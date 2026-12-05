# 6. Runtime View

The repository has no running service. These are the three ways its code runs. Each is based on the files read; none was executed while writing this section.

## Scenario 1: a learner runs one snippet

A learner compiles one file, runs it and types input at the console. The stack example pushes 10, 20 and 30, prints the stack from the top (`30 20 10`), pops 30 and prints the rest.

```mermaid
sequenceDiagram
    participant Learner
    participant Compiler
    participant Program
    Learner->>Compiler: compile one snippet with g++ -std=c++17
    Compiler-->>Learner: executable file
    Learner->>Program: run executable
    Program-->>Learner: prompt on standard output
    Learner->>Program: type values on standard input
    Program-->>Learner: results on standard output
```

Sources: `Programming contest Book 00/Data Structure/Stack.cpp`, `README.md`.

## Scenario 2: the test harness runs

The test file includes 16 snippets, renames each `main()`, and runs 43 checks. It prints `passed/total checks passed`. It returns 0 when no check fails and 1 otherwise.

```mermaid
sequenceDiagram
    participant Developer
    participant Compiler
    participant Harness
    participant Snippets
    Developer->>Compiler: compile the test file with g++ -std=c++17
    Compiler->>Snippets: include 16 snippet files unchanged
    Compiler-->>Developer: harness executable
    Developer->>Harness: run executable
    Harness->>Harness: run each test function
    Harness-->>Developer: passed of total checks, exit code
```

Sources: `tests/contest_book_tests.cpp`, `README.md`. [C4 Level 3](../03-c4-model/03-component.md) shows the parts of the harness.

## Scenario 3: build from the editor

The VS Code build task in `HTML CSS and JS/.vscode/tasks.json` compiles the open file with `/usr/bin/clang++`, writes the executable next to it, and passes no `-std` option. Two TypeScript tasks point at a `tsconfig.json` whose `src` folder is not present (see [section 11](11-risks-and-technical-debt.md), R-12).

```mermaid
sequenceDiagram
    participant Learner
    participant VSCode
    participant Clang
    Learner->>VSCode: run build task on the active file
    VSCode->>Clang: compile active file with clang++
    Clang-->>VSCode: executable next to the source file
    VSCode-->>Learner: compiler messages in the Problems panel
```

## Not applicable

- Background jobs, queues and scheduled tasks: no such code exists.
- Request and response flows: no server code exists.

**Evidence:** `Programming contest Book 00/Data Structure/Stack.cpp`, `tests/contest_book_tests.cpp`, `HTML CSS and JS/.vscode/tasks.json`
