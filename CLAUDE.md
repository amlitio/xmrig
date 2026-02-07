# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

XMRig is a high-performance, cross-platform C++ cryptocurrency miner supporting RandomX, KawPow, CryptoNight, AstroBWT, and Argon2 algorithms. It supports CPU (x64/ARMv8), OpenCL (AMD GPU), and CUDA (NVIDIA GPU via external plugin) backends. Licensed under GPLv3.

## Build Commands

```bash
# Standard build (from repo root)
mkdir build && cd build
cmake .. && make

# Debug build
cmake -DCMAKE_BUILD_TYPE=Debug .. && make

# Static binary
cmake -DBUILD_STATIC=ON .. && make

# Disable specific features to speed up compilation
cmake -DWITH_OPENCL=OFF -DWITH_CUDA=OFF .. && make

# Generate OpenCL kernel code (requires Node.js)
npm run build   # runs: node scripts/generate_cl.js
```

Dependencies: libuv (required), hwloc (recommended), OpenSSL (optional, for TLS), libcurl (optional, for HTTP). Build scripts for dependencies are in `scripts/` (build.uv.sh, build.hwloc.sh, build.openssl.sh, build_deps.sh).

## Key CMake Options

| Option | Default | Purpose |
|--------|---------|---------|
| `WITH_RANDOMX` | ON | RandomX algorithm family |
| `WITH_ARGON2` | ON | Argon2 algorithm family |
| `WITH_CN_LITE` / `WITH_CN_HEAVY` / `WITH_CN_PICO` | ON | CryptoNight variants |
| `WITH_ASTROBWT` | ON | AstroBWT algorithm family |
| `WITH_KAWPOW` | ON | KawPow algorithm family |
| `WITH_OPENCL` | ON | AMD GPU backend |
| `WITH_CUDA` | ON | NVIDIA GPU backend |
| `WITH_HTTP` | ON | HTTP API support |
| `WITH_TLS` | ON | OpenSSL/TLS support |
| `WITH_ASM` | ON | Assembly optimizations |
| `WITH_HWLOC` | ON | Hardware topology support |
| `WITH_MSR` | ON | MSR mod & Ryzen fix |
| `WITH_BENCHMARK` | ON | Built-in RandomX benchmark |
| `WITH_DMI` | ON | DMI/SMBIOS reader |
| `WITH_PROFILING` | OFF | Developer profiling |

## Architecture

### Control Flow

```
xmrig.cpp (main) → App → Controller → Miner + Network
```

- **App** (`src/App.h`): Entry point, handles console commands and OS signals. Platform-specific: `App_unix.cpp` / `App_win.cpp`.
- **Controller** (`src/core/Controller.h`): Central coordinator, extends `Base`. Owns `Miner` and `Network`.
- **Miner** (`src/core/Miner.h`): Manages mining backends (`IBackend` implementations). Receives jobs from Network, dispatches to backends.
- **Network** (`src/net/Network.h`): Manages pool connections via strategy pattern (`IStrategy`). Handles job distribution and result submission. Includes donate strategy.

### Source Layout

- **`src/base/`** — Framework foundation (reused across xmrig projects)
  - `kernel/` — Process lifecycle, signal/timer/console listeners
  - `net/` — Stratum protocol client, HTTP client/server, DNS
  - `io/` — Logging (Console, FileLog), JSON config loading
  - `crypto/` — Algorithm enum definitions, coin types
  - `api/` — HTTP API framework
- **`src/backend/`** — Mining backend implementations
  - `cpu/` — CPU mining workers and thread management
  - `opencl/` — OpenCL kernel compilation, AMD GPU workers
  - `cuda/` — CUDA plugin interface (actual CUDA code in external xmrig-cuda repo)
  - `common/` — Shared: `IBackend` interface, `IWorker`, benchmarking, thread management
- **`src/crypto/`** — Algorithm implementations
  - `randomx/` — RandomX PoW (dataset/cache management, JIT)
  - `cn/` — CryptoNight variants (with x86 ASM and ARM NEON)
  - `argon2/` — Argon2 memory-hard hashing
  - `common/` — VirtualMemory (huge pages), memory pools, nonce management
- **`src/core/`** — Application-specific config and control
- **`src/net/`** — High-level networking: `JobResults` aggregation, pool strategies (failover, donate)
- **`src/hw/`** — Hardware info: DMI/SMBIOS reader, hardware API
- **`src/3rdparty/`** — Vendored: rapidjson, fmt, argon2 reference

### Key Design Patterns

- **Interface-driven**: Core abstractions use pure virtual interfaces (`IBackend`, `IClient`, `IStrategy`, `IWorker`, `IMemoryPool`). All listener callbacks follow `I*Listener` pattern.
- **`XMRIG_DISABLE_COPY_MOVE_DEFAULT(ClassName)`**: Macro used on nearly all classes to delete copy/move constructors.
- **Compile-time feature toggles**: `#ifdef XMRIG_FEATURE_*` and `#ifdef XMRIG_ALGO_*` guard optional features throughout the codebase. These map to the CMake `WITH_*` options.
- **Platform abstraction**: OS-specific code in separate `_unix.cpp`/`_win.cpp` files (e.g., `VirtualMemory_unix.cpp`, `App_unix.cpp`).
- **Pimpl**: Some classes use d-pointer pattern (e.g., `Miner` uses `MinerPrivate *d_ptr`).
- **JSON config**: All configuration is JSON-based via rapidjson. Config can be modified at runtime through the HTTP API.

### Build System Structure

CMake includes are modular: `cmake/` contains per-feature cmake files (randomx.cmake, argon2.cmake, asm.cmake, etc.) and `src/base/base.cmake`, `src/backend/backend.cmake` aggregate source lists. The main `CMakeLists.txt` pulls everything together.

## Code Conventions

- All code lives in `namespace xmrig {}`
- C++11 standard (`CMAKE_CXX_STANDARD 11`), C99 for C files
- RTTI disabled (`-fno-rtti`)
- `std::shared_ptr` used for major component ownership (Console, Controller, Signals, Miner, Network)
- Version defined in `src/version.h` (APP_VER_MAJOR/MINOR/PATCH)
- Compiler flags: `-Ofast` for release builds, `-Wall`, AES intrinsics enabled by default on x86
