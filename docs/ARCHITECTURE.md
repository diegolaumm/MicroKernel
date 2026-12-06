# Project MicroKernel — Technical Architecture

This document describes the verified technical architecture of **Project MicroKernel** as implemented through **Cross-Engine Stable V9** (126-patch manifest) and the accepted **V10 Development Candidate** (127 patches, Windows TLS Trust Bridge).

---

## 1. Design Philosophy

Project MicroKernel is designed around four engineering principles:
1. **Translation Layer Over Full VM**: Avoid booting a Linux kernel, Zygote, or full Android OS stack. Execute guest ARM32/ARM64 ELF libraries and Dalvik (`classes*.dex`) bytecode directly inside a native Windows x86-64 host process.
2. **Strict Upstream Isolation**: Keep the upstream [Lunaria](https://github.com/yui0/lunaria) repository (`c1935762...`) strictly read-only. All Windows extensions, security hardenings, and Android API implementations are delivered as ordered, LF-normalized patches tracked by SHA-256 manifests and built in clean, isolated staging directories.
3. **Fail-Closed Security & Memory Safety**: Reject malformed ZIP/ELF inputs, overlapping `MAP_FIXED` overwrites, untrusted or unverified certificate stores, and unauthorized cross-package library loads rather than silently falling back.
4. **Target-Driven Pragmatism**: Implement Android Framework and Bionic APIs based on observed workload requirements and reproducible test fixtures rather than chasing full AOSP parity.

---

## 2. Layered System Architecture

```mermaid
flowchart TD
    subgraph Tooling["MicroKernel Standalone Tooling & Verification"]
        Analyzer["Read-Only APK Static Analyzer (Python)"]
        Bench["Telemetry & Benchmark Harness (PresentMonAPI2 + Win32 + PDH)"]
        Builder["Manifest-Driven Clean Build & SHA-256 Inventory Pipeline"]
    end

    subgraph Runtime["Windows x86-64 Compatibility Runtime (Lunaria Base + 126/127 Ordered Patches)"]
        Staging["Case-Sensitive APK Staging & .res-cache"]
        Loader["Transactional Split Native ELF Loader & Bounded Linker"]
        DVM["Dalvik VM Interpreter & Isolated Split JNI Bridge"]
        JIT["Dynarmic 6.7.0 (ARM64 / ARM32 Dynamic Binary Translator)"]
        VMem["Windows Explicit Commit & Restricted Mapping Layer"]
        Framework["Android Framework & Services (PackageManager, Handler/Looper, SystemClock, NIO)"]
        Subsys["Runtime Subsystems (ICU4C, libxml2, TRE Regex, Win32 CryptoAPI TLS Bridge)"]
    end

    subgraph Host["Windows 11 x86-64 Host Platform"]
        Gfx["ANGLE (EGL / GLES 2.0–3.0 -> Direct3D 11) + GLFW 3"]
        Audio["WASAPI / WinMM Audio Pull Thread + MediaFoundation / Vorbis"]
        WinAPI["Win32 VirtualAlloc / CRYPT32 / Host Filesystem"]
    end

    Analyzer -.-> Staging
    Builder --> Runtime
    Staging --> Loader
    Loader --> JIT
    DVM <--> JIT
    DVM --> Framework
    Framework --> Subsys
    JIT --> VMem
    VMem --> WinAPI
    Subsys --> WinAPI
    DVM --> Gfx
    JIT --> Gfx
    Framework --> Audio
    Bench -.-> Host
```

---

## 3. Core Subsystems

### 3.1 ARM32 / ARM64 Dynamic Binary Translation (Dynarmic)
- **Foundation**: Uses upstream Lunaria's integration of **Dynarmic 6.7.0** (0BSD) compiled for Windows x86-64 under MSYS2 UCRT64 (`GCC 16.2` / `C++20`, `-msse4.2 -mpopcnt`, `DYNARMIC_IPO=OFF`).
- **Execution**: Translates guest AArch64 (`arm64-v8a`) and AArch32 (`armeabi-v7a`) native libraries (such as Unity's `libmain.so`, `libunity.so`, `libil2cpp.so`, and LibGDX's `libgdx.so` / `libgdx-freetype.so`) into x86-64 machine code on the fly.
- **Host Compatibility**: Validated on 13th Gen Intel Core i3-1315U (SSE4.2, AVX, AVX2, NX/DEP; no AVX-512 required).

### 3.2 Windows Memory Management & Restricted Mapping
- **Problem Addressed**: On 7.65 GiB RAM Windows hosts, eager `VirtualAlloc(..., MEM_RESERVE | MEM_COMMIT, ...)` of a 4 GiB guest address space immediately consumed ~4.5 GiB of Windows system commit charge before game initialization.
- **Implemented Architecture**:
  - **Explicit Commit & Guarded Mapping (Phase 03–04B)**: Replaces eager full-range commit with explicit commit management and strict page-protection tracking. Cross-view `MAP_FIXED` overlays that would silently corrupt existing file mappings are rejected (`ENOTSUP`) before destructive modification.
  - **Runtime Reclamation & DirectBuffer Contracts (V8–V9)**: Added runtime `MappedByteBuffer` reclamation, FreeType face-lease failure-path cleanup, and explicit external `ByteBuffer` memory-safety contracts for JNI/AudioTrack paths (closing host/guest memory safety defects verified under independent review).
  - **Known Limitation**: Because the DVM currently lacks a full tracing garbage collector and conservatively retains some direct buffers until shutdown, Private Bytes still grow over multi-minute sessions (measured at `+156.03 MiB/min` in minutes 4–5 of a 300 s benchmark).

### 3.3 Secure Split APK Staging & Transactional Native Loader
- **Case-Sensitive APK Resources on NTFS (V9)**: Commercial Android APKs frequently obfuscate `res/` entries with case-colliding names (e.g., `res/a.xml` vs. `res/A.xml`). Project MicroKernel blocks raw `res/` extraction onto case-insensitive NTFS, serves ZIP entries directly using case-sensitive lookup, and routes host-path-dependent UI/font lookups through a content-hashed `.res-cache/<sha256(exact_name)><ext>` directory.
- **Transactional Split Native Loader (V5–V6)**:
  - Supports both `ZIP_STORED` and `ZIP_DEFLATED` native `.so` entries across base and Split APKs, with cross-split `DT_NEEDED` dependency resolution.
  - Enforces immutable host-side ELF metadata, bounded allocation budgets (16 MiB / 64 MiB), and a 5-state transactional module state machine.
  - Nested `link_split_library` calls cannot publish symbols prematurely; pre-execution failures roll back locally, while post-execution (`JNI_OnLoad`) failures trigger a controlled fail-stop (`exit(70)`).
  - Separates Split JNI implicit bindings (`g_split_jni_exports64`) and transactional `RegisterNatives` scopes so unpublished or failed libraries never leak symbols into active resolution tables.

### 3.4 Graphics Translation (ANGLE Direct3D 11)
- **Pipeline**: Guest EGL and OpenGL ES 2.0 / 3.0 calls are bridged to **ANGLE** (`libEGL.dll`, `libGLESv2.dll`) configured with the **Direct3D 11** backend (`LUNARIA_ANGLE_BACKEND=d3d11`) and **GLFW 3** windowing on Intel UHD Graphics.
- **Hardening (V1 & V8)**: Resolved EGL context ownership edge cases, GLES20 text/buffer handling, FreeType CJK font rendering (`segoeui.ttf` + `msyh.ttc`), and clean `WM_CLOSE` teardown ordering (joining worker threads prior to resource teardown).

### 3.5 Audio Subsystem
- **Host Output (V3)**: Pull-thread audio backend supporting WASAPI / WinMM with deterministic state machine recovery, ownership gates, and clean shutdown sequencing.
- **Android APIs (V3, V7, V9)**: `AudioTrack` (legacy 7-int and modern PCM constructors, single-VM session IDs, verified external `ByteBuffer` writes with accurate short-write progress) and `SoundPool` multi-voice playback.
- **Compressed Audio Decoding (V7)**: Host decoding for MP3 (mono/stereo + ID3v2), AAC ADTS, M4A, and Ogg Vorbis (`libvorbis`) with strict memory/truncation budgets.

### 3.6 Android Framework, Internationalization & TLS Trust
- **Text, XML & Regex (V2, V7)**:
  - **ICU4C 78.3**: Dynamically loaded exclusively from the executable directory (`LOAD_LIBRARY_SEARCH_*` anti-hijacking) providing streaming `CharsetDecoder` / `CharsetEncoder` / `InputStreamReader`, `Normalizer`, and `UnicodeSet` (validated against 12,620 ICU4C reference differential tests).
  - **libxml2**: Dynamically loaded DOM and SAX2 XML parsers.
  - **TRE / libsystre**: Thread-safe POSIX regex (`g_regex_mu`, `REG_STARTEND`) with bundled licenses.
- **Framework Core (V4, V9)**: `SystemClock` (`uptimeMillis`, `elapsedRealtime`, interruptible `sleep`), `Handler`/`Looper` message queue (`dispatchMessage`, `quitSafely`, post-quit rejection), and `PackageManager` API 33 typed flags (`PackageInfoFlags`, `ApplicationInfoFlags`, `ComponentInfoFlags`, `ResolveInfoFlags`) with component metadata resolution.
- **Windows TLS Trust Bridge (V10 Candidate — Accepted)**:
  - Integrates Windows `CRYPT32.dll` (`ROOT` and `DISALLOWED` stores) into guest OpenSSL verification.
  - Implements three-state fail-closed property inspection for `CERT_DISALLOWED_FILETIME_PROP_ID` (including 0-byte Windows AuthRoot disallow markers) and `CERT_DISALLOWED_ENHKEY_USAGE_PROP_ID`.
  - Any enumeration or property-read error rolls back partial sets and fails closed (`LUNA_CERTS_ERR_SYSTEM` / chain rejection). Explicit `SSL_CERT_FILE` overrides remain strictly isolated from system roots.

---

## 4. Planned Architectural Extensions (Not Yet Implemented)

- **Long-Run Memory Management**: Investigating direct-buffer lifetime reclamation and GC strategies to eliminate monotonic Private Bytes growth.
- **Guest Scheduler & CPU Accounting**: Resumable cooperative `Looper.loop()` support and true per-thread guest CPU time tracking (`currentThreadTimeMillis()`).
- **Verified App Identity & Managed RSA Keystore**: Legitimate, spec-compliant keystore design bound to verified APK identity (strictly preserving platform security boundaries).
- **Persistent Translation / Warmup Caching (Phase 07)**: Evaluating safe, hash-verified pre-JIT warmup lists or translation caching to reduce cold-start compilation spikes.
- **Standalone Windows Launcher (Phase 08)**: Unifying the APK Static Analyzer, declarative game profiles, cache lifecycle manager, and telemetry collector into a lightweight native Windows UI.
