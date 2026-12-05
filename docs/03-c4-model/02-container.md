# C4 Level 2: Container, RedApple repository

This diagram zooms into the repository box. It shows the parts that run or hold data separately: the snippet programs, the test harness, and the files. It is for technical readers.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Runs snippets"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Edits files and docs"])
    compiler["<b>C++ Compiler</b><br/>[External System]<br/>g++ or clang++"]
    editor["<b>VS Code</b><br/>[External System]<br/>Runs build tasks"]
    subgraph boundary ["RedApple Repository [Software System]"]
        snippets["<b>Contest Snippets</b><br/>[Container: C++17 console programs]<br/>74 stand-alone programs by topic"]
        harness["<b>Test Harness</b><br/>[Container: C++17 test program]<br/>Checks 16 snippets with 43 checks"]
        editorcfg["<b>Editor Configuration</b><br/>[Container: VS Code JSON files]<br/>Build task and launch settings"]
        web["<b>Web Course Files</b><br/>[Container: CSS and JavaScript]<br/>Static course exercises, no HTML page"]
        refs[("<b>Reference Files</b><br/>[Container: PDF, PNG and notes]<br/>Books, notes and certificates")]
    end

    learner -->|"Runs programs and types input using<br/>[console, stdin and stdout]"| snippets
    learner -->|"Runs checks using<br/>[g++ -std=c++17]"| harness
    maintainer -->|"Adds and edits files using<br/>[git]"| snippets
    harness -->|"Includes each snippet unchanged using<br/>[#include]"| snippets
    editorcfg -->|"Tells the editor to compile the open file<br/>[tasks.json]"| snippets
    editor -->|"Reads settings from<br/>[.vscode JSON]"| editorcfg
    learner -->|"Reads and opens<br/>[PDF viewer]"| refs
    learner -->|"Opens in a browser<br/>[HTTP, not served by this repo]"| web

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class snippets,harness,editorcfg,web c4container
    class refs c4container
    class compiler,editor c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Contest Snippets | Container | C++17, standard library only, console I/O | 74 stand-alone `.cpp` files in topic folders. 14 are empty. |
| Test Harness | Container | C++17, `#include` of snippets, `CHECK` macro | Runs 43 checks against 16 snippets and returns an exit code. |
| Editor Configuration | Container | VS Code JSON (`tasks.json`, `launch.json`, `tsconfig.json`) | Build task that calls clang++ on the open file. Two other configs point at folders or pages that do not exist. |
| Web Course Files | Container | CSS and JavaScript | Course files from two days. No HTML page is present. `Day 1/script.js` is empty. |
| Reference Files | Container (file store) | PDF, PNG and an Apple Pages file | Reference books, notes and certificates. Kept as files, not parsed. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Contest Snippets | Runs a program and types input | Console |
| Learner | Test Harness | Builds and runs the checks | `g++ -std=c++17` |
| Maintainer | Contest Snippets | Adds and edits files | git |
| Test Harness | Contest Snippets | Includes each snippet unchanged | `#include` with `main` renamed |
| Editor Configuration | Contest Snippets | Compiles the open file (inferred from the task) | clang++ build task |
| VS Code | Editor Configuration | Reads the task and launch settings | JSON |

Not drawn: the web course files have no server in this repository, so the browser arrow is only an external use (inferred). The Pandas placeholder `Pandas/PandasApp/test.py` is empty and is not a container.

**Evidence:** `Programming contest Book 00/`, `tests/contest_book_tests.cpp`, `HTML CSS and JS/.vscode/tasks.json`, `HTML CSS and JS/.vscode/launch.json`, `SIGMA WEB DEV/`, `Book/`, `Online Certificates/`
