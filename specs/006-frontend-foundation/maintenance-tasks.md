# Tasks: INV-0004 frontend test-tool maintenance

**Input:** [US3 and FR-007–009](spec.md), [plan](maintenance-plan.md), [research](maintenance-research.md), [validation guide](maintenance-quickstart.md). Paths below are relative to `investment-frontend`.

## Phase 1 — Setup

- [ ] T001 Confirm the isolated branch starts at current frontend `origin/develop`, F02 is present, Node meets `package.json` engines and the existing `.github/workflows/ci.yml` runs all required commands; record the starting commit in the PR.
- [ ] T002 Capture fresh before reports for `npm ls vitest tinypool`, `npm audit --json` and `npm audit --omit=dev --json`; record exit codes and current critical advisory IDs in the PR without treating the 2026-11-08 count as current.

## Phase 2 — Foundation

- [ ] T003 Inspect compatible Vitest/Tinypool releases and peer/engine constraints for Node 22 and Vite 7; document the smallest acceptable update and any rejected candidate in the PR. Do not use `npm audit fix --force` or incompatible overrides.

## Phase 3 — US3: maintain a trustworthy test gate (P2)

**Independent test:** a clean install of the updated lockfile passes F02 unit, browser/axe and build checks, and the named critical advisory chain is absent from the resolved audit tree.

- [ ] T004 [US3] Update only the necessary development dependency ranges in `package.json` and their resolutions in `package-lock.json`; review the transitive diff for runtime dependency changes and preserve the documented npm scripts.
- [ ] T005 [US3] Run `npm ci`, `npm run lint`, `npm run typecheck`, `npm run test -- --run`, `npm run test:e2e` and `npm run build`; fix test-tool compatibility issues within `vite.config.ts` or test setup only when demonstrated by a failing check, preserving F02 behavior.
- [ ] T006 [US3] Capture after `npm ls vitest tinypool`, full and production-only JSON audits and exit codes; prove the named critical IDs are absent, and explain each remaining advisory by dependency, severity, reach and next action in the PR.

## Phase 4 — Review and delivery

- [ ] T007 Verify the frontend `foundation` CI job passes on the PR head and compare the manifest/lockfile diff with the scoped plan; report exact local and CI results in the PR description.
- [ ] T008 Open a PR from the isolated work branch to frontend `develop`, link INV-0004, US3 and the audit evidence; request Sol technical review. Luna does not merge. Sol may merge only after review and green required CI.

## Dependencies and strategy

T001–T003 precede the lockfile update. T004 precedes T005–T006. T005 and T006 both precede T007–T008. Audit review and F02 test review can be checked independently, but one implementer owns shared `package.json` and `package-lock.json`. The smallest successful compatible update is the intended result; no runtime product change is required.
