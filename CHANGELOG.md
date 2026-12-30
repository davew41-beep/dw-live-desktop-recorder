# Changelog

## v1.0.0 — 2026-12-30
- Initial public portable release of **Live Desktop Recorder** (`DW Presentation Pimp`) by **Dave White (W3VAD)**.
- Direct full-monitor 4K 30 fps GPU capture via `Windows.Graphics.Capture` (`CreateForMonitor`) with **RTX NVENC** hardware encoding and **x264** fallback.
- Slim always-on-top floating control bar with **`Hide bar from video`** (`WDA_EXCLUDEFROMCAPTURE`, ON by default).
- Pure borderless floating **`+ TEXT`** on-screen overlays (drag anywhere, double-click to edit, hover `✕` to remove).
- 3-channel 48 kHz stereo audio mixer (**MIC**, **VB-CABLE**, **PC SOUND**) with **Voice Ducking**, clean raw input (zero hidden compression/AGC/gate), and real **Green → Yellow → Red** VU meters.
- Seamless **Pause / Resume**, YouTube-ready **`★ MARK`** chapter markers (`.chapters.txt`), unlimited recording length, crash-safe fragmented MP4 with `.raw_rescue.mp4` fallback, and non-freezing async background Stop/mux.
- 7 built-in themes (`DW Neon`, `Cyan`, `Amber`, `Emerald`, `Cobalt`, `Crimson`, `Violet`), big red **`✕`** close button, full Windows accessibility (`Narrator` / `NVDA` / `JAWS`), built-in **`? HELP`** (`F1`) manual, and automatic temp file cleanup on exit.
