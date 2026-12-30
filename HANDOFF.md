# Edge Page Translator Cloud — v0.2.0 handoff

## Project and repository
- Repository: davidorff/Edge-Page-Translator-Cloud (public)
- Branch: main
- Target: Microsoft Edge Chromium MV3 extension.
- Cloud runner: GitHub-hosted Windows 2025 only.
- No local Windows/PowerShell build, no self-hosted runner, no paid GitHub usage.
- Existing private projects and v0.1.0 Draft Release must remain unchanged.

## User-confirmed behavior
1. Korean segments must remain unchanged; all non-Korean languages on a mixed-language page should translate to Korean.
2. Clicking the extension icon starts in-page full-page translation and shows the top status bar.
3. X or Escape closes the bar and stops global translation.
4. Translation mode persists across page navigation and new tabs until stopped.
5. Status bar allows the user to choose/override the source language.
6. YouTube SPA navigation/dynamic page text should be handled.
7. Optimize speed through caching, chunking, and bounded concurrency.
8. Sentence selection UI: outside click closes popup; selection icon approximately 30% smaller.
9. Japanese selection pronunciation: kana, word-spaced Hepburn romanization, and approximate IPA. Word boundaries must be preserved; avoid concatenated romaji.

## v0.2.0 implementation notes
- Background service worker persists enabled state and source-language override via chrome.storage.local.
- Content-script reinjection on navigation/tab activation resumes active translation mode.
- Page agent detects language per segment/script, skips Korean, translates all other supported language segments.
- MutationObserver and YouTube navigation events cover dynamic text.
- Translator and detector instances are cached; translation chunks run with bounded concurrency.
- Selection popup gets document-level outside-click dismissal.
- Kuroshiro conversion requests spaced mode for romanization.

## Build and verification
- Source archive: Edge-Page-Translator-v0.2.0-source.tar.xz
- Source archive SHA-256: fea1a64e6fc38ec06a123b9769b1d8b14b3303de5cd1f93707110ae01c9625fd
- Base64 source size: 27,964 chars, uploaded in 7 ordered pieces to bootstrap/v0.2.0/.
- Cloud workflow verifies base64 length, archive SHA-256, runs npm test, npm run build, npm run validate, packages ZIP, uploads one-day artifact, and creates v0.2.0 Draft Release.
- Local static syntax checks and text-segmentation smoke check were performed; no local build/test was run.
- Still required: successful Cloud run, artifact/package integrity, inspect test log, and user Edge real-device verification including YouTube and tab navigation.

## Immediate next steps
1. Commit the seven bootstrap parts and updated windows-build.yml on main.
2. Confirm Cloud Actions Run; diagnose actual failure logs before changing code.
3. Verify all tests and archive validation; inspect v0.2.0 Draft Release asset.
4. Give user the tested ZIP and clear installation/real-device test checklist.
