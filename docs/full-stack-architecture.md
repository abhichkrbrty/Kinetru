# Financial application integration case study

[Repository overview](../README.md) · [KalRu/Ruru full-stack case study](https://github.com/abhichkrbrty/Kala-Engine/blob/main/docs/case-studies/ruru.md)

Audit snapshot: **9 December 2026**. The current canonical source candidate is `KinetruV2UI` at `aaa9580`, later than the older `KinetRuUI` at `f28d9a8`. The implementation was inspected read-only. No private application build, remote backend call or live market session was run for this publication.

## Architecture

```mermaid
flowchart TB
    U[React / Next.js browser workspace] --> L[Live chart and status polling]
    U --> R[Replay discovery and timeline controls]
    U --> A[Market-analysis report view]
    L --> B[Same-origin Next.js route handlers]
    R --> B
    A --> B
    C[Clerk session / selected access guards] --> B
    B -. server-only upstream contract .-> X[Separately configured backend]
    X -. JSON data .-> B
    B --> U
    M[Mock / demonstration modules remain] -. selected components .-> U
```

Solid frontend/BFF relationships are present in source. The upstream connection is a configured contract, not proof that the remote service was available during this audit. No current UI-to-KalRu end-to-end qualification is inferred from the existence of a Kinetru adapter elsewhere.

## Source-verified capabilities

| Area | Inspected selectors | Scope |
| --- | --- | --- |
| Application shell and routing | App Router pages, layout, live/dashboard/replay/report workspaces | Implemented UI composition |
| Live workspace | `components/live/live-workspace.tsx`, live API route family | HTTP polling for status/signals/bars; Lightweight Charts integration |
| Replay | Dashboard/replay workspace, replay API routes and API helper | Available-day loading, selected-day data and chart/timeline behavior |
| Report interface | Market-analysis workspace, report day/sweep handlers and helper | Report fetch/projection with selected cancellation/error handling |
| Identity | `lib/kinetru-api-access.ts`, `lib/access-control.ts`, guarded pages | Clerk session and selected allowlist/access checks |
| Presentation | Signal-presentation helpers, ApexCharts/Lightweight Charts, Tailwind components | Application-specific interaction on established libraries |
| Mock boundary | `lib/mock*` modules and selected component imports | Some dashboard/cards remain demonstration content |

## Integration decisions

Same-origin proxies keep the upstream configuration out of the browser contract and provide a place for input, cache, error and access policy. Dynamic/no-store behavior is explicit on relevant live/replay/report handlers. The browser owns interaction state; the server owns backend integration settings.

Current routes do not share one universal guard. Live routes use the stronger selected access helper; replay uses a signed-in helper; report handlers have a different inspected policy. This review does not certify uniform authorization or deployment security. The narrower claim is implemented server-side integration and identifiable access boundaries.

The current live workspace polls HTTP. It is not described as WebSocket or exchange-timestamp-grade streaming. UI chart updates do not establish low-latency execution infrastructure, model quality or trading profitability.

## Tests, operation and limits

No dedicated application test suite or saved current end-to-end deployment qualification was established in the inspected later checkout. Public CI validates the documentation, not the private UI. Mock components, upstream availability, cancellation/race behavior and route policy need explicit qualification before stronger operational claims.

No raw data, strategy logic, private API details, credentials, provider screenshots or backend source is included. The public repository is an architecture case study; the private implementation is not licensed by it.

For stronger runnable software evidence, see [KalRu's public reference](https://github.com/abhichkrbrty/Kala-Engine/tree/main/examples/reference_runtime). For provider/risk/order engineering, see [EbisRu execution boundaries](https://github.com/abhichkrbrty/EbisRu/blob/main/docs/trading-infrastructure.md).
