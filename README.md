# Edge Page Translator Cloud

Chromium Manifest V3 extension for Microsoft Edge 148+ using Edge-managed on-device Translator and Language Detector APIs.

- In-place whole-page translation to Korean.
- Top status bar with close and Escape restore.
- MutationObserver for newly inserted page text while translating.
- Selection bubble and in-page translation card.
- Japanese reading, Hepburn romanization, approximate IPA, and available Japanese system TTS.
- No remote translation API, API key, bundled translation model, or pinned Edge model.

## Cloud-only policy
Public repository, GitHub-hosted Windows 2025 runner only. No local Windows/PowerShell builds, no self-hosted runners, no paid GitHub usage. Stop and report if free usage is exceeded. Keep temporary artifacts for one day and prefer Draft Releases for distribution.

## Limits
Runtime language-pair availability and model readiness are checked through Edge APIs. Long text is split into manageable segments, but browser input quotas and device performance remain practical constraints. Japanese IPA is approximate; uncommon names and ambiguous kanji may require correction. Speech uses an available Japanese OS/browser voice.
