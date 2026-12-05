# ADR-0002: One self-contained program per file, grouped by topic

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is unknown because no file in the repo records when the decision was made.

## Context

The code lives in `Programming contest Book 00/`, which holds 74 C++ snippet files. Most of them are standalone learning examples. Of the 74 files, 55 define their own `main()` function and read input from the console. The repo has no build system, no package manifest and no shared library. Learners open one topic at a time, so each file has to be understandable and runnable without the others.

## Decision

Each algorithm or data structure lives in its own `.cpp` file. Files are grouped in topic folders such as Data Structure, TREE and Graph, inside `Programming contest Book 00/`. Each file carries its own `#include` lines and, where it has one, its own `main()`.

## Alternatives Considered

### Alternative 1: Shared library with headers and one main per topic
- **Pros**: Code reuse between files. Fewer duplicated helpers.
- **Cons**: Needs a build step and header files. Learners must compile several files together.
- **Why not**: (inferred) The repo has no build tool and the learning material is meant to be read one file at a time.

### Alternative 2: One large file per topic
- **Pros**: Fewer files to browse.
- **Cons**: Several `main()` functions would collide in one file. Harder to find one algorithm.
- **Why not**: (inferred) Each snippet has its own `main()`, so one file per topic cannot hold them.

### Alternative 3: A CMake or other build project
- **Pros**: Standard build and test targets.
- **Cons**: Adds a manifest and a tool that learners must install.
- **Why not**: (inferred) No such manifest exists. The README gives a single `g++` command for the tests instead.

## Consequences

### Positive
- A learner can compile and run one file with one command.
- Each topic folder can be read on its own.

### Negative
- Helpers are repeated in several files.
- Files cannot share code without changing this decision.

### Risks
- 14 of the 74 snippet files are empty or contain only whitespace. They look like programs but do nothing. See [11-risks-and-technical-debt](../architecture/11-risks-and-technical-debt.md).
- Folder names are not consistent. Two folders for bit manipulation exist, one with a trailing space in its name.
