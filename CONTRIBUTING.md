# Contributing to ARA 3006 — Storyteller · Dragons

Thank you for helping the Storyteller grow. This repository is a local-first, trilingual (EN/PT/ES) dreams-and-fantasy agent themed around dragons. Welcome contributions include a new tale shape, a dragon voice, a motif, a translation fix, or an accessibility improvement.

## Ground rules
- **Local-first, always.** `index.html` must keep working as a single static file opened directly in a browser: no account, no tracking, no remote fonts or third-party scripts.
- **i18n parity is non-negotiable.** Every prompt, tale structure and motif must exist in English, Portuguese (pt-BR) and Spanish with equal meaning and tone.
- **Fiction stays fiction.** Tales must not be presented as history, prophecy, diagnosis or advice.
- **Original examples only.** Never commit real journals or personal data; invent seeds like those in `examples/scenarios.md`.

## Development
1. Open `index.html` in a modern browser; there is no build step.
2. Make your change in all three locales.
3. Run the tests from the repository root:

   ```sh
   node tests/run.mjs
   ```

   They check structure and EN/PT/ES parity and must pass before a pull request; CI runs the same command on push and pull request.
4. Update `docs/guide.md` and `examples/scenarios.md` when storytelling behavior changes.

## Style
- Plain HTML/CSS/JS, no frameworks or build tooling.
- Check contrast, keyboard focus and screen-reader labels in EN, PT and ES.
- Imperative commit messages, e.g. `Add trickster fable shape`.

## Pull requests
Say what changed, why, and how you verified it, including `node tests/run.mjs` output and explicit EN/PT/ES parity confirmation. One topic per pull request.

## Português (resumo)
Mantenha local-first, paridade i18n completa EN/PT/ES e ficção claramente ficção. Rode `node tests/run.mjs` antes do pull request.

## Español (resumen)
Mantén local-first, paridad i18n completa EN/PT/ES y la ficción claramente como ficción. Ejecuta `node tests/run.mjs` antes del pull request.
