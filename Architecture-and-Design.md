# Architecture and Design

## System overview

The extension connects BlueJ event callbacks to telemetry models. The
telemetry root is then serialized to JSON or passed to the PDF report
pipeline.

```mermaid
flowchart LR
    BlueJ[BlueJ Extensions API]
    Entry[Fukurou extension]
    Menu[PDF export menu action]
    Handlers[Event handlers]
    Models[TelemetryData facade]
    EventLog[EventLog and TelemetryEvent]
    Json[JsonGenerator]
    Pdf[PdfGenerator]
    Builder[ReportBuilder]
    Blocks[ReportBlock tree]
    Renderer[ReportRenderer]
    Files[Session JSON and PDF files]

    BlueJ -->|startup and callbacks| Entry
    Entry -->|registers listeners| Handlers
    Handlers --> Models
    Handlers --> EventLog
    Entry --> Menu
    Menu --> Pdf
    Entry --> Json
    Entry --> Pdf
    Models --> Json
    Models --> Builder
    Builder --> Blocks
    Blocks --> Renderer
    Renderer --> Pdf
    Json --> Files
    Pdf --> Files
```

## Class diagram

![Fukurou class diagram](INSERT_UPLOADED_IMAGE_URL_HERE)

*The class diagram shows: `Fukurou` composes `TelemetryData`, which aggregates
the four category models (`CompileData`, `LifecycleData`, `InvocationData`,
`EditorData`), `SessionMetadata`, and `EventLog`. Handlers depend on their
respective data model and the shared `EventLog`. `Generator` is implemented
by `JsonGenerator` and `PdfGenerator`. BlueJ is the event Subject; the four
handlers are Observers.*

## Main responsibilities

- **Extension entry point:** `Fukurou` registers BlueJ listeners and the PDF
  export menu, then finalizes and exports the session.
- **Event handling:** `CompileHandler`, `LifecycleHandler`,
  `InvocationHandler`, and `EditorActivityHandler` convert callbacks into
  updates to telemetry models and the event log.
- **Telemetry:** `TelemetryData`, `EventLog`, `TelemetryEvent`, and the
  metric models hold session metrics and timestamped events.
- **Output selection:** `Generator` defines the common generation contract,
  while `OutputPaths` chooses file locations.
- **JSON output:** `JsonGenerator` serializes telemetry using Jackson.
- **PDF output:** `PdfGenerator`, `ReportBuilder`, and `ReportRenderer` build
  report blocks, render pages, and save the document.

## Design patterns

### Observer

BlueJ is the event source; listener implementations receive callbacks when
events occur. `Fukurou.startup` registers the compile, class, package, and
invocation listeners. The handlers update telemetry without BlueJ needing to
know how Fukurou stores or reports it.

**Code references:**
[`Fukurou.startup`](https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/Fukurou.java),
[`CompileHandler`](https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/CompileHandler.java),
[`LifecycleHandler`](https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/LifecycleHandler.java),
[`InvocationHandler`](https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/InvocationHandler.java),
[`EditorActivityHandler`](https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/EditorActivityHandler.java).

### Strategy

`Generator` defines the operation for producing an output file. `JsonGenerator`
and `PdfGenerator` implement that contract with different formats.
`Fukurou` holds each generator through the shared interface, so the same
`generate(TelemetryData)` call produces either JSON or PDF depending on
which concrete strategy is invoked.

```java
private final Generator jsonGenerator = new JsonGenerator();
private final Generator pdfGenerator = new PdfGenerator();
```

The common interface keeps the extension's export calls separate from
format-specific serialization and rendering.

**Code references:**
[`Generator`](https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/Generator.java),
[`JsonGenerator`](https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/JsonGenerator.java),
[`PdfGenerator`](https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/PdfGenerator.java).

### Builder

`ReportBuilder.build` constructs the ordered PDF content from headings,
summary text, charts, and error details. `PdfGenerator` delegates layout
assembly to the builder instead of constructing all report sections itself.

### Composite

`ReportBlock` gives text, chart, and row blocks a common `height`/`render`
contract. `RowBlock` contains other `ReportBlock` objects, allowing the
renderer to process a nested layout through the common interface. The
renderer walks the tree without needing to know whether each child is a
leaf or another composite.

### Facade

`TelemetryData` provides one root object for the compile, lifecycle,
invocation, editor, session, and event-log models. The JSON generator can
serialize that root rather than wiring every model separately; the PDF
generator and menu action receive the same facade. `finishSession()` on the
facade triggers the session-metadata finalization without callers needing
to know which sub-models depend on the timestamps.

## SOLID design notes

- **Single Responsibility:** event handlers, telemetry models, output
  strategies, report construction, and PDF rendering are separate
  responsibilities.
- **Open/Closed:** new output formats can implement `Generator`; new report
  elements can implement `ReportBlock`.
- **Liskov Substitution:** `JsonGenerator` / `PdfGenerator` implement the
  same `Generator` contract; report-block implementations can be measured
  and rendered through `ReportBlock`.
- **Interface Segregation:** `Generator` and `ReportBlock` expose small
  contracts tied to their respective tasks.
- **Dependency Inversion:** the extension uses the `Generator` abstraction
  for report output, while individual handlers receive their telemetry
  collaborators through constructors rather than instantiating them directly.