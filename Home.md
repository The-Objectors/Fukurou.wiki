# Fukurou(梟）

Fukurou is a BlueJ extension that collects programming session data; outputting
usage metric summaries in JSON and PDF formats. The name, Fukurou comes from 
the Japanese word 梟, meaning owl; Fukurou always keeps an eye on the user!

Developed for the COMP3607 Object Oriented Programming II group project 
(2026/2027 Semester 1).

## Wiki pages

- [Home] — project overview, team, scope, setup, usage, testing.
- [API Guide] — architecture, design patterns, SOLID
  principles, event handlers, telemetry model, and report API.

## Project purpose

Fukurou observes selected student coding activity during a BlueJ session,
aggregates telemetry, and produces JSON data and a PDF report. The plugin is
intended for use alongside BlueJ during programming activities. The exported
data is a summary of observed editor and development events; it is not a
source-code grader and does not determine whether a student submission is
correct.

## Team

- **Cody Deonarine** — Project lead. Coordinates the overall design and
  integration across handlers, telemetry models, and report generators.
- **Hovan Thomas** — PDF report generator and report pipeline.
- **Andy Lin** — Lifecycle telemetry: class and project event handlers,
  method-definition capture via BlueJ's reflection API, and lifecycle JSON
  output.

## Scope objectives

Within BlueJ, Fukurou records:

- Class lifecycle changes (creation, modification, deletion) via the
  `ClassListener` API.
- Project open/close events and per-project class modification counts.
- Method definitions observed at each class state change via
  `BClass.getDeclaredMethods()`.
- Keyboard activity in BlueJ editor windows: keystroke count, inter-key
  intervals, pause counts, idle periods, and edit-session metrics.
- Compilation outcomes including messages and line numbers when available.
- Method invocation outcomes (normal exit, exception exit, user
  termination).
- Session metadata: start/end timestamps, total duration, estimated
  active and idle time.

The collected session data is exported as JSON and formatted into a PDF
summary, both available on demand and on extension termination.

### Boundaries and limitations

The extension records events available through the BlueJ Extensions API and
the JavaFX editor-window input filters it uses. It does not claim to observe
every action in the IDE.

- **Project creation vs. opening.** BlueJ does not expose distinct
  project-creation and project-opening events; both fire `packageOpened`.
  Fukurou therefore counts "projects opened" rather than distinguishing
  creation from opening.
- **Project closure frequency.** BlueJ also fires `packageClosing` in cases
  other than a true project close (editor transitions, dialogs). The
  `projectsClosed` counter is a best-effort signal, not a strict match for
  actual project closes.
- **Compilation error codes.** Compile events include messages and line
  numbers, but the public event interface does not provide a separate
  compiler error-code field.
- **Console output.** Invocation events record outcomes, not console output
  summaries.
- **Method timeline.** Method definitions are captured at each class state
  change and appear in the event timeline as class-modify events with
  method counts in the `detail` field. They are not plotted as a separate
  PDF timeline.
- **Editor timing.** Active and idle time are derived from keypress
  intervals and configured pause/idle thresholds, not from wall-clock
  session duration.

## Setup and Usage

### Requirements

- BlueJ with the Extensions API.
- A JDK compatible with the installed BlueJ release. The BlueJ extension
  guide recommends aligning the development JDK with the JDK used by
  BlueJ.
- Maven.

The Maven project compiles for Java 8 bytecode. The BlueJ dependency is marked `provided`, so Maven needs the BlueJ API JAR installed in the local Maven repository before building on a new machine.

### Install the BlueJ API dependency

Find `bluej.jar` in the BlueJ installation directory and install it using PowerShell. 
Replace the example path with the actual path on your computer:

```powershell
mvn install:install-file -Dfile="lib/bluej.jar" -DgroupId=org.bluej -DartifactId=bluej -Dversion=1.0 -Dpackaging=jar
