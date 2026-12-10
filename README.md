# KinetRu

**Financial intelligence as an interactive research environment**

How can a person inspect a market development, examine the analysis attached to it, and understand what the system actually knew at the time?

KinetRu brings that question into software. Its original vision combined expert-driven analysis, historical replay, and session evaluation. I built an application through which a research result could be explored as an unfolding event and as a broader analytical report.

[Interactive research case study](docs/full-stack-architecture.md) · [Purpose and comparative context](docs/research-context.md) · [Quantitative portfolio](https://github.com/abhichkrbrty/abhichkrbrty/blob/main/docs/quantitative-research.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/research-workspace-dark.svg">
  <img alt="KinetRu's inspection loop links session selection, replay of a developing event, analytical output and session-level assessment" src="assets/research-workspace-light.svg">
</picture>

*An analytical interaction map, not a fabricated application screenshot. Working paths and planned interpretation remain distinct.*

<a id="connecting-an-interface-to-a-backend"></a>
<a id="engineering-scope"></a>
<a id="implementation-scope"></a>
<a id="verified-implementation"></a>

## Why replay and reports have different jobs

A chart marker is local: it belongs to an observation and a time. A report is aggregate: it evaluates a declared population and horizon. Mixing those meanings can turn a visually convincing example into a misleading conclusion.

I separated selected-session inspection from analytical reports. The later implementation includes day discovery/loading, chart and timeline controls, selected output presentation, report fetching, and a live workspace polling status/signals/bars. Established chart libraries provide rendering; the application work coordinates selection, time, analytical meaning, and backend state.

## Relationship to EbisRu

KinetRu predates the current EbisRu foundation and connected to an earlier expert/research backend. EbisRu later developed the independent research-to-execution environment. They occupy complementary parts of the research journey: investigation and modeling on one side, interactive inspection on the other.

A current direct EbisRu-to-KinetRu feed is not established. The wider idea is a usable financial-intelligence environment in which analysis can be interrogated rather than accepted from a static output.

## What the implementation demonstrates

The work translates research contracts into a navigable application. React/Next.js/TypeScript, chart components, server-side integration, and selected identity controls provide its implementation depth. Their significance is the complete interaction around the data, not the choice of a frontend library.

The [case study](docs/full-stack-architecture.md) follows replay, reporting, and data integration. The [comparative assessment](docs/research-context.md) relates the design to interactive analysis without claiming better productivity or signal quality than another platform.

## Scope

This is a public case study of a private application, not a runnable distribution. Some components remain mock/demo-driven; route policies differ. A current full application-test pass, uniform security qualification, upstream availability, and deployment were not established. The implemented live workspace uses HTTP polling.

Replay does not establish executable fills, qualified signal quality, or profitable trading. Private strategies, source, endpoints, licensed data, and screenshots are excluded. The older generic ecosystem picture is retained as history rather than a current deployment diagram.
