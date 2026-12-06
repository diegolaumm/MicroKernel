# Project MicroKernel — Development Roadmap

Project MicroKernel follows a **phase-gated engineering roadmap** (Phase 00 through Phase 09). Every phase requires explicit Project Owner authorization to begin, reproducible verification evidence, and independent technical review before closeout.

> **Current Position (December 2026)**:  
> - **Latest Frozen Stable Baseline**: **Cross-Engine Stable V9** (126-patch manifest, Architect Decision 193 — `FROZEN / PASS WITH NOTES`)  
> - **Latest Accepted Dev Candidate**: **V10 Candidate** (127-patch manifest, Phase 07A.1-R2 Windows TLS Trust Bridge `ACCEPTED`; not yet frozen)  
> - **Milestone 1 (Playable Commercial Target — Soul Knight)**: **Pending** (blocked on legitimate platform APIs such as Verified App Identity / Managed RSA Keystore; DRM/anti-cheat bypass is strictly prohibited)

---

## Phase Progression Overview

| Phase | Focus Area | Status | Key Verified Outcomes |
| :--- | :--- | :--- | :--- |
| **Phase 00** | Project Initialization & Feasibility | **Closed** (`Conditional Pass`) | Hardware/OS audit, upstream source analysis (Lunaria, Dynarmic), governance & risk register |
| **Phase 01** | Upstream Runtime Validation | **Closed** (`Conditional Pass`) | Reproducible MSYS2 UCRT64 Windows x86-64 build pipeline for unmodified upstream Lunaria |
| **Phase 02** | APK Dependency & Runtime Analysis | **Completed** (`Ready for Review`) | Read-only Python APK Static Analyzer, ARM32/ARM64 libc audit, memory commit investigation |
| **Phase 03** | Boot Compatibility & Memory Commit | **Closed** (`Pass`) | Explicit Windows virtual memory commit strategy for 8 GiB hosts; core boot stabilization |
| **Phase 04** | Framework, Restricted Mapping & Graphics | **Closed with Notes** (`Stable V1`) | Restricted `MAP_FIXED` protection, ANGLE D3D11 rendering for LibGDX (ShatteredPD) & Unity IL2CPP ARM64 (Daggerfall Unity), EGL/JNI hardening |
| **Phase 05B** | Reusable Components (ICU4C & libxml2) | **Closed with Notes** (`Stable V2`) | Dynamic-load ICU4C 78.3 streaming `Charset` (12,620/12,620 reference tests), `libxml2` DOM/SAX2, safe DLL loading |
| **Phase 05C** | Audio Runtime & Security Hardening | **Closed with Notes** (`Stable V3`) | WASAPI/WinMM pull-thread `AudioTrack`/`SoundPool`, ownership & shutdown safety |
| **Phase 05D.1–05D.3** | System Services, Split APK, Secure Native Loader, Compressed Audio & Regex | **Closed with Notes** (`Stable V4 → V8`) | Transactional Split APK & ELF native loader, isolated Split JNI bindings, MP3/AAC/M4A/Ogg decoding, thread-safe POSIX regex (`libtre`/`libsystre`), CJK/FreeType & `MappedByteBuffer` reclamation |
| **Phase 06A** | Performance Baseline & Human Telemetry | **Closed with Notes** (`Stable V8`) | Automated cold/warm start + 120 s & 300 s real-desktop `PresentMonAPI2` benchmarks (`58.61 FPS` post-15s on ShatteredPD) |
| **Phase 06B–06C** | Cross-Engine API Compatibility Batches | **Closed with Notes** (`Stable V9`) | Case-sensitive APK resource cache on NTFS, `SystemClock`, `Handler`/`Looper`, `AudioTrack` external buffer safety, `PackageManager` API 33 typed flags & metadata |
| **Phase 07A.1** | Windows TLS Trust Bridge | **Closed with Notes** (`V10 Dev Candidate`) | Fail-closed Windows `CRYPT32` `ROOT`/`DISALLOWED` bridge (Patch 0134 R2, 127 patches; V10 not yet frozen) |
| **Phase 07B.1** | `AsyncTask` Lifecycle Compatibility | **Closed Without Merge** (`Rejected / Deferred`) | Patch 0135 R2 rejected after independent review found 2 unresolved Major issues; rolled back cleanly to 127-patch V10 baseline |
| **Phase 06/07 (Next)** | Optimization, Memory & Pretranslation Research | **Planned / In Progress** | Memory plateauing (direct-buffer/GC lifecycle), GIL contention reduction, persistent translation / warmup pre-JIT research, Java SQLite & NIO channel fixes |
| **Phase 08** | Standalone Windows Launcher | **Planned** | Native lightweight launcher integrating APK analysis, declarative game profiles, cache lifecycle, and diagnostics |
| **Phase 09** | Multi-Game Generalization | **Planned** | Profile-driven generalization across additional Unity IL2CPP and native Android engines with automated regression matrices |

---

## Frozen Baseline History

Each frozen baseline is archived as an immutable, SHA-256-verified snapshot with an ordered patch manifest over the untouched upstream Lunaria commit (`c1935762bd548240b84f9cf56c8b2659331c9ea8`):

- **Stable V1** (`24` patches) — Cross-engine ANGLE D3D11 graphics & EGL/JNI hardening (ShatteredPD + Daggerfall Unity)
- **Stable V2** (`29` patches) — ICU4C 78.3 streaming charset & `libxml2` DOM/SAX integration
- **Stable V3** (`46` patches) — WASAPI/WinMM audio pull thread, recovery & shutdown safety
- **Stable V4** (`54` patches) — Android Framework & system services batch
- **Stable V5** (`74` patches) — Split APK compatibility & secure staging
- **Stable V6** (`93` patches) — Transactional Split Native ELF loader & isolated Split JNI binding tables
- **Stable V7** (`99` patches) — Compressed audio decoding (MP3/AAC/M4A/Ogg) & thread-safe regex (`libtre`/`libsystre`)
- **Stable V8** (`109` patches) — CJK/FreeType font fixes, GLES20 text/buffer fixes, `MappedByteBuffer` reclamation & Phase 06A benchmark baseline
- **Stable V9** (`126` patches) — Case-sensitive APK resource cache, `SystemClock`, `Handler`/`Looper`, external `ByteBuffer` memory-safety contracts, and `PackageManager` API 33 typed flags/metadata

---

## Near-Term Engineering Priorities

1. **Cross-Engine Stable V10 Integration & Freeze**: Complete cross-engine verification of the 127-patch V10 candidate (incorporating the accepted Windows TLS Trust Bridge) before freezing.
2. **Targeted Compatibility & Correctness**:
   - Java SQLite transaction, cursor lifecycle, and rollback dynamic verification.
   - Java NIO channel callback buffer-window progress edge cases.
   - Clean redesign of `AsyncTask` and cooperative guest `Looper` scheduling.
   - Legitimate, spec-compliant design for Verified App Identity and Managed RSA Keystore (strictly without bypassing security/DRM controls).
3. **Runtime Memory & Frame-Time Optimization**:
   - Investigate and mitigate the steady `+156 MiB/min` Private Bytes growth observed in 300-second runs.
   - Reduce interpreter GIL wait spikes (`55–386 ms` observed in automated telemetry).
   - Research persistent translation / hotspot pre-JIT warmup caching to reduce cold-start compilation spikes.
4. **End-User Tooling (Phase 08–09)**:
   - Package the APK static analyzer, declarative game profiles, cache manager, and telemetry collector into a standalone Windows launcher.
