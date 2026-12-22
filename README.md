<div align="center">
  <a href="https://github.com/Yozang/laminar-speed/releases/latest">
    <img src="assets/hero-banner.png" alt="Laminar Speed v4.7.2 — Free GPU Optical Flow & RSMB for Adobe After Effects (Windows & macOS)" width="100%" />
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
  <img src="https://img.shields.io/badge/GPU-DirectML%20%7C%20Apple%20Metal-0EA5E9?style=for-the-badge&labelColor=111110" alt="DirectML and Apple Metal FP16 GPU" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20%7C%20macOS%20Universal-64748B?style=for-the-badge&labelColor=111110" alt="Windows 10/11 and macOS Universal" />

  <h3>
    <a href="https://github.com/Yozang/laminar-speed/releases/download/v4.7.2/Laminar_Speed_v4.7.2_Setup.exe">Windows v4.7.2 (.exe · 13.98 MB)</a>
    &nbsp;&nbsp;|&nbsp;&nbsp;
    <a href="https://github.com/Yozang/laminar-speed/releases/download/v4.7.2/Laminar_Speed_v4.7.2_macOS_Universal.dmg">macOS v4.7.2 (.dmg · 12.38 MB · NEW)</a>
    &nbsp;&nbsp;|&nbsp;&nbsp;
    <a href="https://www.youtube.com/watch?v=wdWXKLdQXRM">Watch Official Tutorial (YouTube)</a>
    &nbsp;&nbsp;|&nbsp;&nbsp;
    <a href="https://laminarfx.com/speed#benchmarks">Interactive 60fps Demo</a>
  </h3>
</div>

---

**Laminar Speed v4.7.2** is a **100% free** native GPU optical-flow slow-motion and directional motion-blur (RSMB) plugin for **Adobe After Effects (CC 2020–2027)** on **Windows 10/11 (64-bit)** and **macOS 12+ Universal (Apple Silicon M1–M4 & Intel)**.

Built on a fused **DirectML FP16 (Windows)** and **Apple Metal / MPSGraph FP16 (macOS)** v11.26 optical-flow pipeline, it renders **4–5x faster than Twixtor** and **2–3x faster than SpeedX**, runs locally on **NVIDIA RTX/GTX, AMD Radeon RX, Intel Arc, and Apple Silicon / Intel Macs**, and ships as self-contained one-click installers (`.exe` & `.dmg`) with zero watermarks, zero subscriptions, and zero license keys.

### What's New in v4.7.2
- **Native macOS Universal Release (`arm64` + `x86_64`):** Built on Apple Metal & MPSGraph FP16 with full parity to the Windows DirectML v11.26 engine, native `.dmg` installer, and native macOS More Plugins hub with built-in Diagnostic Logs viewer.
- **3-Slot Multi-Resolution GPU Session LRU Cache (Windows & macOS):** Keeps up to 3 active inference resolutions hot simultaneously on GPU so switching between main composition, Quarter/Half preview scales, and AE 64×64 effect thumbnails takes 0 ms with zero graph recompilation stalls.
- **Cross-Platform Project Interoperability:** Shared model weights (`laminar_v11.26_fp16.bin`) and identical AE match name (`LAMINAR_FLOW_V1`) across Windows and macOS.
- Includes all v4.7.1 / v4.7 / v4.6 updates (rebuilt Speed % velocity curve integration, AE 2024–2025 startup scan fix, offset/negative-timecode precomps incl. `uwu2x Pro`, non-AVX2 CPU support, and SmartFX stability).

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

### 3. Fast Motion / Lineart — Twixtor ($329) vs Laminar Speed v4.7.2 (Free)
Notice the edge preservation around fast-moving contours and collar lines without classic pixel-block smearing:
<p align="center">
  <img src="assets/compare-anime.webp" alt="Twixtor vs Laminar Speed v4.7.2 Frame Comparison" width="100%" />
</p>

