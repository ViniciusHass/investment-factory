# Tasks: INV-0006 backend C01 core

**Input:** [spec](spec.md), [backend plan](backend-plan.md), [database design](../../docs/database-design.md), [canonical OpenAPI](../../contracts/portfolio/v1/openapi.json), [card](../../cards/INV-0006.md). Paths below are relative to the `investment-backend` repository. These tasks do not modify the completed contract-design [tasks.md](tasks.md).

## Phase 1: Setup

- [ ] T001 Verify backend `develop`, owner scaffold, Python 3.14 availability and existing manifests without renaming `src/aplication` or `src/infrastruct`; record findings in `README.md`.
- [ ] T002 Add pinned FastAPI, SQLAlchemy, Alembic, PostgreSQL driver, Pydantic, pytest, test-client, Ruff and mypy dependencies to `pyproject.toml` and commit the generated lockfile `uv.lock`.
- [ ] T003 Configure runnable app, database URL injection and error middleware in `src/main.py`, `src/api/dependencies/` and `src/api/middleware/`, without embedding credentials.
- [ ] T004 Configure Alembic metadata and disposable PostgreSQL 17 test connection in `alembic.ini`, `alembic/env.py` and `tests/conftest.py`; require a test-only database URL and refuse migration tests against an unmarked database.

## Phase 2: Foundational persistence

- [ ] T005 Implement strict decimal-text, currency, UUID, date and RFC 9457 problem validation in `src/domain/` and `src/api/requests/`; reject exponent, NaN, Infinity, implicit coercion and text longer than 128 characters.
- [ ] T006 Create M1 SQLAlchemy models and reviewed Alembic migration for `currencies`, `portfolios`, `instruments`, `instrument_listings`, `holdings` and empty `cash_accounts` in `src/infrastruct/` and `alembic/versions/`; retain original decimal text plus exact numeric and nullable historical cost.
- [ ] T007 Create M2 models and reviewed migration for `allocation_nodes` and append-only `portfolio_revisions` in `src/infrastruct/` and `alembic/versions/`; enforce same-portfolio parent references and protect history from runtime mutation.
- [ ] T008 Implement portfolio-row locking, `If-Match` checks, one revision per mutation and atomic snapshot append in `src/aplication/services/portfolio_transaction.py`; use one consistent read snapshot for ETag plus collections.
- [ ] T009 Test M1/M2 migration upgrade, inspected constraints/triggers and downgrade/re-upgrade only against disposable PostgreSQL 17 in `tests/integration/test_migrations.py`.

## Phase 3: US1 — empty portfolio and owned holdings (P1)

**Independent test:** create an empty portfolio with zero cash; enter and correct a holding; restart the process and retrieve exact originals, unknown cost as NULL, one position and unchanged cash.

- [ ] T010 [US1] Add HTTP/contract tests for core portfolio, settings and holdings routes, errors, pagination, ETags and idempotent replay in `tests/api/test_portfolios.py` and `tests/api/test_holdings.py`.
- [ ] T011 [US1] Implement portfolio creation/read/settings, known zero cash and revision snapshots in `src/aplication/usecase/portfolios.py` and `src/api/routes/portfolios.py`.
- [ ] T012 [US1] Implement normalized listed-instrument identity, venue/currency distinction and duplicate-position rejection in `src/domain/instruments.py`, `src/aplication/usecase/holdings.py` and `src/api/routes/holdings.py`.
- [ ] T013 [US1] Implement holding create/read/update/delete with original quantity/cost round trip in `src/aplication/usecase/holdings.py` and `src/api/routes/holdings.py`; registration must not create a purchase or cash movement.
- [ ] T014 [US1] Test stock `2` and `2.000` accepted, `2.5` rejected, unknown cost distinct from zero, original `1234.5600` BRL preserved, reporting-currency change leaving originals intact and idempotent replay in `tests/integration/test_portfolio_persistence.py` and `tests/integration/test_quantity_rules.py`.

## Phase 4: US2 — target hierarchy (P1)

**Independent test:** set a valid tree with omitted intermediate levels, read its effective weights, and reject invalid replacements without changing the prior tree or revision.

- [ ] T015 [US2] Add HTTP and PostgreSQL integration tests for empty trees, leaves, omitted levels, exact sibling sums, orphan/cross-portfolio parent, cycle including disconnected cycle, reverse level and reparenting in `tests/api/test_targets.py` and `tests/integration/test_allocation_transactions.py`.
- [ ] T016 [US2] Implement exact relative-weight and full-graph validation in `src/domain/allocation.py`; validate final sibling groups against 100 without floating point.
- [ ] T017 [US2] Implement atomic target replacement/read and effective weights in `src/aplication/usecase/targets.py` and `src/api/routes/targets.py`, using the shared transaction protocol.
- [ ] T018 [US2] Add deferred PostgreSQL guards for tree invariants in an M2 `alembic/versions/` migration and verify invalid commits roll back nodes and revision together in `tests/integration/test_allocation_transactions.py`.

## Phase 5: Cross-cutting verification and PR

- [ ] T019 Test two real PostgreSQL connections for lock waiting, stale 412 after waiting, no lost update, exactly one revision and immutable history in `tests/integration/test_portfolio_concurrency.py`.
- [ ] T020 Export runtime OpenAPI and compare all 13 implemented operations, request/response schemas and documented error statuses against Factory `contracts/portfolio/v1/openapi.json` in `tests/contract/test_c01_openapi.py`; exclude valuation and contribution preview explicitly.
- [ ] T021 Add Python 3.14 and a disposable PostgreSQL 17 service to `.github/workflows/ci.yml`; remove the existing conditional skip after adding both manifests. Document and run `uv sync --locked --all-extras --dev`, `uv run ruff check .`, `uv run mypy src`, `uv run python -m compileall -q src` and `uv run pytest -q` in `README.md` and CI. The pytest run must include API, contract and PostgreSQL integration suites; report actual local and CI results.
- [ ] T022 Review the backend diff against INV-0006 acceptance, publish test evidence in a PR from its isolated work branch to `develop`, and report the link to the owner; do not merge.

## Dependencies and execution

T001–T004 establish the runtime. T005–T009 establish persistence before story endpoints. US1 (T010–T014) delivers the first independently testable increment; US2 (T015–T018) follows the shared portfolio transaction protocol. T019–T022 are the release gate. Separate review of API tests and migration SQL can proceed in parallel, but one implementer owns shared migrations and transaction code. No US3 optimizer implementation is authorized by this card.

**Suggested first increment:** T001–T014, then verify the US1 test above before starting US2. The whole INV-0006 card reaches REVIEW only after T001–T022 and required CI pass.
