# SupplyTrace Frontend

The React and TypeScript frontend provides an overview, four core views, API integration, deep links, and loading, empty, and error states. The overview summarizes recent exceptions from the six seeded orders.

## Stack

- React 19 and TypeScript with strict checks
- Vite 8 for development and builds
- React Router 7 for deep links
- Recharts 3 for average and P90 duration charts
- Locally bundled Inter Variable and JetBrains Mono fonts

The dark theme uses graphite surfaces, fine borders, blue accents for interactive elements, and distinct status markers.

## Run Locally

Vite proxies `/api` and `/health` to `http://127.0.0.1:8001` by default. Prepare the database and start the backend using the [Part 3 setup guide](../docs/part3/DATABASE_SETUP.md), then run:

```bash
cd frontend
npm ci
npm run dev
```

Open `http://localhost:5173`. The header shows `API live` when the backend is reachable. Swagger UI is available at `http://127.0.0.1:8001/docs`.

```bash
npm run build
npm run preview
```

Build output is generated in `frontend/dist/`. Vite preview proxies API and health requests on port 4173. For static hosting, configure a SPA fallback to `index.html`. When the API is on another origin, set `VITE_API_BASE` or forward `/api` through a reverse proxy.

### Environment Variables

Copy `.env.example` to the Git-ignored `.env.local` to set local overrides.

| Variable | Default | Purpose |
|---|---|---|
| `VITE_API_BASE` | Empty | Backend origin. An empty value uses the Vite proxy. |
| `VITE_BACKEND_URL` | `http://127.0.0.1:8001` | Development and preview proxy target, omitted from the browser bundle. |
| `VITE_USE_MOCK` | `false` | Set to `true` to use bundled response fixtures. |
| `VITE_DEV_PORT` | `5173` | Vite development port. |
| `VITE_PREVIEW_PORT` | `4173` | Vite preview port. |

Mock mode covers supplier delay (orders `SO-SYN-000001` and `SO-SYN-000002`, root-cause events 10 and 3, and impact event 3) and unfiltered eight-stage duration statistics. Duration filters return an explanatory error in mock mode. Other scenarios return 404.

## Routes

| Route | View | API data |
|---|---|---|
| `/` | Overview with order search, recent exceptions, and three demo scenarios | Static configuration and timelines for six seeded orders |
| `/orders/:orderNumber` | Order timeline, newest event first | `GET /api/orders/{orderNumber}/timeline` |
| `/events/:eventId/root-cause` | Root-cause chain | `GET /api/events/{eventId}/root-cause?max_depth=64` |
| `/events/:eventId/impact` | Propagation graph and affected orders | `GET /api/events/{eventId}/impact?max_depth=64` |
| `/durations?order_number=&order_line_id=&start_time=&end_time=` | Average and P90 for eight stages | `GET /api/analytics/stage-durations` |

The URL preserves selections and duration filters so views can be opened directly. Time filters take local input and send UTC to the API.

## Demo Walkthrough

[benchmark_cases.json](../benchmark_cases.json) defines the scenario IDs. They are the same in the 57-event and 100,000-event datasets.

1. Open the overview. `Latest exceptions` lists the newest `WARNING` or `FAILED` events among the six seeded orders. The main exception link leads to the newest one, event 57.
2. Open `SO-SYN-000001`. The timeline shows event 10 (`DELIVERY_SIGNED`, warning) first, followed farther down by event 3 (`SUPPLIER_DELAYED`) and event 1 (`ORDER_CONFIRMED`).
3. Trace event 10 upstream. The primary chain runs from event 1 to 10, with event 3 marked as the earliest exception.
4. Open the impact view for event 3. It shows both affected orders and their order lines, current commitments, and causal hops.
5. Open stage durations. Compare average and P90 across the eight stages, or filter by order, order line, and time window.

