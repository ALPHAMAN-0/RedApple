# 5. Building Block View

## Level 1: whole repository

```mermaid
flowchart TD
    Repo["RedApple repository"] --> Contest["Programming contest Book 00 snippets"]
    Repo --> Tests["tests harness"]
    Repo --> Web["Web course folders"]
    Repo --> Pandas["Pandas folder"]
    Repo --> Books["Book reference files"]
    Repo --> Certs["Online Certificates"]
    Repo --> Docs["docs folder"]
    Tests -->|"includes snippets unchanged"| Contest
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Contest snippets | 74 C++ files on algorithms and data structures, grouped by topic. | `Programming contest Book 00/` |
| Test harness | One C++ file that checks 16 snippets with 43 checks. | `tests/contest_book_tests.cpp` |
| Web course folders | CSS and JavaScript from two course days. No HTML page is present. | `SIGMA WEB DEV/` and `HTML CSS and JS/` |
| Pandas folder | Placeholder for Pandas exercises. Its only file is empty. | `Pandas/PandasApp/test.py` |
| Book reference files | Reference PDFs and notes, not code. | `Book/` |
| Online Certificates | Certificate files, not code. | `Online Certificates/` |
| docs folder | Documentation written by this docs set. | `docs/` |

## Level 2: contest snippets

The snippets are grouped by topic. Each folder holds stand-alone programs. See [ADR-0002](../adr/0002-one-self-contained-program-per-file.md).

```mermaid
flowchart TD
    Contest["Programming contest Book 00"] --> DS["Data Structure"]
    Contest --> TREE["TREE"]
    Contest --> Graph["Graph"]
    Contest --> SS["Searching and sorting"]
    Contest --> NT["Number Theory"]
    Contest --> Tec["Tecnique"]
    Contest --> Adv["Advance"]
    Contest --> DP["Dynamic Programming"]
    Contest --> Greedy["Greedy Tecnique"]
    Contest --> STL["STL"]
    Contest --> Bit["Bit Manupulations"]
```

| Block | Responsibility | Source path | Files | Checked by the test harness |
|-------|----------------|-------------|-------|------------------------------|
| Data Structure | Stack, queue, deque, monotonic stack, linked lists, a dynamic queue. | `Programming contest Book 00/Data Structure/` | 7 (1 empty) | 4 |
| TREE | Binary search tree, trie, and two empty tree files. | `Programming contest Book 00/TREE/` | 4 (2 empty) | 1 |
| Graph | BFS, DFS, adjacency list and matrix, connected components, cycle detection, SCC. | `Programming contest Book 00/Graph/` | 7 (1 empty) | 0 |
| Searching and sorting | Binary, ternary, interpolation and linear search. Insertion, selection and bubble sort. Merge sort is empty. | `Programming contest Book 00/Searching and sorting/` | 8 (1 empty) | 3 |
| Number Theory | GCD, LCM, extended GCD, sieve, array rotation, base conversion and similar. Seven files are empty. | `Programming contest Book 00/Number Theory/` | 20 (7 empty) | 4 |
| Tecnique | Kadane, prefix sum, bit tricks, trailing zeros. | `Programming contest Book 00/Tecnique/` | 9 (1 empty) | 2 |
| Advance | Sliding window, binary exponentiation, power set. | `Programming contest Book 00/Advance/` | 3 (1 empty) | 1 |
| Dynamic Programming | Subset sum. | `Programming contest Book 00/Dynamic Programming/` | 1 | 1 |
| Greedy Tecnique | Two knapsack files. | `Programming contest Book 00/Greedy Tecnique/` | 2 | 0 |
| STL | Iterators, vectors, pairs, sets, maps and containers from the standard library. | `Programming contest Book 00/STL/` | 11 | 0 |
| Bit Manupulations | Print without plus or increment. The same file appears in a second folder whose name ends with a space. | `Programming contest Book 00/Bit Manupulations/` | 1 (duplicated) | 0 |

Totals: 74 snippet files. 14 are empty or whitespace only. 16 are checked by the test harness. Counts are from a static reading of the file tree.

## Test harness

`tests/contest_book_tests.cpp` includes 16 snippets, one namespace each, and runs 43 checks. It prints a count of passed checks and returns 0 only when no check fails. The harness is described in [ADR-0003](../adr/0003-tests-include-programs-unchanged.md).

## Non-code parts

`Book/` holds PDFs and one Apple Pages file. `Online Certificates/` holds PDFs and one PNG. `Pandas/` and `SIGMA WEB DEV/` hold a few small files. These are not built or run.
