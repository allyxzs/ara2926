# Contributing to ARA 2926 · Organizer · Lighting

Thank you for helping improve this local-first, trilingual (EN/PT/ES) home agent. Code, translations, documentation and lighting-organisation ideas are welcome.

## Principles

- **Local-first:** features must work offline in the browser, with no account and no required network calls. Inventories, routines and notes stay on the device unless the user explicitly exports them.
- **Trilingual parity:** every user-facing string exists in English, Português (pt-BR) and Español. Add or change all three languages in the same change; never leave one behind.
- **Small and readable:** a single-page agent (`index.html`) plus docs and tests. Prefer clear, dependency-free code over frameworks.
- **Safe light:** guidance must respect electrical safety, IP ratings near water, contrast and flicker sensitivity. Never suggest improvising wiring.

## Running the tests

```sh
node tests/run.mjs
```

The script checks page structure, the three language blocks and required files. It must pass before a pull request; CI runs the same command on every push and pull request.

## Making a change

1. Fork and branch from `main`.
2. One focused change per commit, with a clear message such as `Add seasonal timer routine`.
3. Verify EN/PT/ES parity; update `README.md`, `README.pt-BR.md` and `README.es.md` together when described there.
4. Run `node tests/run.mjs` and open `index.html` locally in all three languages.
5. Open a pull request describing what changed, why, and how you tested it.

## Documentation

Guidance lives in `docs/guide.md` (trilingual) and examples in `examples/scenarios.md`. New scenarios include English plus Portuguese and Spanish summaries, specific to the Organizer role and the Lighting theme.

## Reporting problems

Open an issue with browser, language, room/fixture involved and steps to reproduce. Do not include personal data — this agent is designed so data never has to leave your home.
