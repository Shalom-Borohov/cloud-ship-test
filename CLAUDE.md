# CLAUDE.md

A throwaway repo for proving cloud issue runs.

- `docs/specs/2026-11-29-cloud-ship-test.md` is the source of truth for behaviour. Record new decisions there as numbered items.
- `npm run lint`, `npm test`, `npm run build`.
- Tests live only under `test/`.
- Every PR with a change the user can notice raises `version` in `package.json` (minor for features, patch for fixes) and adds a release to `src/changelog.js`.
