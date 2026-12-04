# Implementation plan: INV-0004 frontend test-tool maintenance

**Date:** 2026-12-04. **Spec:** [spec.md](spec.md), maintenance US3. **Card:** [INV-0004](../../cards/INV-0004.md). **Implementation base:** frontend `origin/develop` after F02 PR #4; isolated worktree and PR to `develop`.

## Technical context and scope

The current frontend uses Node >=22.12, Vite 7, Vitest 3, npm lockfile, Testing Library and Playwright/axe. The existing `.github/workflows/ci.yml` runs `npm ci`, lint, typecheck, unit tests, browser tests and build in the required `foundation` job. This card updates development dependencies and their lockfile only, plus documentation if the updated tool requires it. No app, API, finance or runtime dependency change is planned.

## Design and research

Use the [maintenance research](maintenance-research.md) and a new audit from frontend `develop`. Inspect `npm ls` and package peer/engine requirements before choosing the smallest compatible version. Record exact before/after dependency and advisory trees. Keep production and development audit results separate. If a candidate fails F02 checks, select another compatible release and document the decision; do not force a lockfile resolution.

There is no new data model or external API contract. The observable developer contract is the existing npm scripts and `foundation` CI workflow; see [validation guide](maintenance-quickstart.md). The app must still start without backend data or invented values.

## Constitution check

Specification: US3 and INV-0004 define measurable outcomes. Traceability: plan, tasks, audit evidence and PR link the card. Reproducibility: lockfile and clean install. Separation: frontend toolchain only. Human authority: Luna opens PR, Sol reviews CI/diff and may merge to frontend `develop`; no `main` promotion. Finance and least privilege: no data, credentials or provider access. No exception is requested.

## Delivery

Baseline audit and tree → compatible locked update → clean install and full checks → after audit/CI → Sol review and PR merge authority. The initial historical advisory counts are not verification of the final change.
