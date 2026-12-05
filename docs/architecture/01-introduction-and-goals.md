# 1. Introduction and Goals

## Purpose

RedApple is a personal collection of study material. It holds C++ programs for competitive programming and data structures, a small test harness, reference PDFs and course notes, and a few web, Pandas and certificate files. The root `README.md` describes the folders. This section describes what the code is for.

## Key features

- Stand-alone C++ examples for data structures, searching, sorting, number theory, graphs, dynamic programming, greedy methods, bit tricks and the STL. The topic folders are listed in [5. Building block view](05-building-block-view.md).
- A test file, `tests/contest_book_tests.cpp`, that checks 16 of the 74 C++ snippets. It has 43 checks.
- Reference PDFs and notes under `Book/`, and course folders for web development and Pandas.

## Top quality goals

1. **Learnability**: each file shows one idea and can be run from a terminal. See [ADR-0002](../adr/0002-one-self-contained-program-per-file.md).
2. **Correctness of the examples**: the algorithms in the tested files give the expected answers. See [ADR-0003](../adr/0003-tests-include-programs-unchanged.md).
3. **Portability**: the code needs only a C++ compiler and the standard library. See [ADR-0004](../adr/0004-standard-cpp17-without-dependencies.md).
4. **Honest content**: empty files and known defects are visible, not hidden. See [11. Risks and technical debt](11-risks-and-technical-debt.md).

## Stakeholders

| Role | Interest |
|------|----------|
| Repository owner | Keeps the study material and the examples current. (inferred from the repo's personal layout) |
| Learner or reader | Reads the code and runs single files. |
| Contest preparer | Looks up a standard algorithm quickly. (inferred from the folder name "Programming contest Book") |
| Reviewer of docs changes | Checks that docs match the code before a pull request is merged. |
