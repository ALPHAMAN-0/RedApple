# 1. Introduction and Goals

RedApple is a personal study repository. It gives the reader C++ programs for competitive programming and data structures, a small test harness, reference files and some course material. This section says what the repository is for.

## Requirements overview

- Stand-alone C++ examples for stacks, queues, linked lists, trees, searching, sorting, number theory, graphs, dynamic programming, greedy methods, bit tricks and the STL. The topic folders are listed in [section 5](05-building-block-view.md).
- A test harness, `tests/contest_book_tests.cpp`, that checks 16 of the 74 snippets with 43 checks.
- Reference PDFs and notes under `Book/`, and course folders for web development and Pandas.

The full list of requirements, with IDs and status, is in the [RTM](../05-rtm/README.md#functional-requirements).

## Quality goals

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Learnability (ISO 25010: usability) | Each file shows one idea and runs from a terminal. Motivation is in the README and [ADR-0002](../04-adr/0002-one-self-contained-program-per-file.md). |
| 2 | Functional correctness | The tested examples must give expected answers (the harness). Motivation (inferred): the harness was added in commit `8565284` to fix out-of-bounds access. See [ADR-0003](../04-adr/0003-tests-include-programs-unchanged.md). |
| 3 | Portability (ISO 25010) | Only a C++ compiler and the standard library are needed. See [ADR-0004](../04-adr/0004-standard-cpp17-without-dependencies.md). |
| 4 | Maintainability | Topic folders and one file per algorithm. Motivation (inferred). |
| 5 | Honest content | Empty files and known defects stay visible. See [section 11](11-risks-and-technical-debt.md). Motivation (inferred). |

Linked non-functional requirements: NFR-04 and NFR-05 for learnability and honesty, NFR-01 for portability and NFR-03 for correctness, in the [RTM](../05-rtm/README.md#non-functional-requirements).

## Stakeholders

| Role | Expectation |
|------|-------------|
| Maintainer | Keeps the study material and the examples current. (inferred from the personal layout) |
| Learner | Reads the code and runs one file at a time. |
| Contest preparer | Looks up a standard algorithm quickly. (inferred from the folder name "Programming contest Book") |
| Docs reviewer | Checks that docs match the code before a change lands on `main`. |

**Evidence:** `README.md`, `Programming contest Book 00/`, `tests/contest_book_tests.cpp`, `docs/04-adr/`
