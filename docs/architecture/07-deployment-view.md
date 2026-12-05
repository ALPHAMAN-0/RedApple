# 7. Deployment View

## How the code is built

No build system exists. Each snippet is built by hand, or by the editor task. The documented commands are in `README.md`.

Test file, from the repo root:

```bash
g++ -std=c++17 tests/contest_book_tests.cpp -o tests/contest_book_tests.out
./tests/contest_book_tests.out
```

Single snippet, by hand:

```bash
g++ -std=c++17 "Programming contest Book 00/Data Structure/Stack.cpp" -o stack
./stack
```

The compiled output files are ignored by git, as set in `.gitignore`.

## How the code is run

Programs run on the learner's own computer, from a terminal or the editor. There is no server, container or hosting target.

## Runtime environment

| Item | Value |
|------|-------|
| Operating system | Not stated in the repo. The VS Code task uses `/usr/bin/clang++`, which suggests macOS or Linux. (inferred) |
| Compiler | `g++` in `README.md`. `clang++` in `HTML CSS and JS/.vscode/tasks.json`. |
| Language standard | C++17 in the README command. Compiler default in the editor task. |
| Browser | Not applicable: the CSS and JavaScript files are course material and no HTML page is present. |
| Python | Not applicable: the one Python file is empty. |

## Containers and cloud

Not applicable: no Dockerfile, compose file, Vercel or cloud configuration was found in the repo.

## Environment variables

Not applicable: the files read do not use environment variables. The snippets read from the console. This was checked by reading the files, not by a full text search.

## CI and deployment workflows

Not applicable: no GitHub workflow folder exists. The test harness is not run automatically.

## Known gaps in this view

- `HTML CSS and JS/.vscode/tsconfig.json` sets the root folder to a `src` folder and includes everything under it. No such folder exists in the repo.
- `HTML CSS and JS/.vscode/launch.json` opens an `index.html` page on a local port. No such page exists in the repo.
