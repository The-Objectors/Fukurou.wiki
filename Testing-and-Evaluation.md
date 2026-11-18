# Testing and Evaluation

## Approach

The test suite uses **JUnit 5** and runs without BlueJ. Tests are organised in
the same packages as the code they test:

| Test package | What it checks |
|---|---|
| `com.fukurou.handlers` | That BlueJ callbacks update the right counters and record the right events. |
| `com.fukurou.telemetry` | Counter behaviour, typing-metric arithmetic, session timestamps and JSON serialisation. |
| `com.fukurou.report` and `report.block` | JSON and PDF file generation, output paths, charts, report building, rendering and text wrapping. |

BlueJ event objects (`CompileEvent`, `ClassEvent`, `PackageEvent`,
`InvocationFinishedEvent`) cannot be created outside a running BlueJ, so they
are replaced with **Mockito** mocks. Everything else uses real objects: a
handler test creates a real `CompileData` and `EventLog`, sends a mocked event,
then checks both the counters and the recorded event.

These tests cover the three areas required by the handout:

| Required area | Test classes |
|---|---|
| Telemetry parser and event listeners | `CompileHandlerTest`, `LifecycleHandlerTest`, `InvocationHandlerTest` |
| JSON serialiser | `TelemetryJsonTest`, `JsonGeneratorTest` |
| Report data aggregators | `EditorDataTest`, `CompileDataTest`, `InvocationDataTest`, `LifecycleDataTest`, `SessionMetadataTest`, `ReportBuilderTest` |

## Running the tests

From the project root, after completing the setup steps on [[Home]]:

```powershell
mvn test
```

Maven prints a summary for each test class and a final total. JaCoCo then
writes a coverage report to:

```text
target/site/jacoco/index.html
```

Open it in a browser to see coverage by package and class; click a class to
see which lines were and were not run.

## Results

Measured on 18 November 2026 at commit `a7a1d0d`:

- **72 tests, 0 failures, 0 errors.**
- **Line coverage: 82%** (591 of 721 lines).
- **Instruction coverage: 81.6%.**
- **Branch coverage: 67%.**

| Package | Line coverage |
|---|---|
| `com.fukurou.telemetry` | 98% (204 / 208) |
| `com.fukurou.report.block` | 98% (96 / 98) |
| `com.fukurou.report` | 84% (171 / 203) |
| `com.fukurou.handlers` | 71% (120 / 168) |
| `com.fukurou` | 0% (0 / 44) |

The uncovered code is the code that only runs inside BlueJ's user interface:

- `Fukurou`, the extension entry point that BlueJ starts.
- `EditorActivityHandler`, which needs live JavaFX windows.
- `PdfExportMenuGenerator`, the Tools menu item.

These parts are checked manually in BlueJ and shown working in the demo video.

> JaCoCo 0.8.5 prints warnings about BlueJ classes compiled for a newer Java
> version (class file version 65). The tests and the coverage report are still
> produced correctly.

## Test classes

| Test class | Tests | What is verified |
|---|---:|---|
| `CompileHandlerTest` | 6 | Each compile callback updates the right counter; elapsed time is logged on success and failure; error messages and line numbers are stored; a blank error message is replaced with a placeholder. |
| `LifecycleHandlerTest` | 4 | The first class event is a create and later ones are modifies; method-count baseline and changes are logged; renames and removals; project open and close; the `"unknown"` project fallback. |
| `InvocationHandlerTest` | 5 | Normal, exception and terminated exits; constructor calls are not counted; an error reading the result does not stop the outcome being recorded. |
| `EditorDataTest` | 13 | Default and custom thresholds; invalid thresholds are rejected; keystroke counts, pauses, idle periods and sessions; active and idle totals; cadence (CV), burst metrics, and median with odd and even interval counts. |
| `LifecycleDataTest` | 11 | Create, modify and delete counting; known-class tracking per project; deleting from an unknown project; null project names; method counts; project open and close counts. |
| `SessionMetadataTest` | 7 | Placeholder student ID; start time set on creation; end time empty until a snapshot; `finish()` fixes the end time permanently. |
| `InvocationDataTest` | 5 | Exceptions and terminations also increase the invocation total; mixed outcomes give consistent totals. |
| `CompileDataTest` | 3 | Counters start at zero and increase independently; error messages are kept in order. |
| `TelemetryJsonTest` | 1 | `TelemetryData` serialises to JSON with the expected structure. |
| `JsonGeneratorTest` | 1 | A valid, parseable JSON file is written. |
| `OutputPathsTest` | 5 | File names have no characters that are unsafe on Windows; fallback to the folder name or `session`; JSON and PDF are written to the project folder. |
| `PdfGeneratorTest` | 1 | A PDF with at least one page is written for a populated session. |
| `ReportBuilderTest` | 1 | The report is built from session data. |
| `ReportRendererTest` | 1 | A block taller than the printable page is rejected with an `IOException`. |
| `ChartsTest` | 4 | Every chart can be built from empty data without errors. |
| `TextWrapperTest` | 4 | Wrapping at the page width, splitting over-long words, keeping blank lines, and replacing characters the PDF font cannot draw. |
| **Total** | **72** | |

## Demo video

**Demo video:** *link to be added once the video is uploaded to YouTube.*

The video shows Fukurou in three kinds of BlueJ session:

1. **Fully correct:** code that compiles and runs first time.
2. **Partially correct:** code with some compile errors that are then fixed.
3. **Completely incorrect:** code that repeatedly fails to compile or throws
   runtime exceptions.

For each one, the video shows the JSON file and PDF report produced, and how
they differ. It also shows `mvn test` running and the JaCoCo coverage report.

## Evaluation scope

- **Automated tests** cover handler logic, model calculations, JSON
  serialisation, report construction and output paths.
- **Manual testing in BlueJ** covers the behaviour that needs the live IDE:
  - the extension loading,
  - keystroke capture in editor windows,
  - the Tools menu export,
  - export on shutdown.

  That behaviour is demonstrated in the video.
