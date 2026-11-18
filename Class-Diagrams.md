# Class Diagrams

UML class diagrams for Fukurou, written in Mermaid so GitHub renders them directly.
Sources live in `diagrams/*.mmd`; PNG exports sit beside them.

**Notation:** solid line with hollow triangle = inheritance; dashed line with hollow
triangle = interface realization; filled diamond = composition; hollow diamond =
aggregation; solid arrow = association; dashed arrow = dependency (labelled «use» or
«create»). Visibility: `+` public, `-` private, `~` package-private. Underlined members
are static. Guillemet labels on classes (for example «Leaf») name each class's role in the pattern.

## 1. Overall solution

One UML package per Java package, plus the BlueJ Extensions API types Fukurou depends on.
`TelemetryData` *owns* the telemetry models (composition); the handlers only *reference*
the models and the shared `EventLog` (association). Members are limited to key operations;
full members appear in the pattern diagrams below.

```mermaid
---
title: Fukurou - overall class diagram
---
classDiagram
    direction TB

    namespace bluej_extensions2 {
        class Extension {
            <<abstract>>
        }
        class MenuGenerator {
            <<abstract>>
        }
        class CompileListener {
            <<interface>>
        }
        class ClassListener {
            <<interface>>
        }
        class PackageListener {
            <<interface>>
        }
        class InvocationFinishedListener {
            <<interface>>
        }
    }

    namespace com_fukurou {
        class Fukurou {
            +startup(bluej: BlueJ) void
            +terminate() void
            +isCompatible() boolean
            -exportPdf() void
        }
    }

    namespace com_fukurou_handlers {
        class CompileHandler
        class LifecycleHandler
        class InvocationHandler
        class EditorActivityHandler {
            +start() void
        }
    }

    namespace com_fukurou_telemetry {
        class TelemetryData {
            +finishSession() void
            +updateSessionSnapshot() void
        }
        class SessionMetadata
        class CompileData
        class LifecycleData
        class InvocationData
        class EditorData
        class EventLog {
            +record(event: TelemetryEvent) void
            +getEvents() List~TelemetryEvent~
        }
        class TelemetryEvent
    }

    namespace com_fukurou_report {
        class Generator {
            <<interface>>
            +generate(data: TelemetryData) File
        }
        class JsonGenerator
        class PdfGenerator
        class PdfExportMenuGenerator
        class OutputPaths {
            <<utility>>
        }
        class ReportBuilder {
            +build(data: TelemetryData) List~ReportBlock~
        }
        class ReportRenderer {
            +render(doc: PDDocument, blocks: List~ReportBlock~) void
        }
        class Charts {
            <<utility>>
        }
    }

    namespace com_fukurou_report_block {
        class ReportBlock {
            <<interface>>
            +height(contentWidth: float) float
            +render(doc, content, x, yTop, contentWidth) void
        }
        class TextBlock
        class ChartBlock
        class RowBlock
        class TextWrapper
    }

    %% entry point
    Extension <|-- Fukurou
    Fukurou "1" *-- "1" TelemetryData : data
    Fukurou "1" *-- "1" CompileHandler
    Fukurou "1" *-- "1" LifecycleHandler
    Fukurou "1" *-- "1" InvocationHandler
    Fukurou "1" *-- "1" EditorActivityHandler
    Fukurou "1" --> "2" Generator : jsonGenerator, pdfGenerator
    Fukurou ..> PdfExportMenuGenerator : «create»

    %% handlers (Observer)
    CompileListener <|.. CompileHandler
    ClassListener <|.. LifecycleHandler
    PackageListener <|.. LifecycleHandler
    InvocationFinishedListener <|.. InvocationHandler
    CompileHandler --> "1" CompileData
    CompileHandler --> "1" EventLog
    LifecycleHandler --> "1" LifecycleData
    LifecycleHandler --> "1" EventLog
    InvocationHandler --> "1" InvocationData
    InvocationHandler --> "1" EventLog
    EditorActivityHandler --> "1" EditorData

    %% telemetry model (Facade)
    TelemetryData "1" *-- "1" SessionMetadata
    TelemetryData "1" *-- "1" CompileData
    TelemetryData "1" *-- "1" LifecycleData
    TelemetryData "1" *-- "1" InvocationData
    TelemetryData "1" *-- "1" EditorData
    TelemetryData "1" *-- "1" EventLog
    EventLog "1" *-- "0..*" TelemetryEvent : events

    %% output (Strategy)
    Generator <|.. JsonGenerator
    Generator <|.. PdfGenerator
    JsonGenerator ..> OutputPaths : «use»
    PdfGenerator ..> OutputPaths : «use»
    PdfGenerator ..> ReportBuilder : «create»
    PdfGenerator ..> ReportRenderer : «create»
    MenuGenerator <|-- PdfExportMenuGenerator

    %% PDF report (Builder + Composite)
    ReportBuilder ..> Charts : «use»
    ReportBuilder ..> ReportBlock : «create»
    ReportRenderer ..> ReportBlock : «use»
    ReportBlock <|.. TextBlock
    ReportBlock <|.. ChartBlock
    ReportBlock <|.. RowBlock
    RowBlock "1" o-- "1..*" ReportBlock : children
    TextBlock "1" *-- "1" TextWrapper
```

