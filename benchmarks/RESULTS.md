# Verified Results and Performance Benchmarks

This document summarizes the verified runtime test outcomes and hardware telemetry collected for **Project MicroKernel**. All figures come directly from locally executed tests and archived measurement logs; unverified or unmeasured metrics are explicitly labeled.

---

## 1. Test Hardware & Environment

All benchmarks were executed on a modest mainstream Windows laptop without discrete graphics:

| Parameter | Verified Specification |
| :--- | :--- |
| **CPU** | 13th Gen Intel Core i3-1315U (`6` physical cores / `8` logical processors; SSE4.2, AVX, AVX2, NX/DEP) |
| **System RAM** | `7.65 GiB` (`7,835.82 MiB` visible; system commit limit `~16.15 GiB`) |
| **GPU & Driver** | Intel UHD Graphics (integrated), Driver `32.0.101.7076` (D3D11 FL 11.0, OpenGL 4.6, Vulkan 1.4) |
| **Operating System** | Windows 11 x64 (`Version 10.0.26200` / Build `26200`) |
| **Display & Power** | `1920 x 1080 @ 60 Hz`, `125%` DPI scaling, Windows **Balanced** power plan |
| **Runtime Settings** | `1280 x 720` window, `LUNARIA_ANGLE_BACKEND=d3d11`, `LUNARIA_COMPOSITOR=0`, diagnostic traces disabled during benchmarking |

### Measurement Methodology
- **True Displayed FPS & Frame Times**: Captured via **`PresentMonAPI2.dll` v3.3.0** (`PresentMonSharedService` ETW DXGI `Present()` events). Only frames with `PM_METRIC_DROPPED_FRAMES == 0` and valid `PM_METRIC_BETWEEN_DISPLAY_CHANGE` are counted as Displayed FPS. Internal emulator draw/present counters are **never** misrepresented as FPS.
- **1% Low FPS Definitions**: Computed directly from measured frame-time distributions as both `1% Low (P99) = 1000 / P99_ms` and `1% Low (Tail Mean) = 1000 / mean(slowest 1% frames)`.
- **CPU, Memory & GPU Telemetry**: 1 Hz sampling via Win32 `GetProcessTimes` (normalized across 8 logical processors), `GetProcessMemoryInfo` (Working Set & Private Bytes), and Windows PDH `\GPU Engine(pid_*)\Utilization Percentage`.
- **Clean Shutdown**: Verified via `WM_CLOSE` message delivery and exit-code / fatal-log inspection.

---

## 2. Human Gameplay Benchmarks (Cross-Engine Stable V8 — Phase 06A)

> **Status**: `PHASE 06A — PASS WITH NOTES / CLOSED` (Architect Decision 146)  
> **Workload**: Unmodified **Shattered Pixel Dungeon 4.0.2** (`LibGDX`), `1280 x 720`, ANGLE D3D11, `AUDIO=1`, interactive Windows 11 desktop gameplay (main menu, dungeon exploration, combat, inventory/UI navigation).

### 2.1 300-Second Continuous Gameplay Run
| Metric | Measured Value | Notes |
| :--- | :---: | :--- |
| **Displayed Avg FPS (All SwapChains, 300 s)** | **`56.59 FPS`** | Avg frame time `17.67 ms`; `1% Low (P99) = 58.4`, `1% Low (Tail Mean) = 8.44` |
| **Displayed Avg FPS (Post-15s Game SwapChain)** | **`58.61 FPS`** | `16,683` frames; `1% Low (P99) = 58.69`, `1% Low (Tail Mean) = 17.22` |
| **Displayed / Dropped Presents** | **`16,925` / `681`** | `3.87%` drop rate (`COMPOSED_COPY_WITH_GPU_GDI`) |
| **Max Display Interval (Startup)** | `7,126.635 ms` | Occurred during startup (`t = 11.546 s`, `cpu_frame_time = 16.962 ms`, `gpu_time = 16.286 ms`) |
| **Notable Mid-Run Display Interval** | `1,881.572 ms` | At `t = 238.086 s` (`cpu_frame_time = 15.786 ms`, `gpu_time = 12.399 ms`) |
| **Peak Working Set / Private Bytes** | **`749.30` / `1,522.11 MiB`** | 1 Hz process telemetry peak |
| **Final-Minute Private Bytes Growth (`240–300 s`)** | **`+156.03 MiB`** | `1,365.16 -> 1,521.19 MiB` (`159.89 MiB/min`) |
| **Safety Memory Guard (`2.5 GiB` / `<512 MiB` free)** | **Not Triggered** | Host remained responsive throughout |
| **Clean Shutdown & Fatal Errors** | **`Exit 0` / `0` fatal** | `WM_CLOSE` completed cleanly in `427.88 ms` at `301.97 s` |

### 2.2 120-Second Continuous Gameplay Run
| Metric | Measured Value | Notes |
| :--- | :---: | :--- |
| **Displayed Avg FPS (Overall, 120 s)** | **`58.47 FPS`** | `6,963` displayed frames; P95 `16.798 ms`, P99 `17.116 ms` |
| **Displayed Avg FPS (Post-15s Game SwapChain)** | **`59.75 FPS`** | `6,252` frames; `1% Low (P99) = 58.97`, `1% Low (Tail Mean) = 39.13` |
| **Minute 2 Steady-State (`60–120 s`)** | **`60.02 FPS`** | `1% Low (Tail Mean) = 55.59`, Max frame time `33.358 ms` |
| **Memory Growth Deceleration** | `+481.10 MiB` (`0–60 s`) → `+100.22 MiB` (`60–120 s`) | Private Bytes peak `1,029.29 MiB`; Working Set peak `632.39 MiB` |

