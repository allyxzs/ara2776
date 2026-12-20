# Contributing to ARA 2776 — Field Biologist · Dogs

Thanks for helping this local-first, trilingual (EN/PT/ES) wildlife agent about dogs, written from a Field Biologist's point of view.

## Ground rules
- **Local-first, always.** No accounts, analytics, trackers, external fonts, CDNs or network calls. The app is a single self-contained `index.html`; user data lives only in `localStorage` under `ara2776:` keys.
- **i18n parity.** Every user-facing string must exist in English, Portuguese (PT-BR) and Spanish (ES) with the same keys. A fact, quiz question, ethogram label or field added in one language must be added in all three in the same change. Keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync too.
- **Scientific accuracy.** Behavior and senses content should be verifiable and careful: describe observable signals (ears, tail, posture) rather than claiming to read a dog's mind, and never present the app as veterinary diagnosis.
- **Animal welfare.** Never encourage handling, cornering or stressing unknown dogs for data. Observation is from a respectful distance, with owner permission for focal follows.
- **Accessibility.** Semantic HTML, visible focus, contrast and keyboard operation in all languages.

## Development
1. Open `index.html` directly in a browser — no build step, no dependency install.
2. Keep the EN/PT/ES dictionaries aligned key-for-key.
3. Run the tests before committing:

   ```bash
   node tests/run.mjs
   ```

   CI runs the same command on push and pull requests (`.github/workflows/ci.yml`).
4. Manually verify: switch EN → PT → ES, search facts, favorite one, log a sampling session, add a dated observation, reload and confirm local persistence.

## Documentation
- `docs/guide.md` is the detailed trilingual guide; `examples/scenarios.md` has three scenarios with PT/ES summaries. Update all language sections together.
- Record user-visible changes in `CHANGELOG.md`.

## Pull requests
- One focused change per PR, clear title, and a note of what you tested including `node tests/run.mjs` output.
- Do not commit personal field data, editor files or OS junk — see `.gitignore`.

## Issues
Include selected language, browser, reproduction steps and whether local data was involved. Never paste private observation notes.
