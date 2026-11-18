# Architecture and Design

## System overview

BlueJ calls Fukurou's handlers when the student compiles, runs code, or changes
a class or project; a JavaFX key filter observes typing. The handlers update the
telemetry models held by `TelemetryData`. At shutdown, or when the student
chooses the Tools menu item, the generators turn that data into a JSON file and
a PDF report.

```mermaid
flowchart LR
    BlueJ[BlueJ Extensions API]
    FX[JavaFX key events]
    Entry[Fukurou extension]
    Menu[Tools menu: Export PDF]
    Handlers[Event handlers]
    Models[TelemetryData]
    Json[JsonGenerator]
    Pdf[PdfGenerator]
    Builder[ReportBuilder]
    Blocks[ReportBlock list]
    Renderer[ReportRenderer]
    Files[Session JSON and PDF files]

    BlueJ -->|startup, terminate| Entry
    BlueJ -->|compile, class, package,<br>invocation callbacks| Handlers
    FX -->|key presses| Handlers
    Entry -->|registers| Handlers
    Entry --> Menu
    Handlers -->|update| Models
    Entry -->|terminate| Json
    Entry -->|terminate| Pdf
    Menu --> Pdf
    Models --> Json
    Models --> Pdf
    Pdf --> Builder
    Builder --> Blocks
    Pdf --> Renderer
    Blocks --> Renderer
    Json --> Files
    Renderer --> Files
```

## Class diagram

![Fukurou overall class diagram](diagrams/01-overall.png)

The overall class diagram, grouped by package. `Fukurou` owns one
`TelemetryData`, which owns the six telemetry models. The handlers hold
references to the models they update and to the shared `EventLog`. Detailed
diagrams for each design pattern are on the [[Class Diagrams]] page.

## Responsibilities

| Area | Classes | Responsibility |
|---|---|---|
| Entry point | `Fukurou` | Wires handlers to BlueJ, installs the menu item, exports on shutdown. |
| Event handling | `CompileHandler`, `LifecycleHandler`, `InvocationHandler`, `EditorActivityHandler` | Translate callbacks into model updates and timestamped events. |
| Telemetry | `TelemetryData`, `SessionMetadata`, `CompileData`, `LifecycleData`, `InvocationData`, `EditorData`, `EventLog`, `TelemetryEvent` | Hold counters, derived metrics and the event history. |
| Output | `Generator`, `JsonGenerator`, `PdfGenerator`, `OutputPaths` | Write the JSON and PDF files to session-specific paths. |
| PDF report | `ReportBuilder`, `ReportRenderer`, `Charts`, `ReportBlock` and its implementations | Decide the report's content, then lay it out across pages. |

## Design patterns

Fukurou uses five design patterns. Observer, Strategy and Composite are
the core of the design; Builder and Facade are lighter-weight applications,
and their limits are noted.

### 1. Observer

**Where:** BlueJ is the subject. [`CompileHandler`][CompileHandler],
[`LifecycleHandler`][LifecycleHandler] and [`InvocationHandler`][InvocationHandler]
are concrete observers of the BlueJ listener interfaces `CompileListener`,
`ClassListener`, `PackageListener` and `InvocationFinishedListener`. They are
registered in [`Fukurou.startup`][Fukurou].

```java
// Fukurou.startup: each handler subscribes to the events it cares about
bluej.addPackageListener(lifecycleHandler);
bluej.addCompileListener(compileHandler);
bluej.addClassListener(lifecycleHandler);       // one observer, two subjects' event types
bluej.addInvocationFinishedListener(invocationHandler);
```

```java
// CompileHandler: BlueJ pushes the event; the handler decides what it means
@Override
public void compileStarted(CompileEvent event){
    startTime = LocalTime.now();
    compileData.countIncrease();
    log.record(Target.COMPILE, Type.START, null, fileNames(event), null);
}
```

`EditorActivityHandler` applies the same idea to JavaFX: it registers key-event
filters on each `Window` (`w.addEventFilter(KeyEvent.KEY_PRESSED, pressedFilter)`)
and also listens to `Window.getWindows()` so that windows opened later are
observed too.

**Benefits:**
- BlueJ knows nothing about how Fukurou stores or reports data; it only calls
  an interface.
- Collection is event-driven. Fukurou never polls BlueJ, so it adds no work
  while the student is idle.
- New telemetry sources are added by writing another listener and registering
  it, without changing the existing handlers.

