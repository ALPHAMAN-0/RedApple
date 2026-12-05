# Requirements Traceability Matrix

**Date of this matrix**: 2026-12-05
**Scope**: the whole RedApple repository, as a collection of study material and snippets.

## 1. Where the requirements come from

The repo has no requirements document and no issue tracker data. The requirements below come from two sources:

- `README.md`, which describes the folders and the test command.
- `Inferred from code`: the purpose of each snippet folder, as shown by its file names and code. These are marked as inferred in the Source column.

### Status legend

| Status | Meaning |
|--------|---------|
| Implemented | The code for the requirement exists and was read. |
| Partial | Some of the code exists. Something named in the requirement is empty, missing or defective. |
| Not implemented | Described in the docs or README, but missing in code. |
| Unverified | Code exists, but static reading cannot tell whether it works. |

Test paths in the Verification column are the automated checks in the repo. Only `tests/contest_book_tests.cpp` is an automated check. Nothing was run while writing this matrix.

## 2. Matrix

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Stack, queue, deque and monotonic stack programs. | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-one-self-contained-program-per-file.md) | `Programming contest Book 00/Data Structure/Stack.cpp`, `Programming contest Book 00/Data Structure/Queue.cpp`, `Programming contest Book 00/Data Structure/Dequeu.cpp`, `Programming contest Book 00/Data Structure/Monotomic Stack.cpp` | `tests/contest_book_tests.cpp` | Implemented |
| FR-02 | Singly and doubly linked list programs. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Programming contest Book 00/Data Structure/Single LinkList.cpp`, `Programming contest Book 00/Data Structure/Double LinkList.cpp` | None (no automated test) | Unverified |
| FR-03 | Binary search tree: insert, search, delete, traversals, range print and balance check. | Inferred from code | [§5](../architecture/05-building-block-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `Programming contest Book 00/TREE/BST.cpp` | None (no automated test) | Partial |
| FR-04 | Trie stores lowercase words and refuses other characters. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Programming contest Book 00/TREE/Tri.cpp` | `tests/contest_book_tests.cpp` | Implemented |
| FR-05 | Binary, ternary and interpolation search find a value in a sorted array. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Programming contest Book 00/Searching and sorting/Searching/Binary search.cpp`, `Programming contest Book 00/Searching and sorting/Searching/Ternary search.cpp`, `Programming contest Book 00/Searching and sorting/Searching/Interpolation Search.cpp` | `tests/contest_book_tests.cpp` | Implemented |
| FR-06 | Insertion, selection, bubble and merge sort. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Programming contest Book 00/Searching and sorting/Sorting/Insertion Sort.cpp`, `Programming contest Book 00/Searching and sorting/Sorting/Selection Sort.cpp`, `Programming contest Book 00/Searching and sorting/Sorting/Boubble Sort.cpp`, `Programming contest Book 00/Searching and sorting/Sorting/MergeSort.cpp` (empty file) | None (no automated test) | Partial |
| FR-07 | Number theory helpers: GCD, LCM, extended GCD, prime sieve and array rotation. | Inferred from code | [§5](../architecture/05-building-block-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `Programming contest Book 00/Number Theory/LCM.cpp`, `Programming contest Book 00/Number Theory/ExtendedGCD.cpp`, `Programming contest Book 00/Number Theory/LinearSieve.cpp`, `Programming contest Book 00/Number Theory/ArrayRotate.cpp` | `tests/contest_book_tests.cpp` | Implemented |
| FR-08 | Bit manipulation: check, set, toggle, rightmost set bit, reverse bits and count set bits. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Programming contest Book 00/Tecnique/CheckOnOffBit.cpp`, `Programming contest Book 00/Tecnique/TOGGLE.cpp`, `Programming contest Book 00/Tecnique/Right Most Set Bit.cpp`, `Programming contest Book 00/Tecnique/ReverseIntergerBit.cpp`, `Programming contest Book 00/Number Theory/Kernighans's Algo(count set bit in a number).cpp` | None (no automated test) | Implemented |
| FR-09 | Graph algorithms: BFS, DFS, adjacency list and matrix, connected components, cycle detection and SCC. | Inferred from code | [§5](../architecture/05-building-block-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `Programming contest Book 00/Graph/BFS.cpp`, `Programming contest Book 00/Graph/DFS.cpp`, `Programming contest Book 00/Graph/Find Cycle.cpp`, `Programming contest Book 00/Graph/Adjacency List.cpp`, `Programming contest Book 00/Graph/Adjacency Matrix.cpp`, `Programming contest Book 00/Graph/Find Connected Components.cpp`, `Programming contest Book 00/Graph/SCC.cpp` (empty file) | None (no automated test) | Partial |
| FR-10 | Dynamic programming and greedy examples: subset sum and fractional knapsack. | Inferred from code | [§5](../architecture/05-building-block-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `Programming contest Book 00/Dynamic Programming/Subset Sum.cpp`, `Programming contest Book 00/Greedy Tecnique/Knapsack.cpp` | `tests/contest_book_tests.cpp` (subset sum only) | Partial |
| FR-11 | Prefix sum, Kadane's algorithm and sliding window sums. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Programming contest Book 00/Tecnique/PrefixSum.c++`, `Programming contest Book 00/Tecnique/Kadane's.cpp`, `Programming contest Book 00/Advance/Sliding Window Technique.cpp` | `tests/contest_book_tests.cpp` | Implemented |
| FR-12 | STL examples: iterators, vectors, pairs, sets and maps. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Programming contest Book 00/STL/iterator.cpp`, `Programming contest Book 00/STL/Set/set.cpp`, `Programming contest Book 00/STL/Map/Order Maps.cpp` | None (no automated test) | Unverified |
| FR-13 | Web course exercises: CSS and JavaScript from two course days. | `README.md` | [§5](../architecture/05-building-block-view.md) | `SIGMA WEB DEV/Day 2/index.css`, `SIGMA WEB DEV/Day 1/style.css`, `SIGMA WEB DEV/Day 1/script.js` (empty file) | None (no automated test) | Partial |
| FR-14 | Pandas exercises. | `README.md` | [§5](../architecture/05-building-block-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `Pandas/PandasApp/test.py` (empty file) | None (no automated test) | Not implemented |
| FR-15 | Reference books, notes and certificates are kept as files. | `README.md`, `Online Certificates/README.md` | [§5](../architecture/05-building-block-view.md) | `Book/Operating System Notes.pdf`, `Online Certificates/Cisco/Cisco.pdf`, `Online Certificates/CodeChef/Codechef.pdf` | None (no automated test) | Partial |
| NFR-01 | Standard C++ library only, with no third-party code. | Inferred from code | [ADR-0004](../adr/0004-standard-cpp17-without-dependencies.md) | `tests/contest_book_tests.cpp` | None (no automated test) | Implemented |
| NFR-02 | Each program reads input from, and writes output to, the console. | Inferred from code | [ADR-0005](../adr/0005-console-input-and-output.md) | `Programming contest Book 00/Data Structure/Stack.cpp`, `Programming contest Book 00/Searching and sorting/Searching/Ternary search.cpp` | None (no automated test) | Implemented |
| NFR-03 | Selected snippets are checked by automated tests. | `README.md` (Tests section) | [ADR-0003](../adr/0003-tests-include-programs-unchanged.md), [§10](../architecture/10-quality-requirements.md) | `tests/contest_book_tests.cpp` | `tests/contest_book_tests.cpp` | Partial |

## 3. Coverage summary

- Requirements: 15 functional (FR) and 3 non-functional (NFR), 18 in total.
- With automated tests: 6 FR and 1 NFR (NFR-03, which is the harness itself). That is 7 of 18.
- Status counts: 8 Implemented, 7 Partial, 2 Unverified, 1 Not implemented.
- Snippet files covered by the harness: 16 of 74 (see [§10](../architecture/10-quality-requirements.md)).

## 4. Gaps

### Requirements without automated tests
- FR-02, FR-03, FR-06, FR-08, FR-09, FR-12, FR-13, FR-14, FR-15.
- NFR-01 and NFR-02 have no automated check either.
- FR-10 is only partly tested: the knapsack file has no check.

### Documented features missing from the code
- FR-14: the Pandas file `Pandas/PandasApp/test.py` is empty.
- FR-06: `Programming contest Book 00/Searching and sorting/Sorting/MergeSort.cpp` is empty.
- FR-09: `Programming contest Book 00/Graph/SCC.cpp` is empty.
- FR-13: no HTML page exists for the CSS and JavaScript files. `Online Certificates/README.md` names Oracle and Google certificates, and FR-15 has no files for them.

### Defects found in implemented requirements
- FR-03: post-order print calls the pre-order function on subtrees. Root deletion result is not stored.
- FR-09: the directed flag in `Programming contest Book 00/Graph/Find Cycle.cpp` is inverted.
- FR-10: the comparator in `Programming contest Book 00/Greedy Tecnique/Knapsack.cpp` uses the same weight for both values.

See [11. Risks and technical debt](../architecture/11-risks-and-technical-debt.md) for the mitigations.
