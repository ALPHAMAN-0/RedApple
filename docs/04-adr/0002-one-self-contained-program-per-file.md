---
status: accepted
date: 2025-02-26
decision-makers: project maintainers
---

# One Self-Contained Program per File, Grouped by Topic

## Context and Problem Statement

The contest material in `Programming contest Book 00/` holds 74 C++ snippet files. Most are standalone learning examples, and 55 of them define their own `main()`. The repository has no build system and no shared library. A learner opens one topic at a time, so each file must run without the others. How should the snippets be organised?

## Decision Drivers

* A learner can compile and run one file with one command.
* A topic can be read on its own.
* No build tool is needed.

## Considered Options

* One `.cpp` file per algorithm or data structure, grouped in topic folders
* A shared library with headers and one `main` per topic
* One large file per topic
* A CMake or other build project

## Decision Outcome

Chosen option: "One `.cpp` file per algorithm or data structure, grouped in topic folders", because each file carries its own `#include` lines and its own `main()`, so a learner needs only a compiler and one file.

### Consequences

* Good, because a learner can compile and run one file with one command (see the README).
* Good, because each topic folder can be read on its own.
* Bad, because helper code is repeated in several files.
* Bad, because files cannot share code without changing this decision.

### Confirmation

Each file under `Programming contest Book 00/` has its own `#include` lines, and 55 of the 74 files define `main()`. The test harness includes 16 of them unchanged (see [ADR-0003](0003-tests-include-programs-unchanged.md)).

## Pros and Cons of the Options

### Shared library with headers and one `main` per topic

* Good, because code is reused between files.
* Bad, because learners must compile several files together, which needs a build step (inferred).

### One large file per topic

* Good, because there are fewer files to browse.
* Bad, because several `main()` functions would collide in one file (inferred).

### CMake or another build project

* Good, because build and test targets are standard.
* Bad, because it adds a manifest and a tool that learners must install (inferred). The README gives a single `g++` command instead.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Programming contest Book 00/` (first added in commit `1c15eba`, 2025-02-26), `README.md`, `tests/contest_book_tests.cpp`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Known weaknesses of this layout: 14 snippet files are empty or whitespace only, and folder names are inconsistent (for example `Tecnique`, and a bit-manipulation folder with a trailing space in its name). See [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md).
