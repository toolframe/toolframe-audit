# Verification guide

This guide describes reproducible package checks for contributors. Run them
from the repository root with Python 3.14 or later. The commands below use the
project's `.venv`. Generated wheels and reports stay under ignored `build/`,
`dist/` or `.local/` directories.

## Package checks

```sh
uv venv --python 3.14 .venv
uv pip install --python .venv/bin/python --no-sources --group dev -e '.[ui]'
.venv/bin/pytest
.venv/bin/ruff check .
uv build --out-dir dist
```

The test suite should exercise a real SQLite storage provider for persistence,
transactions, limits, filters, deduplication, conflicting IDs, owner
isolation, retention, and outbox replay. It should also cover packaged SQL,
schemas, public exports, and the independently packaged outbox-producer
fixture. Keep historical test counts and environment-specific results in local
working notes rather than turning them into support claims.

## Clean-wheel smoke check

Build into a new directory and check the installed wheel with the published SDK.

```sh
mkdir -p build
wheel_dir=$(mktemp -d build/audit-wheel.XXXXXX)
uv build --no-sources --wheel --out-dir "$wheel_dir"
.venv/bin/python scripts/verify_wheel.py \
  "$wheel_dir"/toolframe_audit-*.whl
```

The smoke script inspects wheel metadata and assets, then creates an isolated
temporary environment and imports the installed public package and entry point.
It verifies that development-only fixture sources remain outside the wheel.
To include local SDK wheels, pass `--find-links` with their directory.

## Core acceptance

The [release validation command](releasing.md#validate) runs these scenarios with
published Core and plugin fixtures and the candidate Audit wheel. To exercise
sibling development revisions, put the Core, SDK, SQLite, Auth, Dashboard Auth
and Cordis checkouts beside Audit and run:

```sh
uv pip install --python .venv/bin/python --no-sources --group dev -e '.[ui]' \
  ../toolframe-sdk ../toolframe-sql-sqlite ../toolframe-core ../fastapi-cordis
TOOLFRAME_AUDIT_CORE_TESTS=1 .venv/bin/pytest -q tests/test_core.py
```

The Core tests install immutable wheels and exercise service admission and
lifecycle in disposable applications. Page tests use the real Streamlit test
runtime with a simulated public service bridge. Full installed Dashboard and
MCP flows require the corresponding providers in the acceptance application.
The read tool is named `audit__list_events` and the service
route is `/_toolframe/v1/services/audit/audit.events/list_events`:

1. install the built Audit wheel and a SQL storage provider into a fresh app;
2. enable Audit and verify that its migration persists through reload, disable,
   and restart;
3. invoke `audit.events/list_events` with `audit.read` and verify pagination,
   exact filters, empty results, the 512,000-byte response bound, and denied
   scopes;
4. run the Dashboard and inspect bounded rows, errors, JSONL page export, and
   the `system.plugins.manage` preview/apply retention flow;
5. run an independently built producer that commits a business mutation with
   `enqueue`, drain it through the internal dependency, and simulate an
   acknowledgment failure to verify safe replay.

Do not use existing shared applications or fixed ports for this check. Record
the exact package revisions and environment in local notes when reporting an
acceptance result. PostgreSQL migration syntax is packaged, but PostgreSQL
runtime behavior remains a separate verification target for this release.
