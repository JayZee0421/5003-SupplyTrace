# SupplyTrace Part 2 Data Quality Report

The verification used Windows, Python 3.13, PostgreSQL 18.6, and seed `5003`. The fixed benchmark and all three dataset scales were loaded into schema v1. Foreign keys and triggers remained enabled. The counts below come from SQL checks after import.

| Events | Orders / order lines | Supplier delays | Quality failures | Transport disruptions | Late receipts | Failed checks / total |
|---:|---:|---:|---:|---:|---:|---:|
| 57 | 6 / 6 | 1 | 1 | 1 | 6 | 0 / 24 |
| 100,000 | 10,989 / 10,989 | 415 | 351 | 333 | 1,102 | 0 / 24 |
| 500,000 | 54,945 / 54,945 | 1,862 | 1,810 | 1,823 | 5,498 | 0 / 24 |
| 1,000,000 | 109,890 / 109,890 | 3,665 | 3,669 | 3,656 | 10,993 | 0 / 24 |

Each dataset contains three supplemental causal edges. Maximum primary-chain depth is nine, and the root count equals the number of order lines.

## Checks

- Validate CSV headers and SHA-256 checksums. After import, compare row counts for all 15 imported tables with the manifest. Foreign keys and triggers check references. The validation SQL also checks that events refer to the corresponding order lines, purchase orders, work orders, shipments, and commitments.
- Verify endpoints, ID order, and event times for both edge types. Every edge leads to a higher ID, which rules out self-loops and cycles. Every event after order confirmation has a primary parent at the expected depth.
- Verify one line per order, nine baseline events per line, and at most one direct exception per line.
- For each fixed scenario, verify the ten primary-chain nodes, earliest exception, supplemental edge, two affected orders, and two signed receipts against [benchmark_cases.json](benchmark_cases.json).

## Repeatability and Negative Tests

- Regenerating the fixed benchmark and all three scales with seed `5003` reproduced the SHA-256 checksum of each of the 15 CSV files and each manifest.
- At 100,000 events, seed `42` produced different bulk events while preserving the fixed prefixes across all 15 tables. See the bundled [benchmark data](benchmark_data/manifest.json).
- A separate `--validate-only` run after the million-event import passed all 24 checks again.
- The default import rejected a second load into the 57-event database. Removing a fixed supplemental edge and updating its manifest caused `--replace` to fail at `fixture:supplier_delay`. After rollback, the original database passed all 24 checks.
- Six invalid datasets were tested after updating their manifests so the errors reached the database checks. All were rejected, covering invalid foreign keys, orphan events, self-loops, cycles containing both edge types, inverted timestamps, and an incorrect order count. The database still passed all 24 checks afterward.
- After import, inserting a new entity with its default identity generated ID 7, following the fixture's six explicit IDs.

Use the [README commands](README.md#part-2-synthetic-data) to import any scale. Use the same manifest to validate an existing import.

```bash
python import_data.py generated/events-100000 --dbname supplytrace_generated --validate-only
```
