# 2. Architecture Constraints

These constraints limit how the repository can change.

## Technical

| Constraint | Background / evidence |
|------------|-----------------------|
| All program code is C++. | 74 snippet files and one test file end in `.cpp` or `.c++`. |
| Standard library only, no third-party dependency. | No package manifest or lock file exists. See [ADR-0004](../04-adr/0004-standard-cpp17-without-dependencies.md). |
| C++17 is the documented target. | `README.md` gives `g++ -std=c++17` for the test file. |
| The editor task compiles with `/usr/bin/clang++` and no `-std` flag. | `HTML CSS and JS/.vscode/tasks.json`. |
| No server, database or network access. | No such code was found in the files read. |
| Programs use console input and output. | Programs use `cin` and `cout`. See [ADR-0005](../04-adr/0005-console-input-and-output.md). |

## Organisational

| Constraint | Background / evidence |
|------------|-----------------------|
| One maintainer. | The repository is personal in scope (inferred). |
| No CI workflow. | No GitHub workflow folder exists. The harness is run by hand. |
| Reference files are kept as they are. | PDFs and images under `Book/` and `Online Certificates/` are not changed or parsed. |

## Conventions

- File and folder names use mixed case and spaces, for example `Programming contest Book 00/Number Theory/BigMod.cpp`.
- One topic per folder under `Programming contest Book 00/`.
- Each snippet is named after the technique it shows. Some names are misspelled (`Tecnique`, `Monotomic Stack`, `Boubble Sort`). They are kept as they are.
- Root notes (`README.md`, `ARCHITECTURE.md`, `CLAUDE.md`) describe the repository. They are outside `docs/` and this docs set does not change them.

## Constraint on documentation

- Documentation lives under `docs/`, next to the code. See [docs/README.md](../README.md) and [Docs as Code](../01-docs-as-code/README.md).
- Decisions go in [ADR](../04-adr/README.md) files, numbered and never deleted.

**Evidence:** `README.md`, `tests/contest_book_tests.cpp`, `HTML CSS and JS/.vscode/tasks.json`, `.gitignore`, `ARCHITECTURE.md`
