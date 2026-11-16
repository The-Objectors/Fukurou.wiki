# API Guide

This page summarises the extension's main classes by role. JavaDoc for each
public class and method is written directly in the source.

## Package layout

All classes live in `com.fukurou`. Classes are grouped by role:

- **Extension entry point:** `Fukurou`.
- **Event handlers:** `CompileHandler`, `LifecycleHandler`,
  `InvocationHandler`, `EditorActivityHandler`.
- **Telemetry models:** `TelemetryData`, `EventLog`, `TelemetryEvent`,
  `CompileData`, `LifecycleData`, `InvocationData`, `EditorData`,
  `SessionMetadata`.
- **Report generators:** `Generator` (interface), `JsonGenerator`,
  `PdfGenerator`.
- **UI integration:** `PdfExportMenuGenerator`.

## Extension entry point

[`Fukurou`](https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/Fukurou.java)
extends BlueJ's `Extension`.

- `startup(BlueJ)` registers the compile, class, package, and invocation
  listeners, starts `EditorActivityHandler` on the JavaFX thread, and
  registers the PDF export menu item.
- `terminate()` finalizes session metadata via
  `TelemetryData.finishSession()` and generates JSON and PDF output.
- `isCompatible()` checks the BlueJ Extensions API major version.

## Event handlers

Handlers translate BlueJ callbacks into updates of the telemetry models
and the shared `EventLog`. Each handler receives its data model and the
event log through its constructor. On each BlueJ callback, the handler
updates the relevant model and records a `TelemetryEvent`.

### `CompileHandler`

Implements `bluej.extensions2.event.CompileListener`. Callbacks are
`compileStarted`, `compileSucceeded`, `compileFailed`, `compileError`,
and `compileWarning`.

- `compileStarted` increments `compileCount` and stores the start time.
- `compileSucceeded` / `compileFailed` increment the success or failure
  counter and record the elapsed milliseconds against the start time.
- `compileError` increments `compileError`, appends the trimmed error
  message to `errorInfo`, and records a timeline event with the line
  number.
- `compileWarning` increments `compileWarn` and records the warning.
- Files from `CompileEvent.getFiles()` are recorded as comma-separated
  names on the compile event.

### `LifecycleHandler`

Implements `ClassListener` and `PackageListener`. Callbacks are
`classStateChanged`, `classNameChanged`, `classRemoved`, `packageOpened`,
and `packageClosing`.

- **Class creation vs. modification.** Tracked per project: the first
  event for an unseen class name in a project is logged as `create`;
  subsequent events are `modify`. `knownClassesPerProject` in
  `LifecycleData` backs this check.
- **Project resolution.** `resolveProject()` retries
  `event.getBClass().getPackage().getProject().getName()` when
  `currentProjectName` is null. If `ProjectNotOpenException` or
  `PackageNotFoundException` is thrown, the event fired with no project
  open and `"unknown"` is recorded.
- **Method definitions.** `BClass.getDeclaredMethods()` runs on each
  class state change. The count is compared with the previous count for
  that class, and any increase or decrease is logged as a `modify` event
  with the delta in the `detail` field.

### `InvocationHandler`

Implements `InvocationFinishedListener`. `invocationFinished` classifies
the outcome:

- `NORMAL_EXIT` increments `invocations` unless the result is a `BObject`
  (a constructor call, not a method run).
- `EXCEPTION_EXIT` increments both `invocations` and `runtimeExceptions`.
- `TERMINATED_EXIT` increments both `invocations` and
  `userTerminations`.

### `EditorActivityHandler`

`start()` attaches `KEY_PRESSED` / `KEY_RELEASED` event filters to every
BlueJ `Window`, and to any window opened during the session, on the
JavaFX thread. A keystroke is counted as an editing keystroke only if:

- the key is not a modifier, navigation, or function key, and
- the shortcut modifier is not held, and
- the event target is inside the BlueJ editor (`bluej.editor`).

Interval and burst calculations are delegated to `EditorData`.

## Telemetry model

- `TelemetryData`: the root object passed to both generators. It groups
  the session metadata, the four category models, and the event log.
  `finishSession()` records the session end time. Serialized as one JSON
  object with keys `session`, `compile`, `lifecycle`, `invocations`,
  `editor_activity`, and `events`.
- `TelemetryEvent`: one timestamped event with a target (`CLASS`,
  `PROJECT`, `COMPILE`, `EXECUTE`), a type (`CREATE`, `MODIFY`, `DELETE`,
  `OPEN`, `CLOSE`, `START`, `SUCCESS`, `FAIL`, `ERROR`, `WARNING`), an
  optional name, project, and detail. Timestamps are ISO-8601 strings.
- `EventLog`: synchronized `ArrayList<TelemetryEvent>` shared by all
  handlers. `getEvents()` returns a defensive copy.
- `CompileData`, `LifecycleData`, `InvocationData`, `EditorData`:
  category counters and derived measures. Getters that return `null` mean
  "metric not yet computable".
- `SessionMetadata`: student-ID placeholder and session timestamps.
  Active time is the sum of gaps between events, capped at 5 minutes per
  gap. Idle time is total minus active.

## Report API

`Generator` defines the report-generation contract:
`generate(TelemetryData) throws IOException`. Two implementations:

- `JsonGenerator`: serializes the `TelemetryData` root with Jackson to a
  `.json` file. Directory and filename are chosen inline.
- `PdfGenerator`: builds a PDF using PDFBox. Report text is produced by
  the private `createReportLines(TelemetryData)` method; page layout is
  handled inside `generate()`.

`PdfExportMenuGenerator` extends BlueJ's `MenuGenerator` and binds a
`Runnable` export action to the **Tools → Export Fukurou PDF Report** menu
item.