*Want to scrub frame-by-frame at `0.25x` with a draggable split curtain? Try the [live 60fps comparison player on laminarfx.com](https://laminarfx.com/speed#benchmarks).*

---

## Benchmark & Feature Comparison

| Feature | **Laminar Speed v4.7.2** | Twixtor | SpeedX |
| :--- | :---: | :---: | :---: |
| **Price** | **Free ($0 · Commercial OK)** | $329.95 *(Pro $595)* | $99.99 |
| **Render Throughput (1080p / 4K)** | **4–5x faster vs Twixtor** | Baseline | 2–3x slower |
| **Optical Flow Pipeline** | **DirectML & Apple Metal FP16 v11.26** | Classical Optical Flow | GPU Optical Flow |
| **Multi-Res GPU Session Cache** | **3-Slot LRU Cache (0 ms switching)** | — | — |
| **Built-in Directional RSMB** | **Included (single GPU pass)** | Separate ($109+) | Not included |
| **Hard-Cut Detection** | **Automatic shot-cut guard** | Manual keyframing | Basic |
| **Freeze-Frame Hold & 8x Slow-Mo** | **Included** | Warps on steep ramps | Supported |
| **GPU & OS Support** | **Win (RTX · RX · Arc) & macOS (M1–M4 · Intel)** | CUDA / OpenCL / Metal | CUDA / DirectML |
| **Watermarks / Subscriptions** | **None** | Paid license | Paid license |
| **Installers** | **13.98 MB `.exe` & 12.38 MB Universal `.dmg`** | Separate suite | Manual setup |

---

## Core Capabilities

- **DirectML & Apple Metal FP16 v11.26 Optical Flow** — Runs natively across NVIDIA, AMD Radeon RX, Intel Arc (Windows), and Apple Silicon M1–M4 / Intel Macs (macOS) with low VRAM overhead and sharp occlusion separation.
- **3-Slot Multi-Resolution GPU Session Cache** — Keeps up to 3 inference resolutions hot simultaneously on GPU so switching between full comp, preview scales, and 64×64 AE effect thumbnails incurs 0 ms graph recompilation overhead.
- **Built-in Directional RSMB Motion Blur** — Physically grounded shutter motion blur calculated directly from the same GPU flow vectors, eliminating the need for a separate $109 motion-blur pass.
- **Automatic Hard-Cut Detection** — Resets optical flow cleanly across montage cuts so Shot A never morphs or ghosts into Shot B.
- **Flexible Time Control** — Switch cleanly between **Speed % Time Stretch**, keyframed **Manual Source Frame** Graph Editor curves, and **Freeze-Frame Hold** for choppy 12fps/24fps edits.
- **100% Local & Offline** — Zero cloud rendering, zero telemetry, zero background launcher daemons.

---

## Quick Install (30 Seconds)

### Windows (10 / 11 64-bit)
1. **Download** [`Laminar_Speed_v4.7.2_Setup.exe`](https://github.com/Yozang/laminar-speed/releases/download/v4.7.2/Laminar_Speed_v4.7.2_Setup.exe) *(13.98 MB, direct download)*.
2. **Run & Click Install** — The setup wizard automatically detects all installed **Adobe After Effects CC 2020–2027** folders and installs the `.aex` plugin + bundled DirectML runtime cleanly.
3. **Apply in After Effects** — Open **Effects / Laminar Labs / Laminar Speed** on your footage layer inside a **60 fps** composition *(disable legacy Frame Blending on the layer)*.

### macOS (12+ · Apple Silicon M1–M4 & Intel)
1. **Download** [`Laminar_Speed_v4.7.2_macOS_Universal.dmg`](https://github.com/Yozang/laminar-speed/releases/download/v4.7.2/Laminar_Speed_v4.7.2_macOS_Universal.dmg) *(12.38 MB, Universal arm64 + x86_64)*.
2. **Open & Install** — Open the `.dmg`, right-click the `.pkg` installer and select **Open** *(if Gatekeeper prompts on the unsigned free release, go to **System Settings → Privacy & Security → Open Anyway**)*.
3. **Apply in After Effects** — Open **Effects / Laminar Labs / Laminar Speed**; Apple Metal / MPSGraph FP16 runs automatically with built-in Diagnostic Logs inside **More Plugins**.

### Binary Verification (SHA-256), Gatekeeper & SmartScreen

Because Laminar Labs is an independent studio shipping free releases without EV/Apple notarization yet, Windows SmartScreen or macOS Gatekeeper may show an unrecognized developer prompt on first open. Verify the exact cryptographic checksum before running:

```powershell
# Windows (PowerShell)
Get-FileHash .\Laminar_Speed_v4.7.2_Setup.exe -Algorithm SHA256
```

```bash
# macOS (Terminal)
shasum -a 256 Laminar_Speed_v4.7.2_macOS_Universal.dmg
```

| Platform | File | Size | SHA-256 |
| :--- | :--- | :---: | :--- |
| **Windows x64** | `Laminar_Speed_v4.7.2_Setup.exe` | `14,656,024 bytes` (`13.98 MB`) | `0130123B7309FA3607D629D6A736CF64A23860CD787DC505CF8EB3DF9738D8EB` |
| **macOS Universal** | `Laminar_Speed_v4.7.2_macOS_Universal.dmg` | `12,984,592 bytes` (`12.38 MB`) | `74C68FA78FBAA14B7B2A47BF5E7BFE3C6B21E1A4842AB7FC9988F6568C32E95D` |

See [SECURITY.md](SECURITY.md) for full verification details.

---

## System Requirements

- **Windows:** Windows 10 / 11 (64-bit) with DirectX 12 GPU — **NVIDIA GTX/RTX** *(Studio Driver 550+)*, **AMD Radeon RX** *(Adrenalin 24.x+)*, or **Intel Arc**
- **macOS:** macOS 12 Monterey or later — **Apple Silicon (M1 / M2 / M3 / M4)** or **Intel Mac** with Metal GPU support
- **Host:** Adobe After Effects CC 2020, 2021, 2022, 2023, 2024, 2025, 2026, or 2027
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
- [x] **v4.7.2** — Native macOS Universal launch (Apple Silicon M1–M4 & Intel · Metal FP16), native macOS Diagnostic Logs viewer, and 3-slot Multi-Resolution GPU Session LRU Cache on both Windows & macOS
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
