# C4 Deployment: how the repository runs

This supplementary diagram shows where the containers run. The repository has no hosting, no server and no deployment file. Everything runs on a developer's machine, so the only deployment node is that machine.

```mermaid
flowchart TB
    subgraph devmachine ["Developer machine [Deployment node: local terminal and editor]"]
        snippetsI["<b>Contest Snippets</b><br/>[Container: compiled executables]"]
        harnessI["<b>Test Harness</b><br/>[Container: compiled test executable]"]
        compilerI["<b>C++ Compiler</b><br/>[External System: g++ or clang++]"]
    end
    compilerI -->|"Builds each file into<br/>[executable]"| snippetsI
    compilerI -->|"Builds the harness into<br/>[executable]"| harnessI
    harnessI -->|"Runs checks against<br/>[#include]"| snippetsI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class snippetsI,harnessI c4container
    class compilerI c4external
    style devmachine fill:none,stroke:#444444
```

Production hosting is not applicable: no hosting configuration exists in the repository. The operating system is not stated; the editor task uses `/usr/bin/clang++` (inferred to be macOS or Linux).

**Evidence:** `README.md`, `HTML CSS and JS/.vscode/tasks.json`, `.gitignore`
