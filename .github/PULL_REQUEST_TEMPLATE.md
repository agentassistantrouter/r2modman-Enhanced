## What

<!-- One topic. Link the issue. -->

Closes #

## Type

- [ ] Snapshot / restore
- [ ] Cache
- [ ] Dependency graph
- [ ] Share codes
- [ ] UI
- [ ] Packaging / build
- [ ] Docs

## Profile storage rules

- [ ] All paths go through `resolveWithin`
- [ ] No delete outside profile/cache root
- [ ] Restore stages + verifies hashes before swapping

## Checks

- [ ] `npm run lint && npm test` pass
- [ ] Tested with a real profile (attach `--doctor` before/after)
- [ ] Changelog entry under *Unreleased*
- [ ] Screenshot in the PR body for UI changes
