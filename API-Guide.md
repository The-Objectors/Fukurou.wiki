# API Guide

This page describes Fukurou's packages and the public behaviour of each class.
Full JavaDoc is written in the source; see [Generating the JavaDoc](#generating-the-javadoc).
For diagrams of how the classes relate, see [[Class Diagrams]].

## Generating the JavaDoc

```powershell
mvn javadoc:javadoc
```

The HTML documentation is written to `target/reports/apidocs/index.html`.

## Package layout

| Package | Classes | Responsibility |
|---|---|---|
| `com.fukurou` | [`Fukurou`][Fukurou] | Extension entry point: registers listeners, exports on shutdown. |
| `com.fukurou.handlers` | [`CompileHandler`][CompileHandler], [`LifecycleHandler`][LifecycleHandler], [`InvocationHandler`][InvocationHandler], [`EditorActivityHandler`][EditorActivityHandler] | Turn BlueJ and JavaFX callbacks into telemetry updates. |
| `com.fukurou.telemetry` | [`TelemetryData`][TelemetryData], [`SessionMetadata`][SessionMetadata], [`CompileData`][CompileData], [`LifecycleData`][LifecycleData], [`InvocationData`][InvocationData], [`EditorData`][EditorData], [`EventLog`][EventLog], [`TelemetryEvent`][TelemetryEvent] | Hold session counters, derived metrics and the timestamped event log. |
| `com.fukurou.report` | [`Generator`][Generator], [`JsonGenerator`][JsonGenerator], [`PdfGenerator`][PdfGenerator], [`ReportBuilder`][ReportBuilder], [`ReportRenderer`][ReportRenderer], [`Charts`][Charts], [`OutputPaths`][OutputPaths], [`PdfExportMenuGenerator`][PdfExportMenuGenerator] | Produce the JSON file and the PDF report. |
| `com.fukurou.report.block` | [`ReportBlock`][ReportBlock], [`TextBlock`][TextBlock], [`ChartBlock`][ChartBlock], [`RowBlock`][RowBlock], [`TextWrapper`][TextWrapper] | Layout elements that make up a PDF page. |

## `com.fukurou`

### `Fukurou`

Extends BlueJ's `Extension`. It creates one `TelemetryData` and passes each
handler the parts of it that the handler updates.

| Method | Behaviour |
|---|---|
| `startup(BlueJ bluej)` | Registers `LifecycleHandler` as package and class listener, `CompileHandler` as compile listener and `InvocationHandler` as invocation listener; starts `EditorActivityHandler`; installs the **Tools → Export Fukurou PDF Report** menu item. |
| `terminate()` | Calls `TelemetryData.finishSession()`, writes the JSON file, then writes the PDF report. A JSON failure is logged and does not stop the PDF export. |
| `isCompatible()` | Returns `true` when the BlueJ Extensions API major version is 3 or higher. |
| `getName()`, `getVersion()`, `getDescription()`, `getURL()` | Identify the extension in **Help → Installed Extensions**. |

## `com.fukurou.handlers`

Each handler receives its telemetry model, and where relevant the shared
`EventLog`, through its constructor. On each callback it updates the model and
records a `TelemetryEvent`.

### `CompileHandler`

Implements `CompileListener`.

| Callback | Effect on `CompileData` | Event recorded |
|---|---|---|
| `compileStarted` | `countIncrease()`; stores the start time | `compile / start`, file names |
| `compileSucceeded` | `successIncrease()` | `compile / success`, elapsed time in ms |
| `compileFailed` | `failIncrease()` | `compile / fail`, elapsed time in ms |
| `compileError` | `errorIncrease()`; `addErrorInfo(message)` (trimmed, or `"(no error message)"` if blank) | `compile / error`, `"Line N: message"` |
| `compileWarning` | `warnIncrease()` | `compile / warning`, message |

File names from `CompileEvent.getFiles()` are stored comma-separated in the
event's `name` field.

### `LifecycleHandler`

Implements `ClassListener` and `PackageListener`.

| Callback | Behaviour |
|---|---|
| `classStateChanged` | The first event for a class not yet seen in the project is logged as `class / create`; later events are `class / modify`. It then compares the class's `getDeclaredMethods()` count with the previous count and logs the change (`baseline: N method(s)`, `+ N method(s)` or `- N method(s)`) in the event's `detail`. |
| `classNameChanged` | Counts a modification and logs `class / modify` with `renamed from <old name>`. |
| `classRemoved` | Calls `LifecycleData.classDelete` and logs `class / delete`. |
| `packageOpened` | Stores the project name and folder (used later for output paths), counts the open and logs `project / open`. |
| `packageClosing` | Clears the current project, counts the close and logs `project / close`. |

When no project name is stored yet, the private `resolveProject` method reads
it from the event's class. If that throws `ProjectNotOpenException` or
`PackageNotFoundException`, the project is recorded as `"unknown"`.

### `InvocationHandler`

Implements `InvocationFinishedListener`. `invocationFinished` classifies the
outcome:

| Outcome | Effect on `InvocationData` | Event recorded |
|---|---|---|
| `NORMAL_EXIT` | `invocationsIncrease()`, unless the result is a `BObject` (a constructor call, which is not counted) | `execute / success` |
| `EXCEPTION_EXIT` | `runtimeExceptionsIncrease()`, which also increases the invocation total | `execute / fail` |
| `TERMINATED_EXIT` | `userTerminationsIncrease()`, which also increases the invocation total | `execute / fail` |

If reading the invocation result throws, the result is treated as `null` so the
outcome is still recorded.

### `EditorActivityHandler`

Not a BlueJ listener: it observes JavaFX key events directly. `start()` runs on
the JavaFX thread and attaches `KEY_PRESSED` and `KEY_RELEASED` filters to every
open `Window` and to every window opened later. A key press is passed to
`EditorData.recordKeystroke` only if:

- it is not a key that is already held down (auto-repeat is ignored),
- it is not a modifier, navigation or function key,
- the shortcut modifier (Ctrl) is not held, and
- the event target belongs to the BlueJ editor (`bluej.editor` classes).

## `com.fukurou.telemetry`

| Class | Purpose |
|---|---|
| `TelemetryData` | Root object that owns every model below. `finishSession()` fixes the session end time; `updateSessionSnapshot()` updates it for a mid-session export. Serialised with the keys `session`, `compile`, `lifecycle`, `invocations`, `editor_activity`, `events`. |
| `SessionMetadata` | Student-ID placeholder, start time (set on creation) and end time. After `finish()`, later snapshots no longer change the end time. |
| `CompileData` | Compile counters (`compileCount`, `compileSuccess`, `compileFail`, `compileError`, `compileWarn`) and the list of error messages, `errorInfo`. |
| `LifecycleData` | Class create, modify and delete counts; projects opened and closed; total method definitions; modifications per project; the set of known classes per project; the current project's name and folder. |
| `InvocationData` | Invocation total, runtime exceptions and user terminations. |
| `EditorData` | Typing metrics derived from keystroke times. See below. |
| `EventLog` | Thread-safe list of `TelemetryEvent`s shared by the handlers. `record(...)` appends; `getEvents()` returns a copy. |
| `TelemetryEvent` | One event: `target` (`class`, `project`, `compile`, `execute`), `type` (`create`, `modify`, `delete`, `open`, `close`, `start`, `success`, `fail`, `error`, `warning`), optional `name`, `project` and `detail`, and an ISO-8601 `timestamp`. |

### How `EditorData` classifies typing

Each gap between two keystrokes is compared with two thresholds (defaults:
pause 2 000 ms, idle 15 000 ms):

| Gap | Classification |
|---|---|
| Less than 2 s | Part of the current typing burst. |
| 2 s up to 15 s | A **pause**: ends the burst. |
| 15 s or more | An **idle period**: ends the burst, starts a new edit session and is added to idle time. |

Active typing time is the sum of all gaps under 15 s. Total duration is active
time plus idle time. Keystrokes per minute, mean and median interval, the
coefficient of variation (cadence) and burst statistics are all calculated from
the gaps under 15 s. Getters that return `Double` return `null` when there is
not yet enough data.

## `com.fukurou.report`

| Class | Purpose |
|---|---|
| `Generator` | Interface: `File generate(TelemetryData data) throws IOException`. Returns the file written. |
| `JsonGenerator` | Writes `TelemetryData` as pretty-printed JSON with Jackson. |
| `PdfGenerator` | Asks `ReportBuilder` for the report's blocks, has `ReportRenderer` draw them into a PDFBox document, and saves it. |
| `ReportBuilder` | `build(TelemetryData)` returns the report as an ordered `List<ReportBlock>`: title, session details, key figures, two summary charts, the error-frequency chart, the class timeline and the error table. |
| `ReportRenderer` | `render(PDDocument, List<ReportBlock>)` draws the blocks top to bottom on US Letter pages, starting a new page when a block does not fit. Throws `IOException` if one block is taller than a page. |
| `Charts` | Static methods that build JFreeChart charts: `activeIdleDonut`, `compileOutcome`, `errorBar`, `classTimeline`. |
| `OutputPaths` | Package-private. Chooses the output folder (the project folder, or `~/fukurou` as a fallback) and builds a file-system-safe name from the project name and session start time. |
| `PdfExportMenuGenerator` | Extends BlueJ's `MenuGenerator`; adds **Export Fukurou PDF Report** to the Tools menu and runs the export action it was given. |

## `com.fukurou.report.block`

| Class | Purpose |
|---|---|
| `ReportBlock` | Interface for anything placed on a page: `height(contentWidth)` and `render(doc, content, x, yTop, contentWidth)`. |
| `TextBlock` | Wrapped text in a given font, size and line spacing. Caches the wrapped lines for the last width used. |
| `ChartBlock` | A JFreeChart chart drawn as an image at a fixed size. |
| `RowBlock` | Places child blocks side by side with a gap; its height is the tallest child's. |
| `TextWrapper` | Package-private. Splits text into lines that fit a width, breaks words that are too long, and replaces characters the PDF font cannot draw. |

[Fukurou]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/Fukurou.java
[CompileHandler]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/handlers/CompileHandler.java
[LifecycleHandler]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/handlers/LifecycleHandler.java
[InvocationHandler]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/handlers/InvocationHandler.java
[EditorActivityHandler]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/handlers/EditorActivityHandler.java
[TelemetryData]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/telemetry/TelemetryData.java
[SessionMetadata]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/telemetry/SessionMetadata.java
[CompileData]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/telemetry/CompileData.java
[LifecycleData]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/telemetry/LifecycleData.java
[InvocationData]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/telemetry/InvocationData.java
[EditorData]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/telemetry/EditorData.java
[EventLog]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/telemetry/EventLog.java
[TelemetryEvent]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/telemetry/TelemetryEvent.java
[Generator]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/Generator.java
[JsonGenerator]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/JsonGenerator.java
[PdfGenerator]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/PdfGenerator.java
[ReportBuilder]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/ReportBuilder.java
[ReportRenderer]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/ReportRenderer.java
[Charts]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/Charts.java
[OutputPaths]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/OutputPaths.java
[PdfExportMenuGenerator]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/PdfExportMenuGenerator.java
[ReportBlock]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/block/ReportBlock.java
[TextBlock]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/block/TextBlock.java
[ChartBlock]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/block/ChartBlock.java
[RowBlock]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/block/RowBlock.java
[TextWrapper]: https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/block/TextWrapper.java