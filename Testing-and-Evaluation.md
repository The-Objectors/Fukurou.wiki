# Testing and Evaluation

## Test approach

The project uses JUnit 5. Tests are grouped by the code they exercise:

- **`com.fukurou.handlers`** — BlueJ event listeners and their mapping
  into telemetry models and the shared event log.
- **`com.fukurou.telemetry`** — metric calculations, event serialisation,
  and session data.
- **`com.fukurou.report`** — JSON/PDF generation, chart construction,
  output paths, report building, and rendering.

Mockito is used for BlueJ event collaborators that are difficult to
construct independently of a running BlueJ session (for example,
`ClassEvent`, `CompileEvent`, `PackageEvent`, `InvocationFinishedEvent`).
Tests use real telemetry models where practical so they verify both state
changes and recorded events end-to-end.

## Run the tests and view coverage

From the project directory:

```powershell
mvn test
```

JaCoCo is configured to create its HTML report at:

```text
target/site/jacoco/index.html
```

Open the report to inspect project-wide and per-class coverage. Review
missed lines as well as the overall percentage — the percentage alone
does not prove that important behaviour is tested.

## Current measured result

On the checked project revision, `mvn test` completed with **72 tests, 0
failures, and 0 errors**. The generated JaCoCo XML report measured **82%
line coverage** and **81.6% instruction coverage** across the application
classes analysed in the report.

JaCoCo 0.8.5 also printed instrumentation warnings for BlueJ API classes
with class-file version 65 in the current JDK. The tests and report
generation completed, but the group should re-run the command in the
final submission environment and retain the generated report as evidence.

## Representative tests

The suites cover the following behaviours:

**Handler tests.** Simulate BlueJ callbacks via mocked events and assert
that the corresponding data model counters advance and that the correct
`TelemetryEvent` is recorded. For `LifecycleHandler`, this includes the
create-then-modify sequence per project, the `resolveProject()` fallback
when `getBClass().getPackage().getProject()` throws, and the method-count
delta tracking via `getDeclaredMethods()`. For `CompileHandler`, this
includes the elapsed-time measurement and the `errorInfo` accumulation
path. For `InvocationHandler`, this includes the three exit categories
and the constructor-result suppression (`BObject` check).

**Telemetry model tests.** Verify derived metrics: `EditorData` interval
mean, median, coefficient of variation, and burst calculations;
`SessionMetadata` active/idle split with the 5-minute gap cap;
`EventLog` synchronisation and defensive-copy behaviour.

**Report tests.** Round-trip serialisation of `TelemetryData` through
Jackson and schema-shape assertions; `ReportBuilder` content ordering;
`ReportRenderer` page-break logic on synthetic `ReportBlock` trees;
`OutputPaths` filename sanitisation and fallback-directory selection;
`PdfGenerator` producing a non-empty PDF for a populated
`TelemetryData`.

## Demo video

A demonstration video is available at:

> **[YouTube link — insert before submission]**

The video walks through three use cases required by the course rubric —
a fully correct submission, a partially correct submission, and a
completely incorrect submission — showing how Fukurou collects telemetry
during each session and the JSON and PDF output produced at termination.
Running the test suite is also demonstrated.

## Evaluation scope

The tests exercise handler logic, model arithmetic, event serialisation,
report construction, and output-path selection. They do not attempt to
simulate a live BlueJ GUI; that behaviour is exercised by the demo video
and by manual testing in BlueJ. Any behaviour not covered by an automated
test is exercised at least once during the demo, and the demo makes the
manual coverage explicit rather than implying full automated coverage.