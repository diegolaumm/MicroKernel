# Screenshots & Performance Charts

This directory stores real-machine Windows 11 desktop gameplay captures and generated performance charts (from raw Phase 06A telemetry).

---

## Included Live Desktop Captures

1. **`shatteredpd-windows-d3d11.png`** — Unmodified *Shattered Pixel Dungeon 4.0.2* (LibGDX, GLES 2.0) running natively in a Windows 11 desktop window via ANGLE Direct3D 11, demonstrating dungeon rendering and CJK FreeType font support (taskbar cropped; game rendering and Windows title bar preserved unmodified).
2. **`daggerfall-unity-arm64-3d.png`** — Unmodified *Daggerfall Unity 1.1.1.2* (Unity `2022.3.30f1` ARM64 IL2CPP, GLES 3.0) rendering 3D scenes on Windows 11 with Intel UHD Graphics via ANGLE Direct3D 11 (taskbar cropped; game rendering and Windows title bar preserved unmodified).

---

## Included Performance Charts (Generated from Raw Telemetry)

1. **`fps-benchmark.png`** — Displayed FPS comparison (120 s & 300 s interactive *Shattered Pixel Dungeon 4.0.2* runs on Stable V8, `58.61 FPS` post-15s Game SwapChain) and 60-second window progression, measured via `PresentMonAPI2` ETW scanout events.
2. **`startup-cold-vs-warm.png`** — Cold Start vs. Warm Start (APK cache hit) milestone breakdown (`137.3 ms` / `116.7 ms` first visible window; `~5.5–6.9 s` vs. `~2.5–3.2 s` estimated time to first game frame).
3. **`memory-usage-over-time.png`** — 1 Hz Win32 `GetProcessMemoryInfo` Working Set and Private Bytes time-series over 300 seconds (`1,522.11 MiB` peak Private Bytes, `+156.03 MiB` in `240–300 s`, post-`WM_CLOSE` teardown drop excluded).

---

## Optional Future Captures

- **`apk-analyzer-cli.png`** — Sanitized CLI output of the read-only Python APK Static Analyzer running on an open-source test APK.

> **Privacy & Compliance Reminder**: Before committing any additional screenshot or video, verify that no Windows username, personal file paths, API keys, account credentials, or commercial game assets appear in the frame.
