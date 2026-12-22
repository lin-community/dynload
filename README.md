# dynload

Cross-platform safe dynamic library loading foundation for the [Lin](https://github.com/linlang-dev/lin) programming language.

面向 Lin 的跨平台安全动态库加载底座。

[English](#english) | [简体中文](./README.zh-CN.md)

---

## English

### Positioning

`dynload 0.1.2` is the shared loader foundation extracted from the P0-6/P0-7/P0-8 hardening patterns used by Lin FFI packages (`wgpu`, `sdl3`, `raylib`, `miniaudio`, `openal`, `zstd`, `jpeg`, `webp`, `sqlite`, `gfx-ffi`). It centralizes four pieces of loader logic so every FFI package gets the same safety behavior by importing one package:

- **Candidate resolution**: exact explicit paths, environment-variable overrides, ordered deduplicated defaults.
- **Serialization**: a cooperative `LoaderLock` built on a seeded `Channel[Bool]` semaphore (no atomic spinlock, so `--race` sees the synchronization and cooperative coroutines cannot starve lock owners).
- **Atomic registry**: `SafeRegistry[T]` resolves all symbols through a caller callback before publishing, closes only the freshly opened handle on failure, preserves existing state on failure, and retires old handles on successful swaps without ever calling `dlclose` early.
- **Thin native wrappers**: `Open`, `Sym`, `Close` around `dlopen`/`dlsym`/`dlclose` on Unix/macOS and `LoadLibraryA`/`GetProcAddress`/`FreeLibrary` on Windows, with a closed-state handle that is safe to copy and close idempotently.

This package intentionally uses `core.ffi` (C ABI types and `CFunc[F]`), `std.ffi` (`ToCString` fallback), `std.alloc` (`Free`), and `@Extern` at its core: it **is** the FFI loader boundary for Lin packages. It is not marked as a pure-Lin package and contains no package dependencies. Platform backends are isolated in `src/dynload_unix.lin` and `src/dynload_windows.lin`.

### Features

- **`ResolveCandidates(explicitPath, envVar, defaultNames)`**: when `explicitPath` is non-empty, returns **only** `[explicitPath]` (exact, no env/default fallback). Otherwise looks up environment variable **`envVar`** (the variable name, not a value), adds its non-empty value first, then non-empty `defaultNames`, deduplicating while preserving order and always returning a fresh list.
- **`LoaderLock`**: `New()` seeds one `Channel[Bool]` token; `Acquire` receives it cooperatively; `Release` returns it; `With[R](f)` acquires, runs `f`, and releases via `defer` on normal return or panic.
- **`SafeRegistry[T]`**: generic registry storing caller state `T` plus library path and handle. `LoadFrom` / `LoadCandidates` open a fresh handle, invoke `resolver(handle, path) -> T ! DynError` **outside** the registry lock (so callbacks may safely read `Current()`), publish atomically only after all symbols resolve, close the fresh handle on any resolver failure, keep the previous state untouched on failure, and push replaced handles into a never-unloaded retired list. `Current`, `CurrentPath`, `IsLoaded`, and `RetiredCount` provide synchronized snapshots.
- **Native wrappers**: `DynHandle` (copyable shared lifecycle, idempotent `Close`, checks on `Sym`/`Raw`/`IsValid` after close), `DynSymbol` (`Raw`, `Address`, `AsFunc[F]` cast to `core.ffi.CFunc[F]`), `DynError { kind, message }` with `ToString`. Short paths/symbols are converted through a zero-allocation stack C-string buffer; long inputs use a locked `std.ffi.ToCString` fallback freed with `std.alloc.Free`.
- **Platform support**: macOS (`dlopen`/`dlsym`/`dlclose` with `RTLD_LAZY|RTLD_LOCAL = 5`, no global symbol pollution), Linux/BSD (`dlopen`/`dlsym`/`dlclose` with `RTLD_LAZY = 1`), Windows (`LoadLibraryA`/`GetProcAddress`/`FreeLibrary`). Other targets compile and return structured `.OpenFailed`/`.SymbolNotFound` errors without unsafe native calls.

### Installation

Add the package to `lin.toml`:

```toml
[dependencies]
"lin-community/dynload" = "0.1.2"
```

Then fetch and check:

```bash
lin fetch
lin check --deny-warnings .
```

Requires Lin `>=0.20.0` (validated with official Lin `0.20.2`).

### Quick Start

#### Resolve candidates

```lin
import dynload

let defaults: List[String] = ["libfoo.dylib", "/usr/local/lib/libfoo.dylib"]
// Explicit path wins exclusively (environment and defaults are ignored).
let exact = dynload.ResolveCandidates("/opt/libfoo.dylib", "LIN_FOO_LIB", defaults)

// Empty explicit path: read LIN_FOO_LIB, then append defaults in order without duplicates.
let search = dynload.ResolveCandidates("", "LIN_FOO_LIB", defaults)
```

#### Safe registry with arbitrary API state

```lin
import core.ffi
import dynload

struct FooApi {
	add: ffi.CFunc[(I64, I64) -> I64]
}

fun ResolveFoo(handle: dynload.DynHandle, path: String) -> FooApi ! dynload.DynError {
	// Resolve ALL required symbols before returning; a missing symbol aborts publication.
	let sym = try dynload.Sym(handle, "foo_add")
	.Ok(FooApi{ add: sym.AsFunc[(I64, I64) -> I64]() })
}

fun LoadFoo() -> FooApi ! dynload.DynError {
	let registry = dynload.SafeRegistry[FooApi].New()
	let candidates = dynload.ResolveCandidates("", "LIN_FOO_LIB", ["libfoo.dylib"])
	registry.LoadCandidates(candidates, ResolveFoo)
}
```

#### Direct loader wrappers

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

### Lifecycle and Safety Semantics

1. **Resolve all symbols before publishing**: `SafeRegistry` passes the fresh handle to the caller's resolver. Only when the resolver returns `.Ok(T)` is `T` published; callback failure never exposes a half-initialized API table.
2. **Failure preserves state and closes only the fresh handle**: if `Open` fails or the resolver returns `.Err`, the registry closes only the just-opened `DynHandle` and leaves the current entry, path, and retired list unchanged.
3. **Retired handles are never closed early**: a successful replacement moves the old handle into the registry's retired list. Old function pointers cached by callers remain callable for process lifetime; the OS reclaims mappings at exit. `RetiredCount()` exposes the list length for tests and diagnostics.
4. **Resolver runs unlocked**: the registry does not hold its lock while invoking `resolver`, so a resolver may call `Current()` or other read methods without deadlocking. Only the short publish/read critical sections take the `LoaderLock`.
5. **Copy-safe handle lifecycle**: `DynHandle` copies share one lifecycle state; `Close` marks all copies closed before unloading, is idempotent, and prevents later `Sym`/`Raw` calls from touching a dangling library handle. It is still the caller's responsibility not to invoke cached function pointers after explicitly closing the handle that owns them; use `SafeRegistry` to keep retired handles mapped.
6. **Cooperative lock**: `LoaderLock` uses a seeded `Channel[Bool]` token and blocks through the channel runtime rather than spinning. It is non-reentrant; do not call `Acquire`/`With` on the same lock from inside its own critical section. The channel operations are visible to `lin test --race`.

### Platform Support

| Platform | Open | Sym | Close | Notes |
| :--- | :--- | :--- | :--- | :--- |
| macOS | `dlopen` (`lib: "dl"`) | `dlsym` | `dlclose` | `RTLD_LAZY\|RTLD_LOCAL = 5`; opened libraries do not pollute the global symbol namespace. System libraries such as `/usr/lib/libSystem.B.dylib` resolve from the dyld shared cache. |
| Linux / BSD | `dlopen` (`lib: "dl"`) | `dlsym` | `dlclose` | `RTLD_LAZY = 1`. |
| Windows | `LoadLibraryA` (`kernel32`) | `GetProcAddress` | `FreeLibrary` | Path converted to a NUL-terminated UTF-8 C string (stack buffer for short inputs, `std.ffi.ToCString` fallback for long inputs) and passed to the ANSI entry point. |
| Other targets | unsupported | unsupported | no-op | Returns structured errors, never panics. |

### Known Limitations

- **FFI by design**: the core imports `core.ffi`, `std.ffi`, `std.alloc`, and declares `@Extern` native entry points; it is not a `[pure]` package and should only be used by FFI-facing packages.
- **Windows ANSI code page**: `LoadLibraryA` follows the existing Lin loader convention. Library paths containing characters outside the active ANSI code page may not open on Windows; use an ASCII path or place the DLL on `PATH`.
- **RTLD_LAZY**: symbol resolution uses lazy binding like the existing Lin loaders; missing data symbols are still reported by `dlsym`, while unresolved lazy function relocations surface when the loaded library first uses them. On macOS the open flags are `RTLD_LAZY|RTLD_LOCAL = 5` (no global symbol pollution), while other Unix targets use `RTLD_LAZY = 1`.
- **Non-reentrant lock**: `LoaderLock` is a simple mutex. `SafeRegistry` keeps callbacks outside its lock, but direct users must not recursively call `With` on the same lock.
- **No explicit unload of current state**: `SafeRegistry` has no `Unload`/`Clear` operation; loaded libraries and retired handles stay mapped until process exit to avoid use-after-free of cached function pointers.
- **No symbol caching**: `Sym` performs a native lookup on every call; `SafeRegistry` callers resolve all symbols once into their own `T` table.

### Development

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
```

CI runs the same gates on Ubuntu and Windows with official Lin `0.20.2`, plus an optional manual macOS workflow dispatch job.

### License

Apache-2.0. See [LICENSE](./LICENSE).
