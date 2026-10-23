# AndroSpecter documentation

<p align="center">
  <img width="1000" src="https://raw.githubusercontent.com/JordanSamhi/AndroSpecter/main/data/androspecter_logo_v2.png" alt="AndroSpecter logo">
</p>

AndroSpecter is a Java library that wraps Soot and FlowDroid for Android call-graph
construction, code inspection, taint analysis, and instrumentation. Your application
owns execution and output; the library does not provide a standalone CLI.

This wiki describes the **1.2.0-SNAPSHOT development APIs**, using Java 17 or later,
Soot 4.7.1, and FlowDroid 2.15.1. The development artifact must be built and installed
locally; it is not a Maven Central release. See [Getting started](Getting-started).

## Choose a task

| I want to… | Read |
| --- | --- |
| Install the library and run a complete example | [Getting started](Getting-started) |
| Open and close an analysis safely | [Analysis sessions](Analysis-sessions) |
| Query callers/callees or inspect selected code | [Call graphs and inspection](Call-graphs-and-inspection) |
| Configure sources/sinks and export structured findings | [Taint analysis](Taint-analysis) |
| Insert logging probes and combine transformations | [Instrumentation](Instrumentation) |
| Control deadlines, cancellation, CLI parsing, and logging | [Cancellation and logging](Cancellation-and-logging) |
| Upgrade an existing integration or investigate an error | [Migration and troubleshooting](Migration-and-troubleshooting) |

The repository contains [four runnable examples](https://github.com/JordanSamhi/AndroSpecter/tree/main/examples)
with their own Maven project. Start with `InspectApk`, then adapt its package filter
to your analysis. `AnalyzeTaint`, `InstrumentInMemory`, and `CancelAnalysis` demonstrate
additional workflows.

## Reference and supporting utilities

Public methods have Javadoc describing parameters, return values, failure behavior,
and lifecycle constraints. Generate the reference locally using the command in
[Getting started](Getting-started#api-reference).

Existing integrations can continue to use [FlowdroidUtils](FlowdroidUtils),
[SootUtils](SootUtils), and the other utility pages listed in the sidebar. Pages for
older singleton workflows explain their current behavior and point to the instance
APIs. [AndroZooUtils](AndroZooUtils), [RedisManager](RedisManager), and
[AndroidAppsProcessor](AndroidAppsProcessor) are optional supporting tools; they are
not prerequisites for analyzing a local APK.

[Repository](https://github.com/JordanSamhi/AndroSpecter) ·
[Issues](https://github.com/JordanSamhi/AndroSpecter/issues) ·
[Contribution guidelines](https://github.com/JordanSamhi/AndroSpecter/blob/main/CONTRIBUTING.md)
