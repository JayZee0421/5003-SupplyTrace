# SupplyTrace Part 2 Data Dictionary

See [schema v1](supplytrace_schema_v1.sql) and the [Part 1 field dictionary](supplytrace_data_dictionary.csv) for types, nullability, constraints, and keys. This document describes how the synthetic data is generated and linked.

## Generated Files

The generator writes UTF-8 CSV files with headers and a `manifest.json` file. Empty fields load as SQL NULL. The manifest records the format version, seed, target event count, and each table's row count and SHA-256 checksum. Business identifiers include `SYN`. Timestamps are in UTC, quantities are in units, and monetary values use the schema's default currency, CNY.

| Tables | Generation rules |
|---|---|
| `entities`, `locations`, `items` | Six entities, five locations, and two items. Two customers alternate orders. |
| `orders`, `order_lines` | Each customer order has one finished-goods line. The original receipt date is stored in `required_date`. |
| `purchase_orders`, `po_lines`, `purchase_line_allocations` | Each order line has one raw-material purchase line and allocation. The purchased, allocated, and finished quantities are equal. |
| `production_orders`, `shipments`, `shipment_lines` | Each order line has one work order, shipment, and shipment line. Work orders and shipments record planned and actual timestamps. |
| `delivery_commitments` | Each line has one current commitment. On delay, the original version becomes `SUPERSEDED` and the new one points to it. The receipt references the current version. |
| `event_types` | The 11 event types and their default states come from the Part 1 sample. |
| `supply_chain_events` | Each order line has nine baseline events. A directly affected order has one extra event. The second order in each fixed scenario has nine events and receives the impact through a supplemental edge. |
| `causal_links` | Each fixed scenario has one `CONTRIBUTING` edge from the first order's exception to the second order's recovery stage. |
| `audit_log` | The schema's audit triggers create the audit entries. Audit timestamps come from the import clock. |

## Event Fields

| Field | Meaning |
|---|---|
| `event_id` | Topological ID starting at 1. Causal edges point to higher IDs. Independent orders can have interleaved event times. |
| `event_time`, `recorded_at` | Business event time and simulated record time. The record time follows the event by one minute. |
| `order_id`, `order_line_id` | Every event refers to its order and order line for stage-duration calculations. |
| `purchase_order_id`, `po_line_id` | The purchase, supplier confirmation, and quality stages refer to purchase records. |
| `production_order_id`, `shipment_id`, `delivery_commitment_id` | Production events refer to the work order. Events from dispatch through receipt refer to the shipment. The signed receipt also refers to the delivery commitment. |
| `caused_by_event_id`, `causal_depth` | A null parent marks the order confirmation root. A non-null parent refers to the preceding event on the order line. A PostgreSQL trigger calculates depth. |
| `status` | Baseline events use the event type's default status. Failed inspections use `FAILED`. Supplier delays, transport disruptions, and late receipts use `WARNING`. |
| `payload` | Quality checks include `lot`. Direct exceptions also include `scenario` and `delay_minutes`. |

The baseline sequence is `ORDER_CONFIRMED` → `PURCHASE_CREATED` → `SUPPLIER_CONFIRMED` → `QUALITY_CHECK` (`NORMAL`) → `PRODUCTION_STARTED` → `PRODUCTION_COMPLETED` → `SHIPMENT_DISPATCHED` → `SHIPMENT_ARRIVED` → `DELIVERY_SIGNED`. Stage durations use the successful quality check. Failures and retests share the same event code and differ by status.

## Fixed Benchmark Scenarios

The first 57 events form a fixed dataset for six orders across all scales and seeds. Load the bundled [benchmark data](benchmark_data/manifest.json) or generate it with `--events 57`. Trace backward from the first order's late receipt to find the earliest exception. Trace forward over primary and supplemental edges to reach both orders' receipts. See [benchmark_cases.json](benchmark_cases.json) for the expected nodes and ordering.

| Scenario | Exception and recovery | Exception ID | Trace from receipt | Supplemental edge target | Affected orders |
|---|---|---:|---:|---:|---|
| Supplier delay | Supplier confirmation is postponed after a warning. | 3 | 10 | 13 | `SO-SYN-000001`, `SO-SYN-000002` |
| Quality failure | The first inspection is `FAILED` and the retest is `NORMAL`. | 23 | 29 | 33 | `SO-SYN-000003`, `SO-SYN-000004` |
| Transport disruption | Transport is interrupted after dispatch and resumes before arrival. | 46 | 48 | 56 | `SO-SYN-000005`, `SO-SYN-000006` |

Each direct exception delays the recovery stage and later stages by 36 hours. For the remaining orders, the seed determines stage durations, quantities, and which orders receive direct exceptions (about 10%).
