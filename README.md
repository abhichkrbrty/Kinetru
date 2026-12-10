# Kinetru

**Financial application integration — React, Next.js and TypeScript**

Kinetru is supporting evidence of application engineering around chart workspaces, historical replay, server-side API proxies and identity/access boundaries. This public repository documents a separately maintained private implementation; it is not a complete runnable application distribution.

[Full-stack architecture and source evidence](docs/full-stack-architecture.md) · [Software engineering portfolio](https://github.com/abhichkrbrty/abhichkrbrty/blob/main/docs/software-engineering.md)

## Verified implementation

- React/Next.js/TypeScript application routes and chart components.
- A live workspace that polls same-origin status, signal and bar routes.
- Replay day discovery/loading and interactive chart controls.
- Server-side proxy routes for live, replay and report contracts.
- Clerk session checks and an explicit access policy on selected live routes.
- Dynamic/no-store transport on relevant proxy paths; selected request cancellation/error states.

The current source also contains mock/demo components. Access checks differ by route, and the report path is not asserted to have the same guards as the live path. No current all-route security qualification, automated application-test pass, production availability or broker execution was established by this review.

## Engineering scope

The source-audited implementation is the later `KinetruV2UI` revision `aaa9580`; the earlier Material UI application is historical lineage. Chart and transport libraries are attributed as dependencies, not original frameworks. The current implementation uses HTTP polling; this is not a claim of browser WebSocket streaming.

The older ecosystem diagram described intended relationships among research, runtime, KalRu and products. Those relationships are not presented as an independently verified current end-to-end deployment. See the case study for actual observed boundaries.

For deeper backend and application-runtime evidence, review [KalRu and Ruru](https://github.com/abhichkrbrty/Kala-Engine). For current data/research and execution limits, review [EbisRu](https://github.com/abhichkrbrty/EbisRu).

No private source, endpoint, credentials, strategy output, licensed market observation or application screenshot is published here. No private implementation license is granted.
