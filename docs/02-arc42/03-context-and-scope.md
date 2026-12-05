# 3. Context and Scope

This section shows who uses the repository and what it talks to. The diagram is [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Business context

RedApple is used to study and to prepare for programming contests. A reader opens a folder, reads a snippet and compiles it. The repository stores no user data and runs no transactions.

| Actor | What it sends to the repository | What it gets back |
|-------|---------------------------------|-------------------|
| Learner | Reads files and types test input at the console. | Program output on the console. |
| Maintainer | Adds and edits files, and commits them. | The repository history. |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Console | Text on standard input and output | Every program. See [ADR-0005](../04-adr/0005-console-input-and-output.md). |
| C++ compiler | `g++ -std=c++17` (README) or `clang++` (editor task) | Command line or VS Code build task. |
| VS Code | JSON settings (`tasks.json`, `launch.json`, `tsconfig.json`) | Editor folder `HTML CSS and JS/.vscode/`. |
| git | Repository files | Maintainer's local clone. |

## Scope

In scope: the C++ snippets, the test harness, the editor configuration, the web and Pandas folders, and the documentation under `docs/`.

Out of scope: the content of the reference PDFs and certificate images, which are kept as files and not parsed. Hosting is not described in the repository.

Not applicable: no network or database interface exists, and no user accounts exist.

**Evidence:** `README.md`, `tests/contest_book_tests.cpp`, `HTML CSS and JS/.vscode/tasks.json`, `HTML CSS and JS/.vscode/launch.json`