## 2. Observer: BlueJ events to telemetry handlers

**Subject:** BlueJ (`bluej.extensions2.BlueJ`). **Observer interfaces:** `CompileListener`,
`ClassListener`, `PackageListener`, `InvocationFinishedListener`. **Concrete observers:**
`CompileHandler`, `LifecycleHandler`, `InvocationHandler`. `Fukurou.startup()` registers each
handler; BlueJ calls back on every event, and each handler updates its model and the `EventLog`.
`EditorActivityHandler` is not shown: it observes JavaFX `Window` key events, not BlueJ.

```mermaid
---
title: Observer pattern - BlueJ events to telemetry handlers
---
classDiagram
    direction TB

    class BlueJ {
        <<Subject>>
        +addCompileListener(l: CompileListener) void
        +addClassListener(l: ClassListener) void
        +addPackageListener(l: PackageListener) void
        +addInvocationFinishedListener(l: InvocationFinishedListener) void
    }

    class CompileListener {
        <<interface>>
        +compileStarted(event: CompileEvent) void
        +compileError(event: CompileEvent) void
        +compileWarning(event: CompileEvent) void
        +compileSucceeded(event: CompileEvent) void
        +compileFailed(event: CompileEvent) void
    }
    class ClassListener {
        <<interface>>
        +classStateChanged(event: ClassEvent) void
        +classNameChanged(event: ClassEvent) void
        +classRemoved(event: ClassEvent) void
    }
    class PackageListener {
        <<interface>>
        +packageOpened(event: PackageEvent) void
        +packageClosing(event: PackageEvent) void
    }
    class InvocationFinishedListener {
        <<interface>>
        +invocationFinished(event: InvocationFinishedEvent) void
    }

    class CompileHandler {
        <<ConcreteObserver>>
        -startTime: LocalTime
        -timeTaken: long
        -compileData: CompileData
        -log: EventLog
        +CompileHandler(compileData: CompileData, log: EventLog)
        -timeBetween(start: LocalTime) long
        -fileNames(event: CompileEvent) String
    }
    class LifecycleHandler {
        <<ConcreteObserver>>
        -data: LifecycleData
        -log: EventLog
        -methodCountPerClass: Map~String, Integer~
        +LifecycleHandler(data: LifecycleData, log: EventLog)
        -resolveProject(event: ClassEvent) String
    }
    class InvocationHandler {
        <<ConcreteObserver>>
        -data: InvocationData
        -log: EventLog
        +InvocationHandler(data: InvocationData, log: EventLog)
        -safeResult(ife: InvocationFinishedEvent)$ Object
    }

    class Fukurou {
        <<Client>>
        +startup(bluej: BlueJ) void
    }

    class EventLog {
        +record(target: Target, type: Type, project: String, name: String, detail: String) void
    }

    BlueJ "1" o-- "0..*" CompileListener : notifies
    BlueJ "1" o-- "0..*" ClassListener : notifies
    BlueJ "1" o-- "0..*" PackageListener : notifies
    BlueJ "1" o-- "0..*" InvocationFinishedListener : notifies

    CompileListener <|.. CompileHandler
    ClassListener <|.. LifecycleHandler
    PackageListener <|.. LifecycleHandler
    InvocationFinishedListener <|.. InvocationHandler

    Fukurou ..> BlueJ : registers handlers in startup()
    CompileHandler --> EventLog
    LifecycleHandler --> EventLog
    InvocationHandler --> EventLog

    note for BlueJ "Subject (BlueJ Extensions API).<br>Fukurou.startup() calls the add*Listener methods;<br>BlueJ then calls back on every event."
    note for LifecycleHandler "One observer registered for two<br>subjects' event types (class + package)."
```

