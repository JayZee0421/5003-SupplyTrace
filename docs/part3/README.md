# Part 3 Backend

Part 3 delivers four API query categories, parameterized SQL, response contracts, test fixtures, and measured execution plans.

| Deliverable | Location |
|---|---|
| Backend and configuration | `backend/main.py`, `backend/config.py`, `backend/db.py`, and `backend/service.py` |
| Pydantic models | `backend/contracts.py` |
| SQL and recursive CTEs | `backend/sql/`, including `baseline_impact.sql` for benchmarking |
| API contract | [API_CONTRACT.md](API_CONTRACT.md), [openapi.json](openapi.json), and [schemas](schemas/) |
| Recorded API responses | [Mock examples](examples/mock/) and [real examples](examples/real/) for four successful responses, 404, and 422 |
| Setup and reproduction | [DATABASE_SETUP.md](DATABASE_SETUP.md) |
| Test record | [TEST_RESULTS.txt](TEST_RESULTS.txt), 40 passed |
| Part 1 sample regression | [part1_baseline.json](part1_baseline.json) |
| Query plans | [PERFORMANCE.md](PERFORMANCE.md) and [plans/summary.json](plans/summary.json) |
| HTTP checks | [HTTP_SMOKE.json](HTTP_SMOKE.json) |

## Validation

- The original Part 1 fixture returned 11 timeline events, 11 root-cause nodes, earliest exception 204, and affected orders A and B. It contained 17 events, one root, five exceptions, and a maximum depth of ten.
- The Part 2 fixtures returned the expected chain for each root exception. Events 3, 23, and 46 respectively affected orders 1–2, 3–4, and 5–6. The 57-event integration tests and the 100,000-event benchmark passed.
- Duration tests calculate the mean and interpolated P90 independently in Python and cover failed inspections followed by retests, zero intervals, missing events, negative intervals, unfinished orders, and time windows.
- Graph tests cover cycles in primary or supplemental links, the 64-level limit, leaves, branches, converging paths, multiple edge kinds, empty results, and ordering when event times match.
- Service tests cover consistent read-only snapshots, statement timeouts, sanitized errors, CORS, Swagger, and OpenAPI. The test record includes a Starlette warning about `httpx`.

The schema provides the target indexes. The experiment verified their use and measured each query with and without its target index using rollback transactions. [PERFORMANCE.md](PERFORMANCE.md) covers the original 100,000-event experiment. [BENCHMARK_SUMMARY.md](BENCHMARK_SUMMARY.md) records the later 100,000-, 500,000-, and 1,000,000-event experiments.
