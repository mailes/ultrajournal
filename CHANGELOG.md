# Changelog

All notable releases of **UltraJournal (超级日记)** are documented here.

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