## 3. Strategy: interchangeable output generators

**Context:** `Fukurou` holds both outputs as the `Generator` interface. **Strategy:** `Generator`.
**Concrete strategies:** `JsonGenerator`, `PdfGenerator`. Both choose their file location
through `OutputPaths`, so every format follows the same naming rules.

```mermaid
---
title: Strategy pattern - interchangeable output generators
---
classDiagram
    direction TB

    class Fukurou {
        <<Context>>
        -jsonGenerator: Generator
        -pdfGenerator: Generator
        ~data: TelemetryData
        +terminate() void
        -exportPdf() void
    }

    class Generator {
        <<interface>>
        +generate(data: TelemetryData) File
    }

    class JsonGenerator {
        <<ConcreteStrategy>>
        +generate(data: TelemetryData) File
    }

    class PdfGenerator {
        <<ConcreteStrategy>>
        +generate(data: TelemetryData) File
    }

    class OutputPaths {
        <<utility>>
        -FALLBACK_DIR: String$
        ~jsonFile(data: TelemetryData)$ File
        ~pdfFile(data: TelemetryData)$ File
        ~sessionLabel(projectName: String, startedUtc: String)$ String
        -label(data: TelemetryData)$ String
        -outputDirectory(data: TelemetryData)$ File
    }

    class TelemetryData

    Fukurou "1" --> "2" Generator : jsonGenerator, pdfGenerator
    Generator <|.. JsonGenerator
    Generator <|.. PdfGenerator
    Generator ..> TelemetryData : «use»
    JsonGenerator ..> OutputPaths : «use»
    PdfGenerator ..> OutputPaths : «use»

    note for Generator "Strategy: generate() throws IOException.<br>The context only depends on this interface."
    note for JsonGenerator "Serialises TelemetryData with Jackson ObjectMapper."
    note for PdfGenerator "Delegates to ReportBuilder + ReportRenderer (PDFBox)."
```

## 4. Composite: PDF report blocks

**Component:** `ReportBlock`. **Leaves:** `TextBlock`, `ChartBlock`. **Composite:** `RowBlock`,
which holds `1..*` child `ReportBlock`s. **Client:** `ReportRenderer` measures and draws every
block through the `ReportBlock` interface, without knowing whether it is a leaf or a row.

```mermaid
---
title: Composite pattern - PDF report blocks
---
classDiagram
    direction TB

    class ReportRenderer {
        <<Client>>
        -MARGIN_X: float$
        -TOP_Y: float$
        -BOTTOM_Y: float$
        -pageSize: PDRectangle
        +render(doc: PDDocument, blocks: List~ReportBlock~) void
        -newPage(doc: PDDocument) PDPage
    }

    class ReportBlock {
        <<interface>>
        +height(contentWidth: float) float
        +render(doc, content, x, yTop, contentWidth) void
    }

    class TextBlock {
        <<Leaf>>
        -raw: String
        -font: PDFont
        -fontSize: float
        -leading: float
        -textWrapper: TextWrapper
        -cachedLines: List~String~
        -cachedWidth: float
        +TextBlock(text: String, font: PDFont, fontSize: float, leading: float)
        +height(w: float) float
        +render(doc, c, x, yTop, w) void
        -lines(width: float) List~String~
    }

    class ChartBlock {
        <<Leaf>>
        -chart: JFreeChart
        -width: float
        -chartHeight: float
        +ChartBlock(chart: JFreeChart, width: float, chartHeight: float)
        +height(w: float) float
        +render(doc, c, x, yTop, w) void
    }

    class RowBlock {
        <<Composite>>
        -children: List~ReportBlock~
        -gap: float
        +RowBlock(gap: float, kids: ReportBlock...)
        +height(w: float) float
        +render(doc, c, x, yTop, w) void
        -childWidth(w: float) float
    }

    class TextWrapper {
        ~wrap(text: String, font: PDFont, fontSize: float, maxWidth: float) List~String~
    }

    ReportRenderer ..> ReportBlock : «use»
    ReportBlock <|.. TextBlock
    ReportBlock <|.. ChartBlock
    ReportBlock <|.. RowBlock
    RowBlock "1" o-- "1..*" ReportBlock : children
    TextBlock "1" *-- "1" TextWrapper

    note for ReportBlock "Component: common contract for leaves and containers.<br>render(doc: PDDocument, content: PDPageContentStream,<br>x: float, yTop: float, contentWidth: float) throws IOException"
    note for RowBlock "height() = max child height;<br>render() lays children out side by side,<br>calling each child through ReportBlock."
```

