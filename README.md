# Project MicroKernel

**A lightweight, performance-oriented Android compatibility runtime for Windows x86-64 — running unmodified ARM32/ARM64 Android games directly on Windows without a full Android VM.**

![Platform](https://img.shields.io/badge/Platform-Windows%20x86--64-0078D4?style=flat-square)
![Target ABI](https://img.shields.io/badge/Guest%20ABI-ARM64%20%7C%20ARM32-2563EB?style=flat-square)
![Graphics](https://img.shields.io/badge/Graphics-ANGLE%20Direct3D%2011-0D9488?style=flat-square)
![Frozen Baseline](https://img.shields.io/badge/Frozen%20Baseline-Stable%20V9%20(126%20Patches)-16A34A?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active%20R%26D%20(0.0.1--dev)-D97706?style=flat-square)

---

## Highlights at a Glance

| Metric / Milestone | Verified Result | Scope & Conditions |
| :--- | :--- | :--- |
| **Steady-State Displayed FPS** | **`58.61 FPS`** | **Stable V8**, 300 s *Shattered Pixel Dungeon 4.0.2* (`1280×720`, ANGLE D3D11, `AUDIO=1`, Post-15s Game SwapChain via `PresentMonAPI2`) |
| **Warm Startup Latency** | **`~2.5–3.2 s`** *(Estimated)* | **Stable V8**, APK cache hit to first game frame (vs. `~5.5–6.9 s` est. cold start; `116.7 ms` first window, `708.4 ms` first DXGI present) |
| **Dual-Engine Validation** | **LibGDX + Unity ARM64 IL2CPP** | Verified on *Shattered Pixel Dungeon 4.0.2* (LibGDX) & *Daggerfall Unity 1.1.1.2* (Unity `2022.3.30f1` IL2CPP, GLES 3.0) on Intel UHD Graphics |
| **Reproducible Baselines** | **9 Frozen Baselines (V1–V9)** | Immutable patch manifests + per-file SHA-256 inventories (`126` patches in Stable V9; `127`-patch V10 TLS candidate not yet frozen) |

> **Hardware Target**: Mainstream Windows 11 laptops without discrete GPUs — all benchmarks measured on an **Intel Core i3-1315U**, **7.65 GiB RAM**, and **Intel UHD Graphics**.

### Quick Navigation

- [Technical Architecture](docs/ARCHITECTURE.md) — Subsystems, Dynarmic JIT, restricted memory mapping, transactional ELF loader, ANGLE D3D11, and TLS bridge
- [Verified Benchmarks & Methodology](benchmarks/RESULTS.md) — `PresentMonAPI2` ETW telemetry, startup breakdown, hardware specs, and non-claims
- [Development Roadmap](ROADMAP.md) — Phase-gated progression, V1–V9 frozen baseline history, and upcoming optimization targets
- [Engineering Workflow](docs/DEVELOPMENT_WORKFLOW.md) — Human-led, multi-agent governance and anti-hallucination evidence rules
- [Third-Party Notices](THIRD_PARTY_NOTICES.md) — Upstream attributions and license compliance (MPL-2.0, 0BSD, BSD-3-Clause, Unicode-3.0, Apache-2.0)
- [Screenshots & Capture Guide](screenshots/README.md) — Benchmark charts and instructions for live desktop captures

---

## System Architecture

```mermaid
flowchart LR
    APK["Unmodified Android APK\n(ARM64 / ARM32 ELF + DEX)"] --> Staging["Case-Sensitive Staging\n& .res-cache"]
    Staging --> Loader["Transactional Split\nNative ELF Loader"]
    Staging --> DVM["Dalvik VM & Isolated\nSplit JNI Bridge"]
    Loader --> JIT["Dynarmic 6.7.0\nARM64/ARM32 -> x86-64"]
    DVM <--> JIT
    DVM --> Framework["Android Framework, ICU4C,\nlibxml2, Regex & TLS Bridge"]
    JIT --> VMem["Explicit Windows Commit\n& Guarded Mapping"]
    JIT --> ANGLE["ANGLE (EGL / GLES 2–3\n-> Direct3D 11) + GLFW"]
    Framework --> Audio["WASAPI / WinMM Audio\n+ MediaFoundation / Vorbis"]
    VMem --> WinHost["Windows 11 x86-64 Host\n(Intel Core i3 + UHD Graphics)"]
    ANGLE --> WinHost
    Audio --> WinHost
```

---

## Runtime Demonstration & Verified Telemetry

### Live Windows 11 Desktop Execution (Cross-Engine)

Unmodified Android APKs executing directly on Windows 11 x86-64 (Intel Core i3-1315U + Intel UHD Graphics) via ANGLE Direct3D 11—no full Android VM:

| *Shattered Pixel Dungeon 4.0.2* (LibGDX) | *Daggerfall Unity 1.1.1.2* (Unity ARM64 IL2CPP) |
| :---: | :---: |
| ![Shattered Pixel Dungeon on Windows 11 via ANGLE D3D11](screenshots/shatteredpd-windows-d3d11.png) | ![Daggerfall Unity ARM64 IL2CPP on Windows 11 via ANGLE D3D11](screenshots/daggerfall-unity-arm64-3d.png) |
| *GLES 2.0 + CJK FreeType font rendering on Windows 11* | *ARM64 IL2CPP + GLES 3.0 3D scene rendering on Intel UHD Graphics* |

### Verified Performance Telemetry (Stable V8)

All charts below are generated directly from raw `PresentMonAPI2` ETW and Win32 `1 Hz` telemetry logs collected on **Stable V8** (*Shattered Pixel Dungeon 4.0.2*, `1280×720`, ANGLE Direct3D 11, `AUDIO=1`). Internal emulator present counters are never reported as displayed FPS.

| Displayed FPS (120s & 300s Runs) | Cold vs. Warm Startup Breakdown |
| :---: | :---: |
| ![Displayed FPS Benchmark](screenshots/fps-benchmark.png) | ![Cold vs Warm Startup](screenshots/startup-cold-vs-warm.png) |

![Memory Usage Over Time](screenshots/memory-usage-over-time.png)

---

## Engineering Challenges Where Grok Can Help

> **Transparency Note**: Grok has **not** participated in Project MicroKernel's development to date. The items below describe the active engineering problems we plan to tackle with Grok if selected for the **Grok for Builders** program.

- **Solving Long-Run Memory Growth**: Investigating why Private Bytes grow at `+156.03 MiB/min` in minutes 4–5 of the 300-second run and designing safe `DirectByteBuffer` / tracing reclamation without regressing memory safety.
- **Reducing Interpreter GIL Contention**: Profiling and mitigating `55.5–386.0 ms` Dalvik interpreter lock waits between guest JNI threads.
- **Framework & Spec-Compliant Compatibility**: Redesigning `AsyncTask` (deferred after Patch `0135` R2 rejection), cooperative `Looper.loop()` scheduling, Java SQLite transaction verification, and a spec-compliant Managed RSA Keystore for commercial titles.
- **Persistent Translation / Warmup Caching**: Evaluating hash-verified pre-JIT warmup strategies to cut cold-start compilation overhead.

---

> **Repository Role**: Public Technical Showcase & Engineering Documentation  
> **Current Frozen Baseline**: Cross-Engine Stable V9 (126-Patch Reproducible Manifest, frozen December 2026)  
> **Active Development Baseline**: V10 Development Candidate (127 Patches — Windows TLS Trust Bridge accepted; V10 not yet frozen)  
> **Development Status**: Active R&D (`0.0.1-dev`) — Not a public end-user release

---

## 1. Project Overview

**Project MicroKernel** is a performance-oriented Android compatibility runtime for **Windows x86-64**, designed to execute unmodified Android APK binaries directly on Windows—specifically targeting mainstream hardware such as Intel integrated graphics and memory-constrained systems (8 GiB RAM)—without booting a full Android virtual machine.

Rather than re-implementing a complete Android operating system or hypervisor-based emulator, Project MicroKernel builds a modular Windows compatibility layer atop the open-source [Lunaria](https://github.com/yui0/lunaria) runtime (MPL-2.0) and [Dynarmic](https://github.com/merryhime/dynarmic) (0BSD) ARM32/ARM64 dynamic binary translator, extending it with Windows-native memory management, graphics translation via [ANGLE](https://chromium.googlesource.com/angle/angle) (Direct3D 11), transactional native library loading, Android Framework & JNI compatibility, audio/text/TLS subsystems, and a rigorous, reproducible verification pipeline.

## 2. Motivation

Running Android applications and games on Windows today typically relies on full-system Android virtual machines or heavy hypervisor-based emulators. On modest Windows laptops (e.g., 8 GiB RAM, Intel Core i3 + Intel UHD Graphics), full VM stacks impose substantial overhead:
- **Memory & Commit Pressure**: Full guest OS kernels, Zygote, SystemServer, and duplicated graphics buffers consume gigabytes of RAM before an application even starts.
- **Cold-Start & Scheduling Overhead**: Booting a full virtualized Android image introduces multi-second startup latency and double-scheduling overhead.
- **Opaque Compatibility**: Debugging native ARM64 ELF/JNI/GLES issues inside black-box emulators is difficult and non-reproducible.

Project MicroKernel investigates an alternative **translation-and-compatibility-layer** approach on Windows: executing guest ARM32/ARM64 ELF binaries and Dalvik bytecode (`classes*.dex`) directly inside a lightweight host process, translating OpenGL ES calls to Direct3D 11 through ANGLE, and bridging only the Android Framework, Bionic, JNI, audio, and TLS APIs actually exercised by target workloads.

## 3. Technical Architecture

Project MicroKernel separates its **unmodified upstream runtime base** from **versioned, manifest-driven Windows extensions and standalone tooling**:

```text
+-------------------------------------------------------------------------+
|               Project MicroKernel (Windows x86-64 Host)                 |
|  APK Static Analyzer  |  Benchmark Harness  |  Manifest Build Pipeline  |
+-----------------------------------+-------------------------------------+
                                    |
+-----------------------------------v-------------------------------------+
|          Compatibility Runtime (Lunaria Base + Ordered Patches)         |
|  +-----------------------+  +-----------------------+  +-------------+  |
|  | ARM32 / ARM64 JIT     |  | Android ELF Linker &  |  | Dalvik VM & |  |
|  | (Dynarmic 6.7.0 DBT)  |  | Transactional Split   |  | JNI Bridge  |  |
|  |                       |  | Native Loader         |  |             |  |
|  +-----------------------+  +-----------------------+  +-------------+  |
|  +-----------------------+  +-----------------------+  +-------------+  |
|  | Windows Memory Mgmt   |  | Android Framework API |  | TLS Trust & |  |
|  | (Explicit Commit &    |  | (PackageManager, NIO, |  | ICU4C / XML |  |
|  |  Guarded Mapping)     |  |  Handler/Looper, GZIP)|  | / Regex     |  |
|  +-----------------------+  +-----------------------+  +-------------+  |
+-------------------+---------------------------+-------------------------+
                    |                           |
       +------------v-----------+  +------------v------------+
       | Graphics Backend       |  | Audio & Host I/O        |
       | ANGLE (EGL / GLES 2/3  |  | WASAPI / WinMM Pull     |
       | -> Direct3D 11) + GLFW |  | + MediaFoundation / Ogg |
       +------------------------+  +-------------------------+
```

Key architectural pillars:
- **ARM32 / ARM64 Execution**: Dynarmic 6.7.0 dynamic binary translation targeting Windows x86-64 (SSE4.2 / AVX2 host support) with an isolated MSYS2 UCRT64 build pipeline.
- **Memory Management**: Explicit Windows virtual memory commit and strict page-protection boundaries replacing unsafe fixed-mapping overlays, keeping footprint manageable on 7.65 GiB RAM hosts.
- **Transactional Split APK & Native Loader**: Verified ELF loading for single and Split APKs (`ZIP_STORED` and `ZIP_DEFLATED`), case-sensitive APK resource resolution on case-insensitive NTFS via hashed private cache, isolated JNI binding state, and fail-stop rollback semantics on post-execution init failure.
- **Graphics Translation**: OpenGL ES 2.0/3.x to Direct3D 11 translation via ANGLE (`libEGL.dll` / `libGLESv2.dll`) on Intel UHD Graphics, with EGL ownership hardening and FreeType/CJK font rendering fixes.
- **Android API & JNI Compatibility**: Progressive implementation of Dalvik/JNI DirectByteBuffer ownership contracts, `PackageManager` API 33 typed flags and component metadata, `SystemClock`, `Handler`/`Looper`, `AudioTrack`/`SoundPool` (WASAPI/WinMM + compressed MP3/AAC/M4A/Ogg decoding), ICU4C 78.3 streaming `Charset` conversion, `libxml2` DOM/SAX, POSIX regex (`libtre`/`libsystre`), and a fail-closed Windows CryptoAPI TLS trust bridge (V10 candidate).

For a deeper architectural breakdown, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## 4. Implemented Capabilities

All capabilities below are tracked against formally accepted baselines and automated/manual verification gates.

### Formally Frozen in Cross-Engine Stable V9 (126-Patch Manifest)
- **Reproducible Windows x86-64 Build Pipeline**: Clean, isolated MSYS2 UCRT64 builds applying 126 ordered LF-normalized patches over an untouched upstream Lunaria tree, verified with per-file SHA-256 inventories across baselines V1 through V9.
- **Cross-Engine Execution (LibGDX & Unity IL2CPP ARM64)**: Validated on both OpenGL ES 2.0/3.0 workloads—**Shattered Pixel Dungeon 4.0.2** (LibGDX) and **Daggerfall Unity 1.1.1.2** (Unity 2022.3.30f1 ARM64 IL2CPP)—using ANGLE Direct3D 11 on Intel UHD Graphics.
- **Explicit Memory Commit & Protected Mapping**: Restricted `MAP_FIXED` semantics preventing silent corruption across existing file views, plus runtime `MappedByteBuffer` reclamation and conservative direct-buffer lifetime bounds.
- **Secure Split APK & Native ELF Loader**: Case-sensitive ZIP resource handling (resolving NTFS collisions via `.res-cache`), bounded ELF parsing, nested transaction commit isolation, and separated Split JNI binding tables.
- **Text, XML, Regex & Internationalization**: Dynamically loaded ICU4C 78.3 (`CharsetDecoder`/`CharsetEncoder` streaming validated against 12,620 reference test cases), `libxml2` DOM/SAX2, and thread-safe POSIX regex (`libtre`/`libsystre`).
- **Audio Subsystem**: WASAPI/WinMM pull-thread `AudioTrack` and `SoundPool`, PCM external `ByteBuffer` memory-safety contracts, and compressed audio decoding (MP3, AAC ADTS, M4A, Ogg Vorbis).
- **Android Framework Services**: `SystemClock` (`uptime`/`elapsed`/interruptible `sleep`), `Handler`/`Looper` message dispatch and `quitSafely`, and `PackageManager` API 33 typed flags (`PackageInfoFlags`, `ApplicationInfoFlags`, `ComponentInfoFlags`, `ResolveInfoFlags`) with component metadata queries.
- **Read-Only APK Static Analyzer & Benchmark Harness**: Python tooling for read-only APK/manifest/ELF dependency inspection and ETW-based (`PresentMonAPI2` + Win32 + PDH) performance telemetry.

### Accepted in V10 Development Candidate (127 Patches — Not Yet Frozen)
- **Windows TLS Trust Bridge (Patch 0134 R2)**: Bridges Windows `CRYPT32.dll` `ROOT` and `DISALLOWED` certificate stores into the guest OpenSSL/TLS stack with fail-closed error handling, 0-byte AuthRoot disallow property handling, explicit `SSL_CERT_FILE` isolation, and fault-injection test coverage.

### Explicitly Withdrawn / Deferred (Not Included)
- **`AsyncTask` Lifecycle Patch (Phase 07B.1 / Patch 0135 R2)**: Rejected and closed without merge after independent code review identified two unresolved Major defects. The V10 development baseline was cleanly restored to the accepted 127-patch state; `AsyncTask` compatibility is **not** claimed.

## 5. Verified Results and Benchmarks

All measurements were collected on a modest Windows 11 laptop (**Intel Core i3-1315U** 6C/8T, **7.65 GiB RAM**, **Intel UHD Graphics** driver `32.0.101.7076`, `1920x1080 @ 60 Hz`, Balanced power mode) using **PresentMonAPI2** (DXGI scanout ETW events), Win32 process telemetry, and Windows PDH counters.

### Cross-Engine Runtime Verification (Stable V9 & V10 Candidate)
| Workload | Engine / ABI | Baseline | Observed Result |
| :--- | :--- | :--- | :--- |
| **Shattered Pixel Dungeon 4.0.2** | LibGDX (GLES / ARM) | Stable V9 (126 patches) | 60 s smoke PASS (`present-direct #2820`, `0` fatal errors); interactive desktop launch `USER-REPORTED PASS` |
| **Daggerfall Unity 1.1.1.2** | Unity 2022.3.30f1 IL2CPP (ARM64, GLES 3.0) | Stable V9 (126 patches) | 30 s smoke PASS (`swap #50`, `0` fatal errors); 3D rendering validated |
| **ShatteredPD & DFU Smoke** | LibGDX + Unity IL2CPP | V10 Candidate (127 patches) | SPD 60.55 s (`present-direct #11280`) & DFU 31.24 s (`swap #450`), `0` fatal errors |
| **TLS Trust Bridge Suite** | Host C + Guest ARM64 | V10 Candidate (127 patches) | 10/10 host TLS tests, 5/5 R2 fail-closed fault-injection tests, and end-to-end guest TLS tests PASS (41 valid system roots loaded; untrusted/expired/wrong-host/non-serverAuth rejected) |

### Human Gameplay Benchmark (Stable V8 — Phase 06A Closed Baseline)
Tested with **Shattered Pixel Dungeon 4.0.2** at `1280x720`, ANGLE Direct3D 11, `AUDIO=1` on a normal interactive Windows 11 desktop:

| Metric | 120-Second Run | 300-Second Run | Notes |
| :--- | :---: | :---: | :--- |
| **Displayed Avg FPS (Overall)** | `58.47 FPS` | `56.59 FPS` | True DWM-displayed frames via `PresentMonAPI2` |
| **Displayed Avg FPS (Post-15s Game SwapChain)** | `59.75 FPS` | `58.61 FPS` | Excludes initial startup loading frames |
| **1% Low FPS (P99 Frame Time)** | `58.97 FPS` (Post-15s) | `58.69 FPS` (Post-15s) | Tail Mean 1% Low: `39.13` (120 s) / `17.22` (300 s) |
| **Displayed / Dropped Presents** | `6,963` displayed | `16,925` / `681` (`3.87%`) | `COMPOSED_COPY_WITH_GPU_GDI` |
| **Peak Working Set / Private Bytes** | `632.39` / `1,029.29 MiB` | `749.30` / `1,522.11 MiB` | Private Bytes grew `+156.03 MiB` in `240–300 s` (not yet plateaued) |
| **Clean Shutdown & Fatal Errors** | `Exit 0` / `0` fatal | `Exit 0` / `0` fatal | Clean `WM_CLOSE` exit (`427.88 ms` on 300 s run) |

### Automated Startup & Resource Profile (Stable V8 — `ShatteredPD`, `1280x720`, D3D11)
- **Cold Start → First Game Frame (Estimated)**: `~5.5–6.9 s` (measured first visible window avg `137.27 ms`, first DXGI Present avg `865.60 ms`).
- **Warm Start (APK Cache Hit) → First Game Frame (Estimated)**: `~2.5–3.2 s` (measured first visible window avg `116.69 ms`, first DXGI Present avg `708.40 ms`).
- **Normalized Process CPU**: `15.2%–17.4%` avg (`20.98%` peak across 8 logical processors).
- **Clean Shutdown**: `10/10` automated runs exited cleanly via `WM_CLOSE` in `136–284 ms` (`exit_code = 0`, `fatal_count = 0`).

Full benchmark methodology, interpretation guardrails, and unmeasured metrics are documented in [benchmarks/RESULTS.md](benchmarks/RESULTS.md).

## 6. Current Limitations

We intentionally document verified boundaries rather than overstating readiness:
- **Commercial Game Compatibility (Milestone 1 Pending)**: End-to-end gameplay of commercial titles such as *Soul Knight* is **not yet achieved**. In controlled testing, *Soul Knight 8.7.0* (ARM64) completes APK staging, DEX loading, Application/Privacy Activity startup, and initial ELF/`JNI_OnLoad` steps, then stops on a protected component calling `KeyPairGenerator.initialize(AlgorithmParameterSpec)` (AndroidKeyStore RSA). Project MicroKernel strictly prohibits modifying commercial APKs or bypassing DRM, anti-cheat, login, or payment mechanisms; any future support must rely on legitimate, spec-compliant platform APIs.
- **Runtime Memory Growth**: In the 300-second benchmark on Stable V8, Private Bytes continued increasing (`+156.03 MiB` in the final minute) due to conservative direct-buffer retention and lack of a full tracing Java GC. Long-duration (>30 min) memory equilibrium is not yet solved.
- **Android Framework Gaps**: Cooperative guest `Looper.loop()` scheduling, per-thread guest CPU accounting (`currentThreadTimeMillis()`), `AsyncTask` (deferred after Patch 0135 rejection), full `MediaCodec`/`SensorManager`, Managed RSA Keystore, and complete Java SQLite transaction verification remain open work items.
- **Benchmarking Scope**: No head-to-head comparison against commercial Android emulators has been conducted yet, so no comparative performance advantage is claimed. Hardware input latency is not yet instrumented.
- **Intermittent Regression Under Investigation**: An intermittent Application Step 5 initialization failure observed in sandboxed environments remains under root-cause tracking (normal desktop execution renders normally).

## 7. Development Roadmap

Project MicroKernel progresses through phase-gated milestones (Phase 00 – Phase 09), currently spanning **Phase 06–07** compatibility and foundational research:
- **Completed / Frozen Foundations**: Environment & upstream validation (Phase 00–01), APK static analyzer (Phase 02), explicit memory commit & cross-engine boot/graphics (Phase 03–04), ICU4C/XML/Audio/Split APK/Transactional Native Loader/Regex/PackageManager/TLS Trust Bridge (Stable V1 → V9 + V10 candidate).
- **Next Priorities**:
  - **V10 Integration & Freeze**: Finalize V10 baseline with the accepted Windows TLS Trust Bridge and cross-engine verification.
  - **Core Compatibility**: Java SQLite transaction/cursor verification, NIO channel buffer-window semantics, redesigned `AsyncTask` & cooperative guest scheduling, and spec-compliant Verified App Identity / Managed RSA Keystore design.
  - **Memory & Performance Optimization (Phase 06–07)**: Address long-run direct-buffer retention, reduce GIL contention, profile hot JIT/SVC paths, and evaluate persistent translation / pre-JIT warmup caching.
  - **Windows Launcher & Generalization (Phase 08–09)**: Standalone Windows launcher integrating APK analysis, game profiles, cache management, and diagnostics.

See [ROADMAP.md](ROADMAP.md) for the full phase-by-phase breakdown.

## 8. AI-Assisted Engineering Workflow

Project MicroKernel is developed using a **human-led, multi-agent, phase-gated engineering workflow**:
- **Project Owner (Human)**: Owns all technical direction, requirements, scope boundaries, phase authorization, architecture sign-off, manual gameplay/visual acceptance, and release decisions.
- **Architect Role**: Designs system specifications, decomposes work packages, evaluates review severity (`P0`–`P4`), and issues formal phase decisions.
- **Lead Developer Agent**: Implements isolated patches, build scripts, unit/guest tests, and benchmark harnesses strictly within the authorized phase scope.
- **Independent Technical Reviewer Agent (Read-Only)**: Performs adversarial security, memory-safety, concurrency, and regression audits on every candidate patch before acceptance—and has repeatedly blocked or rejected patches (such as Patch 0135 R2) until defects were resolved or deferred.

Every frozen baseline (V1–V9) is backed by an immutable patch manifest, per-file SHA-256 inventory, host/guest regression tests, and formal handoff/review records. See [docs/DEVELOPMENT_WORKFLOW.md](docs/DEVELOPMENT_WORKFLOW.md) for details.

## 9. How Grok Could Accelerate Development

> **Transparency Note**: Grok has **not** participated in Project MicroKernel's development to date. The capabilities below describe how we plan to integrate Grok if selected for the **Grok for Builders** program.

As Project MicroKernel transitions from foundational compatibility into deeper systems engineering, we plan to use Grok to accelerate six high-leverage areas:
1. **Low-Level Systems & Runtime Development**: Assisting with C/C++ implementation of Windows virtual memory reclamation, lock-free audio/render synchronization, and Bionic/SVC edge cases.
2. **ABI & JNI Compatibility Research**: Analyzing subtle ARM32/ARM64 calling conventions, `va_list`/variadic trampolines, Dalvik-to-native marshaling, and Android Framework API specifications (e.g., Managed Keystore, SQLite, NIO channels).
3. **Cross-Architecture Debugging**: Triaging complex ARM64-on-x86-64 crash traces, Dynarmic JIT edge cases, and intermittent Windows desktop vs. sandbox initialization differences.
4. **Automated Test & Fault-Injection Generation**: Generating deterministic C host tests, synthetic ARM64/DEX guest test APKs, and negative security/memory-safety test suites.
5. **Performance Profiling & Optimization**: Analyzing PresentMon ETW frame-time distributions, GIL contention logs, and Dynarmic hot-block profiles to guide Phase 06–07 memory and JIT cache optimizations.
6. **Independent Technical & Security Review**: Acting as an additional adversarial reviewer for memory safety, certificate/TLS validation, ELF loader hardening, and patch-manifest hygiene.

## 10. Project Status and Source Availability

- **Current Status**: Active engineering research & development (`0.0.1-dev`). This repository serves as a **public technical showcase** documenting verified architecture, benchmarks, governance, and third-party attributions.
- **Source Availability**: Core runtime patches, build manifests, and internal workspaces are currently maintained in a private development repository during active stabilization and license-compliance review. No commercial game APKs, proprietary binaries, or copyrighted game assets are included or distributed.
- **Third-Party Attribution & Licensing**: Project MicroKernel builds upon open-source software including Lunaria (MPL-2.0), Dynarmic (0BSD), ANGLE (BSD-3-Clause), ICU4C (Unicode-3.0), OpenSSL (Apache-2.0), libxml2 (MIT), GLFW (zlib), and others. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for full attributions and license compliance notes.
