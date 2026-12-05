# 5. Building Block View

This section lists the parts of the repository and what each one holds. The diagrams are in [C4 Level 2](../03-c4-model/02-container.md) and [C4 Level 3](../03-c4-model/03-component.md).

## Level 1: whole repository

The repository has five main blocks and the docs folder. The test harness is the only block that uses another block's code.

[C4 Level 2: Container](../03-c4-model/02-container.md) draws these blocks with their arrows.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Contest snippets | 74 C++ files on algorithms and data structures, in topic folders. | `Programming contest Book 00/` |
| Test harness | One C++ file that checks 16 snippets with 43 checks. | `tests/contest_book_tests.cpp` |
| Web course files | CSS and JavaScript from two course days. No HTML page is present. | `SIGMA WEB DEV/` |
| Editor configuration | VS Code build and launch settings for C++ and TypeScript. | `HTML CSS and JS/.vscode/` |
| Pandas placeholder | Pandas exercises. The one file is empty. | `Pandas/PandasApp/test.py` |
| Reference files | PDFs, notes and certificate images. Not code. | `Book/`, `Online Certificates/` |
| Docs | Architecture docs, C4 pages, ADRs and the RTM. | `docs/` |

## Level 2: contest snippets

Each folder holds stand-alone programs. See [ADR-0002](../04-adr/0002-one-self-contained-program-per-file.md).

| Topic folder | Responsibility | Files | Empty files | Checked by the harness |
|--------------|----------------|-------|-------------|------------------------|
| Data Structure | Stack, queue, deque, monotonic stack, singly and doubly linked lists, dynamic queue. | 7 | 1 | 4 |
| TREE | Binary search tree, trie, and two more tree files. | 4 | 2 | 1 |
| Graph | BFS, DFS, adjacency list and matrix, connected components, cycle detection, SCC. | 7 | 1 | 0 |
| Searching and sorting | Binary, ternary and interpolation search. Insertion, selection and bubble sort. | 8 | 1 | 3 |
| Number Theory | GCD, LCM, extended GCD, sieve, array rotation, base conversion and similar. | 20 | 7 | 4 |
| Tecnique | Kadane's algorithm, prefix sum, bit tricks, trailing zeros. | 9 | 1 | 2 |
| Advance | Sliding window, binary exponentiation, power set. | 3 | 1 | 1 |
| Dynamic Programming | Subset sum. | 1 | 0 | 1 |
| Greedy Tecnique | Two knapsack files. | 2 | 0 | 0 |
| STL | Iterators, vectors, pairs, sets, maps. | 11 | 0 | 0 |
| Bit Manupulations | Print without plus or increment. The same file also sits in a second folder whose name ends with a space. | 1 | 0 | 0 |

Totals: 74 snippet files. 14 are empty or whitespace only. 16 are checked by the test harness. The counts come from a static reading of the file tree.

Known defects in the snippets are listed in [section 11](11-risks-and-technical-debt.md).

## Level 3: test harness

`tests/contest_book_tests.cpp` includes 16 snippets, one namespace each, and runs 43 checks. It prints the pass count and returns 1 if any check fails. See [C4 Level 3](../03-c4-model/03-component.md) and [ADR-0003](../04-adr/0003-tests-include-programs-unchanged.md).

## Interfaces between blocks

- The harness includes snippet source files directly. A snippet's function names are part of the interface.
- The editor build task compiles the open file with clang++. It does not depend on other files.

**Evidence:** `Programming contest Book 00/`, `tests/contest_book_tests.cpp`, `HTML CSS and JS/.vscode/tasks.json`, `SIGMA WEB DEV/`, `Pandas/PandasApp/test.py`, `ARCHITECTURE.md`
