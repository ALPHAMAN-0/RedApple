---
status: accepted
date: 2026-11-25
decision-makers: project maintainers
---

# Tests Include the Programs Unchanged

## Context and Problem Statement

The test harness must check the same code that learners read. Each snippet defines its own `main()`, so the harness cannot link them together. Copying the code into the test file would let the two copies drift apart. How can the harness run the real snippets without changing them?

## Decision Drivers

* The tests run the code that learners read, not copies.
* The harness needs only a C++ compiler and the standard library.
* The snippets stay unchanged.

## Considered Options

* `#include` the selected snippets inside a namespace each, renaming their `main()`
* Copy the functions into the test file
* Use a test framework such as Google Test or Catch2
* Split each program into a header and a `main` file

## Decision Outcome

Chosen option: "`#include` the selected snippets inside a namespace each, renaming their `main()`", because the harness then compiles the real files, and it needs no dependency (see [ADR-0004](0004-standard-cpp17-without-dependencies.md)).

### Consequences

* Good, because the tests run the same code that learners read.
* Good, because the harness needs only a C++ compiler.
* Bad, because the test code depends on macro renaming (`#define main programMain`). A snippet that uses `main` in another sense could break it.
* Bad, because each included file must keep its function names, since the tests call them by name.

### Confirmation

`tests/contest_book_tests.cpp` defines `#define main programMain`, includes 16 snippet files, and prints `N/M checks passed`. It returns 0 only when no check fails. Running it is manual: no CI workflow runs it (inferred from the absence of a GitHub workflow folder).

## Pros and Cons of the Options

### Copy the functions into the test file

* Good, because no macro tricks are needed.
* Bad, because two copies of the code exist, and a fix in one is not seen by the other.

### Google Test or Catch2

* Good, because assertions and reports are standard.
* Bad, because it adds an external dependency, which conflicts with ADR-0004.

### Split each program into a header and a `main` file

* Good, because headers include cleanly.
* Bad, because it changes the layout of [ADR-0002](0002-one-self-contained-program-per-file.md) and doubles the file count.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `tests/contest_book_tests.cpp` (added in commit `8565284`, 2026-11-25), `README.md` (Tests section). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Coverage: 16 of 74 snippet files are checked, so 58 have no automated check (see [RTM](../05-rtm/README.md#coverage-summary)).
