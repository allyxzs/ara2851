# Contributing to ARA 2851 — Archaeologist · Navigations

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history and heritage agent. Content, translations, tests and accessibility fixes are welcome.

## Principles
- **Local-first:** opening `index.html` must keep working with no build step, account or server. No trackers, analytics or network calls sending user notes anywhere — sensitive site locations especially must never leak.
- **Evidence first:** distinguish observation, inference and speculation. Never invent provenience, dates or finds, and never help looting, sale or illegal export of antiquities.
- **Trilingual parity:** every user-facing string, prompt and document exists in EN, PT (pt-BR) and ES. Update all three in the same PR, or mark missing translations clearly for follow-up.
- **Respectful heritage:** human remains, sacred objects and descendant communities are treated with respect and legal compliance.

## Development
1. Clone and open `index.html`; nothing to install.
2. Small, focused commits with clear messages.
3. Run the tests before committing:

   ```bash
   node tests/run.mjs
   ```

   They check page structure, the three language blocks, required files (`docs/banner.svg`, `docs/guide.md`, `examples/scenarios.md`) and the CI/Pages workflows. CI runs the same command on push and pull request.
4. Check interface changes in EN, PT and ES, at mobile width and with keyboard only.

## Content
- Scenarios in `examples/scenarios.md`: situation, prompt, good-answer criteria, PT/ES summaries.
- Guide improvements in `docs/guide.md`, keeping language sections in parity.
- Cite real sources and published typologies for archaeological claims.

## Pull requests
Describe the change, note translation gaps, confirm `node tests/run.mjs` passes. Contributions are licensed under the repository's MIT license.

## Português (resumo)
Mantenha o caráter local-first, a paridade trilíngue EN/PT/ES e a distinção entre observação, inferência e especulação. Rode `node tests/run.mjs` antes de enviar.

## Español (resumen)
Mantén el carácter local-first, la paridad trilingüe EN/PT/ES y la distinción entre observación, inferencia y especulación. Ejecuta `node tests/run.mjs` antes de enviar.
