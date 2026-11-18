# Telemetry and Reports

## Event collection

Fukurou registers its listeners when BlueJ starts the extension. Each handler
updates its own model and appends a timestamped `TelemetryEvent` to the shared
`EventLog`. Typing is the exception: it is recorded in `EditorData` only.

| Category | Source | Recorded in | What is captured |
|---|---|---|---|
| Projects | `packageOpened`, `packageClosing` | `LifecycleData` | Projects opened and closed; the current project's name and folder. |
| Classes | `classStateChanged`, `classNameChanged`, `classRemoved` | `LifecycleData` | Class creates, modifies (including renames) and deletes, per project. |
| Methods | `BClass.getDeclaredMethods()` on each class state change | `LifecycleData` + event `detail` | Method count per class and changes to it. |
| Typing | JavaFX key events in BlueJ editor windows | `EditorData` | Keystrokes, pauses, idle periods, bursts, edit sessions, active and idle time. |
| Compilation | `CompileListener` callbacks | `CompileData` | Attempts, successes, failures, warnings, error messages with line numbers, compile time in ms. |
| Execution | `invocationFinished` | `InvocationData` | Method calls, runtime exceptions and user-terminated runs. Constructor calls are not counted. |
| Session | Extension start and finish | `SessionMetadata` | Student-ID placeholder, start and end timestamps. |

### Typing thresholds

Keystroke gaps are classified using two thresholds:

| Gap between keystrokes | Meaning |
|---|---|
| Under 2 s | Continuous typing (same burst). |
| 2 s to under 15 s | A pause. |
| 15 s or more | An idle period, which also starts a new edit session. |

Active typing time is the sum of the gaps under 15 s; idle time is the sum of
the gaps of 15 s or more.

## JSON export

`JsonGenerator` writes the whole `TelemetryData` object. The top-level keys are
`session`, `compile`, `lifecycle`, `invocations`, `editor_activity` and
`events`.

The handout asks for these values in the session metadata. In Fukurou they are
stored as follows:

| Required value | JSON location |
|---|---|
| Student ID placeholder | `session.studentId` |
| Session start and end | `session.startedAtUtc`, `session.endedAtUtc` |
| Total compilation attempts | `compile.compileCount` |
| Total session duration (active + idle typing time, in ms) | `editor_activity.total_duration` |

### Example

The output below was produced by the current code for a short session: open
project `Shapes`, create class `Circle`, type, compile once with an error, fix
it, compile successfully, then run a method. Timestamps are adjusted to show a
realistic sequence; the event list is abbreviated.

```json
{
  "session" : {
    "studentId" : "REPLACE_WITH_STUDENT_ID",
    "startedAtUtc" : "2026-11-18T14:02:11.204Z",
    "endedAtUtc" : "2026-11-18T14:09:47.880Z"
  },
  "compile" : {
    "compileCount" : 2,
    "compileSuccess" : 1,
    "compileFail" : 1,
    "compileError" : 1,
    "compileWarn" : 0,
    "errorInfo" : [ "';' expected" ]
  },
  "lifecycle" : {
    "classCreates" : 1,
    "classModifies" : 1,
    "classDeletes" : 0,
    "projectsOpened" : 1,
    "projectsClosed" : 0,
    "totalMethodDefinitions" : 2,
    "classModifiedPerProject" : { "Shapes" : 1 }
  },
  "invocations" : {
    "invocations" : 1,
    "runtimeExceptions" : 0,
    "userTerminations" : 0
  },
  "editor_activity" : {
    "pause_threshold_ms" : 2000,
    "idle_threshold_ms" : 15000,
    "keystrokes" : 10,
    "keystrokes/min" : 122.44897959183675,
    "burst_count" : 3,
    "average_burst_length" : 3.3333333333333335,
    "pauses" : 1,
    "edit_sessions" : 2,
    "idle_periods" : 1,
    "total_idle_ms" : 16000,
    "active_typing_ms" : 3920,
    "total_duration" : 19920,
    "typing_cadence(internal_cv)" : 1.7405321065817108,
    "medianIntervalMs" : 195.0,
    "meanIntervalMs" : 490.0
  },
  "events" : [ {
    "type" : "open",
    "target" : "project",
    "name" : "Shapes",
    "project" : "Shapes",
    "timestamp" : "2026-11-18T14:02:11.950Z"
  }, {
    "type" : "create",
    "target" : "class",
    "name" : "Circle",
    "project" : "Shapes",
    "timestamp" : "2026-11-18T14:02:30.412Z"
  }, {
    "type" : "error",
    "target" : "compile",
    "name" : "Circle.java",
    "detail" : "Line 12: ';' expected",
    "timestamp" : "2026-11-18T14:05:02.118Z"
  }, {
    "type" : "fail",
    "target" : "compile",
    "name" : "Circle.java",
    "detail" : "412ms",
    "timestamp" : "2026-11-18T14:05:02.140Z"
  }, {
    "type" : "success",
    "target" : "compile",
    "name" : "Circle.java",
    "detail" : "388ms",
    "timestamp" : "2026-11-18T14:06:40.731Z"
  }, {
    "type" : "modify",
    "target" : "class",
    "name" : "Circle",
    "project" : "Shapes",
    "detail" : "baseline: 2 method(s)",
    "timestamp" : "2026-11-18T14:06:40.802Z"
  }, {
    "type" : "success",
    "target" : "execute",
    "name" : "Circle",
    "timestamp" : "2026-11-18T14:07:15.336Z"
  } ]
}
```