## 5. Builder: assembling the PDF report

**Director:** `PdfGenerator`. **Builder:** `ReportBuilder`, whose `build()` runs the private
construction steps in a fixed order. **Product:** the ordered `List<ReportBlock>`, which is then
handed to `ReportRenderer`.

```mermaid
---
title: Builder pattern - assembling the PDF report
---
classDiagram
    direction LR

    class PdfGenerator {
        <<Director>>
        +generate(data: TelemetryData) File
    }

    class ReportBuilder {
        <<Builder>>
        -BODY_FONT: PDFont$
        -HEADING_FONT: PDFont$
        -BODY_SIZE: float$
        -HEADING_SIZE: float$
        -BODY_LEADING: float$
        -HEADING_LEADING: float$
        +build(data: TelemetryData) List~ReportBlock~
        -heading(s: String) ReportBlock
        -text(s: String) ReportBlock
        -sessionHeader(data: TelemetryData) String
        -kpiStrip(ed: EditorData, cd: CompileData) String
        -errorTable(errors: List~String~) List~ReportBlock~
        -successRate(cd: CompileData) String
        -formatDouble(d: Double) String
        -formatDuration(ms: long) String
    }

    class ReportBlock {
        <<interface>>
    }

    class Charts {
        <<utility>>
        +activeIdleDonut(ed: EditorData)$ JFreeChart
        +compileOutcome(cd: CompileData)$ JFreeChart
        +errorBar(errors: List~String~)$ JFreeChart
        +classTimeline(log: EventLog)$ JFreeChart
    }

    class ReportRenderer {
        +render(doc: PDDocument, blocks: List~ReportBlock~) void
    }

    class TextBlock
    class ChartBlock
    class RowBlock
    class TelemetryData

    PdfGenerator ..> ReportBuilder : «create» build(data)
    PdfGenerator ..> ReportRenderer : «create» render(doc, blocks)
    ReportBuilder ..> TelemetryData : «use»
    ReportBuilder ..> Charts : «use»
    ReportBuilder ..> TextBlock : «create»
    ReportBuilder ..> ChartBlock : «create»
    ReportBuilder ..> RowBlock : «create»
    ReportBuilder ..> ReportBlock : builds product List~ReportBlock~
    ReportBlock <|.. TextBlock
    ReportBlock <|.. ChartBlock
    ReportBlock <|.. RowBlock

    note for ReportBuilder "build() runs the construction steps in order:<br>heading, session header, KPI strip, chart row,<br>error chart, timeline chart, error table."
    note for PdfGenerator "Director: asks the builder for the product,<br>then hands it to ReportRenderer."
```

## 6. Facade: TelemetryData over the telemetry subsystem

**Facade:** `TelemetryData`. **Subsystem:** `SessionMetadata`, `CompileData`, `LifecycleData`,
`InvocationData`, `EditorData`, `EventLog`/`TelemetryEvent`. **Clients:** `Fukurou`,
`JsonGenerator` and `ReportBuilder` work with one root object, and `finishSession()` hides
which sub-models need the session end time.