Diagram: [Class Diagrams](Class-Diagrams#2-observer-bluej-events-to-telemetry-handlers)

### 2. Strategy

**Where:** [`Generator`][Generator] is the strategy interface.
[`JsonGenerator`][JsonGenerator] and [`PdfGenerator`][PdfGenerator] are concrete
strategies. [`Fukurou`][Fukurou] is the context: it holds both outputs through
the interface type.

```java
// Generator: one operation, any output format
public interface Generator {
    File generate(TelemetryData data) throws IOException;
}
```

```java
// Fukurou: fields are typed by the interface, not the concrete class
private final Generator jsonGenerator = new JsonGenerator();
private final Generator pdfGenerator = new PdfGenerator();

public void terminate() {
    data.finishSession();
    try {
        jsonGenerator.generate(data);
    } catch (IOException ex) { ... }
    exportPdf();          // calls pdfGenerator.generate(data)
}
```

**Benefits:**
- The serialisation format (Jackson) and the PDF layout (PDFBox) are hidden
  behind one method, so `Fukurou` does not depend on either library.
- A new format, such as CSV, is a new `Generator` implementation; existing
  generators do not change.
- Each strategy can be tested on its own with a `TelemetryData` instance
  (`JsonGeneratorTest`, `PdfGeneratorTest`).

**Limitation:** `Fukurou` creates the two concrete strategies itself instead of
receiving them, so swapping a strategy still means editing `Fukurou`.

Diagram: [Class Diagrams](Class-Diagrams#3-strategy-interchangeable-output-generators)

### 3. Composite

**Where:** [`ReportBlock`][ReportBlock] is the component interface.
[`TextBlock`][TextBlock] and [`ChartBlock`][ChartBlock] are leaves.
[`RowBlock`][RowBlock] is the composite: it holds child `ReportBlock`s and
implements the same interface by delegating to them.
[`ReportRenderer`][ReportRenderer] is the client.

```java
// RowBlock: a container that is itself a ReportBlock
public class RowBlock implements ReportBlock {
    private final List<ReportBlock> children;
    private final float gap;

    @Override
    public float height(float w) throws IOException {
        float cw = childWidth(w);
        float max = 0;
        for (ReportBlock block : children) {
            max = Math.max(max, block.height(cw));   // ask each child
        }
        return max;
    }

    @Override
    public void render(PDDocument doc, PDPageContentStream c,
                       float x, float yTop, float w) throws IOException {
        float cw = childWidth(w);
        float cx = x;
        for (ReportBlock block : children) {
            block.render(doc, c, cx, yTop, cw);      // leaf or row, same call
            cx = cx + cw + gap;
        }
    }
}
```

```java
// ReportRenderer: treats every block uniformly
for (ReportBlock block : blocks) {
    float h = block.height(contentWidth);
    if (y - h < BOTTOM_Y && y < TOP_Y) { /* start a new page */ }
    block.render(doc, content, MARGIN_X, y, contentWidth);
    y -= h;
}
```

**Benefits:**
- Pagination is written once. The renderer needs only a block's height to
  decide where to break pages, whatever the block contains.
- The two side-by-side charts at the top of the report are a single `RowBlock`
  (`new RowBlock(20f, new ChartBlock(...), new ChartBlock(...))`). Rows can
  contain any block, so richer layouts need no change to the renderer.
- A new element, such as a table, only has to implement `height` and `render`.

Diagram: [Class Diagrams](Class-Diagrams#4-composite-pdf-report-blocks)

### 4. Builder

**Where:** [`ReportBuilder`][ReportBuilder] builds the report, which is an
ordered `List<ReportBlock>`, through a sequence of private construction steps.
[`PdfGenerator`][PdfGenerator] acts as the director: it asks for the product and
passes it to the renderer.

```java
// PdfGenerator.generate: build the product, then render it
List<ReportBlock> blocks = new ReportBuilder().build(data);
new ReportRenderer().render(document, blocks);
document.save(output);
```

```java
// ReportBuilder.build: the report is assembled step by step
blocks.add(heading("Fukurou Telemetry Report"));
blocks.add(text(sessionHeader(data)));
blocks.add(text(kpiStrip(ed, cd)));
blocks.add(new RowBlock(20f, new ChartBlock(Charts.activeIdleDonut(ed), 200, 200),
                             new ChartBlock(Charts.compileOutcome(cd), 200, 200)));
blocks.add(heading("Compilation error frequency"));
blocks.add(new ChartBlock(Charts.errorBar(cd.getErrorInfo()), 500, 220));
...
```

**Benefits:**
- *What* the report contains (`ReportBuilder`) is separate from *how* it is
  drawn (`ReportRenderer`). Reordering or adding sections touches only the
  builder.
- Fonts, sizes and spacing are defined once as builder constants, so every
  section is styled consistently.
- The product can be tested without creating a PDF (`ReportBuilderTest`).

**Limitation:** this is a simplified Builder. There is one concrete builder and
its steps are private, so callers cannot assemble a different report from the
same steps.

Diagram: [Class Diagrams](Class-Diagrams#5-builder-assembling-the-pdf-report)

### 5. Facade

**Where:** [`TelemetryData`][TelemetryData] is one entry point to the telemetry
subsystem (`SessionMetadata`, `CompileData`, `LifecycleData`, `InvocationData`,
`EditorData`, `EventLog`). Its clients are `Fukurou`, `JsonGenerator`,
`ReportBuilder` and `OutputPaths`.

```java
// TelemetryData: creates and owns the subsystem
public TelemetryData(){
    compileData = new CompileData();
    lifecycleData = new LifecycleData();
    invocationData = new InvocationData();
    eventLog = new EventLog();
    sessionMetadata = new SessionMetadata();
    editorData = new EditorData();
}

public void finishSession(){
    sessionMetadata.finish();
}
```

**Benefits:**
- `Fukurou` creates one object and ends the session with one call. It does not
  need to know which model stores the end time.
- `JsonGenerator` serialises the whole session from this one root, and
  `@JsonPropertyOrder` on `TelemetryData` fixes the top-level JSON layout in one
  place.
- Every generator receives the same type, which is what makes the `Generator`
  strategy interface possible.

**Limitation:** clients still read sub-models through getters such as
`data.getCompileData()`, so the facade simplifies creation and the session
lifecycle more than it hides the subsystem.

Diagram: [Class Diagrams](Class-Diagrams#6-facade-telemetrydata-over-the-telemetry-subsystem)

## SOLID principles

### Single Responsibility

Each class has one reason to change:
- Handlers interpret events, for example `CompileHandler` only handles compile
  events.
- Models store and calculate, for example `EditorData` only does typing
  arithmetic.
- `OutputPaths` only decides file locations and names.
- `ReportBuilder` decides report content; `ReportRenderer` decides layout and
  pagination.
- `TextWrapper` only wraps text.

Separating `ReportBuilder` from `ReportRenderer` (commit `4a9fd2c`) split what
had been a single `PdfGenerator` class.

### Open/Closed

- New output formats implement `Generator`.
- New report elements implement `ReportBlock`.
- New telemetry sources implement another BlueJ listener and register in
  `startup`.

None of these changes requires editing existing generators, blocks or handlers.

### Liskov Substitution

- `JsonGenerator` and `PdfGenerator` both satisfy the `Generator` contract:
  each writes a file and returns it, or throws `IOException`.
- `TextBlock`, `ChartBlock` and `RowBlock` all report a height and render within
  it, so `ReportRenderer` and `RowBlock` can use any of them interchangeably.
  `ReportRendererTest` checks how the renderer handles a block that breaks the
  height expectation.

### Interface Segregation

- `Generator` has one method and `ReportBlock` has two, so implementers
  depend only on what they use.
- `LifecycleHandler` implements both `ClassListener` and `PackageListener`
  because it needs both. `CompileHandler` implements only `CompileListener`.

### Dependency Inversion

- `Fukurou` calls generators only through `Generator`.
- `ReportRenderer` and `RowBlock` depend only on `ReportBlock`.
- Handlers receive their models through constructors
  (`new CompileHandler(data.getCompileData(), data.getEventLog())`). This is
  what lets the tests pass in real models and mocked BlueJ events.

**Where the design could go further:**
- `Fukurou` creates its concrete handlers and generators directly.
- `PdfGenerator` creates `ReportBuilder` and `ReportRenderer` with `new`.

Injecting these through constructors would complete Dependency Inversion and
make the Strategy swappable without editing code.

[Fukurou]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/Fukurou.java
[CompileHandler]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/handlers/CompileHandler.java
[LifecycleHandler]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/handlers/LifecycleHandler.java
[InvocationHandler]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/handlers/InvocationHandler.java
[TelemetryData]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/telemetry/TelemetryData.java
[Generator]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/Generator.java
[JsonGenerator]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/JsonGenerator.java
[PdfGenerator]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/PdfGenerator.java
[ReportBuilder]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/ReportBuilder.java
[ReportRenderer]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/ReportRenderer.java
[ReportBlock]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/block/ReportBlock.java
[TextBlock]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/block/TextBlock.java
[ChartBlock]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/block/ChartBlock.java
[RowBlock]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/block/RowBlock.java
