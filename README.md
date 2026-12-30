# Edge Page Translator Cloud

Chromium Manifest V3 extension for Microsoft Edge, using Edge-managed on-device Translator and Language Detector APIs.

## v0.2.0 changes
- Mixed-language pages: preserve Korean, translate non-Korean segments to Korean.
- Persist whole-page translation state across navigation and newly opened tabs until X or Escape stops translation globally.
- Source-language override in the translation status bar.
- YouTube SPA navigation and dynamically inserted text handling.
- Faster processing through translator/detector caching, text chunking, and bounded concurrency.
- Selection popup dismisses on outside click; selection button is approximately 30% smaller.
- Japanese reading, Hepburn romanization, approximate IPA, and Japanese system TTS; romanization uses word-aware spacing.

## Privacy and engine
- Uses Microsoft Edge-managed on-device Translator and Language Detector APIs.
- No Google/Azure/cloud translation API, API key, or bundled/pinned translation model.
- Japanese dictionary data for reading analysis is packaged locally; the Edge translation model remains browser-managed.

## Cloud-only development policy
- GitHub-hosted Windows 2025 runner only.
- No local Windows/PowerShell builds and no self-hosted runner.
- No paid GitHub usage. Stop/report if free usage limits are exceeded.
- Test artifacts retained for one day; stable installers are held in GitHub Draft Releases.

## Practical limitations
API language-pair availability and model readiness are determined by Edge at runtime. Large pages are segmented and processed concurrently, but the browser API quota and local device performance remain practical limits. Japanese IPA is approximate, especially for proper names and ambiguous kanji. TTS requires an available Japanese voice.
