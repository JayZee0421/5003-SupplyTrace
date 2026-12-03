# SupplyTrace API v1 Contract

The API uses schema v1 and the fixed scenarios in `benchmark_cases.json`. [openapi.json](openapi.json) contains the machine-readable contract. A running backend serves `/docs`, `/redoc`, and `/openapi.json`. Response models are defined in `backend/contracts.py`. Fields that allow null are still included.

## Routes and Requests

| GET path | Parameters | 200 response |
|---|---|---|
| `/api/orders/{order_number}/timeline` | Nonempty order number, up to 100 characters | Timeline with `order_number`, `count`, and `events` |
| `/api/events/{event_id}/root-cause` | Positive BIGINT and `max_depth` from 0 to 64, default 64 | Graph with `earliest_exception_event_id` and `chain_start_event_id` |
| `/api/events/{event_id}/impact` | Positive BIGINT and `max_depth` from 0 to 64, default 64 | Graph with `affected_order_count` and `orders` |
| `/api/analytics/stage-durations` | Optional `order_number`, `order_line_id`, `start_time`, and `end_time` | Applied filters and `stages` |
| `/health` | None | `{"status":"ok"}` after checking the database |

Time filters require a time zone. `start_time` must precede `end_time`. Event timestamps use UTC ISO 8601 and commitment dates use `YYYY-MM-DD`. Hour values are rounded to two decimal places. JSON numbers may omit trailing zeros. IDs are JSON integers and the synthetic dataset uses values within JavaScript's safe integer range.

## Events and Graphs

Every event includes `event_id`, `event_type_code`, `event_name`, `event_time`, `status`, `is_exception`, `entity_type`, `entity_id`, `subject_entity`, and `causal_depth`. The fields `location_id`, `location_name`, `order_id`, `order_line_id`, `caused_by_event_id`, `message`, and `current_commitment` can be null. `current_commitment` comes from the order line's `ACTIVE` version and is null when none exists. Exceptions come from the event's own `WARNING` or `FAILED` status.

A graph contains `selected_event_id`, `max_depth`, `count`, `nodes`, `edges`, `truncated`, and `cycle_detected`. A node extends an event with `steps` and `path`. The selected event has zero steps and a path containing only its own ID. With `max_depth=0`, only that node is returned. `count` counts distinct nodes.

- Nodes are sorted by ascending `event_time` and then `event_id`.
- `steps` counts the shortest hops from the selected event. `path` gives one shortest path. Impact traversal uses breadth-first search in ascending ID order to break ties.
- Edges point from cause to effect and are sorted by `cause_event_id`, `effect_event_id`, and `kind`. Edge kinds are `PRIMARY`, `CONTRIBUTING`, `ALTERNATIVE`, and `CORRECTIVE`. Different kinds may share the same endpoints. Nodes, orders, and order lines are deduplicated.
- `truncated` is true when the depth limit excludes a reachable node. `cycle_detected` describes an observed cycle in the returned subgraph. A truncated traversal can exclude cycles beyond the depth limit.

Root-cause tracing follows `caused_by_event_id` upstream. Paths run from the selected event to its ancestors. Edges still point from cause to effect. `earliest_exception_event_id` identifies the earliest returned exception by time and ID, or null if none is found. A truncated trace can omit an earlier exception. `chain_start_event_id` gives the returned node with no parent, or null when a cycle or the depth limit prevents reaching it.

Impact tracing follows primary and supplemental causal edges downstream. It includes the order linked to the selected event, so a source with no descendants can still return an order. Orders are sorted by `order_number` and `order_id` and include `order_id`, `order_number`, `customer_name`, and `lines`. The affected lines are sorted by `line_number` and `order_line_id` and include the current commitment, latest affected event ID and time, and shortest hop count to that event. An event linked only to an order can yield an empty `lines` array. With no order association, `orders` may be empty.

## Stage Durations

The eight stages follow Part 1's order and English labels. For each order line, the query uses the earliest qualifying event at each stage. Only a `NORMAL` quality check counts as a pass. The query subtracts adjacent timestamps in hours, excludes missing and negative intervals, and keeps zero intervals. Completed stages of unfinished orders also contribute.

If both order filters are supplied, the query intersects them. The time window `[start_time,end_time)` selects order lines by `ORDER_CONFIRMED`, then includes their full event history. Without a time filter, an order confirmation is optional. Each stage returns its valid `sample_lines` count, arithmetic mean in `average_hours`, and interpolated P90 in `p90_hours` using PostgreSQL `percentile_cont(0.9)`. All eight stages are returned. Empty stages have zero samples and null statistics.

## Errors and Empty Results

Responses use an error envelope such as `{"error":{"code":"NOT_FOUND","message":"Event does not exist"}}`.

| HTTP | Code | Meaning |
|---|---|---|
| 404 | `NOT_FOUND` | An explicitly requested order, order line, or event does not exist. |
| 422 | `VALIDATION_ERROR` | Invalid parameter, missing time zone, or reversed time range. |
| 503 | `DATABASE_UNAVAILABLE` | Database connection or pool unavailable. |
| 504 | `QUERY_TIMEOUT` | Database statement timed out. |
| 500 | `INTERNAL_ERROR` | Other internal errors. Responses omit SQL, credentials, and stack traces. |

An existing order with no events returns 200 and an empty `events` array. A duration query with no qualifying samples returns 200 and eight empty stages. An unknown order or line still returns 404 when a second filter would yield no matches.

[Mock examples](examples/mock) are fixed snapshots of the [real responses](examples/real) captured through FastAPI and Pydantic on the 100,000-event database. The examples use order `SO-SYN-000001`, root-cause event 10, impact source 3, and unfiltered durations. Both directories contain four successful responses and examples for 404 and 422. Automated tests cover connection failures and timeouts.
