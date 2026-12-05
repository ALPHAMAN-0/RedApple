# C4 Level 1: System Context, RedApple repository

This diagram shows the repository as one box, the people who use it and the tools it works with. It is for everyone.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Runs snippets and types console input"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Adds and edits study material and docs"])
    repo["<b>RedApple Repository</b><br/>[Software System]<br/>Stand-alone C++ study programs, a test harness and reference files"]
    compiler["<b>C++ Compiler</b><br/>[External System]<br/>Builds each program with g++ or clang++"]
    editor["<b>VS Code</b><br/>[External System]<br/>Editor that runs the build task on the open file"]

    learner -->|"Runs programs and reads results using<br/>[terminal, stdin and stdout]"| repo
    maintainer -->|"Adds and edits files using<br/>[git]"| repo
    learner -->|"Compiles snippets with<br/>[g++ -std=c++17]"| compiler
    editor -->|"Invokes clang++ on the open file using<br/>[cppbuild task]"| compiler
    learner -->|"Opens files in<br/>[VS Code]"| editor

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class repo c4system
    class compiler,editor c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | n/a | Runs the snippets, types input and reads output. |
| Maintainer | Person | n/a | Adds and edits the files and the docs. |
| RedApple Repository | Software system | Files and folders | The study material, the test harness and the docs. |
| C++ Compiler | External system | `g++` (README), `/usr/bin/clang++` (editor task) | Turns each `.cpp` file into an executable. |
| VS Code | External system | Editor build and launch settings | Runs the build task on the open file. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | RedApple Repository | Runs programs and reads results | Console, standard input and output |
| Maintainer | RedApple Repository | Adds and edits files | git |
| Learner | C++ Compiler | Compiles snippets | `g++ -std=c++17` |
| VS Code | C++ Compiler | Invokes clang++ on the open file | Build task in `tasks.json` |
| Learner | VS Code | Opens the files | Editor |

There are no network calls, database connections or hosted services in the code (checked by reading the files).

**Evidence:** `README.md`, `HTML CSS and JS/.vscode/tasks.json`, `Programming contest Book 00/`, `tests/contest_book_tests.cpp`
