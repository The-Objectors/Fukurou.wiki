# Fukurou (梟)

Fukurou is a BlueJ extension that records a student's programming session and
exports usage metrics as a JSON data file and a PDF report. The name comes from
the Japanese word 梟, meaning owl: Fukurou always keeps an eye on the user.

Developed for the COMP3607 Object Oriented Programming II group project
(2026/2027 Semester 1).

## Wiki pages

- [[Home]]: purpose, team, scope, setup and usage.
- [[Architecture and Design]]: system overview, design patterns with code
  snippets, and SOLID principles.
- [[Class Diagrams]]: the overall UML class diagram and one diagram per design
  pattern.
- [[API Guide]]: packages, classes and public methods, with links to the source
  and instructions for generating the JavaDoc.
- [[Telemetry and Reports]]: what is collected, the JSON schema, the PDF report
  and known limitations.
- [[Testing and Evaluation]]: the JUnit 5 test suite, coverage and the demo
  video.

## Project purpose

Fukurou observes coding activity during a BlueJ session, aggregates it into
telemetry, and produces a JSON data file and a PDF report. The data summarises
how a student worked (typing, compiling, running and changing classes); it is
not a grader and does not judge whether a submission is correct.

## Team

| Member | Role | Main contributions |
|---|---|---|
| **Cody Deonarine** | Project lead and integration | `CompileHandler`, `InvocationHandler`, `EditorActivityHandler` and `EditorData`; the shared `EventLog`; JSON export with Jackson; the refactor of the PDF pipeline into the Builder and Composite patterns; package restructure; telemetry model unit tests; JaCoCo and JavaDoc setup. |
| **Hovan Thomas** | PDF report and export | The original PDF report generator (PDFBox); the Tools menu item for manual PDF export; the `Generator` Strategy refactor; tests for charts, `JsonGenerator`, `PdfGenerator`, `ReportBuilder` and `TextWrapper`. |
| **Andy Lin** | Lifecycle telemetry | `LifecycleHandler` and `LifecycleData`: class create/modify/delete tracking, project open/close events and method-definition capture; `InvocationData` changes; handler tests; JavaDoc for the telemetry package. |

## Scope

### Fukurou records

- **Class lifecycle:** class creation, modification, renaming and deletion
  (`ClassListener`).
- **Projects:** project open and close events, and class modifications per
  project (`PackageListener`).
- **Method definitions:** the number of declared methods per class, captured at
  each class state change with `BClass.getDeclaredMethods()`.
- **Editor activity:** keystrokes inside BlueJ editor windows, inter-key
  intervals, pauses, idle periods, typing bursts and edit sessions.
- **Compilation:** compile attempts, successes, failures, warnings, and error
  messages with line numbers.
- **Execution:** method invocations, runtime exceptions and user-terminated
  runs.
- **Session metadata:** a student-ID placeholder and session start and end
  timestamps.

All of this is exported as JSON and summarised in a PDF report, on demand from
the Tools menu and automatically when BlueJ closes.

### Fukurou does not

- Distinguish creating a project from opening one (BlueJ reports both the same
  way).
- Record compiler error codes (BlueJ provides messages and line numbers only).
- Capture console output from program runs.
- Assess whether code is correct.

The reasons for each limit are explained in
[Telemetry and Reports](Telemetry-and-Reports#limitations).

## Setup

### Requirements

- **BlueJ 5 or later**, which provides Extensions API version 3 or later.
- **A JDK** to build with. The project compiles to Java 8 bytecode, so any
  current JDK works.
- **Maven 3**.

### 1. Get the code

```powershell
git clone https://github.com/The-Objectors/Fukurou.git
cd Fukurou
```

### 2. Install the BlueJ API into your local Maven repository

The BlueJ API is a `provided` dependency, so Maven must be told where to find
it. A copy of `bluej.jar` is included in the repository's `lib` folder. From
the project root, run:

```powershell
mvn install:install-file -Dfile="lib/bluej.jar" "-DgroupId=org.bluej" -DartifactId=bluej "-Dversion=1.0" -Dpackaging=jar
```

The quotes around `-DgroupId` and `-Dversion` are required in PowerShell. In
Bash or Command Prompt they can be left out.

### 3. Build the extension

```powershell
mvn package
```

This compiles the code, runs the test suite and writes the extension JAR to
`target/fukurou-1.0.jar`. To build without running the tests, add
`-DskipTests`.

### 4. Install the extension in BlueJ

Copy `target/fukurou-1.0.jar` into one of BlueJ's extension folders:

- **For your user only (Windows):** `%USERPROFILE%\bluej\extensions2`
- **For all users:** `<BlueJ install folder>\lib\extensions2`

Then restart BlueJ.

### 5. Check that it loaded

In BlueJ, open **Help → Installed Extensions**. Fukurou should be listed as
version 1.0.0 with the description "Collect usage metrics from users."

## Usage

1. Open or create a project in BlueJ and work normally: write classes, compile
   and run methods.
2. To export a report at any time, choose **Tools → Export Fukurou PDF
   Report**. A dialog shows where the PDF was saved.
3. When you close BlueJ, Fukurou automatically writes both the JSON file and
   the PDF report.

Files are saved in the open project's folder. If no project folder is known,
they are saved in a `fukurou` folder in your home directory. Each file name
combines the project name and the session start time, for example
`Shapes_2026-11-18T04-48-38-972918600Z.pdf`, so every session gets its own
files.

## Troubleshooting

| Problem | Fix |
|---|---|
| Maven cannot resolve `org.bluej:bluej:1.0` | Run step 2 again from the project root. In PowerShell, check that `-DgroupId` and `-Dversion` are quoted. |
| Fukurou is missing from **Help → Installed Extensions** | Check the JAR is in an `extensions2` folder (not `extensions`) and restart BlueJ. |
| No **Export Fukurou PDF Report** item in the Tools menu | Open a project first; the menu item is attached to a project's Tools menu. |
| Files are not in the project folder | No project was open when the file was written, so the fallback `fukurou` folder in your home directory was used. |