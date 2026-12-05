# Requirements Traceability Matrix

The requirements below come from the README feature list, from behaviour the code clearly implements (marked `Inferred from code`), and from non-functional rules visible in the code. They were traced against commit `8565284` (code as of 2026-11-25; the later commit `d0c4605` only added docs). The matrix was migrated to this layout on 2026-12-06. No test was run while tracing.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

Status describes the code. The Verification column names the automated check, if any. Only `tests/contest_book_tests.cpp` is an automated check.

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Stack, queue, deque and monotonic stack programs work. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-one-self-contained-program-per-file.md) | `Programming contest Book 00/Data Structure/Stack.cpp`, `Programming contest Book 00/Data Structure/Queue.cpp`, `Programming contest Book 00/Data Structure/Dequeu.cpp`, `Programming contest Book 00/Data Structure/Monotomic Stack.cpp` | `tests/contest_book_tests.cpp` | Implemented |
| FR-02 | Singly and doubly linked list programs. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Programming contest Book 00/Data Structure/Single LinkList.cpp`, `Programming contest Book 00/Data Structure/Double LinkList.cpp` | None (no automated test) | Unverified |
| FR-03 | Binary search tree: insert, search, delete, traversals, range print and balance check. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `Programming contest Book 00/TREE/BST.cpp` | None (no automated test) | Partial |
| FR-04 | Trie stores lowercase words and refuses other characters. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 L3](../03-c4-model/03-component.md) | `Programming contest Book 00/TREE/Tri.cpp` | `tests/contest_book_tests.cpp` | Implemented |
| FR-05 | Binary, ternary and interpolation search find a value in a sorted array, and agree with a plain look-up on empty and tiny arrays. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§10](../02-arc42/10-quality-requirements.md) | `Programming contest Book 00/Searching and sorting/Searching/Binary search.cpp`, `Programming contest Book 00/Searching and sorting/Searching/Ternary search.cpp`, `Programming contest Book 00/Searching and sorting/Searching/Interpolation Search.cpp` | `tests/contest_book_tests.cpp` | Implemented |
| FR-06 | Insertion, selection, bubble and merge sort. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Programming contest Book 00/Searching and sorting/Sorting/Insertion Sort.cpp`, `Programming contest Book 00/Searching and sorting/Sorting/Selection Sort.cpp`, `Programming contest Book 00/Searching and sorting/Sorting/Boubble Sort.cpp`, `Programming contest Book 00/Searching and sorting/Sorting/MergeSort.cpp` (empty file) | None (no automated test) | Partial |
| FR-07 | Number theory helpers: GCD, LCM, extended GCD, prime sieve and array rotation. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§10](../02-arc42/10-quality-requirements.md) | `Programming contest Book 00/Number Theory/LCM.cpp`, `Programming contest Book 00/Number Theory/ExtendedGCD.cpp`, `Programming contest Book 00/Number Theory/LinearSieve.cpp`, `Programming contest Book 00/Number Theory/ArrayRotate.cpp` | `tests/contest_book_tests.cpp` | Implemented |
| FR-08 | Bit manipulation: check, set, toggle, rightmost set bit, reverse bits and count set bits. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Programming contest Book 00/Tecnique/CheckOnOffBit.cpp`, `Programming contest Book 00/Tecnique/TOGGLE.cpp`, `Programming contest Book 00/Tecnique/Right Most Set Bit.cpp`, `Programming contest Book 00/Tecnique/ReverseIntergerBit.cpp`, `Programming contest Book 00/Number Theory/Kernighans's Algo(count set bit in a number).cpp` | None (no automated test) | Implemented |
| FR-09 | Graph algorithms: BFS, DFS, adjacency list and matrix, connected components, cycle detection and SCC. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `Programming contest Book 00/Graph/BFS.cpp`, `Programming contest Book 00/Graph/DFS.cpp`, `Programming contest Book 00/Graph/Find Cycle.cpp`, `Programming contest Book 00/Graph/Adjacency List.cpp`, `Programming contest Book 00/Graph/Adjacency Matrix.cpp`, `Programming contest Book 00/Graph/Find Connected Components.cpp`, `Programming contest Book 00/Graph/SCC.cpp` (empty file) | None (no automated test) | Partial |
| FR-10 | Dynamic programming and greedy examples: subset sum and fractional knapsack. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `Programming contest Book 00/Dynamic Programming/Subset Sum.cpp`, `Programming contest Book 00/Greedy Tecnique/Knapsack.cpp` | `tests/contest_book_tests.cpp` (subset sum only) | Partial |
| FR-11 | Prefix sum, Kadane's algorithm and sliding window sums. Sliding window refuses a window size outside the array. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#input-validation) | `Programming contest Book 00/Tecnique/PrefixSum.c++`, `Programming contest Book 00/Tecnique/Kadane's.cpp`, `Programming contest Book 00/Advance/Sliding Window Technique.cpp` | `tests/contest_book_tests.cpp` | Implemented |
| FR-12 | STL examples: iterators, vectors, pairs, sets and maps. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Programming contest Book 00/STL/iterator.cpp`, `Programming contest Book 00/STL/Set/set.cpp`, `Programming contest Book 00/STL/Map/Order Maps.cpp` | None (no automated test) | Unverified |
| FR-13 | Web course exercises: CSS and JavaScript from two course days. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [C4 L2](../03-c4-model/02-container.md) | `SIGMA WEB DEV/Day 2/index.css`, `SIGMA WEB DEV/Day 1/style.css`, `SIGMA WEB DEV/Day 1/script.js` (empty file) | None (no automated test) | Partial |
| FR-14 | Pandas exercises. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `Pandas/PandasApp/test.py` (empty file) | None (no automated test) | Not implemented |
| FR-15 | Reference books, notes and certificates are kept as files. | `README.md`, `Online Certificates/README.md` | [§5](../02-arc42/05-building-block-view.md), [C4 L2](../03-c4-model/02-container.md) | `Book/Operating System Notes.pdf`, `Online Certificates/Cisco/Cisco.pdf`, `Online Certificates/CodeChef/Codechef.pdf` | None (no automated test) | Partial |
| FR-16 | Stack reports an underflow on an empty pop and on an empty top, on the error stream. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#error-handling) | `Programming contest Book 00/Data Structure/Stack.cpp` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Standard C++ library only, with no third-party code. | Inferred from code | [ADR-0004](../04-adr/0004-standard-cpp17-without-dependencies.md) | `Programming contest Book 00/`, `tests/contest_book_tests.cpp` | None (no automated test) | Implemented |
| NFR-02 | Each program reads input from, and writes output to, the console. | Inferred from code | [ADR-0005](../04-adr/0005-console-input-and-output.md) | `Programming contest Book 00/Data Structure/Stack.cpp`, `Programming contest Book 00/Searching and sorting/Searching/Ternary search.cpp` | None (no automated test) | Implemented |
| NFR-03 | Selected snippets are checked by automated tests. | `README.md` (Tests section) | [ADR-0003](../04-adr/0003-tests-include-programs-unchanged.md), [§10](../02-arc42/10-quality-requirements.md) | `tests/contest_book_tests.cpp` | `tests/contest_book_tests.cpp` | Partial |
| NFR-04 | Each snippet is one stand-alone file that compiles with one command. | `README.md` (How to Use), [ADR-0002](../04-adr/0002-one-self-contained-program-per-file.md) | [§10](../02-arc42/10-quality-requirements.md) | `Programming contest Book 00/` | None (no automated test) | Partial |
| NFR-05 | Prompts and messages are in English. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#internationalisation) | `Programming contest Book 00/Advance/Sliding Window Technique.cpp`, `Programming contest Book 00/TREE/Tri.cpp` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 21 (16 FR, 5 NFR) |
| With an automated test | 7 (6 FR, and NFR-03 which is the harness itself) |
| Implemented / Partial / Not implemented / Unverified / Removed | 10 / 8 / 1 / 2 / 0 |