### Event fields

| Field | Always present | Meaning |
|---|---|---|
| `type` | Yes | `create`, `modify`, `delete`, `open`, `close`, `start`, `success`, `fail`, `error` or `warning`. |
| `target` | Yes | `class`, `project`, `compile` or `execute`. |
| `name` | No | Class name, project name, or the compiled file names. |
| `project` | No | Project the event belongs to (class and project events). |
| `detail` | No | Extra information, for example compile time, an error line and message, a rename, or a method-count change. |
| `timestamp` | Yes | ISO-8601 UTC time the event was recorded. |

Fields with no value are left out of the JSON.

## PDF report

The PDF is created when BlueJ closes, or at any time from **Tools → Export
Fukurou PDF Report**. `ReportBuilder` assembles these sections in order:

1. **Header:** student ID, start and end times (UTC) and session duration.
2. **Key figures:** active typing time, idle time, keystrokes, keystrokes per
   minute, compile attempts and compile success rate.
3. **Two donut charts:** active vs. idle time, and compile outcomes (success,
   failed, errors, warnings).
4. **Compilation error frequency:** a horizontal bar chart of each distinct
   error message, most frequent first.
5. **Class event timeline:** a step chart of the number of classes over the
   session (creates add one, deletes remove one), in minutes from the first
   class event.
6. **Compilation error detail:** each distinct error message with its number of
   occurrences, or "No compilation errors recorded."

The PDF shows a summary. Detailed typing statistics (median and mean interval,
cadence, bursts) and the full event list are in the JSON file.

## Output files

| Situation | Folder |
|---|---|
| A project was opened during the session | That project's folder. |
| No project folder is known | `fukurou` in the user's home directory (created if missing). |

File names are `<project>_<session start>.json` and `.pdf`. Characters that are
not safe in file names are replaced (`:` and `.` in the timestamp become `-`).
If no project name is known, the project folder's name is used; if neither is
known, `session` is used. Because the session start time is part of the name,
each session produces its own pair of files and earlier reports are never
overwritten. See [`OutputPaths`](https://github.com/The-Objectors/Fukurou/blob/main/src/main/java/com/fukurou/report/OutputPaths.java).

## Limitations

These come from what the BlueJ Extensions API exposes. Where data is missing, it
means "not observable", not "no activity".

- **Project creation vs. opening:** BlueJ fires `packageOpened` for both, so
  Fukurou counts projects opened.
- **Project closing:** BlueJ can also fire `packageClosing` during some dialogs
  and editor transitions, so `projectsClosed` is a best-effort count.
- **Compiler error codes:** compile events give a message and line number but
  no separate error code.
- **Console output:** invocation events give the outcome (normal, exception,
  terminated) but not what the program printed.
- **Method timeline:** method-count changes appear in the event list as `detail`
  on class `modify` events. The PDF timeline plots classes, not methods.
- **Duration is typing-based:** `total_duration` and the PDF's session duration
  are worked out from keystroke gaps. Time before the first keystroke and after
  the last one is not included, and a session with no typing shows a duration
  of 0. The wall-clock length of the session is the difference between
  `startedAtUtc` and `endedAtUtc`.
- **Student ID:** the value is a fixed placeholder. It must be replaced with an
  identifier the institution permits before real use.
