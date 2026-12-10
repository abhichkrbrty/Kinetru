# KinetRu in context: an interface for interrogating research

[Project](../README.md) · [Application case study](full-stack-architecture.md)

## Objective and lineage

KinetRu's early plans describe an expert-driven market-intelligence, replay, and evaluation environment. The goal was to make a session understandable: inspect how a development unfolded, examine the associated analytical output, and compare that local event with a session-level report.

The interface predates the current EbisRu foundation. Its implemented integration targeted an earlier expert/research backend. EbisRu later developed the independent research-to-execution program. Their connection is a shared research lineage and complementary roles; a current direct EbisRu-to-KinetRu feed has not been established.

## Existing approaches and independent choices

Financial research platforms commonly combine charts, event annotations, replay, and reports. Interactive visualization research also treats selection and coordinated views as ways to investigate a dataset. [Vega-Lite](https://idl.uw.edu/papers/vega-lite) offers a formal grammar for those kinds of interactions. KinetRu uses established chart libraries, not Vega-Lite; the comparison concerns interaction objectives, not implementation equivalence.

My design separated a focused replay view from aggregate analytical reports. Replay asks what happened and when; reports ask how a declared analytical output behaved over a session or horizon. The distinction prevents a local marker from carrying the meaning of an aggregate evaluation, and prevents a retrospective report from pretending to be a prediction available at the time.

## Built and learned

The later application implements session discovery, day loading, chart/timeline controls, selected output presentation, report fetching, and live status/signal/bar polling. The result is an interactive surface around research contracts rather than only a static plot or report file.

This makes research inspectable through a working interface. It does not establish that the underlying signals are useful, that replay is a qualified execution simulator, or that every planned analytical interpretation is implemented. Some components remain demonstration-driven; source-backed and mock surfaces are distinguished in the case study.

## Comparative results and future value

No controlled study measures research productivity, interpretation accuracy, signal quality, latency, or usability against another financial platform. The potential benefit is linking a human question to a reproducible session and analytical result. A useful future comparison would assess whether users can trace an output to the correct observation time, recognize an unsupported result, and distinguish replay information from information available during a decision.

The current stack and route behavior provide implementation depth. They remain supporting detail beneath that research-interaction objective. Current deployment, uniform authorization, complete application tests, and direct integration with later EbisRu remain unqualified.
