# 3. Context and Scope

## Business context

RedApple is used to study and to prepare for programming contests. A reader opens a folder, reads a snippet, and compiles it. No user data is stored and no transactions happen. The repo has no users in the software sense.

| Partner | Input to RedApple | Output from RedApple |
|---------|-------------------|----------------------|
| Learner | Reads files and types test input at the console. | Program output on the console. |
| Repository owner | Adds and edits files. | Commits and pull requests. |

## Technical context

```mermaid
flowchart LR
    Learner["Learner or developer"] -->|"reads and edits files"| Repo["RedApple repository"]
    Learner -->|"runs compile commands"| Compiler["g++ or clang++ compiler"]
    Compiler -->|"builds program"| Program["Single snippet program"]
    Learner -->|"types input and reads output"| Program
    Learner -->|"runs test command"| TestRun["tests/contest_book_tests.cpp"]
    TestRun -->|"includes snippet files"| Repo
    VSCode["VS Code build task"] -->|"invokes clang++ on active file"| Compiler
    Learner -->|"opens"| VSCode
```

## External interfaces

| Interface | Direction | Notes |
|-----------|-----------|-------|
| Console (stdin and stdout) | In and out | Every program. See [ADR-0005](../adr/0005-console-input-and-output.md). |
| C++ compiler (`g++` or `clang++`) | Build | Named in `README.md` and in `HTML CSS and JS/.vscode/tasks.json`. |
| VS Code | Editor | Launch and task settings in `HTML CSS and JS/.vscode/`. |
| GitHub | Hosting | Not described in the repo files. The brief for this docs set says the repo is public on GitHub. |

## Scope

In scope: the C++ snippets, the test file, the web and Pandas folders, and the documentation under `docs/`.

Out of scope: the content of the reference PDFs and the certificate images. They are kept as files and are not parsed.

Not applicable: no network or database interfaces exist. No user accounts exist.
