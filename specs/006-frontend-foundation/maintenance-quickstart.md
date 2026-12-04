# Validate INV-0004

From a clean worktree of frontend `develop` on Node >=22.12 and npm matching the lockfile:

1. Capture `node --version`, `npm --version`, `npm ls vitest tinypool` and `npm audit --json` plus `npm audit --omit=dev --json` before the update. Audit commands may exit nonzero when findings exist; retain their reports and exit codes.
2. After the candidate update, run `npm ci`, `npm run lint`, `npm run typecheck`, `npm run test -- --run`, `npm run test:e2e` and `npm run build`. Install Chromium with `npm run test:e2e:install` if needed locally. Compare F02 language and accessibility tests before/after.
3. Repeat both audits and `npm ls vitest tinypool`; check the exact critical IDs from INV-0004 are absent, then describe all remaining findings by dependency, severity and reach in the PR. Confirm the `foundation` job passes on the PR head.

The tests run in `investment-frontend`; this guide records expected commands, not results from the Factory planning worktree.
