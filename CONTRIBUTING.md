# Contributing to ARA 2696 — Meteorologist

Thanks for helping the Meteorologist (Climates theme) get better.

## Ground rules
- **Local-first:** single `index.html`, no account, no tracking, no required network calls. No analytics, remote fonts or third-party scripts.
- **i18n parity:** every user-facing string in English, Português (pt-BR) and Español with same meaning/placeholders. Update all three READMEs together; keep `docs/guide.md` trilingual.
- **Specific, real content:** Köppen thresholds and climate examples must be accurate. No placeholder text.
- **Accessibility:** keep labels, focus order and contrast intact.

## Development
1. Clone and open `index.html` — no build step.
2. Small, focused commits with clear messages.
3. Run tests before committing:

   ```sh
   node tests/run.mjs
   ```

   All checks must pass; extend `tests/run.mjs` for new features.
4. Verify EN/PT/ES manually for fallback or overflow.

## Pull requests
Describe what/why (EN, PT or ES), mention `node tests/run.mjs` output, one topic per PR.

## Issues
Include inputs (temperatures, rainfall, seasonality), language, browser, expected result. Never paste personal location history.
