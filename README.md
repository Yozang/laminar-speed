<div align="center">
  <a href="https://github.com/Yozang/laminar-speed/releases/latest">
    <img src="assets/hero-banner.png" alt="Laminar Speed v4.7.1 — Free GPU Optical Flow & RSMB for Adobe After Effects" width="100%" />
  </a>

  <br /><br />

  <a href="https://github.com/Yozang/laminar-speed/releases/latest">
    <img src="https://img.shields.io/github/v/release/Yozang/laminar-speed?style=for-the-badge&color=FFE600&labelColor=111110&label=Release" alt="Latest Release" />
  </a>
  <a href="https://github.com/Yozang/laminar-speed/releases">
    <img src="https://img.shields.io/github/downloads/Yozang/laminar-speed/total?style=for-the-badge&color=22C55E&labelColor=111110&label=Downloads" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Price-100%25%20Free%20(Commercial%20OK)-FFE600?style=for-the-badge&labelColor=111110" alt="Free for Commercial Use" />
  <img src="https://img.shields.io/badge/After%20Effects-CC%202020--2027-9999FF?style=for-the-badge&labelColor=111110" alt="Adobe After Effects CC 2020-2027" />
  <img src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD%20%7C%20Intel%20Arc-0EA5E9?style=for-the-badge&labelColor=111110" alt="DirectML FP16 GPU" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-64748B?style=for-the-badge&labelColor=111110" alt="Windows 10/11 64-bit" />

  <h3>
    <a href="https://github.com/Yozang/laminar-speed/releases/latest">Download v4.7.1 Installer (12.92 MB .exe — Direct, No Login)</a>
    &nbsp;&nbsp;|&nbsp;&nbsp;
    <a href="https://laminarfx.com/speed#benchmarks">Interactive 60fps Curtain Demo</a>
    &nbsp;&nbsp;|&nbsp;&nbsp;
    <a href="https://github.com/Yozang/laminar-speed/issues/new/choose">Report Bug / Share Feedback</a>
  </h3>
</div>

---

**Laminar Speed v4.7.1** is a **100% free** native GPU optical-flow slow-motion and directional motion-blur (RSMB) plugin for **Adobe After Effects (CC 2020–2027)** on Windows 10/11.

Built on a fused **DirectML FP16 v11.26** optical-flow pipeline, it renders **4–5x faster than Twixtor** and **2–3x faster than SpeedX**, runs locally on **NVIDIA RTX/GTX, AMD Radeon RX, and Intel Arc**, and ships as a single **12.92 MB** self-contained `.exe` installer with zero watermarks, zero subscriptions, and zero license keys.

### What's New in v4.7.1
- Rebuilt Speed % (Time Stretch) mode with accurate keyframe & curve integration for smooth velocity edits (including steep speed ramps, expressions, and split layers).
- Includes all v4.7 & v4.6 fixes (AE 2024–2025 startup plugin scan fix, offset/negative-timecode precomps incl. `uwu2x Pro`, non-AVX2 CPU compatibility, and SmartFX stability).

