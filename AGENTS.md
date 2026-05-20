# memory — Agent Instructions

## Quick commands

```
go test ./...           # run tests (no deps needed)
go build                # verifies compilation
```

No external dependencies beyond Go stdlib. `go.mod` declares `go 1.16`.

## Architecture

Single-package library (`package memory`). Three public API functions live in `doc.go`:

- `TotalMemory() uint64` — physical RAM accessible to the kernel
- `FreeMemory() uint64` — RAM free for applications
- `AvailableMemory() uint64` — estimate of usable memory (includes reclaimable cache/buffers)

Platform implementations are split by build tags:

| File | Platform | Memory source |
|------|----------|---------------|
| `memory_linux.go` | Linux | `syscall.Sysinfo()` for total/free; `/proc/meminfo` MemAvailable for available (falls back to Freeram if /proc unavailable) |
| `memory_darwin.go` | macOS | sysctl (`hw.memsize`, `vm.pagesize`, `vm.page_free_count`, `vm.page_purgeable_count`, `vm.page_speculative_count`) |
| `memory_bsd.go` | FreeBSD/OpenBSD/DragonFly/NetBSD | sysctl (`hw.physmem`, `hw.usermem`) |
| `memsysctl.go` | (bsd helper) | Shared sysctlUint64/sysctlUint32 helpers used by darwin and bsd |
| `memory_windows.go` | Windows | `GlobalMemoryStatusEx` via kernel32.dll |
| `stub.go` | Unsupported platforms | all return 0 |

## Gotchas

- **Fork identity**: This is a fork of `github.com/pbnjay/memory` (license holder is now StnMrshx). `go.mod` says `github.com/stnmrshx/memory`, but `example_test.go` still imports the original `github.com/pbnjay/memory`. If you update the module path, fix the example import too.
- **`README.md` GoDoc link** still points to the original `pbnjay/memory` godoc.org URL — not incorrect, just the upstream mirror.
- **Linux `/proc/meminfo`**: `AvailableMemory()` falls back silently to `FreeMemory()` if `/proc/meminfo` cannot be opened or `MemAvailable` line is missing (common in containers without full /proc).
- **Darwin available memory** includes purgeable + speculative pages, not just free. This differs from FreeMemory on macOS.
- **32-bit Linux**: `TotalMemory()` and `FreeMemory()` cast `uint32` fields to `uint64` explicitly — never overflow on 32-bit kernels.

## Style conventions

- Uses legacy `// +build` directives (not only `go:build`), so it compiles back to Go 1.16.
- Platform files use the same build tag prefix but split darwin and bsd implementations differently — darwin has its own platform file, bsd shares one.
- All platform functions return `0` on failure rather than panicking.
