# ADR-0003: Tests include the programs unchanged

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is unknown because no file in the repo records when the decision was made.

## Context

Sixteen snippet files in `Programming contest Book 00/` are checked by `tests/contest_book_tests.cpp`. Each of those files defines its own `main()`, so the test file cannot link them directly. Copying the code into the test file would let the two copies drift apart. The test file also needs a way to capture what a program prints.

## Decision

The test file `#include`s the selected programs inside a namespace for each program. Before the includes it runs `#define main programMain` and wraps them in `#pragma GCC diagnostic` lines, so each `main()` is renamed and does not clash. The checks use a small `CHECK` macro that counts failures. No test framework is used.

## Alternatives Considered

### Alternative 1: Copy the functions into the test file
- **Pros**: No macro tricks. Each test file is self-contained.
- **Cons**: Two copies of the same code. A fix in one copy is not seen by the other.
- **Why not**: (inferred) The test file exists to check the real snippets, so it must read them, not copies.

### Alternative 2: Use a test framework such as Google Test or Catch2
- **Pros**: Standard assertions and reports.
- **Cons**: Adds an external dependency, which conflicts with ADR-0004.
- **Why not**: (inferred) The repo has no package manifest, and ADR-0004 keeps the code free of dependencies.

### Alternative 3: Split each program into a header and a main file
- **Pros**: Headers can be included cleanly.
- **Cons**: Changes the layout that ADR-0002 chose and doubles the file count.
- **Why not**: (inferred) Would undo ADR-0002.

## Consequences

### Positive
- The tests run the same code that learners read.
- The harness needs only a C++ compiler.

### Negative
- Test code depends on macro renaming. A file that uses `main` as a name in another context could break.
- Each included file must keep its function names, because the test calls them by name.

### Risks
- Only 16 of 74 snippet files are covered. The other 58 have no automated check. See [10-quality-requirements](../architecture/10-quality-requirements.md).
- The harness is not run by any CI workflow in the repo. It must be run by hand.