### 2.3 Mandatory Interpretation Guardrails
1. **Memory Equilibrium Is NOT Yet Achieved**: In the 300-second run, Private Bytes dropped at shutdown (`511.82 MiB` final sample) solely due to `WM_CLOSE` resource teardown. Because Private Bytes grew `+156.03 MiB` during `240–300 s`, runtime memory is **not** plateaued and remains a primary Phase 06 optimization target.
2. **Long Display Intervals Are Not Solely GPU Bottlenecks**: Both the `7,126.635 ms` startup interval and `1,881.572 ms` mid-run interval recorded normal single-frame CPU (`~15.8–17.0 ms`) and GPU (`~12.4–16.3 ms`) times with `0` fatal errors and clean exit, indicating window/DWM/pause/scheduling effects rather than a GPU render crash.

---

## 3. Automated Startup & Resource Telemetry (Stable V8)

Multi-run automated benchmarks (`ShatteredPD 4.0.2`, `1280 x 720`, ANGLE D3D11, isolated desktop; 30 s per run):

| Scenario (Runs) | First Visible Window (Avg) | First DXGI Present (Avg) | First Game Frame (Est.) | Process CPU Avg (Max) | Working Set Peak | Private Bytes Peak | `WM_CLOSE` Exit |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Cold Start, Audio=1** (`3 x 30 s`) | `137.27 ms` | `865.60 ms` | `~5.5–6.9 s` | `15.62%–16.68%` (`20.98%`) | `566.9–633.4 MiB` | `947.4–1,014.3 MiB` | `168–284 ms` (`Exit 0`) |
| **Warm Start, Audio=1** (`3 x 30 s`) | `116.69 ms` | `708.40 ms` | `~2.5–3.2 s` | `16.57%–17.38%` (`20.95%`) | `608.9–661.8 MiB` | `989.5–1,043.0 MiB` | `213–250 ms` (`Exit 0`) |
| **Warm Start, Audio=0** (`2 x 30 s`) | `135.17 ms` | `727.96 ms` | `~2.8–3.3 s` | `15.15%–15.62%` (`18.93%`) | `517.1–558.3 MiB` | `897.4–938.2 MiB` | `136–187 ms` (`Exit 0`) |

- **Note on Isolated-Desktop FPS**: Because isolated non-interactive desktops lack physical monitor DWM scanout throttling, `PresentMonAPI2` reports `100% dropped` / `UNKNOWN` present mode in automated runs; Displayed FPS is therefore marked **`NOT MEASURABLE`** in automated runs and taken exclusively from the interactive human runs in Section 2.
- **Observed Contention**: Automated logs detected occasional Dalvik interpreter GIL waits (`55.5–386.0 ms`, 1–5 events per 30 s run) between guest JNI threads—identified as a concrete optimization target.

---

## 4. Cross-Engine & Subsystem Verification Summary (Stable V9 & V10 Candidate)

| Verification Suite | Baseline | Result |
| :--- | :--- | :--- |
| **Shattered Pixel Dungeon 4.0.2 (LibGDX)** | Stable V9 (126 patches) | 60 s smoke PASS (`present-direct #2820`, `0` fatal); interactive desktop launch `USER-REPORTED PASS` |
| **Daggerfall Unity 1.1.1.2 (Unity 2022.3.30f1 IL2CPP, ARM64)** | Stable V9 (126 patches) | 30 s smoke PASS (`swap #50`, `0` fatal); 3D rendering verified |
| **Cross-Engine Smoke (SPD + DFU)** | V10 Dev Candidate (127 patches) | SPD 60.55 s (`present-direct #11280`) & DFU 31.24 s (`swap #450`), `0` fatal |
| **ICU4C 78.3 Streaming Charset Differential Tests** | Stable V2+ | `12,620 / 12,620 PASS` against ICU4C reference (including Shift_JIS, EUC-JP, GB18030 edge cases) |
| **Transactional Split Native ELF & JNI Loader Suite** | Stable V6+ | Host C + ARM64 Guest suites PASS (`15/15` secure native, `9/9` transactional, `5/5` nested commit/JNI isolation, `8/8` ZIP negative) |
| **PackageManager API 33 Typed Flags & Metadata** | Stable V9 | Controlled before/after DEX suite PASS (`PM_TYPED_FLAGS_PASS`, `0` unimplemented warnings; Framework `13/13`, DirectByteBuffer `1/1`) |
| **Windows TLS Trust Bridge (Patch 0134 R2)** | V10 Dev Candidate (127 patches) | `10/10` host TLS tests, `5/5` R2 fail-closed fault-injection tests, and end-to-end guest TLS tests PASS (`41` valid system roots loaded) |
| **Soul Knight 8.7.0 (Commercial ARM64 Target)** | V9 Pre-Freeze Probe (117-patch manifest) | **Partial (Not Playable)**: Passes CP1–CP3 (staging, DEX, Application/Privacy Activity, ELF/`JNI_OnLoad`); stops at CP4 (`KeyPairGenerator.initialize` AndroidKeyStore RSA). Unity/IL2CPP/first frame **not reached**. (Note: Final frozen Stable V9 contains 126 patches.) |

---

## 5. Unmeasured Metrics & Explicit Non-Claims

- **Commercial Emulator Comparison**: **Not yet performed.** Project MicroKernel makes **no claim** of outperforming commercial Android emulators until controlled side-by-side benchmarks are completed.
- **Input Latency**: **`NOT MEASURABLE`** (hardware/ETW input-to-photon instrumentation has not been implemented yet).
- **V9 Individual Long-Run Benchmarks**: The 120 s / 300 s `PresentMonAPI2` benchmarks were measured on Stable V8; Stable V9 has verified 60 s/30 s cross-engine smoke runs and interactive `USER-REPORTED PASS`, while full V9/V10 300 s re-benchmarking is pending.