| Scenario | Exception event | Trace starting point | Affected orders |
|---|---|---|---|
| Supplier delay | `#3` | `#10` | `SO-SYN-000001` / `SO-SYN-000002` |
| Quality failure | `#23` | `#29` | `SO-SYN-000003` / `SO-SYN-000004` |
| Transport disruption | `#46` | `#48` | `SO-SYN-000005` / `SO-SYN-000006` |

## Interface Behavior

- Timestamps are labeled in UTC and durations are shown in hours to two decimals. The timeline displays newest events first. The root-cause view displays the causal order.
- The overview preview illustrates the supplier-delay scenario, while the main exception link and recent-exceptions panel show the latest activity among the seed orders. The preview, readiness indicator, and panel share timeline requests.
- Statuses have color, icons, and text. Graph edges run from cause to effect and use color and line styles. The impact graph labels each lane with its order number. P90 bars are hatched and average bars are solid.
- The `Display` menu offers `Standard`, `Red-green safe`, `Blue-yellow safe`, and `Monochrome` palettes, along with high contrast and reduced motion. Monochrome status markers use distinct shapes. Preferences are stored in `localStorage`.
- On narrow screens, timeline rows, filters, and metrics stack. Recent exceptions use a card layout with accessible labels for Event, Order, Status, Time, and Open. The impact graph can scroll horizontally and its container accepts keyboard focus. The five navigation items remain available at 375 px.
- Search fields validate input inline. Existing content stays visible during reloads. The UI handles 404, 422, 503, and 504 responses and offers retry actions where relevant. The error boundary preserves navigation if a view fails to render.
- The recent-exceptions table includes the customer and commitment date. `Slowest P90` summarizes the slowest stage by P90, and the average remains visible in the chart and supporting text.
- Navigation stores the last order and event context in `sessionStorage`. The active context stays available from Overview and Durations. Timeline links carry the relevant event when known, including the root for an affected demo order.
- Scenario defaults live in `src/demo.ts`. The overview accepts order numbers through `useRecentExceptions(orderNumbers)`. For a root-cause deep link without `?order=`, the frontend uses `impact?max_depth=0` to look up the source order number. It shows an internal order ID if the lookup fails. Cross-order root-cause nodes keep their own context, and the Timeline link is disabled when an order number cannot be resolved.

## Source Layout

```text
frontend/
  src/
    api/client.ts         # HTTP requests, error envelope, mock routing
    hooks/useApi.ts       # Cancellation and reload behavior
    types.ts              # Types aligned with backend/contracts.py
    lib/format.ts         # UTC, hour, and number formatting
    lib/theme.ts          # Chart and causal edge colors
    components/           # Layout, status, timeline, graph, and chart components
    pages/                # Overview, timeline, root cause, impact, durations, and 404
    mocks/                # Copies of the backend mock examples
  .env.example
  package.json
  vite.config.ts
```

## Verification

- `npm run typecheck`, `npm run build`, and `npm test` passed. The frontend suite covers 53 tests in nine files, including event and date parsing, statistics, graph behavior, demo fixture alignment, sorting, navigation context, deep links, timeline request deduplication and cancellation, retry behavior, and invalid responses.
- The four views and supplier-delay walkthrough were validated with real FastAPI and PostgreSQL data at widths of 1920, 1280, 768, 512, and 375 px. The other two scenarios were verified against the API. [Part 4 evidence](../docs/part4/README.md) includes screenshots.
- On the 100,000-event dataset, all three scenarios retained the same timeline and causal results. The durations view showed 10,989 samples (P90 15.43 h and mean 13.06 h for the slowest stage). Order `SO-SYN-010989` and event 38546 could be opened directly. Screens at 1280 and 375 px showed no console errors or page overflow.
- Route splitting produced a 296.4 kB main bundle (93.3 kB gzip) and a 378.6 kB duration bundle including Recharts (109.1 kB gzip) in the recorded build.
- GET requests retry once after network failures or HTTP 502, 503, and 504. The error boundary refreshes once if a lazy-loaded chunk fails. Controlled responses confirmed the 503 and 504 error states.
- See the [API contract](../docs/part3/API_CONTRACT.md) for response fields and error codes.
