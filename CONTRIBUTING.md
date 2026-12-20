# Contributing to ARA 2661 — Meteorologist · Glaciers

Thank you for improving this local-first, trilingual (EN/PT/ES) earth & climate agent. Keep the meteorologist/glaciers voice specific: freezing level, lapse rate, accumulation vs. ablation, albedo, rain-on-snow, foehn winds, degree-day melt and observation metadata — never generic filler.

## Ground rules
- **Local-first:** works from `index.html` with no build step, no account and no required network calls. No trackers, remote fonts or analytics.
- **i18n parity:** every user-visible string exists in English, Portuguese (pt-BR) and Spanish, added in the same commit.
- **Scientific honesty:** cite source, time, altitude and uncertainty; never present the agent as an official forecast or numerical model.
- **Small, focused commits**, one topic per commit.

## Run the tests
```bash
node tests/run.mjs
```
The script checks page structure, the three language dictionaries and required wording. It must pass before and after your change; CI runs the same command on push and pull request.

## Making a change
1. Fork and branch from `main`.
2. Edit `index.html` and any affected docs.
3. Update `README.md`, `README.pt-BR.md` and `README.es.md` together when user-facing text changes.
4. Run `node tests/run.mjs`; open `index.html` in EN, PT and ES.
5. Open a pull request explaining what changed, why, and verification in all three languages.

## Content guidance
- Prefer dated, sourced observations with station altitude and exposure over vague climate claims.
- Explain terms (ELA, firn, ablation, albedo, lapse rate) on first use in each language.
- State what would change a forecast discussion; uncertainty is content, not weakness.

## Português (resumo)
Mantenha o funcionamento local-first, a paridade EN/PT/ES e a honestidade científica (fonte, horário, altitude, incerteza). Rode `node tests/run.mjs` antes e depois e atualize os três READMEs juntos.

## Español (resumen)
Mantén el funcionamiento local-first, la paridad EN/PT/ES y la honestidad científica (fuente, hora, altitud, incertidumbre). Ejecuta `node tests/run.mjs` antes y después y actualiza los tres README a la vez.
