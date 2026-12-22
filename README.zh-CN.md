# dynload

面向 [Lin](https://github.com/linlang-dev/lin) 语言的跨平台安全动态库加载底座。

Cross-platform safe dynamic library loading foundation for Lin.

[English](./README.md) | [简体中文](#简体中文)

---

## 简体中文

### 定位

`dynload 0.1.2` 是 Lin FFI 包（`wgpu`、`sdl3`、`raylib`、`miniaudio`、`openal`、`zstd`、`jpeg`、`webp`、`sqlite`、`gfx-ffi`）P0-6/P0-7/P0-8 安全加载器实践的公共地基。它把四类重复加载逻辑收拢为一个包：

- **候选路径解析**：显式路径精确匹配、环境变量覆盖、有序去重默认候选。
- **并发串行化**：基于预置令牌 `Channel[Bool]` 信号量的协作式 `LoaderLock`（不自旋、无原子自旋锁，`--race` 可识别同步关系，协作协程不会饿死持锁者）。
- **原子切换注册表**：`SafeRegistry[T]` 先通过调用方回调解析**全部**符号再发布；失败只关闭刚打开的新句柄并保留既有状态；成功替换将旧句柄移入退休列表，永不提前 `dlclose`。
- **轻量原生封装**：Unix/macOS 的 `dlopen`/`dlsym`/`dlclose` 与 Windows 的 `LoadLibraryA`/`GetProcAddress`/`FreeLibrary`，句柄支持值拷贝、幂等 `Close` 与关闭后误用拦截。

本包核心**按设计使用** `core.ffi`（C ABI 类型与 `CFunc[F]`）、`std.ffi`（`ToCString` 回退）、`std.alloc`（`Free`）与 `@Extern`：它本身就是 Lin FFI 包的加载边界，因此不标记为纯 Lin 包，也不含任何包依赖。平台后端分别隔离在 `src/dynload_unix.lin` 与 `src/dynload_windows.lin`。

### 特性

- **`ResolveCandidates(explicitPath, envVar, defaultNames)`**：`explicitPath` 非空时仅返回 `[explicitPath]`（精确路径，不做环境变量/默认回退）；否则查找环境变量 **`envVar`**（参数是变量名，不是变量值），非空则优先加入，再按顺序追加非空 `defaultNames`，保序去重，且每次返回全新列表。
- **`LoaderLock`**：`New()` 预置一个 `Channel[Bool]` 令牌；`Acquire` 协作式接收令牌；`Release` 归还；`With[R](f)` 自动获取并在正常返回或 panic 时通过 `defer` 释放。
- **`SafeRegistry[T]`**：通用注册表，保存调用方状态 `T`、库路径与句柄。`LoadFrom` / `LoadCandidates` 先打开新句柄，在**注册表锁之外**调用 `resolver(handle, path) -> T ! DynError`（回调内可安全读取 `Current()`），全部符号解析成功后才原子发布；任一失败只关闭新句柄、保持原状态不变；成功替换将旧句柄推入永不卸载的退休列表。`Current`、`CurrentPath`、`IsLoaded`、`RetiredCount` 提供加锁快照。
- **原生封装**：`DynHandle`（共享生命周期、幂等 `Close`、关闭后 `Sym`/`Raw`/`IsValid` 拒绝使用）、`DynSymbol`（`Raw`、`Address`、`AsFunc[F]` 转换为 `core.ffi.CFunc[F]`）、`DynError { kind, message }` 与 `ToString`。短路径/符号通过零分配栈上 C 字符串缓冲转换；超长输入回退到加锁的 `std.ffi.ToCString`，并用 `std.alloc.Free` 释放。
- **平台支持**：macOS 使用 `dlopen`/`dlsym`/`dlclose`（`RTLD_LAZY|RTLD_LOCAL = 5`，不污染全局符号命名空间）；Linux/BSD 使用 `dlopen`/`dlsym`/`dlclose`（`RTLD_LAZY = 1`）；Windows 使用 `LoadLibraryA`/`GetProcAddress`/`FreeLibrary`；其他目标可编译并返回结构化 `.OpenFailed`/`.SymbolNotFound`，不做原生调用。

### 安装

在 `lin.toml` 中添加：

```toml
[dependencies]
"lin-community/dynload" = "0.1.2"
```

然后拉取并检查：

```bash
lin fetch
lin check --deny-warnings .
```

要求 Lin `>=0.20.0`（已用官方 `0.20.2` 验证）。

### 快速上手

#### 候选路径解析

```lin
import dynload

let defaults: List[String] = ["libfoo.dylib", "/usr/local/lib/libfoo.dylib"]
// 显式路径独占（忽略环境变量与默认候选）。
let exact = dynload.ResolveCandidates("/opt/libfoo.dylib", "LIN_FOO_LIB", defaults)

// 显式路径为空：读取 LIN_FOO_LIB，再按顺序追加默认候选并去重。
let search = dynload.ResolveCandidates("", "LIN_FOO_LIB", defaults)
```

#### 带任意 API 状态的安全注册表

```lin
import core.ffi
import dynload

struct FooApi {
	add: ffi.CFunc[(I64, I64) -> I64]
}

fun ResolveFoo(handle: dynload.DynHandle, path: String) -> FooApi ! dynload.DynError {
	// 返回前解析全部必需符号；缺失任一符号则中止发布。
	let sym = try dynload.Sym(handle, "foo_add")
	.Ok(FooApi{ add: sym.AsFunc[(I64, I64) -> I64]() })
}

fun LoadFoo() -> FooApi ! dynload.DynError {
	let registry = dynload.SafeRegistry[FooApi].New()
	let candidates = dynload.ResolveCandidates("", "LIN_FOO_LIB", ["libfoo.dylib"])
	registry.LoadCandidates(candidates, ResolveFoo)
}
```

#### 直接使用封装

```lin
import dynload

fun Probe() -> Bool {
	let handle = match dynload.Open("/usr/lib/libSystem.B.dylib") {
		.Ok(h) => h
		.Err(_) => return false
	}
	defer {
		dynload.Close(handle)
	}
	match dynload.Sym(handle, "strlen") {
		.Ok(sym) => sym.Address() > 0usize
		.Err(_) => false
	}
}
```

### 生命周期与安全语义

1. **先解析全部符号再发布**：`SafeRegistry` 把新句柄交给调用方 resolver，只有返回 `.Ok(T)` 才发布 `T`；回调失败绝不暴露半初始化 API 表。
2. **失败保留状态且只关闭新句柄**：`Open` 失败或 resolver 返回 `.Err` 时，仅关闭刚打开的 `DynHandle`，当前条目、路径与退休列表保持不变。
3. **退休句柄永不提前关闭**：成功替换把旧句柄移入注册表退休列表；调用方缓存的旧函数指针在进程生命周期内仍可调用，映射由 OS 在退出时回收。`RetiredCount()` 暴露列表长度供测试与诊断。
4. **resolver 在锁外运行**：调用回调期间注册表不持锁，因此 resolver 内可调用 `Current()` 等读取方法而不会死锁；只有短暂的发布/读取临界区持有 `LoaderLock`。
5. **拷贝安全的句柄生命周期**：`DynHandle` 值拷贝共享同一生命周期状态；`Close` 在卸载前先标记所有副本为已关闭，且幂等，之后 `Sym`/`Raw` 不会触碰悬空句柄。但调用方仍不得在显式 `Close` 所属句柄后继续调用缓存函数指针；需要长期保留旧指针时请使用 `SafeRegistry`。
6. **协作式锁**：`LoaderLock` 使用预置 `Channel[Bool]` 令牌，通过通道阻塞而非自旋等待；不可重入，请勿在其临界区内再次 `Acquire`/`With` 同一把锁。通道操作对 `lin test --race` 可见。

### 平台支持

| 平台 | Open | Sym | Close | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| macOS | `dlopen`（`lib: "dl"`） | `dlsym` | `dlclose` | `RTLD_LAZY\|RTLD_LOCAL = 5`，打开的库不污染全局符号命名空间；`/usr/lib/libSystem.B.dylib` 等系统库由 dyld shared cache 解析。 |
| Linux / BSD | `dlopen`（`lib: "dl"`） | `dlsym` | `dlclose` | `RTLD_LAZY = 1`。 |
| Windows | `LoadLibraryA`（`kernel32`） | `GetProcAddress` | `FreeLibrary` | 路径转换为 NUL 结尾的 UTF-8 C 字符串（短输入走栈缓冲，超长走 `std.ffi.ToCString` 回退）后传给 ANSI 入口。 |
| 其他目标 | 不支持 | 不支持 | 空操作 | 返回结构化错误，不 panic。 |

### 已知限制

- **核心即 FFI 边界**：核心导入 `core.ffi`、`std.ffi`、`std.alloc` 并声明 `@Extern` 原生入口，不是 `[pure]` 包，仅供需要动态加载的 FFI 包使用。
- **Windows ANSI 代码页**：`LoadLibraryA` 沿用现有 Lin 加载器约定；路径包含当前 ANSI 代码页外字符时可能无法打开，请使用 ASCII 路径或将 DLL 放入 `PATH`。
- **RTLD_LAZY**：与现有 Lin 加载器一致采用延迟绑定；缺失数据符号仍由 `dlsym` 报错，未解析的延迟函数重定位会在库首次使用时暴露。macOS 打开标志为 `RTLD_LAZY|RTLD_LOCAL = 5`（不污染全局符号命名空间），其他 Unix 目标为 `RTLD_LAZY = 1`。
- **锁不可重入**：`LoaderLock` 是简单互斥锁；`SafeRegistry` 已把回调移出锁外，但直接使用者不得在同一把锁的临界区内递归 `With`。
- **不显式卸载当前状态**：`SafeRegistry` 不提供 `Unload`/`Clear`；已加载库与退休句柄保持映射直到进程退出，避免缓存函数指针 UAF。
- **无符号缓存**：`Sym` 每次调用都执行原生查找；`SafeRegistry` 调用方应在自己的 `T` 表中一次解析全部符号。

### 开发检查

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
```

CI 在 Ubuntu、Windows 上使用官方 Lin `0.20.2` 执行相同门禁，并提供可选手动触发的 macOS workflow dispatch 任务。

### 许可证

Apache-2.0，详见 [LICENSE](./LICENSE)。
