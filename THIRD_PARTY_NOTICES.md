# Third-Party Notices and Attribution

Project MicroKernel is a Windows compatibility layer and engineering framework built atop several open-source projects. **We do not claim authorship of any upstream runtime, JIT compiler, graphics translator, or third-party library listed below.**

This repository contains documentation and showcase materials only; no third-party source code or binaries are redistributed here. The table below accurately documents the third-party components used in the private development workspace and frozen runtime baselines (up to Cross-Engine Stable V9 / V10 dev candidate).

---

## 1. Core Upstream Foundation

| Project | Role in MicroKernel | Source / Version | License |
| :--- | :--- | :--- | :--- |
| **Lunaria** | Base Android-on-desktop runtime (ELF linker, Dalvik VM interpreter, JNI skeleton, APK parser, host bridges). Kept strictly read-only in `upstream/lunaria/`; MicroKernel extensions are applied via isolated patch manifests. | [github.com/yui0/lunaria](https://github.com/yui0/lunaria) @ `c1935762bd548240b84f9cf56c8b2659331c9ea8` (`src/luna-ui` @ `8a409e03...`) | **MPL-2.0** |
| **Dynarmic** | ARM32 / ARM64 dynamic binary translator (JIT) embedded in Lunaria. | [github.com/merryhime/dynarmic](https://github.com/merryhime/dynarmic) (`6.7.0`, bundled via Lunaria; includes `fmt`, `mcl`, `Zydis`, `Zycore`, `robin-map`, `biscuit`, `oaknut`) | **0BSD** (externals: MIT / BSD / Apache permissive) |

---

## 2. Graphics, Windowing & Runtime Libraries (MSYS2 UCRT64)

The following libraries are linked or dynamically loaded by the Windows x86-64 runtime baseline:

| Component | Binary / Artifact | Purpose | License |
| :--- | :--- | :--- | :--- |
| **ANGLE** | `libEGL.dll`, `libGLESv2.dll` (`mingw-w64-ucrt-x86_64-angleproject`) | OpenGL ES 2.0/3.x to Direct3D 11 translation on Windows | **BSD-3-Clause** |
| **GLFW** | `glfw3.dll` (`3.5.1`) | Windows host window creation and input surface | **zlib / libpng** |
| **OpenSSL** | `libssl-4-x64.dll`, `libcrypto-4-x64.dll` (`4.1.0`) | Guest cryptographic primitives and TLS stack | **Apache-2.0** |
| **ICU4C** | `libicuuc78.dll`, `libicudt78.dll` (`78.3-4`) | Dynamically loaded `Charset` conversion, `Normalizer`, and `UnicodeSet` | **Unicode-3.0** (`Unicode License V3`) |
| **libxml2** | `libxml2-16.dll` (`2.15.4-3`) | Dynamically loaded XML DOM and SAX2 parsing | **MIT** |
| **TRE & libsystre** | `libtre-5.dll`, `libsystre-0.dll` (`1.0.2-3`) | POSIX regular expression engine and wrapper | **BSD-2-Clause** |
| **zlib** | `zlib1.dll`, `libz-1.dll` (`1.4-2`) | Compression / GZIP / ZIP decompression | **zlib** |
| **musl `elf.h`** | Build-time compatibility header (`v1.2.5`) | ELF32/ELF64 struct and relocation constants for UCRT64 builds | **MIT** |
| **MinGW-w64 / GCC Runtime** | `libgcc_s_seh-1.dll`, `libstdc++-6.dll` | C/C++ compiler runtime libraries | **GPL-3.0-or-later WITH GCC-exception-3.1** |
| **winpthreads** | `libwinpthread-1.dll` | POSIX threads runtime on Windows | **MIT / BSD-3-Clause-Clear** |
| **libiconv / gettext** | `libiconv-2.dll`, `libintl-8.dll` | Transitive character-set/locale runtime dependencies (MSYS2 UCRT64) | **LGPL-2.1-or-later** |

---

## 3. Read-Only Research References & Test Workloads

- **soulknight-port** (GPL-3.0): Inspected strictly as a read-only architectural and behavioral reference during Phase 00 feasibility analysis. **Zero code has been copied, derived, or linked** into Project MicroKernel to maintain strict license hygiene.
- **Shattered Pixel Dungeon** (`v4.0.2`, GPL-3.0) and **Daggerfall Unity** (`v1.1.1.2`, MIT): Unmodified open-source Android APKs used solely as external black-box test workloads in local validation; neither APK nor its assets are bundled or redistributed by Project MicroKernel.
- **Intel PresentMon (`PresentMonAPI2.dll` v3.3.0)**: System-installed ETW telemetry service queried at runtime via `ctypes` by the local benchmark harness; not bundled or redistributed.

---

## 4. License Compliance Notes for Future Releases

Project MicroKernel currently does **not** publicly distribute compiled runtime binaries or modified upstream source code. Before any future public binary or source release, the Project Owner will ensure full compliance with all applicable licenses, including:
- **MPL-2.0 (Lunaria)**: Making the source code of any modified MPL-2.0 files publicly available under MPL-2.0 when distributing binaries derived from them.
- **LGPL-2.1-or-later (`libiconv` / `libintl`) & GCC Runtime Exception**: Preserving dynamic linking, bundling full license texts, and providing corresponding source/relinking compliance notices if MSYS2 runtime DLLs are redistributed.
- **Permissive Attribution Notices**: Bundling complete copyright and license texts for ANGLE, Dynarmic, OpenSSL, ICU4C, libxml2, TRE/libsystre, GLFW, zlib, and musl `elf.h` alongside any distributed package.
