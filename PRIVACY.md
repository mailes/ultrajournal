# Privacy Architecture · 隐私架构说明

> **Core Principle:** Your journal is the most private space in your digital life. UltraJournal is engineered so that **your thoughts, voice recordings, and AI interactions never touch our servers — because we don't run a cloud diary backend.**

---

## 1. 100% Local Storage

- All diary entries, photos, voice recordings, tags, Time Capsules, and Super Memory indexes are stored locally on your device.
- No account registration is required to write, record, search, or run on-device AI.
- You can export your entries anytime — zero vendor lock-in.

## 2. 100% On-Device AI & Speech Recognition

- **Speech-to-Text (`SenseVoice-Small INT8`)**: Runs locally via `sherpa-onnx`. Audio is transcribed on your iPhone/iPad and never uploaded to any third-party ASR service.
- **Local LLM (`Qwen3.5-0.8B GGUF`)**: Runs locally via `llama.cpp` with Metal GPU acceleration. Transcript polishing, title/mood generation, Super Memory extraction, and Ask Your Journal all execute offline — even in Airplane Mode.
- **Local RAG (`NLTagger` + BM25)**: Search and retrieval indexes are computed strictly on-device.

## 3. Time Capsule Spoiler Isolation

Sealed Time Capsules are protected by **6-point local spoiler isolation** until their unlock date arrives:
1. Timeline list (displays only the wax-sealed envelope & optional cover hint)
2. Calendar view
3. In-app Search
4. System Spotlight index
5. Home / Lock Screen Widgets
6. Memories & Offline RAG (excluded from AI context until unsealed)

## 4. Optional User-Owned Sync

- Sync is **off by default** and completely optional.
- When enabled, data syncs directly through **your own Apple iCloud** or **your own WebDAV server** — never through an intermediary UltraJournal server.

## 5. Minimal Network Requests on iOS

UltraJournal makes **zero** network requests during normal writing, voice recording, or AI processing. Network access is only used when you explicitly trigger:
- Downloading the open-weight local AI / speech model files onto your device (one-time download).
- Optional iCloud / WebDAV sync configured by you.
- Checking for a new App Store release via Apple's public read-only `itunes.apple.com/lookup` endpoint.
- In-App Purchase verification via Apple StoreKit.

---

## Android direct-install updates and usage counts

The Android direct-install app checks the website for new versions. Usage counts are optional and off by default. When enabled under Settings → About, the app sends the foreground-open event type and the Android release version. The aggregate counters contain no device identifiers or diary data. The website counts requests through its APK download links by version.

## Questions or Security Reports

If you have any questions about how UltraJournal handles local data or want to report a privacy/security concern, please open an [Issue](https://github.com/mailes/ultrajournal/issues) or reach out via [@workskilltools on X](https://x.com/workskilltools).
