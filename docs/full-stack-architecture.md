# KinetRu: making financial data usable in an application

[Repository overview](../README.md) · [KalRu/Ruru full-stack case study](https://github.com/abhichkrbrty/Kala-Engine/blob/main/docs/case-studies/ruru.md)

The application problem was broader than drawing a chart. A user needs to know which session is loaded, whether a backend is ready, which timeline they are inspecting, and whether a report belongs to the selected day. I approached KinetRu as a workspace around backend contracts, with separate live, replay, and report interactions.

This case study describes the later private Next.js/TypeScript implementation. It is useful evidence of application integration alongside the more extensive runtime and persistence work in KalRu/Ruru.

<a id="financial-application-integration-case-study"></a>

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

*Implemented browser and server-route relationships. The upstream is a configured backend contract; the diagram does not assert that it was operational during this review.*

## Three interaction modes, three different state problems

The **live workspace** polls status, signals, and bars over HTTP. The interface has to coordinate backend readiness with data updates and chart presentation. A chart library supplies rendering, but the application supplies the meaning of the current view and how fresh data reaches it.

The **replay workspace** first discovers available days, then loads the selected session and exposes timeline/chart controls. Session selection is explicit rather than inferred from whatever response happened to arrive. This makes historical inspection a navigable application operation instead of a collection of backend calls.

The **report workspace** fetches and projects market-analysis results, with selected cancellation and error handling. Cancellation matters when a user changes context: an abandoned request should not quietly become the next visible result. These source paths provide concrete integration mechanisms; complete race/cancellation qualification remains a testing gap.

## Why the browser calls a same-origin boundary

A browser-facing route family gives the application a stable contract while the upstream remains separately configured. It also creates a place to validate input and apply cache, error, and access policy. Relevant live/replay/report handlers use dynamic/no-store transport so time-sensitive responses are not casually treated as static page content.

Clerk provides session identity. The source includes selected allowlist/access checks, with stronger helpers on selected live routes and a signed-in helper on replay. Report policy differs. This is an architectural lesson as well as a status boundary: centralizing transport does not, by itself, make authorization uniform. A common route-policy matrix and application tests would be needed before asserting consistent protection everywhere.

## Library composition and application ownership

The later implementation uses React, Next.js App Router, TypeScript, Tailwind, Lightweight Charts, and ApexCharts. Those dependencies provide interface primitives and rendering. The original application work is in connecting routes, interaction state, session loading, data helpers, chart controls, and domain presentation.

Some dashboard/card modules remain mock-driven. Keeping those modules distinguishable from backend-connected workspaces matters: a polished card does not prove an operational data path. The same distinction applies to the older ecosystem diagram, whose intended product/runtime relationships are not current end-to-end integration evidence.

<a id="source-verified-capabilities"></a>

## Implementation map

| Surface | Source selector | Engineering responsibility |
| --- | --- | --- |
| Live workspace | `components/live/live-workspace.tsx`, live API route family | Status/signal/bar polling and chart integration |
| Replay | Dashboard/replay workspace, API helpers and routes | Day discovery, session loading, timeline behavior |
| Reports | Market-analysis workspace and day/sweep handlers | Report projection, selected cancellation/error handling |
| Identity | `lib/kinetru-api-access.ts`, `lib/access-control.ts`, guarded pages | Session and selected access policies |
| Presentation | Signal helpers and chart components | Domain-specific interaction on established libraries |
| Demonstration content | `lib/mock*` and selected imports | Explicitly separate mock-driven surfaces |

<a id="integration-decisions"></a>

## What transfers to other full-stack products

The same integration problems appear in operational dashboards, research platforms, and enterprise workspaces. A frontend must translate backend state into something a user can navigate. Server-side integration settings, identity, request freshness, cancellation, and error behavior belong in that design from the start.

KinetRu provides a focused example of that application layer. [KalRu/Ruru](https://github.com/abhichkrbrty/Kala-Engine/blob/main/docs/case-studies/ruru.md) extends the portfolio into canonical conversations, structured context, durable request identity, streaming contracts, and inference. [EbisRu](https://github.com/abhichkrbrty/EbisRu/blob/main/docs/trading-infrastructure.md) covers the separate research/execution boundary.

## Tests, operation and limits

The read-only source snapshot is `KinetruV2UI` at `aaa9580`, reviewed on 9 December 2026, later than `KinetRuUI` at `f28d9a8`. No private build, remote backend call, or live session was run for this publication. No dedicated current application-test suite or saved end-to-end operational qualification was established. Public CI checks these documents and diagrams, not the private UI.

Mock content, policy consistency, upstream availability, and interaction races remain explicit qualification gaps. The browser uses HTTP polling, not a claimed WebSocket stream. No direct current UI-to-KalRu deployment, live execution, latency guarantee, or trading-performance claim follows from the source. Private source, endpoints, credentials, strategy outputs, restricted data, and screenshots are excluded; no private implementation license is granted.
