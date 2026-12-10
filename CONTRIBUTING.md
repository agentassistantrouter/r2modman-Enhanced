# Contributing

Most valuable contribution right now: **corrupted-profile reproductions** and **dependency conflict pairs**.

## Reproducing a broken profile

1. `r2modman.exe --doctor --profile "<name>"` and attach the output.
2. Export the failing profile: `--export-pack broken.r2z`.
3. Say which snapshot still worked.

## Code

1. Branch from `main` (`feat/…`, `fix/…`).
2. `npm ci && npm run lint && npm test` must pass.
3. One topic per PR. UI changes get a screenshot in the PR body.
4. New IPC channels need a type in `shared/ipc.ts` and a line in `docs/architecture.md`.
5. No reformat-only diffs; Prettier config is authoritative.

## Storage code

Snapshot and cache code has hard rules:

* Every path goes through `resolveWithin(profileRoot, …)`.
* No delete outside the profile or cache root.
* Restores are all-or-nothing: stage, verify hashes, then swap.

## Commits

`snapshot: …` · `cache: …` · `graph: …` · `ui: …` · `docs: …` · `build: …`

## Licence

MIT. By opening a PR you confirm the work can be licensed that way.
