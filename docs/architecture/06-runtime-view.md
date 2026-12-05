# 6. Runtime View

The repo has no running service. The three scenarios below are the ways code runs. Each one is based on the files read. None was executed while writing this section.

## Scenario 1: Learner runs one snippet

A learner compiles one file, then runs it and types input at the console. The Stack example pushes 10, 20 and 30, then prints the stack top first, which is `30 20 10`. It then pops 30 and prints the remaining values.

```mermaid
sequenceDiagram
    participant Learner
    participant Compiler
    participant Program
    Learner->>Compiler: compile one snippet file with std C++17
    Compiler-->>Learner: executable file
    Learner->>Program: run executable
    Program-->>Learner: prompt on standard output
    Learner->>Program: type values on standard input
    Program-->>Learner: results on standard output
```

Sources: `Programming contest Book 00/Data Structure/Stack.cpp`. The compile command is in `README.md`.

## Scenario 2: Test harness run

The test file includes 16 snippets, renames each `main()`, and runs 43 checks. It prints the number of passed checks. Its exit code is 0 when no check fails, and 1 otherwise.

```mermaid
sequenceDiagram
    participant Developer
    participant Compiler
    participant Harness
    participant Snippets
    Developer->>Compiler: compile the test file with std C++17
    Compiler->>Snippets: include 16 snippet files unchanged
    Compiler-->>Developer: harness executable
    Developer->>Harness: run executable
    Harness->>Harness: run each test function
    Harness-->>Developer: passed of total checks and exit code
```

Sources: `tests/contest_book_tests.cpp`, `README.md`.

## Scenario 3: Build from the editor

The VS Code task in `HTML CSS and JS/.vscode/tasks.json` compiles the file that is open in the editor with clang++ and writes the executable next to it. The task has no `-std` option. A second task runs the TypeScript compiler on the same editor folder's tsconfig file, whose source folder is not present in the repo. See [11. Risks and technical debt](11-risks-and-technical-debt.md).

```mermaid
sequenceDiagram
    participant Learner
    participant VSCode
    participant Clang
    Learner->>VSCode: run build task on the active file
    VSCode->>Clang: compile active file with clang++
    Clang-->>VSCode: executable next to the source file
    VSCode-->>Learner: compiler messages in Problems panel
```

## Not applicable

- Background jobs, queues and scheduled tasks: not applicable, no such code exists.
- Request and response flows: not applicable, no server code exists.
