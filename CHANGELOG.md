# Changelog — Laminar Speed

All notable releases of **Laminar Speed** for Adobe After Effects (Windows 10/11 x64 & macOS 12+ Universal).

---

## [v5.0.3] — 60 / 120 fps Anime & Cartoon Upscaling and Slow-Motion with Cadence AI v5
- **60 / 120 fps Anime & Cartoon FPS Upscaling & Slow-Motion:** Added support for upscaling anime and cartoons to **60 fps / 120 fps** and creating smooth **60 / 120 fps slow-motion** edits with **Cadence AI v5** — clean freeze-frame dedupe with zero duplicate frames and zero timeline jitter across high-frame-rate compositions on both Windows and macOS.
- **Installers:**
  - Windows x64: `Laminar_Speed_v5.0.3_Setup.exe` (**23.40 MB**, `24,534,010 bytes`)
  - macOS Universal: `Laminar_Speed_v5.0.3_macOS_Universal.dmg` (**13.73 MB**, `14,400,700 bytes`)

## [v5.0.2] — Zero Stop-Frames at Scene Cuts, Bundled DirectML 1.15.4 & Installer Fixes
- **Zero Stop-Frames at Scene Cuts:** Eliminated 2–3 frame freeze holds right before and right after hard scene cuts across `Cadence AI v5`, `Cadence AI v4`, and `Off` modes — outgoing shots stay in smooth motion all the way to the cut and incoming shots begin moving immediately after the clean snap with zero cross-cut warping.
- **Bundled Microsoft DirectML 1.15.4 (Windows):** Ships the official Microsoft-signed `DirectML.dll` v1.15.4 inside the Windows installer so Windows 10 (1903–22H2) and legacy After Effects CC 2019/2020 setups (including GTX 10-series GPUs) run the full Tensor AI v11.26 GPU engine instead of falling back to frame blending.
- **Localized Windows Installer Fix:** Prevented duplicate After Effects entries on localized Windows systems (e.g. German `C:\Programme`, French `C:\Programmes`, Spanish `C:\Archivos de programa`).
- **Installers:**
  - Windows x64: `Laminar_Speed_v5.0.2_Setup.exe` (**23.38 MB**, `24,520,004 bytes`)
  - macOS Universal: `Laminar_Speed_v5.0.2_macOS_Universal.dmg` (**13.71 MB**, `14,375,834 bytes`)

## [v5.0.1] — Aspect-Ratio Scene-Cut Guard & Adjustment Layer Stability
- **Auto Scene-Cut Guard across All Aspect Ratios:** Fixed scene-cut detection on letterboxed and vertical compositions (`1:1` square, `9:16` TikTok/Shorts, `2.39:1` cinemascope, `4:3` pillarbox) so hard cuts snap cleanly with zero warping while keeping `Cadence AI v5` dedupe intact.
- **Empty Gap / Split Precomp Fix:** Fixed After Effects `EffectMain returned error: Generic (1)` when rendering over empty gaps or split precomp boundaries under an Adjustment Layer.

## [v5.0.0] — Laminar Speed V5 (Cadence AI v5, Smart Presets & 25% GPU Speedup)
- **Cadence AI v5:** Next-gen freeze-frame dedupe with **3.5× fewer errors** than v4 (`93.3%` F1 vs `77.4%`, `97.0%` ±1f F1, `95.1%` accuracy), captures subtle eye/lip/hair motion, ignores foreground particles and camera pans, and eliminates timeline jitter (`Cadence AI v4` remains selectable).
- **One-Click Smart Presets:** Added `Real-Life Footage`, `Anime Dedupe`, `Anime Dedupe & Scene-Cut`, and `Real-Life & Scene-Cut` presets with automatic precompose + Time Remap setup in 1 Undo step while preserving RSMB and Blending Modes.
- **Restored Toggleable Auto Scene-Cut Guard:** Cleanly switchable across all modes (`Snap Clean` or `Cross-Fade Dissolve`).
- **Up to 25% Faster GPU Rendering:** Dedicated optimizations for **AMD Vega 8 / iGPUs** and **Intel Arc**, alongside faster execution across NVIDIA and Apple Silicon.
- **In-Plugin Update Notifier:** Added a subtle `Update` badge in the effect panel that checks for new versions every 6 hours and opens the download page in your browser (zero automatic downloads).
- **Multi-Drive Windows Installer:** Upgraded After Effects auto-detection across drives `C:–Z:`, non-Latin/CJK paths, and Beta installs.

## [v4.7.2] — macOS Universal Launch & 3-Slot Multi-Resolution GPU Cache
- **Native macOS Universal Release (`arm64` + `x86_64`):** Built on Apple Metal & MPSGraph FP16 with full parity to the Windows DirectML v11.26 engine, native `.dmg` installer, and native macOS More Plugins hub.
- **3-Slot Multi-Resolution GPU Session LRU Cache (Windows & macOS):** Keeps up to 3 active inference resolutions hot simultaneously on GPU so switching between main composition, Quarter/Half preview scales, and AE 64×64 effect thumbnails takes 0 ms with zero graph recompilation stalls.
- **Native macOS Diagnostic Logs Viewer:** View, copy, and reveal live diagnostic logs directly inside the macOS More Plugins window.

## [v4.7.1] — Rebuilt Speed % (Time Stretch) Engine
- **Speed % & Velocity Curves:** Rebuilt Speed % (Time Stretch) mode with accurate keyframe & curve integration for smooth velocity edits (including steep speed ramps, expressions, and split layers).

## [v4.7] — After Effects 2024–2025 Startup Fix
- **Startup Stability:** Fixed a startup crash on After Effects 2024–2025 during initial plugin scanning.

## [v4.6] — Stability & Compatibility Update
- **Precomp & Timecode Fix:** Fixed a blank/white screen bug on offset and negative-timecode precomps (including `uwu2x Pro` workflows).
- **CPU Compatibility:** Fixed a crash on older CPUs without AVX2 support (e.g., Intel 2nd/3rd gen, older Xeon/AMD).
- **SmartFX & Diagnostics:** Improved SmartFX frame-handling stability and diagnostic logging.

## [v4.4] — Flagship Free Release
- **Engine:** Upgraded to **DirectML FP16 v11.26** optical flow pipeline (4–5× faster than Twixtor, 2–3× faster than SpeedX on identical 1080p/4K timelines).
- **Quality:** Sharper 8× slow-motion edge recovery on fast live-action and lineart footage with reduced foreground-to-background occlusion smearing.
- **Licensing:** 100% free for personal and commercial use with zero watermarks and no license key required.

## [v4.3]
- Integrated native **Directional RSMB Motion Blur** pass directly inside the optical-flow GPU pipeline.
- Refined **Manual Source Frame** keyframing curves for smooth Graph Editor velocity ramps.

## [v4.2]
- Initial public Adobe After Effects release with DirectML GPU acceleration, hardware detection HUD, and Speed % Time Stretch mode.
