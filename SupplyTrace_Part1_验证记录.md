# SupplyTrace Part 1 validation record

## Test environment

The schema, sample data, validation queries, and sample queries were run in a temporary PostgreSQL 16.2 instance on macOS arm64. All tests used the same fresh `supplytrace` database.

## Execution results

| Item | Result |
| --- | --- |
| Schema statements | 74 executed successfully |
| Sample-data statements | 30 executed successfully |
| Tables | 16 |
| Data-dictionary fields | 151 |
| Fixed-scenario events | 17 |
| Root events | 1 |
| Exception events | 5 |
| Maximum causal depth | 10 |

The order timeline returned 11 events for order A. A root-cause query from event 215 followed the primary parent links to event 201 and returned 11 nodes. Event 204 was the earliest exception in that chain.

Impact analysis from event 204 returned orders A and B. The path to order B uses the `CONTRIBUTING` link from event 204 to event 216.

## Integrity checks

Each of the following validation queries returned zero rows:

1. Primary parent events all exist.
2. No primary parent occurs later than its child.
3. Secondary causal links contain no self-links or reversed event times.
4. Every event order line belongs to the order referenced by the same event.
5. Every event purchase line belongs to the purchase order referenced by the same event.

The fixed-scenario summary returned 17 events, one root event, five exception events, and a maximum causal depth of 10.

## Negative tests

PostgreSQL rejected these operations:

- updating an event in `supply_chain_events`;
- inserting a child event with a later parent event time;
- adding a causal link that would close a cycle;
- inserting a second `ACTIVE` delivery commitment for the same order line.

These failures confirm that the triggers and the partial unique index enforce the append-only event model, causal time order, cycle prevention, and single-current-commitment rule.

## Reproduction

Run the files against an empty database with `ON_ERROR_STOP` enabled:

```bash
createdb supplytrace
psql -d supplytrace -v ON_ERROR_STOP=1 -f supplytrace_schema_v1.sql
psql -d supplytrace -v ON_ERROR_STOP=1 -f supplytrace_sample_data.sql
psql -d supplytrace -v ON_ERROR_STOP=1 -f supplytrace_validation_queries.sql
psql -d supplytrace -v ON_ERROR_STOP=1 -f supplytrace_sample_queries.sql
```
