<div align="center">
  <a href="https://github.com/Yozang/laminar-speed/releases/latest">
    <img src="assets/hero-banner.png" alt="Laminar Speed V5 (v5.0.3) — Free GPU Optical Flow, Cadence AI v5 & RSMB for Adobe After Effects (Windows & macOS)" width="100%" />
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
    <a href="https://github.com/Yozang/laminar-speed/releases/download/v5.0.3/Laminar_Speed_v5.0.3_Setup.exe">Windows v5.0.3 (.exe · 23.40 MB)</a>
    &nbsp;&nbsp;|&nbsp;&nbsp;
    <a href="https://github.com/Yozang/laminar-speed/releases/download/v5.0.3/Laminar_Speed_v5.0.3_macOS_Universal.dmg">macOS v5.0.3 (.dmg · 13.73 MB)</a>
    &nbsp;&nbsp;|&nbsp;&nbsp;
    <a href="https://www.youtube.com/watch?v=wdWXKLdQXRM">Watch Official Tutorial (YouTube)</a>
    &nbsp;&nbsp;|&nbsp;&nbsp;
    <a href="https://laminarfx.com/speed#benchmarks">Interactive 60fps Demo</a>
  </h3>
</div>

---

**Laminar Speed V5 (`v5.0.3`)** is a **100% free** native GPU optical-flow slow-motion, **Cadence AI v5** freeze-frame dedupe, and directional motion-blur (RSMB) plugin for **Adobe After Effects (CC 2020–2027)** on **Windows 10/11 (64-bit)** and **macOS 12+ Universal (Apple Silicon M1–M4 & Intel)**.

Built on a fused **DirectML FP16 (Windows)** and **Apple Metal / MPSGraph FP16 (macOS)** Tensor AI v11.26 pipeline, it renders **4–5× faster than Twixtor** and **2–3× faster than SpeedX**, runs locally on **NVIDIA RTX/GTX, AMD Radeon RX / Vega iGPU, Intel Arc, and Apple Silicon / Intel Macs**, and ships as self-contained one-click installers (`.exe` & `.dmg`) with zero watermarks, zero subscriptions, and zero license keys.

### What's New in V5 (`v5.0.3`)
- **60 / 120 fps Anime & Cartoon Upscaling + Slow-Motion with Cadence AI v5:** Upscale anime and cartoons cleanly to **60 fps / 120 fps** and create smooth **60 / 120 fps slow-motion** with **Cadence AI v5** — zero duplicate frames and zero timeline jitter across any composition frame rate.
- **Cadence AI v5 (Next-Gen Anime & Cartoon Dedupe):** Delivers **3.5× fewer errors** than v4 (**93.3% F1**, **97.0% ±1f F1**, **95.1% accuracy**), captures subtle eye/lip/hair motion, ignores particles & camera pans, and eliminates timeline jitter (`Cadence AI v4` remains selectable for comparison).
- **Zero Stop-Frames & Clean Auto Scene-Cut Guard:** Eliminates 2–3 frame freeze holds and cross-cut warping across hard cuts on full-frame, `1:1` square, `9:16` TikTok/Shorts, `2.39:1` cinemascope, and `4:3` pillarbox comps across all modes.
- **One-Click Smart Presets:** Instant workflow presets (`Real-Life Footage`, `Anime Dedupe`, `Anime Dedupe & Scene-Cut`, `Real-Life & Scene-Cut`) that automatically precompose, configure settings, and open Time Remap keyframes in a single Undo step while preserving RSMB and Blending Modes.
- **Up to 25% Faster GPU Rendering & Broad Hardware Support:** Dedicated optimizations for **AMD Vega 8 / iGPUs** and **Intel Arc**, bundled official **Microsoft DirectML 1.15.4** runtime for rock-solid **Windows 10 + AE 2019–2027** compatibility (incl. GTX 10-series), plus 3-slot Multi-Resolution GPU Session LRU caching on Windows & macOS.
- **Built-in Update Notifier & Stability Fixes:** Subtle in-plugin `Update` badge (opens browser manually, zero auto-downloads), fixed `EffectMain returned error: Generic (1)` over empty Adjustment Layer gaps, and fixed duplicate After Effects entries on localized Windows systems.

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

### 3. Fast Motion / Lineart — Twixtor ($329) vs Laminar Speed V5 (Free)
Notice the edge preservation around fast-moving contours and collar lines without classic pixel-block smearing:
<p align="center">
  <img src="assets/compare-anime.webp" alt="Twixtor vs Laminar Speed V5 Frame Comparison" width="100%" />
