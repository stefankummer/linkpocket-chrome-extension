# LinkPocket browser extension — agent instructions

This repository is one of the LinkPocket browser extensions. They live side by side in the app repository folder (`linkpocket/`), each as its own standalone git repository:

- `chrome-extension/` — the reference
- `edge-extension/`
- `firefox-extension/`
- `safari-extension/` — not created yet (`EXTENSIONS.md` §6 in the app repo)

## ⚠️ Parity rule — never skip

**Every change made here is carried over, in the same task, to every other extension repo listed above.** There is no build step sharing the code: each repo is edited by hand.

1. Apply the same change in each sibling repo (`../edge-extension/`, `../firefox-extension/`, `../chrome-extension/`, and `../safari-extension/` once it exists).
2. Keep each engine's deltas (background script, manifest keys, shortcuts, internal-page filter…): see the "Différences avec l'extension Chrome" section of each repo's `README.md` and `PROJECT.md` §10.2 / §10.3 in the app repo.
3. Same version number in every `manifest.json`, same README note.
4. If a change cannot apply to one engine, write it down in that repo's `README.md` — never leave a repo silently behind.
5. Commit each repo on its own (they are not submodules of the app repo). The task is not done until all of them are committed.

When a new extension repo is created (Safari, Opera…), copy this file into it and add it to the list above in every repo, and in `PROJECT.md` §10 of the app repo.

## Context

- The full project rules (language: answer the user in French, code and comments in English; branches; tests) are in the app repo: `../CLAUDE.md` and `../PROJECT.md` (§10 = extensions, API contract the server must preserve).
- Store listings and packaging: `../CHROME-STORE.md`, `../EDGE-STORE.md`, `../FIREFOX-STORE.md`. This file and `README.md` are excluded from the store package.
