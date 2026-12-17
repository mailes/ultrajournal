# Changelog

All notable releases of **UltraJournal (超级日记)** are documented here.

---

## [3.0.0] — Retro `● REC` Video Diary, Life Book & Offline Chat-to-Diary (Android Live)

### Added
- **Retro `● REC` Video Diary Stage**: 4 vintage viewfinder templates (`DV 1999` & `Clean Native` free; `16mm Film` & `Desk Log` Pro), 5-minute clip limit, 3-second countdown, pause/resume, front/back switch, flash, SenseVoice offline speech-to-text transcription, one-tap Video Time Capsule sealing, and LAN video sync.
- **Life Book (人生之书)**: Compile years, journals, and memories into a book with zero-spoiler privacy shielding (strictly excluding locked private journals, hidden journals, and sealed time capsules), non-destructive book revisions, immersive reader, customizable Memories banner visibility, and print-ready PDF & EPUB 3.0 export (Pro).
- **Offline Daily Chat-to-Diary ("聊聊今天")**: 2–3 turn 100% offline conversational check-in that drafts a structured diary entry automatically.
- **Free Send via Email**: Share any diary entry with images and video attachments directly through your mail app from the entry detail menu.

---

## [2.7.0] — Live Activity, Year Heatmap Widgets, On-Device AI 2.0 & Zero-Cloud LAN Sync

### Added
- **Live Activity Voice Recording & System Entry Points (iOS)**: Dynamic Island & Lock Screen Live Activity during voice recording (live timer, 16-bar waveform, interactive Pause/Resume & Finish `LiveActivityIntent` controls, immediate dismissal on stop), iOS 18 Control Center / Action Button widgets (`ultrajournal://voice`, `ultrajournal://quick-append`), Lock Screen Voice Widget, and Siri `OpenDailyRitualIntent`.
- **GitHub-Style Year Heatmap Desktop Widgets (iOS & Android)**: Medium (16 weeks) and Large (52 weeks) widgets built with `WidgetKit` (Theme Accent & Mood Temperature modes) and Jetpack `Glance`, adapting to Light, Warm Paper, and Dark themes while strictly counting sealed time capsules as content-free dots.
- **100% Offline AI Weekly Letter (iOS & Android)**: Envelope card at the top of Memories generating an on-device weekly reflection (strictly excluding sealed/unopened time capsules, capped at 2,048 tokens, with offline rule fallback, permanent archive, and 3x warm-paper poster export on iOS).
- **BYOM Local `.gguf` Import & Live Inference Telemetry Card (iOS & Android)**: Import any compatible `.gguf` model on iOS with automatic 22% RAM Jetsam risk warning (`n_ctx = 2048` cap), plus a live Model Telemetry Card displaying **tok/s**, **TTFT**, **Peak RAM**, and **`0 B Uploaded`** offline verification on both platforms.
- **Photo Journal (iOS)**: Pick 1–9 photos to auto-extract EXIF capture date, reverse-geocoded GPS location, and weather summary into a ready-to-save entry with optional voice note.
- **Privacy-Safe Quote Share Card (iOS & Android)**: Select 1–3 sentences from any entry, pick Warm Paper / Minimal White / Midnight Ink, toggle date, location (off by default), and watermark, and share cleanly.
- **Offline People & Topics Life Graph (iOS)**: On-device entity & topic capsules in Memories (strictly excluding sealed time capsules) to browse related entries chronologically.
- **iOS ↔ Android Zero-Cloud LAN Peer Sync**: Bidirectional incremental sync over local Wi-Fi/hotspot using one-time 6-digit pairing codes and QR codes (`ultrajournal-sync://`), syncing entries, media, stickers, and time capsule state with zero cloud servers.
- **Customizable Memories Layout (iOS & Android)**: Reorder or hide any Memories module on both iOS and Android, with one-tap reset to default.

### Improved
- Android Timeline cards aligned with iOS rich metadata density (colored journal capsules, tinted voice duration badges, adaptive `FlowRow` layout).
- Full bilingual (`zh-Hans` & `en`) localization across all 2.7.0 screens, widgets, Live Activity, and built-in writing templates on both platforms.

---

## [2.6.0] — Voice Stage, Dynamic Island Pull Actions & Time Capsule

### Added
- **Full-Screen Voice Stage**: Dedicated distraction-free voice journaling stage with paper-adapted breathing ink halo, live audio waveform, highlight timestamps (`★`), >3s discard confirmation, screen-awake guard, interruption auto-pause, and in-stage offline AI polishing.
- **Dynamic Island Pull Actions**: 120fps pure SwiftUI `Canvas` micro-interactions emerging from the Dynamic Island across Entries, Calendar, and Memories:
  - *Classic Ink* (Free default)
  - *Playful 3D* (Cat paw & spinning cassette, brass pull-chain lamp, developing Polaroid), *Starry Voyage*, and *Spring Sakura* (Lifetime Pro).
- **Time Capsule**: Handcrafted organic wax-sealed envelopes for letters to your future self, with **6-point spoiler isolation** (Timeline, Calendar, Search, Spotlight, Widgets, Memories/RAG), unlock reminders, and an unseal ceremony.
- **Same-Day Fragment Append**: Flomo-style quick fragment appending (`── HH:mm ──`) to today's entry.
- **Daily Ritual**: Stoic-inspired Morning & Evening 3-prompt reflection cards with a 15-second breathing pause.
- **Crash-Safe Draft Recovery**: Automatic local draft snapshots prevent lost writing if the app is interrupted.
- **100% Offline Ask Your Journal**: Natural-language memory Q&A powered by on-device `NLTagger` + BM25 + time/mood intent parsing, returning clickable cited entry cards with a model-free fallback.
- **Gentle Follow-up Prompts**: Dismissible, non-intrusive reflection nudges after saving an entry.
- **App Store Update Check**: Lightweight read-only version lookup so you always know when a new craft release arrives.

### Improved
- Unified dynamic accent tint across TabBar, navigation bars, and editor toolbars.
- Bilingual official website links (`ultrajournal.app`) integrated in Settings.
- Memory stability improvements for mutually exclusive SenseVoice ↔ Qwen3.5 on-device inference.

---

## [2.5.0] — On-Device Qwen3.5 & Super Memory

### Added
- Upgraded local LLM engine to quantized **Qwen3.5-0.8B (GGUF)** via `llama.cpp` + Metal GPU acceleration.
- Structured JSON extraction with **GBNF grammar constraints** for reliable offline titles, mood tags, and Super Memory cards.
- Refined timeline typography and warm paper themes.

---

## [2.4.0] — Offline Speech-to-Text & Bilingual Craft

### Added
- Integrated **SenseVoice-Small INT8** (`sherpa-onnx`) for fast, 100% offline Chinese & English voice transcription.
- Voice-to-entry workflow with automatic punctuation and optional local AI polishing.
- Expanded localization across English and Simplified Chinese.

---

## [2.3.0] — Calendar, Memories & Widgets

### Added
- Month and Year calendar views with mood indicators and quick day navigation.
- Memories tab featuring "On This Day" flashbacks and visual highlights.
- Lock Screen and Home Screen widgets for quick capture.

---

## [2.2.0] — Local-First Sync & Privacy Controls

### Added
- Optional user-owned sync via **iCloud** and **WebDAV** (bring your own storage).
- Face ID / Touch ID app lock and private journal category.
- Full Markdown and archive export so your data is never locked in.

---

## [2.0.0] — Rebuilt in SwiftUI

### Added
- Complete native SwiftUI rewrite targeting modern iOS with fluid 120Hz animations, paper-inspired design language, and local-first architecture.
