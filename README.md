<p align="center">
  <img src="assets/hero_banner.png" alt="UltraJournal — 100% Offline On-Device AI Diary" width="100%" />
</p>

<h1 align="center">UltraJournal (超级日记)</h1>

<p align="center">
  <strong>A calm, private, 100% offline AI diary for iOS, macOS &amp; Android — powered by on-device speech recognition and local LLM.</strong>
</p>

<p align="center">
  <a href="https://ultrajournal.app/index_en.html"><img src="https://img.shields.io/badge/Website-ultrajournal.app-1a1a1a?style=flat-square&logo=safari&logoColor=white" alt="Website" /></a>
  <a href="https://ultrajournal.app/index.html"><img src="https://img.shields.io/badge/中文官网-ultrajournal.app-4a4a4a?style=flat-square" alt="Chinese Website" /></a>
  <a href="https://apps.apple.com/app/id6743664478"><img src="https://img.shields.io/badge/iOS_%26_macOS-Universal_Purchase-007AFF?style=flat-square&logo=apple&logoColor=white" alt="iOS & macOS Universal Purchase" /></a>
  <img src="https://img.shields.io/badge/macOS-v2.8.0_Live-111111?style=flat-square&logo=apple&logoColor=white" alt="macOS v2.8.0 Live" />
  <img src="https://img.shields.io/badge/AI-100%25_On--Device_Offline-2E7D32?style=flat-square" alt="100% Offline AI" />
  <a href="https://x.com/workskilltools"><img src="https://img.shields.io/badge/X-@workskilltools-000000?style=flat-square&logo=x&logoColor=white" alt="X @workskilltools" /></a>
</p>

<p align="center">
  <strong>English</strong> · <a href="./README_ZH.md">简体中文</a> · <a href="./CHANGELOG.md">Changelog</a> · <a href="./PRIVACY.md">Privacy Architecture</a> · <a href="https://github.com/mailes/ultrajournal/issues">Feedback &amp; Issues</a>
</p>

---