</p>

*Want to scrub frame-by-frame at `0.25x` with a draggable split curtain? Try the [live 60fps comparison player on laminarfx.com](https://laminarfx.com/speed#benchmarks).*

---

## Benchmark & Feature Comparison

| Feature | **Laminar Speed V5 (`v5.0.3`)** | Twixtor | SpeedX |
| :--- | :---: | :---: | :---: |
| **Price** | **Free ($0 · Commercial OK)** | $329.95 *(Pro $595)* | $99.99 |
| **Render Throughput (1080p / 4K)** | **4–5× faster vs Twixtor** | Baseline | 2–3× slower |
| **Optical Flow Pipeline** | **Tensor AI v11.26 (DirectML & Metal FP16)** | Classical Optical Flow | GPU Optical Flow |
| **Anime Freeze-Frame Dedupe** | **Cadence AI v5 (60/120fps · 93.3% F1 · 97.0% ±1f F1)** | Manual | Basic |
| **One-Click Smart Presets** | **Auto-precomp + Time Remap (1 Undo)** | — | — |
| **Built-in Directional RSMB** | **Included (single GPU pass)** | Separate ($109+) | Not included |
| **Auto Scene-Cut Guard** | **Zero stop-frames · all aspect ratios** | Manual keyframing | Basic |
| **Multi-Res GPU Session Cache** | **3-Slot LRU Cache (0 ms switching)** | — | — |
| **GPU & OS Support** | **Win (RTX · GTX · RX · Vega · Arc) & macOS (M1–M4 · Intel)** | CUDA / OpenCL / Metal | CUDA / DirectML |
| **Watermarks / Subscriptions** | **None** | Paid license | Paid license |
| **Installers** | **23.40 MB `.exe` & 13.73 MB Universal `.dmg`** | Separate suite | Manual setup |

---

## Core Capabilities

- **Tensor AI v11.26 (DirectML & Apple Metal FP16)** — Runs natively across NVIDIA RTX/GTX, AMD Radeon RX / Vega iGPU, Intel Arc (Windows), and Apple Silicon M1–M4 / Intel Macs (macOS) with bundled Microsoft DirectML 1.15.4 and low VRAM overhead.
- **Cadence AI v5 Freeze-Frame Dedupe (60 / 120 fps Ready)** — Automatically strips duplicated 2s/3s animation frames with **3.5× fewer errors** than v4, lets you upscale anime & cartoons to **60 / 120 fps** or build smooth **60 / 120 fps slow-motion**, preserves subtle eye/lip/hair movement, and ignores foreground particles.
- **One-Click Smart Presets** — Automatically wraps footage in a precomp, applies optimal Laminar Speed settings, and enables Time Remap keyframes in one Undo step.
- **Auto Scene-Cut Guard** — Detects hard cuts across `16:9`, `1:1`, `9:16`, `2.39:1`, and `4:3` timelines with zero cross-cut warping and zero stop-frames around the cut.
- **Built-in Directional RSMB Motion Blur** — Physically grounded shutter motion blur calculated directly from the same GPU flow vectors, eliminating the need for a separate $109 motion-blur pass.
- **3-Slot Multi-Resolution GPU Session Cache** — Keeps up to 3 inference resolutions hot simultaneously on GPU so switching between full comp, preview scales, and 64×64 AE effect thumbnails incurs 0 ms graph recompilation overhead.
- **100% Local & Offline Rendering** — Zero cloud rendering, zero telemetry, zero background launcher daemons.

---

## Quick Install (30 Seconds)

### Windows (10 / 11 64-bit)
1. **Download** [`Laminar_Speed_v5.0.3_Setup.exe`](https://github.com/Yozang/laminar-speed/releases/download/v5.0.3/Laminar_Speed_v5.0.3_Setup.exe) *(23.40 MB, direct download with bundled DirectML 1.15.4)*.
2. **Run & Click Install** — The setup wizard automatically detects all installed **Adobe After Effects CC 2020–2027** folders (across drives `C:–Z:` and Beta installs) and installs `Laminar_Speed.aex` + GPU runtimes cleanly.
3. **Apply in After Effects** — Open **Effects / Laminar Labs / Laminar Speed** on your footage layer inside a **60 fps / 120 fps** composition *(or pick a one-click Smart Preset directly inside the effect)*.

### macOS (12+ · Apple Silicon M1–M4 & Intel)
1. **Download** [`Laminar_Speed_v5.0.3_macOS_Universal.dmg`](https://github.com/Yozang/laminar-speed/releases/download/v5.0.3/Laminar_Speed_v5.0.3_macOS_Universal.dmg) *(13.73 MB, Universal arm64 + x86_64)*.
2. **Open & Install** — Open the `.dmg`, right-click the `.pkg` installer and select **Open** *(if Gatekeeper prompts on the unsigned free release, go to **System Settings → Privacy & Security → Open Anyway**)*.
3. **Apply in After Effects** — Open **Effects / Laminar Labs / Laminar Speed**; Apple Metal / MPSGraph FP16 runs automatically with built-in Diagnostic Logs inside **More Plugins**.

### Binary Verification (SHA-256), Gatekeeper & SmartScreen

Because Laminar Labs is an independent studio shipping free releases without EV/Apple notarization yet, Windows SmartScreen or macOS Gatekeeper may show an unrecognized developer prompt on first open. Verify the exact cryptographic checksum before running:

```powershell
# Windows (PowerShell)
Get-FileHash .\Laminar_Speed_v5.0.3_Setup.exe -Algorithm SHA256
```

```bash
# macOS (Terminal)
shasum -a 256 Laminar_Speed_v5.0.3_macOS_Universal.dmg
```

| Platform | File | Size | SHA-256 |
| :--- | :--- | :---: | :--- |
| **Windows x64** | `Laminar_Speed_v5.0.3_Setup.exe` | `24,534,361 bytes` (`23.40 MB`) | `E76C85A8117E6B870E307D27635BF347E97A1B0A8C79980CA0F3A0514F04864C` |
| **macOS Universal** | `Laminar_Speed_v5.0.3_macOS_Universal.dmg` | `14,401,150 bytes` (`13.73 MB`) | `B704C7FADFAEBE0528EDA2DEBF7BF3BC842AF469A8BA73A83D61D978F566C19C` |

See [SECURITY.md](SECURITY.md) for full verification details.

---

## System Requirements

- **Windows:** Windows 10 (1903–22H2) / Windows 11 (64-bit) with DirectX 12 GPU — **NVIDIA GTX/RTX** *(Studio Driver 550+)*, **AMD Radeon RX / Vega iGPU** *(Adrenalin 24.x+)*, or **Intel Arc**
- **macOS:** macOS 12 Monterey or later — **Apple Silicon (M1 / M2 / M3 / M4)** or **Intel Mac** with Metal GPU support
- **Host:** Adobe After Effects CC 2020–2027 *(Windows bundled DirectML 1.15.4 also supports legacy AE CC 2019)*
- **AE Setting:** `File / Project Settings / Video Rendering and Effects` set to **Mercury GPU Acceleration**

---

## Testing & Feedback (Help Shape Future Updates)

We actively read every single report from After Effects editors testing Laminar Speed on real timelines. If you hit a GPU fallback, weird edge artifact, crash, or have a workflow request:

- **[Report a Bug](https://github.com/Yozang/laminar-speed/issues/new?template=bug_report.md)** — Include your GPU model, After Effects version, clip resolution/FPS, and your diagnostic log from **More Plugins → Logs**.
- **[Request a Feature](https://github.com/Yozang/laminar-speed/issues/new?template=feature_request.md)** — Vote on Premiere Pro / DaVinci Resolve priority, new presets, or workflow tools.

If Laminar Speed saved you time (or $329 on Twixtor), consider giving this repo a **Star** so more editors can discover it!

---

## Roadmap

- [x] **v4.4 – v4.7.1** — DirectML FP16 v11.26, built-in directional RSMB, rebuilt Speed % velocity curve integration, AE 2024–2025 startup scan fix, offset/negative-timecode precomp fix, non-AVX2 CPU support
- [x] **v4.7.2** — Native macOS Universal launch (Apple Silicon M1–M4 & Intel · Metal FP16), native macOS Diagnostic Logs viewer, and 3-slot Multi-Resolution GPU Session LRU Cache
- [x] **V5 (`v5.0.0 – v5.0.3`)** — **Cadence AI v5** (3.5× fewer errors + 60 / 120 fps anime & cartoon FPS upscaling and slow-motion), One-Click Smart Presets, toggleable Auto Scene-Cut Guard with zero stop-frames across all aspect ratios, up to 25% faster GPU rendering (AMD Vega 8 / Intel Arc optimizations), bundled Microsoft DirectML 1.15.4 for Win10, and built-in Update notifier
- [ ] **v5.1+** — Additional VRAM optimization for 4K 10-bit/16-bit timelines & expanded workflow tools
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
