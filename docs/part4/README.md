# Part 4 Frontend and Visualization

SupplyTrace uses React, TypeScript, and Recharts for order timelines, root-cause tracing, impact analysis, and stage-duration charts. The overview shows the newest exceptions among the seeded orders. See the [frontend guide](../../frontend/README.md) for setup, routes, settings, and demo steps.

## Deliverables

| Area | Evidence |
|---|---|
| Four views | `frontend/src/pages/` implements timeline, root cause, impact, and durations. |
| Search and cross-links | Views accept order numbers or event IDs, link to related records, and preserve selections in the URL. |
| Recent exceptions | `Latest exceptions` shows the latest six warnings or failures among the seed orders and links to root cause and impact. |
| Demo flow | Follow the scenario links from an exception to its earliest observed cause and affected orders. |
| Stage durations | `DurationChart.tsx` compares the mean and P90 for eight stages. |
| Loading, empty, and error states | `useApi`, `Loading`, `EmptyState`, and `ErrorState` handle requests and errors. |
| Demo readiness | The overview checks that the real API can load the first seed order and its expected event. |
| Responsive and accessible layouts | Screenshots cover narrow and desktop widths. Display settings include color vision palettes, high contrast, and reduced motion. |
| Presentation | See the [recording storyboard](VIDEO_STORYBOARD.md) for the 5–8 minute course demo. |

## Verification

- All four views loaded from FastAPI and PostgreSQL using the 57-event fixture generated with seed 5003. Each scenario matched the API for its order timeline, earliest exception, and affected orders.
- Real requests showed 404 and 422 handling. Controlled responses verified 503 and 504 states. Search validation and the route error boundary preserve access to the header and navigation.
- At 1920×1080, the impact example displayed eight columns and 15 nodes with no clipped text. At 375 px, navigation, the main headline, and the preview remained visible. On narrow screens, recent exceptions use a card layout with accessible column labels. The impact graph scrolls horizontally and can receive keyboard focus.
- The latest seeded exception is event 57 on order `SO-SYN-000006` at 15:22 UTC on January 3, 2026. The example preview separately uses the full supplier-delay chain because it gives a two-order impact walkthrough. Timeline rows appear newest first. Root-cause nodes appear in causal order.
- The impact graph labels each lane by order number. Status labels pair text and icons with color. In Monochrome, status markers use distinct shapes. The durations chart uses hatching for P90 and solid fill for the mean.
- Navigation keeps order and event context across views. From an affected demo order, the root and impact links reach the correct scenario event. Live event links can resolve the order number through `impact?max_depth=0`. The timeline navigation is unavailable if an order cannot be resolved.
- On the seed-5003 100,000-event dataset, all three demo cases returned the same scenario-specific results as on the 57-event dataset. The duration query had 10,989 samples. Deep links worked for non-demo events and orders, and the interface was checked at 1280 and 375 px.
- Type checking, the build, and all 53 frontend tests passed. The recorded main bundle is 296.4 kB (93.3 kB gzip), and the duration bundle including Recharts is 378.6 kB (109.1 kB gzip).
- GET requests retry once on network errors or HTTP 502, 503, and 504. A failed lazy-loaded chunk can trigger one recovery refresh.

## Scenario Screenshots

| Scenario | Timeline | Root cause | Impact |
|---|---|---|---|
| Supplier delay `#3` | [Timeline](screenshots/timeline-1920.png) | [Root cause](screenshots/rootcause-1920.png) | [Impact](screenshots/impact-1920.png) |
| Quality failure `#23` | [Timeline](screenshots/timeline-quality-1920.png) | [Root cause](screenshots/rootcause-quality-1920.png) | [Impact](screenshots/impact-quality-1920.png) |
| Transport disruption `#46` | [Timeline](screenshots/timeline-transport-1920.png) | [Root cause](screenshots/rootcause-transport-1920.png) | [Impact](screenshots/impact-transport-1920.png) |

## Screenshots

### 1920×1080

![Overview](screenshots/home-1920.png)

![Order timeline](screenshots/timeline-1920.png)

![Root-cause trace](screenshots/rootcause-1920.png)

![Impact propagation](screenshots/impact-1920.png)

![Stage durations](screenshots/durations-1920.png)

### Narrow Layouts and Statuses

![Impact at 1280 px](screenshots/impact-1280.png)

![Timeline at 768 px](screenshots/timeline-768.png)

![Durations at 768 px](screenshots/durations-768.png)

![Overview at 512 px](screenshots/home-512.png)

![Overview at 375 px](screenshots/home-375.png)

![Latest exceptions at 512 px](screenshots/home-512-recent.png)

![Timeline at 512 px](screenshots/timeline-512.png)

![Durations at 512 px](screenshots/durations-512.png)

![404 error](screenshots/notfound-1280.png)

![422 invalid filter](screenshots/durations-422.png)

![503 database unavailable](screenshots/impact-503.png)

![504 query timeout](screenshots/impact-504.png)

![Display menu](screenshots/display-menu-1280.png)

![Red-green safe mode](screenshots/colorblind-timeline-1920.png)

![Blue-yellow safe mode](screenshots/blue-yellow-timeline-1920.png)

![Monochrome mode](screenshots/monochrome-timeline-1920.png)

![Empty duration results](screenshots/durations-empty.png)

![API live after health polling](screenshots/health-after-poll.png)

## Run Locally

```bash
cd frontend
npm ci
npm run dev
npm run typecheck
npm run build
npm test
```

The frontend is available at `http://localhost:5173` and proxies to `127.0.0.1:8001` by default. Set `VITE_USE_MOCK=true` to try the supplier-delay walkthrough with fixtures before starting the backend. The header shows `Mock data` when this mode is enabled.
