# Changelog — Laminar Speed

All notable releases of **Laminar Speed** for Adobe After Effects (Windows 10/11 x64 & macOS 12+ Universal).

---

## [v4.7.2] — macOS Universal Launch & 3-Slot Multi-Resolution GPU Cache
- **Native macOS Universal Release (`arm64` + `x86_64`):** Built on Apple Metal & MPSGraph FP16 with full parity to the Windows DirectML v11.26 engine, native `.dmg` installer (`12.38 MB`, `12,984,592 bytes`), and native macOS More Plugins hub.
- **3-Slot Multi-Resolution GPU Session LRU Cache (Windows & macOS):** Keeps up to 3 active inference resolutions hot simultaneously on GPU (with tiny-thumbnail cascade preservation) so switching between main composition, Quarter/Half preview scales, and AE 64×64 effect thumbnails takes 0 ms with zero graph recompilation stalls.
- **Native macOS Diagnostic Logs Viewer:** View, copy, and reveal live diagnostic logs directly inside the macOS More Plugins window.
- **Installers:**
  - Windows x64: `Laminar_Speed_v4.7.2_Setup.exe` (**13.98 MB**, `14,656,024 bytes`)
  - macOS Universal: `Laminar_Speed_v4.7.2_macOS_Universal.dmg` (**12.38 MB**, `12,984,592 bytes`)

## [v4.7.1] — Rebuilt Speed % (Time Stretch) Engine
- **Speed % & Velocity Curves:** Rebuilt Speed % (Time Stretch) mode with accurate keyframe & curve integration for smooth velocity edits (including steep speed ramps, expressions, and split layers).
- **Installer:** Self-contained **13.97 MB** (`14,653,559 bytes`) one-click Windows `.exe` setup (`Laminar_Speed_v4.7.1_Setup.exe`).

## [v4.7] — After Effects 2024–2025 Startup Fix
- **Startup Stability:** Fixed a startup crash on After Effects 2024–2025 during initial plugin scanning.
- **Installer:** Self-contained **12.91 MB** (`13,537,899 bytes`) one-click Windows `.exe` setup (`Laminar_Speed_v4.7_Setup.exe`).

## [v4.6] — Stability & Compatibility Update
- **Precomp & Timecode Fix:** Fixed a blank/white screen bug on offset and negative-timecode precomps (including `uwu2x Pro` workflows).
- **CPU Compatibility:** Fixed a crash on older CPUs without AVX2 support (e.g., Intel 2nd/3rd gen, older Xeon/AMD).
- **SmartFX & Diagnostics:** Improved SmartFX frame-handling stability and diagnostic logging.
- **Installer:** Self-contained **12.91 MB** (`13,537,541 bytes`) one-click Windows `.exe` setup (`Laminar_Speed_v4.6_Setup.exe`).

## [v4.4] — Flagship Free Release
- **Engine:** Upgraded to **DirectML FP16 v11.26** optical flow pipeline (4–5x faster than Twixtor, 2–3x faster than SpeedX on identical 1080p/4K timelines).
- **Installer:** Self-contained **12.90 MB** one-click Windows `.exe` setup with bundled GPU runtimes and automatic After Effects CC 2020–2027 detection.
- **Quality:** Sharper 8x slow-motion edge recovery on fast live-action and lineart footage with reduced foreground-to-background occlusion smearing.
- **Cut & Freeze Controls:** Improved Automatic Hard-Cut Detection and Freeze-Frame Hold stability on variable-cadence 12fps/24fps edits.
- **Memory:** Lower DirectML FP16 VRAM footprint across NVIDIA RTX/GTX, AMD Radeon RX, and Intel Arc GPUs.
- **Licensing:** 100% free for personal and commercial use with zero watermarks and no license key required.

## [v4.3]
- Integrated native **Directional RSMB Motion Blur** pass directly inside the optical-flow GPU pipeline.
- Refined **Manual Source Frame** keyframing curves for smooth Graph Editor velocity ramps.
- Improved timeline scrubbing cache responsiveness.

## [v4.2]
- Initial public Adobe After Effects release with DirectML GPU acceleration, hardware detection HUD, and Speed % Time Stretch mode.