> **Direct GitHub Download — No Account Required:** Grab the installer straight from [GitHub Releases](https://github.com/Yozang/laminar-speed/releases/latest). Free for personal, YouTube, client, and commercial projects (see [LICENSE](LICENSE)).

---

## Visual Comparisons (Real After Effects Renders)

### 1. Live Action — Without Laminar (Choppy) vs Laminar Speed 60fps (Birds in Flight)
<p align="center">
  <img src="assets/compare-birds.webp" alt="Without Laminar Choppy vs Laminar Speed 60fps Birds in Flight" width="100%" />
</p>

### 2. Live Action — Original 1x Speed vs Laminar Speed Slow-Motion (Track Racing)
<p align="center">
  <img src="assets/compare-racing.webp" alt="Original 1x Speed vs Laminar Speed Slow-Motion Track Racing" width="100%" />
</p>

### 3. Fast Motion / Lineart — Twixtor ($329) vs Laminar Speed v4.7.1 (Free)
Notice the edge preservation around fast-moving contours and collar lines without classic pixel-block smearing:
<p align="center">
  <img src="assets/compare-anime.webp" alt="Twixtor vs Laminar Speed v4.7.1 Frame Comparison" width="100%" />
</p>

*Want to scrub frame-by-frame at `0.25x` with a draggable split curtain? Try the [live 60fps comparison player on laminarfx.com](https://laminarfx.com/speed#benchmarks).*

---

## Benchmark & Feature Comparison

| Feature | **Laminar Speed v4.7.1** | Twixtor | SpeedX |
| :--- | :---: | :---: | :---: |
| **Price** | **Free ($0 · Commercial OK)** | $329.95 *(Pro $595)* | $99.99 |
| **Render Throughput (1080p / 4K)** | **4–5x faster vs Twixtor** | Baseline | 2–3x slower |
| **Optical Flow Pipeline** | **DirectML FP16 v11.26** | Classical Optical Flow | GPU Optical Flow |
| **Built-in Directional RSMB** | **Included (single GPU pass)** | Separate ($109+) | Not included |
| **Hard-Cut Detection** | **Automatic shot-cut guard** | Manual keyframing | Basic |
| **Freeze-Frame Hold & 8x Slow-Mo** | **Included** | Warps on steep ramps | Supported |
| **GPU Support** | **NVIDIA · AMD RX · Intel Arc** | CUDA / OpenCL | CUDA / DirectML |
| **Watermarks / Subscriptions** | **None** | Paid license | Paid license |
| **Installer** | **12.92 MB one-click `.exe`** | Separate suite | Manual setup |

---

## Core Capabilities

- **DirectML FP16 v11.26 Optical Flow** — Runs natively across NVIDIA, AMD Radeon RX, and Intel Arc GPUs with low VRAM overhead and sharp foreground/background occlusion separation.
- **Built-in Directional RSMB Motion Blur** — Physically grounded shutter motion blur calculated directly from the same GPU flow vectors, eliminating the need for a separate $109 motion-blur pass.
- **Automatic Hard-Cut Detection** — Resets optical flow cleanly across montage cuts so Shot A never morphs or ghosts into Shot B.
- **Flexible Time Control** — Switch cleanly between **Speed % Time Stretch**, keyframed **Manual Source Frame** Graph Editor curves, and **Freeze-Frame Hold** for choppy 12fps/24fps edits.
- **100% Local & Offline** — Zero cloud rendering, zero telemetry, zero background launcher daemons.

---

## Quick Install (30 Seconds)

1. **Download** [`Laminar_Speed_v4.7.1_Setup.exe`](https://github.com/Yozang/laminar-speed/releases/latest) *(12.92 MB, direct download)*.
2. **Run & Click Install** — The setup wizard automatically detects all installed **Adobe After Effects CC 2020–2027** folders and installs the `.aex` plugin + bundled DirectML runtime cleanly.
3. **Apply in After Effects** — Open **Effects / Laminar Labs / Laminar Speed** on your footage layer inside a **60 fps** composition *(disable legacy Frame Blending on the layer)*.

### Binary Verification & Windows SmartScreen

Because Laminar Labs is an independent studio, Windows SmartScreen may show an *"Unknown publisher"* warning on new releases until enough downloads establish reputation. You can verify the exact cryptographic checksum before running:

```powershell
Get-FileHash .\Laminar_Speed_v4.7.1_Setup.exe -Algorithm SHA256
```

| File | Size | SHA-256 |
| :--- | :---: | :--- |
| `Laminar_Speed_v4.7.1_Setup.exe` | `13,544,174 bytes` (`12.92 MB`) | `21FD948F249C27239FB61A1DE071D1F65D1F6F4625A997979B53EA58B2D95B09` |

See [SECURITY.md](SECURITY.md) for full verification details.

---

## System Requirements

- **OS:** Windows 10 / Windows 11 (64-bit)
- **Host:** Adobe After Effects CC 2020, 2021, 2022, 2023, 2024, 2025, 2026, or 2027
- **GPU:** DirectX 12 capable GPU — **NVIDIA GTX/RTX** *(Studio Driver 550+)*, **AMD Radeon RX** *(Adrenalin 24.x+)*, or **Intel Arc**
- **AE Setting:** `File / Project Settings / Video Rendering and Effects` set to **Mercury GPU Acceleration**

---

## Testing & Feedback (Help Shape v4.8+)

We actively read every single report from After Effects editors testing Laminar Speed on real timelines. If you hit a GPU fallback, weird edge artifact, crash, or have a workflow request:

- **[Report a Bug](https://github.com/Yozang/laminar-speed/issues/new?template=bug_report.md)** — Include your GPU model, After Effects version, clip resolution/FPS, and a screenshot if possible.
- **[Request a Feature](https://github.com/Yozang/laminar-speed/issues/new?template=feature_request.md)** — Vote on Premiere Pro / DaVinci Resolve priority, new curve controls, or export presets.

If Laminar Speed saved you time (or $329 on Twixtor), consider giving this repo a **Star** so more editors can discover it!

---

## Roadmap

- [x] **v4.4** — DirectML FP16 v11.26, built-in directional RSMB, Hard-Cut Detection, Freeze-Frame Hold, one-click installer (After Effects CC 2020–2027)
- [x] **v4.6** — Fixed blank/white screen on offset & negative-timecode precomps (`uwu2x Pro` workflows), fixed crash on non-AVX2 CPUs, improved SmartFX frame-handling stability & diagnostic logging
- [x] **v4.7** — Fixed startup crash on After Effects 2024–2025 during initial plugin scanning
- [x] **v4.7.1** — Rebuilt Speed % (Time Stretch) mode with accurate keyframe & curve integration for smooth velocity edits (steep speed ramps, expressions, and split layers)
- [ ] **v4.8** — Additional VRAM optimization for 4K 10-bit/16-bit timelines & expanded GPU telemetry HUD
- [ ] **Premiere Pro** — Native GPU plugin port
- [ ] **DaVinci Resolve** — OFX GPU plugin port

---

## Links & Community

- **Official Website:** [laminarfx.com](https://laminarfx.com)
- **Interactive Benchmarks & Docs:** [laminarfx.com/speed](https://laminarfx.com/speed)
- **Discord Community:** [discord.gg/E2Uf5mysYD](https://discord.gg/E2Uf5mysYD)
- **YouTube:** [youtube.com/@lamilabs](https://youtube.com/@lamilabs)
- **X (Twitter):** [x.com/lamilabs](https://x.com/lamilabs)
- **Telegram:** [t.me/lamilabs](https://t.me/lamilabs)
- **Support:** `support@laminarfx.com`

---

<sub>This repository distributes the official compiled freeware releases, documentation, and issue tracker for Laminar Speed. Source code is proprietary. See <a href="LICENSE">LICENSE</a>.</sub>
