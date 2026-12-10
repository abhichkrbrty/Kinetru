# KinetRu

**Financial application engineering with React, Next.js, and TypeScript**

A research backend can produce useful data and still be difficult to work with. Someone needs to select a session, understand its status, navigate a chart, replay a period, and inspect a report without managing backend requests by hand. I built KinetRu's application workspace to explore that integration problem.

The later implementation combines chart workspaces, historical replay, report views, and server-side API routes. Its live workspace polls status, signal, and bar endpoints through same-origin handlers. Replay discovers available dates and loads selected sessions. These are application concerns as much as visualization concerns: identity, loading, cancellation, errors, cache policy, and chart state have to agree.

[Read the full-stack case study](docs/full-stack-architecture.md) · [Software-engineering portfolio](https://github.com/abhichkrbrty/abhichkrbrty/blob/main/docs/software-engineering.md).

## Connecting an interface to a backend

I used a server-side proxy boundary to keep backend integration settings on the server and give the browser a consistent application contract. Relevant routes use dynamic/no-store behavior, while Clerk sessions and selected access helpers provide identifiable identity and authorization boundaries. The browser owns interaction state; the server owns upstream configuration and route policy.

The interface builds on Lightweight Charts, ApexCharts, and Tailwind rather than treating chart rendering as a framework to reinvent. The engineering is in composing those libraries with session selection, polling, replay controls, report projection, and backend contracts.

The [architecture case study](docs/full-stack-architecture.md) follows these boundaries in more detail. For the data/research side, see [EbisRu](https://github.com/abhichkrbrty/EbisRu); for deeper orchestration, persistence, and end-to-end AI application work, see [KalRu and Ruru](https://github.com/abhichkrbrty/Kala-Engine).

<a id="verified-implementation"></a>
<a id="engineering-scope"></a>

## Implementation scope

This public repository documents a private application, not a runnable distribution. The later `KinetruV2UI` snapshot at `aaa9580` supplies the case study; the older Material UI application is historical lineage. Selected components still use mock/demo content, and access guards differ across live, replay, and report routes. Current all-route security qualification, a dedicated application-test pass, upstream availability, and production deployment were not established.

The live workspace uses HTTP polling. No browser WebSocket feed, direct UI-to-KalRu qualification, broker execution, or profitable trading is inferred. No private source, endpoint, strategy output, licensed observation, or screenshot is distributed. The older ecosystem diagram remains historical and is not used as a current deployment diagram.
