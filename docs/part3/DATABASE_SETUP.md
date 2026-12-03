# Backend and Database Setup

Use Python 3.11+ and PostgreSQL 16+ or Docker Compose. Run these commands from the repository root. On Windows, use `.venv/Scripts/python.exe` in place of `.venv/bin/python`.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
docker compose -f compose.part3.yml up -d --wait
cp .env.example .env
```

Compose binds the development database to local port 55433. To change the default password, set `PART3_DB_PASSWORD` before starting Compose and update `DATABASE_URL` in `.env`. The application reads `.env`, so copy any required settings from a separate `.env.part3` file.

On a fresh `supplytrace_part3` database, choose either the 57-event fixture or the 100,000-event dataset.

```bash
# Fixed 57-event fixture
.venv/bin/python -m scripts.setup_part3_db --database-url postgresql://supplytrace:supplytrace@127.0.0.1:55433/supplytrace_part3

# Alternatively, generate and load 100,000 events in a fresh database
.venv/bin/python data_generator.py --seed 5003 --events 100000 --output generated/events-100000
.venv/bin/python -m scripts.setup_part3_db --database-url postgresql://supplytrace:supplytrace@127.0.0.1:55433/supplytrace_part3 --dataset generated/events-100000
```

The generator requires a new output directory. `setup_part3_db` imports via COPY through psycopg, verifies the Part 2 manifest, synchronizes identity sequences, and runs the 24 SQL checks with foreign keys and triggers enabled. It accepts databases without the SupplyTrace schema. Schema creation and data import use separate transactions, so use a fresh database if an import fails. The [root README](../../README.md#part-2-synthetic-data) also documents `import_data.py` using `psql`.

```bash
.venv/bin/python -m uvicorn backend.main:app --host 127.0.0.1 --port 8001
```

Open `http://127.0.0.1:8001/docs`, `/redoc`, or `/health`. For local frontend access, set the JSON array `CORS_ORIGINS` in `.env` as needed. The defaults allow localhost ports 3000 and 5173.

```bash
curl http://127.0.0.1:8001/api/orders/SO-SYN-000001/timeline
curl http://127.0.0.1:8001/api/events/10/root-cause
curl http://127.0.0.1:8001/api/events/3/impact
curl 'http://127.0.0.1:8001/api/analytics/stage-durations?order_line_id=1'
```

Each request uses a pooled connection and a `REPEATABLE READ READ ONLY` transaction so all statements see the same snapshot. The default statement timeout is 15 seconds and is configurable with `STATEMENT_TIMEOUT_MS`. The pool has at most five connections and waits up to three seconds for one. A failed transaction rolls back. Schema v1 already includes the three relevant indexes.

## Tests and Benchmark Reproduction

```bash
# Unit tests without PostgreSQL
.venv/bin/python -m pytest tests/test_unit.py -q

# Full suite using a connection with CREATEDB permission
.venv/bin/python -m scripts.verify_part3
```

`verify_part3` creates a fresh test database and drops it afterward. It uses `DATABASE_URL`, defaulting to the Compose database above. Some edge-case tests temporarily disable user triggers inside rolled-back transactions to construct invalid fixtures. The API keeps these triggers enabled during normal operation.

To use pytest directly, set `TEST_DATABASE_URL` to a fresh database without the SupplyTrace schema. Without that variable, pytest skips the integration tests.

Use a separate benchmark database because the benchmark holds table locks while briefly removing indexes in transactions that roll back.

```bash
.venv/bin/python -m scripts.benchmark_part3 --database-url postgresql://supplytrace:supplytrace@127.0.0.1:55433/supplytrace_part3 --dataset generated/events-100000
.venv/bin/python -m scripts.export_part3 --database-url postgresql://supplytrace:supplytrace@127.0.0.1:55433/supplytrace_part3
```

For 500,000 or 1,000,000 events, generate each dataset in its own directory and run the benchmark against a dedicated database with the corresponding `--dataset` path. Copy the output from `docs/part3/plans` before running another scale to preserve each set of plans.
