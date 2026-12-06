# Backend implementation plan: INV-0006

**Date:** 2026-11-09. **Source:** [feature spec](spec.md), [C01 contract](../../contracts/portfolio/v1/openapi.json), [database design](../../docs/database-design.md). This plan covers the 13 core portfolio operations only. The contract-design tasks in [tasks.md](tasks.md) remain complete; implementation is tracked separately in [backend-tasks.md](backend-tasks.md).

## Scope and boundaries

Implement portfolio creation, retrieval, settings, owned instrument identity, holdings and allocation targets on the owner's existing FastAPI scaffold. Preserve `src/api`, `src/domain`, `src/aplication` and `src/infrastruct` names. Add the missing `pyproject.toml`, lockfile, SQLAlchemy/Alembic setup and tests within the backend PR; do not treat the existing package tree as an executable API. Target Python 3.14 as required by backend instructions, PostgreSQL 17 from Compose, and pinned dependencies. Do not implement `/valuation` or `/contribution-previews`: their prices, FX, eligibility and allocation policy are separate gates. No provider adapter, score, order or cash mutation is included.

## Persistence and transaction design

Use [database design](../../docs/database-design.md) M1/M2: currencies, portfolios, instruments/listings, holdings, zero-balance cash accounts, allocation nodes and immutable portfolio revisions. Retain accepted decimal spellings in text and exact `numeric` values for comparisons. Unknown historical cost remains NULL. Stock holdings accept integral values such as `2` and `2.000` and reject `2.5`; support for a future fractional product needs verified type-specific rules and is not simulated with a stock ticker.

All mutations lock the portfolio row, compare `If-Match` after the lock, validate final state, increment its revision once and append a revision snapshot in one transaction. Return 428 when the precondition is absent and 412 when stale. Enforce sibling totals, node levels, parent ownership and acyclicity in domain validation and PostgreSQL deferred constraints. Read multi-collection responses and ETags from one consistent snapshot. Preserve revisions on correction; do not cascade-delete history.

## API and contract

Implement the 13 core operations under `/portfolios`, `/portfolios/{portfolio_id}`, `/holdings` and `/targets` as specified in the canonical OpenAPI. Preserve error status, pagination, idempotency and original decimal strings. Only implemented routes appear in runtime OpenAPI. Export the runtime schema in a test and compare the implemented subset against the canonical contract, with explicit allowed FastAPI metadata differences; a successful schema comparison does not replace behavioral tests.

## Verification and delivery

Run unit tests, FastAPI HTTP tests and PostgreSQL 17 integration tests, including two-connection concurrency, migration upgrade and downgrade/re-upgrade on a disposable database, exact decimal round trips, immutable revisions and rollback of invalid target graphs. The existing backend workflow is `.github/workflows/ci.yml`; extend its `foundation` job with a disposable PostgreSQL 17 service and make install, Ruff, mypy, compile and all pytest suites mandatory once the manifest and lockfile are added. Test the package and CI on Python 3.14. Record the actual commands in the PR, then have Sol review the diff and report the backend PR to the owner. The PR targets backend `develop`; neither Luna nor Sol merges it.

## Constitution check

Specification/traceability: feature 001, C01 and INV-0006 identify every operation and test. Objective finance/reproducibility: unknown data stays unknown, original money and revision snapshots persist. Separation: API/domain/storage stay in backend; frontend and Factory are unchanged by this card. Human authority/least privilege: no main merge, no backend merge by agents, no credentials in Git. No constitution exception is requested.
