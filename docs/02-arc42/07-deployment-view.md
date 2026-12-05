# 7. Deployment View

The repository runs on the learner's machine. The diagram is [C4 Deployment](../03-c4-model/05-deployment.md).

## Infrastructure

No hosting, container, server or CI deployment file exists. There is no Dockerfile, compose file, `vercel.json`, Procfile or workflow.

## Environments

Only the local environment is visible: a developer's machine with a terminal and an editor. Production is not applicable.

## Build and run

No build system exists. Commands from `README.md`:

```bash
g++ -std=c++17 tests/contest_book_tests.cpp -o tests/contest_book_tests.out
./tests/contest_book_tests.out
```

A single snippet, compiled by hand:

```bash
g++ -std=c++17 "Programming contest Book 00/Data Structure/Stack.cpp" -o stack
./stack
```

Compiled output (`*.out`, `*.o`, `*.exe`, `*.dSYM/`) is ignored by git in `.gitignore`. These commands were not run while writing this section.

## Runtime environment

| Item | Value |
|------|-------|
| Operating system | Not stated. The editor task uses `/usr/bin/clang++`, which suggests macOS or Linux (inferred). |
| Compiler | `g++` in the README. `clang++` in the editor task. |
| Language standard | C++17 in the README command. Compiler default in the editor task. |
| Browser | Not applicable: no HTML page exists for the CSS and JavaScript files. |
| Python | Not applicable: the one Python file is empty. |

## Configuration

Not applicable: the snippets read their settings from the console, and no environment variable is read by the code read. This was checked by reading the files, not by a full text search.

## Known gaps in this view

- `HTML CSS and JS/.vscode/tsconfig.json` sets `rootDir` to a `src` folder that does not exist.
- `HTML CSS and JS/.vscode/launch.json` opens an `index.html` page on `localhost:5500`. No such page exists.

**Evidence:** `README.md`, `.gitignore`, `HTML CSS and JS/.vscode/tasks.json`, `HTML CSS and JS/.vscode/tsconfig.json`, `HTML CSS and JS/.vscode/launch.json`
