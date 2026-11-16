# Telemetry and Reports

## Event collection

Fukurou registers its listeners during extension startup. The handlers
update their category-specific data objects and append timestamped
`TelemetryEvent` instances to the shared `EventLog`.

- **Project and package lifecycle:** `packageOpened` and `packageClosing`
  callbacks are handled by `LifecycleHandler` and counted in
  `LifecycleData`. BlueJ fires `packageOpened` for both new-project and
  open-existing-project actions, so the counter tracks "projects opened"
  rather than distinguishing creation from opening.
- **Class lifecycle:** `classStateChanged`, `classNameChanged`, and
  `classRemoved` callbacks are handled by `LifecycleHandler`. The first
  event for an unseen class name in a project is logged as `create`;
  subsequent events are logged as `modify`. Method counts are captured at
  each class state change via `BClass.getDeclaredMethods()` and recorded
  as a `detail` string on the class-modify event.
- **Editor activity:** `EditorActivityHandler` observes keystrokes in
  BlueJ editor windows. `EditorData` derives inter-key intervals, pauses,
  idle gaps, and edit sessions. Only non-modifier, non-navigation,
  non-function key presses inside a BlueJ editor window count as editing
  keystrokes.
- **Compilation:** `CompileHandler` and `CompileData` record compile
  start, success, failure, error message and line, and warning callbacks.
  Elapsed times are recorded in milliseconds.
- **Invocation:** `InvocationHandler` and `InvocationData` record normal
  exit, exception exit, and user-terminated outcomes.

`TelemetryEvent` stores a lower-case event type and target, an optional
name, project, and detail, and an ISO-8601 timestamp. The event log is
serialized as an ordered array.

## JSON export

`TelemetryData` is the root object written by `JsonGenerator`. It groups
session metadata, compile metrics, lifecycle metrics, invocation metrics,
editor-activity metrics, and the event list.

The session metadata contains a student-ID placeholder plus start and end
timestamps. Replace the placeholder with an identifier the team is
authorized to include. Compilation attempts are present in the compile
metrics.

Example shape (values abbreviated):

```json
{
  "session": {
    "studentId": "REPLACE_WITH_STUDENT_ID",
    "startedAtUtc": "2026-11-09T15:29:27Z",
    "endedAtUtc": "2026-11-09T15:30:41Z",
    "totalCompilationAttempts": 7,
    "totalDuration": 74074,
    "activeTimeMillis": 74058,
    "idleTimeMillis": 16
  },
  "compile": {
    "compileCount": 7,
    "compileSuccess": 6,
    "compileFail": 1,
    "compileError": 1,
    "compileWarn": 0,
    "errorInfo": ["class, interface, enum, or record expected"]
  },
  "lifecycle": {
    "classCreates": 1,
    "classModifies": 9,
    "classDeletes": 1,
    "projectsOpened": 1,
    "projectsClosed": 1,
    "totalMethodDefinitions": 1,
    "classModifiedPerProject": { "resterraunt": 9 }
  },
  "invocations": { "invocations": 0, "runtimeExceptions": 0, "userTerminations": 0 },
  "editor_activity": { "keystrokes": 9, "pauses": 3, "idlePeriods": 0 },
  "events": [
    {
      "type": "create",
      "target": "class",
      "name": "FireStick",
      "project": "resterraunt",
      "timestamp": "2026-11-09T15:29:46.961979800Z"
    }
  ]
}
```

## PDF report

The report is assembled from a session snapshot at extension termination or
on manual export via **Tools → Export Fukurou PDF Report**. It currently
presents:

- Session identifiers, start and end timestamps, and total duration.
- Active typing and idle-time summaries.
- Keystroke metrics: keystrokes per minute, mean and median inter-key
  interval, interval coefficient of variation, burst count, and mean
  burst length.
- Compile attempts and success rate.
- A cumulative class creation and deletion timeline (class events,
  ordered by timestamp, tagged with project).
- Compilation-error frequency breakdown: each distinct error message is
  listed with its occurrence count.
- Chart visualisations of compile success versus failure and error
  frequency.

## Output files

The output directory is the active BlueJ project directory when available;
otherwise it is the `fukurou` folder under the user's home directory. Each
file name includes a sanitised project-name label and the session start
timestamp so that multiple sessions produce separate files rather than
overwriting one another. See `report.OutputPaths` for the exact
path-selection rules.

## Interpretation and limitations

- The observed project lifecycle is opening and closing, not project
  creation or deletion. BlueJ fires the same `packageOpened` event for
  both actions.
- BlueJ's `packageClosing` event also fires during editor transitions and
  dialog interactions, so the `projectsClosed` counter is a best-effort
  signal rather than a strict match for real project closes.
- Compile events provide messages and line numbers. A separate compiler
  error-code field is not exposed by the current public event interface.
- Invocation events record outcome categories (normal exit, exception
  exit, user termination) but do not capture console output summaries.
- Method counts are captured as `detail` strings on class-modify events
  and appear in the event timeline. They are not plotted as a separate
  PDF timeline.
- Editor active and idle timing is derived from keypress intervals and
  configured pause/idle thresholds. It is not a wall-clock measure of
  total session time — a session with long reading gaps and no keystrokes
  will appear almost entirely "active" because the gap between events is
  short relative to the active-gap threshold.

These limitations will remain explicit in the final report and demo
narration, it will reassure readers that unobserved data is not zero
activity.