# Query Plans and Optimization

The Part 3 experiment ran on November 17, 2026 in Hong Kong using PostgreSQL 16.16 in Docker on aarch64 and Python 3.12. The dataset contained 100,000 events and 10,989 orders and order lines, generated with seed 5003. It passed all 24 data checks. Manifest SHA-256 was `afe3946381fad594572cd997c26d3f63c966a9380cb7d5f4e1acab0fd6c0d7c6`.

Run `python -m scripts.benchmark_part3 --database-url <disposable-database> --dataset generated/events-100000` to reproduce the experiment. The five `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` plans for each query are in `plans/*.json`. See [summary.json](plans/summary.json) for parameter values and results. The tables report median execution time in milliseconds after one warm-up and five measured runs. PostgreSQL chose its own plans.

## Core SQL

| SQL | Execution time (ms) | Representative shared hit blocks | Indexes or access path |
|---|---:|---:|---|
| `timeline` | 0.005 | 4 | `idx_events_order_time` |
| `root_cause` | 0.018 | 30 | `supply_chain_events_pkey` |
| `impact` | 0.085 | 149 | `idx_events_caused_by`, `supply_chain_events_pkey` |
| `stage_durations` | 106.784 | 2893 | Sequential scan |

The timeline selected order ID 1. Root-cause tracing started at event 10 and impact tracing started at event 3. Both had a 64-level limit. The durations query was unfiltered. The timeline result measures the order event ID lookup in `timeline.sql`, with event details fetched separately by `events.sql`. The impact result includes adjacent edges from `impact.sql`. These times exclude connections, serialization, HTTP, and assembling affected orders. Sequential scanning is appropriate for the full-dataset aggregate and the three-row supplemental edge table.

## Isolated Index Comparisons

The script dropped one target index per rollback transaction. Each indexed and unindexed query returned the same results and all three indexes were intact afterward. Schema v1 already defines the indexes.

| Index | Without (ms) | With (ms) | Rows | Shared hits without / with |
|---|---:|---:|---:|---:|
| `idx_events_caused_by` | 4.964 | 0.003 | 1 | 2368 / 4 |
| `idx_events_entity_time` | 4.345 | 0.011 | 50 | 2368 / 4 |
| `idx_events_type_time` | 3.176 | 0.012 | 50 | 2368 / 4 |

The probes selected children of event 3, the 50 newest events for supplier entity 2, and the 50 newest supplier delay events. The time-based probes included events from January 1, 2026 UTC onward. The SQL is in `plans/caused_by.sql`, `plans/entity_time.sql`, and `plans/type_time.sql`. Each indexed plan used the target index and returned actual matches.

## Downstream Traversal

| Query | Execution time (ms) | Shared hit blocks |
|---|---:|---:|
| Part 1 baseline | 70.960 | 2401 |
| Part 3 optimization | 0.052 | 76 |

Both traversals started at event 3 and returned the same event IDs and shortest step counts. The measurements cover traversal alone. The parameterized baseline is stored in `backend/sql/baseline_impact.sql`. [traversal_after.sql](plans/traversal_after.sql) uses the same recursive portion as the live impact query.

The baseline constructs a union of all primary and supplemental edges. The optimized query pushes the parent predicate into a `LATERAL` subquery so it can use `idx_events_caused_by` per node. Supplemental edges use the existing key or a scan of the small edge table. The recursive CTE deduplicates `(event_id, steps)` states with `UNION` and stops at depth 64. The service then reconstructs deterministic shortest paths using ordered breadth-first search and checks the returned subgraph for cycles with Kahn's algorithm.

## Scope

These are single-machine, warm-cache PostgreSQL timings for fixed parameters. Most plans report no shared reads. See the [benchmark summary](BENCHMARK_SUMMARY.md) for the separate larger tests. The service uses a default 15-second statement timeout. The benchmark permits 120 seconds for the baseline and requires a disposable database because index comparisons hold table locks.

All three scenarios passed again at 100,000 events. Supplier delay 3 affects orders 1 and 2, quality failure 23 affects orders 3 and 4, and transport disruption 46 affects orders 5 and 6. Each trace matches the expected ten-node primary chain in [summary.json](plans/summary.json).