```mermaid
---
title: Facade pattern - TelemetryData over the telemetry subsystem
---
classDiagram
    direction TB

    class TelemetryData {
        <<Facade>>
        -compileData: CompileData
        -lifecycleData: LifecycleData
        -invocationData: InvocationData
        -editorData: EditorData
        -sessionMetadata: SessionMetadata
        -eventLog: EventLog
        +TelemetryData()
        +finishSession() void
        +updateSessionSnapshot() void
        +getCompileData() CompileData
        +getLifecycleData() LifecycleData
        +getInvocationData() InvocationData
        +getEditorData() EditorData
        +getSessionMetadata() SessionMetadata
        +getEventLog() EventLog
    }

    class SessionMetadata {
        -studentId: String
        -startTime: Instant
        -endedAtUtc: String
        -finished: boolean
        +updateSnapshot() void
        +finish() void
        +getStudentId() String
        +getStartedAtUtc() String
        +getEndedAtUtc() String
    }

    class CompileData {
        -compileCount: int
        -compileSuccess: int
        -compileFail: int
        -compileError: int
        -compileWarn: int
        -errorInfo: ArrayList~String~
        +countIncrease() void
        +successIncrease() void
        +failIncrease() void
        +errorIncrease() void
        +warnIncrease() void
        +addErrorInfo(e: String) void
    }

    class LifecycleData {
        -classCreates: int
        -classModifies: int
        -classDeletes: int
        -projectsOpened: int
        -projectsClosed: int
        -totalMethodDefinitions: int
        -knownClassesPerProject: Map~String, Set~String~~
        -classModifiedPerProject: Map~String, Integer~
        -currentProjectName: String
        -projectDir: File
        +classCreate(project: String, name: String) void
        +classModify(project: String) void
        +classDelete(project: String, name: String) void
        +isKnownClass(project: String, name: String) boolean
        +projectOpened() void
        +projectClosed() void
        +addMethodCount(n: int) void
    }

    class InvocationData {
        -invocations: int
        -runtimeExceptions: int
        -userTerminations: int
        +invocationsIncrease() void
        +runtimeExceptionsIncrease() void
        +userTerminationsIncrease() void
    }

    class EditorData {
        -pauseThresholdMs: long
        -idleThresholdMs: long
        -keystrokes: long
        -pauses: long
        -idlePeriods: long
        -totalIdleMs: long
        -editSessions: long
        -intervals: List~Long~
        -burstLengths: List~Integer~
        -currentBurst: int
        -lastKeyTime: long
        +recordKeystroke(timeMs: long) void
        +getActiveTypingMs() long
        +getKeystrokesPerMinute() Double
        +getMeanIntervalMs() Double
        +getMedianIntervalMs() Double
        +getIntervalCv() Double
        +getBurstCount() long
        +getMeanBurstLength() Double
        +getTotalDuration() long
        -closeBurst() void
    }

    class EventLog {
        -events: List~TelemetryEvent~
        +record(event: TelemetryEvent) void
        +record(target, type, project, name, detail) void
        +getEvents() List~TelemetryEvent~
    }

    class TelemetryEvent {
        -type: Type
        -target: Target
        -name: String
        -project: String
        -detail: String
        -timestamp: Instant
        +TelemetryEvent(target, type, project, name, detail)
        +getType() String
        +getTarget() String
        +getTimestamp() String
    }

    class Type["TelemetryEvent.Type"] {
        <<enumeration>>
        CREATE
        MODIFY
        DELETE
        OPEN
        CLOSE
        START
        SUCCESS
        FAIL
        ERROR
        WARNING
    }

    class Target["TelemetryEvent.Target"] {
        <<enumeration>>
        CLASS
        PROJECT
        COMPILE
        EXECUTE
    }

    class Fukurou {
        <<Client>>
    }
    class JsonGenerator {
        <<Client>>
    }
    class ReportBuilder {
        <<Client>>
    }

    Fukurou --> TelemetryData : finishSession(), updateSessionSnapshot()
    JsonGenerator ..> TelemetryData : serialises root
    ReportBuilder ..> TelemetryData : reads metrics

    TelemetryData "1" *-- "1" SessionMetadata
    TelemetryData "1" *-- "1" CompileData
    TelemetryData "1" *-- "1" LifecycleData
    TelemetryData "1" *-- "1" InvocationData
    TelemetryData "1" *-- "1" EditorData
    TelemetryData "1" *-- "1" EventLog
    EventLog "1" *-- "0..*" TelemetryEvent : events
    TelemetryEvent --> "1" Type
    TelemetryEvent --> "1" Target

    note for TelemetryData "Single entry point to the telemetry subsystem:<br>one root object for JSON serialisation and the PDF report;<br>finishSession() hides which sub-models need the end time."
```
