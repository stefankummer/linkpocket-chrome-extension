# LinkPocket browser extension — agent instructions

This repository is one of the LinkPocket browser extensions. They live side by side in the app repository folder (`linkpocket/`), each as its own standalone git repository:

- `chrome-extension/`
- `edge-extension/`
- `firefox-extension/`
- `safari-extension/` — not created yet (`EXTENSIONS.md` §6 in the app repo)

## Independent extensions

Since December 2026 every extension is published on its own store (Chrome Web Store, AMO, Edge Add-ons) and **evolves on its own**: its own code, its own version, its own pace. The parity rule (same code everywhere, Chrome as the reference) no longer applies.

1. **A change made here stays here.** Carry it to a sibling repo only when the user asks for it.
2. **Version:** bump this repo's `manifest.json` only, from its own current number. Never re-align the numbers across repos.
3. **Porting on request:** the repos came from the same code (identical up to 1.2.1) but now diverge — read the target repo's code before porting, never copy a file across wholesale, and keep each engine's deltas ("Différences avec l'extension Chrome" in each `README.md`, `PROJECT.md` §10.2 / §10.3 in the app repo).
4. Commit each repo on its own (they are not submodules of the app repo).

When a new extension repo is created (Safari, Opera…), copy this file into it and add it to the list above in every repo, and in `PROJECT.md` §10 of the app repo.

## Context

- The full project rules (language: answer the user in French, code and comments in English; branches; tests) are in the app repo: `../CLAUDE.md` and `../PROJECT.md` (§10 = extensions, API contract the server must preserve).
- Store listings and packaging: `../CHROME-STORE.md`, `../EDGE-STORE.md`, `../FIREFOX-STORE.md`. This file and `README.md` are excluded from the store package.
