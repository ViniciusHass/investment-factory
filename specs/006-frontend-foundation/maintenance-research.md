# Research: INV-0004 frontend test tools

**Observed baseline:** The 2026-11-08 audit recorded 10 development advisories (eight moderate, two critical) and zero production-only advisories. The critical chain included Tinypool and Vitest; see [card](../../cards/INV-0004.md) for advisory IDs. This is historical evidence, not a claim about the current registry.

**Decision:** Begin with the smallest compatible locked upgrade that removes the identified critical test-tool chain. Vitest 4.1.12 was a compatible candidate in the earlier metadata check for Node 22 and Vite 7, but its current availability, peers and final resolved versions must be verified in the implementation worktree. Preserve the F02 npm scripts and behavior.

**Rationale:** A lockfile review and clean install expose transitive changes, while unit, browser/axe and build checks catch regressions from a test-runner upgrade. A forced audit fix or incompatible override could produce a misleading advisory count or break the gate.

**Alternatives considered:** `npm audit fix --force`, downgrading ESLint and blanket overrides were rejected in the existing card because they change more of the toolchain or may hide incompatibility. Remaining moderate issues are assessed by reach and a separate follow-up rather than silently expanded into this card.

**Unknown to verify during implementation:** Current registry audit, locked dependency tree, engines/peers and exact remaining findings. Do not publish old counts as a fresh audit result.
