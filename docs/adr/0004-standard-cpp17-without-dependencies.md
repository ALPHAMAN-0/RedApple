# ADR-0004: Use the C++ standard library only, targeting C++17

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is unknown because no file in the repo records when the decision was made.

## Context

All program code is C++, plus a few small CSS, JavaScript and Python files. The snippets include only standard headers such as `<iostream>`, `<vector>`, `<queue>` and `<algorithm>`. The test command in `README.md` uses `g++ -std=c++17`. The VS Code task in `HTML CSS and JS/.vscode/tasks.json` compiles the active file with the system clang++ and passes no `-std` flag. The repo has no dependency manifest.

## Decision

We use only the C++ standard library. The documented build target is C++17, compiled with `g++`. The editor task uses the compiler's default standard.

## Alternatives Considered

### Alternative 1: Target C++20 or later
- **Pros**: Newer language features.
- **Cons**: Some learners may use older compilers. No snippet needs the newer features.
- **Why not**: (inferred) The repo does not say why C++17 was chosen. The snippets do not need anything newer.

### Alternative 2: Use third-party libraries such as Boost
- **Pros**: Ready-made containers and utilities.
- **Cons**: Needs installation and a build setup.
- **Why not**: (inferred) The snippets teach the algorithms, so they use the standard containers directly.

## Consequences

### Positive
- No installation beyond a C++ compiler.
- The code uses only standard headers, so no install step is needed for the snippets.

### Negative
- The editor task and the README use different standard settings. Output can differ between them.

### Risks
- Compiler defaults change over time. A snippet that compiles today may not compile with a different default.
- The repo does not show that every file was compiled on every compiler. The build status is unverified.