> **About this repository:** UltraJournal is a closed-source commercial indie app. This public repository is the official **product showcase, release notes hub, privacy architecture documentation, and community issue tracker**. If you have a feature request, bug report, or want to discuss on-device AI engineering on iOS, feel free to open an [Issue](https://github.com/mailes/ultrajournal/issues).

---

## Live Preview — What's New in v2.6.0

<p align="center">
  <img src="assets/demo_en.gif" alt="UltraJournal 2.6.0 iOS Demo" width="320" />
</p>

### Screenshots

<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/screen_en_timeline_capsule.png" alt="Entries & Time Capsule" width="210" /><br />
      <sub><strong>Timeline &amp; Time Capsule</strong><br />Wax-sealed letters to your future self</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screen_en_voice_stage.png" alt="Full-Screen Voice Stage" width="210" /><br />
      <sub><strong>Full-Screen Voice Stage</strong><br />Breathing ink halo &amp; highlight markers</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screen_en_calendar_lamp.png" alt="Calendar Pull-Chain Lamp" width="210" /><br />
      <sub><strong>Dynamic Island Pull Actions</strong><br />120fps SwiftUI Canvas brass lamp</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screen_en_memories_polaroid.png" alt="Memories & Ask Your Journal" width="210" /><br />
      <sub><strong>Memories &amp; Local RAG</strong><br />Developing Polaroid &amp; offline Q&amp;A</sub>
    </td>
  </tr>
</table>

---

## Why UltraJournal?

Most AI journaling apps send your most personal thoughts to cloud APIs. **UltraJournal keeps everything on your device — including the AI.**

- **Zero cloud AI calls** — Voice transcription, transcript polishing, mood analysis, Super Memory extraction, and Ask Your Journal all run locally on Apple Silicon. Works in Airplane Mode.
- **No forced account, no subscription trap** — Core journaling, offline voice-to-text, and local AI work without signing up. Lifetime Pro is a one-time unlock.
- **Tactile craft, not another generic wrapper** — Paper-inspired themes, handcrafted wax seals, and 120fps Dynamic Island pull-to-trigger micro-interactions built with pure SwiftUI `Canvas`.

---

## Highlights in v2.8.0 (macOS Native Edition Live · Universal Purchase)

- **Native macOS 2.8.0 on Mac App Store** ([Download on App Store](https://apps.apple.com/app/id6743664478)): Built natively in SwiftUI & AppKit with a three-column workspace, Focus Mode (`⌘⇧F`), rich-text/Markdown/Magazine editorial layouts, Menu Bar Quick Capture, Touch ID private journal lock, Year Heatmap widget, SenseVoice offline voice transcription, large-RAM local Qwen3.5 BYOM (`4B/8B/14B .gguf`), and warm-paper A4 PDF export.
- **Universal Purchase (iPhone · iPad · Mac)**: One-time Lifetime Pro automatically unlocks iPhone, iPad, and Mac — seamlessly synced via private iCloud (`CKSyncEngine`) or zero-cloud 6-digit LAN sync, with Apple Handoff continuity.

## Highlights in v2.7.0

- **Zero-Friction Capture (iOS)**: Live Activity real-time voice recording on Dynamic Island & Lock Screen (live timer, 16-bar waveform, interactive Pause/Finish buttons), Control Center / Action Button / Lock Screen 1-tap launchers (`ultrajournal://voice` & `ultrajournal://quick-append`), Siri `OpenDailyRitualIntent` for nightly automations, and **Photo Journal** (select 1–9 photos → auto-extract EXIF shoot date, GPS location & weather into an instant draft).
- **On-Device AI 2.0 (iOS & Android)**:
  - **100% Offline AI Weekly Letter**: Sunday envelope card at the top of Memories generating a gentle reflection letter on-device (strictly excluding sealed time capsules, with rule-based fallback, permanent archive, and 3x warm-paper image export).
  - **BYOM (Bring Your Own `.gguf` Model) & Live Telemetry Card**: Import any compatible `.gguf` model on iOS & Android (with automatic 22% RAM Jetsam protection capping `n_ctx = 2048`), and inspect real-time **tok/s**, **TTFT**, **Peak RAM**, and **`0 B Uploaded`** offline verification in Settings.
  - **Offline People & Topics Life Graph**: On-device entity & topic capsules in Memories to revisit related journal slices by timeline.
- **Desktop Ritual & Privacy-Safe Sharing (iOS & Android)**:
  - **GitHub-Style Year Heatmap Widget**: Medium (16 weeks) & Large (52 weeks) widgets for iOS `WidgetKit` (Theme Accent & Mood Temperature modes) and Android `Glance`, adapting to light, warm paper, and dark mode.
  - **Privacy-Safe Quote Share Card**: Pick 1–3 sentences from any entry, choose Warm Paper / Minimal White / Midnight Ink, toggle date, location, or watermark, and share without exposing private prose.
- **Cross-Platform Ecosystem & Customization**:
  - **iOS ↔ Android Zero-Cloud LAN Sync**: Two-way incremental sync over local Wi-Fi/hotspot with one-time 6-digit pairing codes & QR codes — zero cloud servers.
  - **Customizable Memories Layout**: Reorder or hide any Memories section on both iOS and Android, plus iOS-aligned rich metadata capsules on Android Timeline cards and full bilingual built-in templates.

## Highlights in v2.6.0

- **Full-Screen Voice Stage**: A dedicated, distraction-free voice journaling stage with a paper-adapted breathing ink halo, real-time audio waveform, highlight timestamps (`★`), >3s discard confirmation, screen-awake guard, interruption auto-pause, and in-stage offline AI polishing.
- **Dynamic Island Pull Actions**: Pull down on Entries, Calendar, or Memories to trigger tactile 120fps SwiftUI `Canvas` animations emerging right from the Dynamic Island:
  - *Classic Ink* (Free default)
  - *Playful 3D* (Cat paw & spinning cassette, glowing brass pull-chain lamp, developing Polaroid), *Starry Voyage*, and *Spring Sakura* (Lifetime Pro).
- **Time Capsule**: Seal a letter to your future self with an organic wax stamp. Protected by **6-point spoiler isolation** (Timeline, Calendar, Search, Spotlight, Widgets, and Memories/RAG stay completely blind until unlock day), with scheduled unlock reminders and an unseal ceremony.
- **Flomo-Style Fragment Append & Daily Ritual**: Quickly append timestamped fragments (`── HH:mm ──`) to today's entry without friction, plus Stoic-inspired Morning/Evening 3-prompt reflection cards with a 15-second breathing pause and automatic crash-safe draft recovery.
- **100% Offline Ask Your Journal**: Query your own memories in natural language using on-device `NLTagger` + BM25 retrieval + time/mood intent parsing, returning clickable cited entry cards — with a graceful model-free fallback when the LLM is not downloaded.

See the full release history in [CHANGELOG.md](./CHANGELOG.md).

---

## On-Device AI Architecture

Running both speech recognition and a local LLM inside an iOS app's strict memory budget (~1.5–2 GB Jetsam limit on consumer iPhones) requires deliberate lifecycle management:

```mermaid
flowchart LR
    A["Microphone Audio"] --> B["SenseVoice-Small INT8\n(sherpa-onnx, on-device)"]
    B -->|"1. Transcribe & Unload"| C["Memory Freed\n(Mutual Exclusion)"]
    C -->|"2. Load on Demand"| D["Qwen3.5-0.8B GGUF\n(llama.cpp + Metal GPU)"]
    D -->|"GBNF JSON Grammar"| E["Polished Text / Title /\nMood / Super Memory"]
    F["User Question"] --> G["NLTagger + BM25\n(Local RAG Index)"]
    G -->|"Top-K Snippets"| D
    D --> H["Cited Answer Cards\n(100% Offline)"]
```

- **Speech-to-Text**: `SenseVoice-Small INT8` via `sherpa-onnx` for fast, accurate bilingual (EN/ZH) offline transcription.
- **Local LLM**: Quantized `Qwen3.5-0.8B` (GGUF) running on `llama.cpp` with **Metal GPU acceleration** and **GBNF grammar constraints** for reliable structured JSON output.
- **Mutually Exclusive Memory Lifecycle**: SenseVoice unloads immediately after transcription before Qwen loads — keeping peak RAM safe from iOS Jetsam terminations.
- **Zero-Network Guarantee**: No prompts, transcripts, or diary entries ever leave the device. Read the full details in [PRIVACY.md](./PRIVACY.md).

---

## Platforms & Availability

| Platform | Status | Link |
| :--- | :--- | :--- |
| **iOS (iPhone & iPad)** | App Store Live (Universal Purchase with macOS) | [App Store](https://apps.apple.com/app/id6743664478) · [ultrajournal.app](https://ultrajournal.app/index_en.html) |
| **macOS (Native)** | **v2.8.0 Live on Mac App Store** (Universal Purchase) | [Mac App Store](https://apps.apple.com/app/id6743664478) |
| **Android** | **v2.9.0 Direct Signed APK** (76 MB · On-Device Semantic Ask Journal, People Memory Archive, Annual Story Cards, iPhone/Mac LAN sync) | [Direct APK](https://api.ultrajournal.app/api/v1/downloads/android/UltraJournal-2.9.0-cn-release.apk) · [GitHub Releases](https://github.com/mailes/ultrajournal/releases/tag/v2.9.0-android) |
| **Web / Official Site** | Live (English & Simplified Chinese) | [EN](https://ultrajournal.app/index_en.html) · [中文](https://ultrajournal.app/index.html) |

---

## Feedback & Community

Have a bug to report, a theme idea, or an on-device AI question?

- **Bug Reports**: [Open a Bug Report](https://github.com/mailes/ultrajournal/issues/new?template=bug_report.md)
- **Feature Requests**: [Request a Feature](https://github.com/mailes/ultrajournal/issues/new?template=feature_request.md)
- **Follow the Maker**: [@workskilltools on X](https://x.com/workskilltools) · Built by Mailes (15+ yrs full-stack & mobile indie developer, also building [workskill.tools](https://workskill.tools))

---

<p align="center">
  <sub>Crafted with patience for people who still believe their inner thoughts belong only to themselves.</sub>
</p>