New IDs added in this migration: FR-16, NFR-04 and NFR-05. Existing IDs were kept with their meaning. FR-11 and FR-05 wording was narrowed to what the harness checks.

## Gaps

- **No automated test:** FR-02, FR-03, FR-06, FR-08, FR-09, FR-12, FR-13, FR-14, FR-15, FR-16, NFR-01, NFR-02, NFR-04, NFR-05.
- **Partly tested:** FR-10 (the knapsack file has no check). NFR-03 covers 16 of 74 snippets.
- **Stated but not implemented:** FR-14, the Pandas file `Pandas/PandasApp/test.py` is empty.
- **Documented but empty:** FR-06 (`MergeSort.cpp`), FR-09 (`SCC.cpp`), FR-13 (`script.js`). NFR-04 is partial for the 14 empty snippet files.
- **Defects in implemented requirements:** FR-03 (post-order calls the pre-order function, and the root deletion result is not stored), FR-09 (the directed flag in `Find Cycle.cpp` is inverted), FR-10 (the comparator in `Knapsack.cpp` divides both values by the same weight).
- **Unverified (cannot tell by reading):** FR-02 and FR-12 are plain examples whose output was not checked.
- **Reference gap:** FR-15, the Oracle and Google certificate files named in `Online Certificates/README.md` are not in the repository.

See [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md) for the mitigations.
