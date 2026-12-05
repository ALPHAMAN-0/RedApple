# 12. Glossary

Terms used in the repository and in these docs, sorted alphabetically. The C4 names used in the diagrams are included.

| Term | Meaning in this repository |
|------|----------------------------|
| ADR | Architecture decision record: a short file that explains one decision. See the [ADR index](../04-adr/README.md). |
| Adjacency list | A graph stored as a list of neighbours for each vertex. See `Programming contest Book 00/Graph/`. |
| Adjacency matrix | A graph stored as a square table of edges. |
| arc42 | A template for architecture documents with twelve sections. This folder follows it. |
| BFS | Breadth-first search. Visits a graph level by level using a queue. |
| Binary exponentiation | Raising a number to a power by repeated squaring. |
| Binary search tree (BST) | A tree where each left child is smaller than its parent and each right child is larger. |
| Bit manipulation | Reading or changing single bits of an integer with operators such as AND, OR and shift. |
| C4 model | A set of architecture diagrams at four zoom levels. See the [C4 pages](../03-c4-model/README.md). |
| Competitive programming | Solving timed algorithm problems in a contest. The folder name "Programming contest Book" refers to it. |
| Console | The terminal where a program reads input and prints output. See [ADR-0005](../04-adr/0005-console-input-and-output.md). |
| Container (C4) | A part that runs or stores data separately, such as a program, a harness or a file store. It is not a Docker container. |
| Contest Snippets | C4 name for the `Programming contest Book 00/` programs. |
| Component (C4) | A part inside one container. In this repository, a part of the test harness. |
| DFS | Depth-first search. Visits a graph by following one branch before backtracking. |
| Dynamic programming (DP) | Solving a problem by storing answers to smaller parts. Subset sum is one example. |
| Editor Configuration | C4 name for the files in `HTML CSS and JS/.vscode/`. |
| Extended GCD | The greatest common divisor with two numbers x and y that satisfy Bezout's identity. |
| Fractional knapsack | A greedy method that fills a bag with items sorted by value per weight, taking part of the last item. |
| GCD and LCM | Greatest common divisor, and least common multiple. |
| Kadane's algorithm | Finds the largest sum of a contiguous part of an array in one pass. |
| Mermaid | A text syntax for diagrams. The diagrams in these docs use `flowchart` and `sequenceDiagram`. |
| Monotonic stack | A stack that keeps values in increasing or decreasing order. It answers next-greater and next-smaller questions. |
| MADR | Markdown Architectural Decision Records, the ADR format used here. |
| Prefix sum | An array where each entry is the sum of all values up to that position. |
| Reference Files | C4 name for the PDF, PNG and notes files. |
| RTM | Requirements traceability matrix: a table that links each requirement to its design, code and tests. See [RTM](../05-rtm/README.md). |
| Sieve | A method to find all primes up to a number by crossing out multiples. |
| SCC | Strongly connected component: a group of vertices in a directed graph that can all reach each other. |
| Sliding window | A fixed-size range that moves across an array, so each step reuses the previous sum. |
| STL | The C++ standard template library: containers such as vector, set and map, plus algorithms. |
| Subset sum | Deciding which numbers from a list add up to a target. |
| Test Harness | C4 name for `tests/contest_book_tests.cpp`. |
| Ternary search | A search that splits a sorted array into three parts each step. |
| Trie | A tree of letters where each path spells a word. |
| Interpolation search | A search that guesses the position from the values, for sorted arrays. |
| Web Course Files | C4 name for the CSS and JavaScript files in `SIGMA WEB DEV/`. |

**Evidence:** `Programming contest Book 00/`, `tests/contest_book_tests.cpp`, `docs/04-adr/`
