---
status: accepted
date: 2025-02-26
decision-makers: project maintainers
---

# Use the C++ Standard Library Only, Targeting C++17

## Context and Problem Statement

All program code is C++. The snippets include only standard headers such as `<iostream>`, `<vector>` and `<queue>`. A learner should need nothing beyond a C++ compiler. Which libraries may the code use, and which language standard is the target?

## Decision Drivers

* No installation beyond a C++ compiler.
* Code compiles the same way on any stock compiler.
* The language standard is named in one place.

## Considered Options

* Standard library only, with C++17 as the documented target
* Target C++20 or later
* Third-party libraries such as Boost

## Decision Outcome

Chosen option: "Standard library only, with C++17 as the documented target", because the snippets need nothing newer, and the test command in `README.md` already uses `g++ -std=c++17`.

### Consequences

* Good, because no install step is needed for the snippets.
* Good, because the code uses only standard headers.
* Bad, because the editor task and the README use different standard settings, so output can differ between them (see [arc42 section 7](../02-arc42/07-deployment-view.md)).
* Bad, because compiler defaults change over time. A snippet that compiles today may not compile with a different default. The build status of each file is not recorded.

### Confirmation

Every `#include` in `Programming contest Book 00/` and `tests/contest_book_tests.cpp` is a standard header (checked by reading the files). The harness command in `README.md` names `-std=c++17`. The VS Code task in `HTML CSS and JS/.vscode/tasks.json` passes no `-std` flag.

## Pros and Cons of the Options

### Target C++20 or later

* Good, because newer language features are available.
* Bad, because some learners may use older compilers, and no snippet needs the newer features (inferred).

### Third-party libraries such as Boost

* Good, because ready-made containers and utilities exist.
* Bad, because it needs installation and a build setup (inferred). The snippets teach the algorithms, so they use the standard containers directly (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Programming contest Book 00/` (first commit `1c15eba`, 2025-02-26), `README.md` (test command, first seen in commit `8565284`, 2026-11-25), `HTML CSS and JS/.vscode/tasks.json` (added in commit `1e34546`, 2025-04-16). The date above is the earliest evidence for the standard-library rule; the C++17 command is recorded from 2026-11-25. The original reasoning was not recorded; points marked (inferred) are reconstructed.
