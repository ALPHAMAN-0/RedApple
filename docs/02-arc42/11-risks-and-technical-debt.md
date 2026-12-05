# 11. Risks and Technical Debt

Each item was seen in the files and was not run. Items are ordered by how much they can mislead a learner. Each has a suggested mitigation.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R-01 | Empty files look like programs. | 14 snippet files are empty or whitespace only, for example `Programming contest Book 00/Graph/SCC.cpp` and `Programming contest Book 00/Searching and sorting/Sorting/MergeSort.cpp`. `Pandas/PandasApp/test.py` and `SIGMA WEB DEV/Day 1/script.js` are empty too. | A learner expects code and finds none. | Fill each file or remove it. List planned files in the README. |
| R-02 | Post-order print is wrong. | `Programming contest Book 00/TREE/BST.cpp`, `PostOrder` calls `PreOrder` on both subtrees. | Wrong output for the post-order example. | Call `PostOrder` on both children, and add a check to the harness. |
| R-03 | Root deletion is not stored. | `Programming contest Book 00/TREE/BST.cpp`, `main` ignores the value that `DeleteNode` returns. | After deleting the root, `Head` still points at the old root. | Assign the returned pointer to `Head`. |
| R-04 | Directed flag is inverted. | `Programming contest Book 00/Graph/Find Cycle.cpp`, `addEdge` adds the reverse edge when `directed` is true. | Directed graphs get extra edges, so cycle results are wrong. | Swap the branches and add checks for both graph types. |
| R-05 | Wrong comparator in fractional knapsack. | `Programming contest Book 00/Greedy Tecnique/Knapsack.cpp`, `compare` divides both values by the second item's weight. | Items are sorted in the wrong order, so the total can be wrong. | Divide each value by its own weight. |
| R-06 | Comment does not match the call. | `Programming contest Book 00/Graph/BFS.cpp` says the traversal starts at vertex 0, but `main` calls `bfs(adj, 4)`. | Misleading example. | Make the comment and the call agree. |
| R-07 | Name does not match the algorithm (inferred). | `Programming contest Book 00/Number Theory/LinearSieve.cpp` is named as a linear sieve, but it marks multiples from each prime's square, which is the Sieve of Eratosthenes pattern. | Misleading name. | Rename the function or the file, and note the algorithm in a comment. |
| R-08 | Duplicate folder with a trailing space. | `Programming contest Book 00/Bit Manupulations/` and a folder with the same name plus a trailing space both hold the same bit-manipulation file. | Confusing paths and duplicate work. | Keep one folder, after checking that nothing refers to the other. |
| R-09 | Misspelled names. | Folders `Tecnique` and `Bit Manupulations`. Files `Monotomic Stack`, `Dequeu`, `Boubble Sort`, `Tri`. | Harder to search. | Rename in one change, and update the harness includes in the same change. |
| R-10 | Low test coverage. | The harness checks 16 of 74 snippet files. | Most snippets can break unnoticed. | Add checks for the most-used topics first. |
| R-11 | The harness does not run automatically. | No GitHub workflow folder exists. | Regressions are found only if someone runs it. | Add a CI workflow that compiles the harness with `g++ -std=c++17`. |
| R-12 | Editor config points to missing files. | `HTML CSS and JS/.vscode/tsconfig.json` sets `rootDir` to `src`, and `launch.json` opens `index.html`. Neither exists. | Tasks fail or do nothing. | Remove the unused config, or add the missing files. |
| R-13 | Promised certificate sources are missing. | `Online Certificates/README.md` names Oracle and Google. No folder for either exists. | The README describes files that are not there. | Add the files, or remove the names from the README. |
| R-14 | Stack underflow returns a valid value. | `Programming contest Book 00/Data Structure/Stack.cpp` returns -1 on an empty pop, the same value a user can store. | A caller can misread a stored -1 as underflow. | Return a flag or throw an exception, and document the choice. |
| R-15 | Memory is not freed. | `Programming contest Book 00/TREE/Tri.cpp` and `Programming contest Book 00/TREE/BST.cpp` call `new` without `delete`. | Low impact for short programs. | Add a note, or free the nodes at the end of `main`. |
| R-16 | File names with special characters. | Names with apostrophes, parentheses or an asterisk, for example `Number Theory/Kernighans's Algo(count set bit in a number).cpp`. | Shell commands need quoting. | Quote paths in commands. Rename files when convenient. |

**Evidence:** `Programming contest Book 00/`, `tests/contest_book_tests.cpp`, `HTML CSS and JS/.vscode/`, `Online Certificates/README.md`, `Pandas/PandasApp/test.py`, `SIGMA WEB DEV/Day 1/script.js`
