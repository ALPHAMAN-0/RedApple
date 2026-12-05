# 11. Risks and Technical Debt

Each item was seen in the files. Each has a suggested mitigation. Nothing here was run.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | Empty files look like programs. | 14 snippet files are empty or whitespace only, for example `Programming contest Book 00/Graph/SCC.cpp` and `Programming contest Book 00/Searching and sorting/Sorting/MergeSort.cpp`. The Pandas file `Pandas/PandasApp/test.py` and the web file `SIGMA WEB DEV/Day 1/script.js` are empty too. | Fill each file or remove it. Keep a list of planned files in the README. |
| R-02 | Bug in the binary search tree post-order print. | `Programming contest Book 00/TREE/BST.cpp`: `PostOrder` calls `PreOrder` on the child subtrees, so the output is not post-order. | Call `PostOrder` on both children. Add a test in `tests/contest_book_tests.cpp`. |
| R-03 | Root deletion is not stored. | `Programming contest Book 00/TREE/BST.cpp`: `main` ignores the value returned by `DeleteNode`, so a new root is not stored in `Head`. | Assign the returned pointer to `Head`. |
| R-04 | Edge direction flag is inverted. | `Programming contest Book 00/Graph/Find Cycle.cpp`: `addEdge` adds the reverse edge when `directed` is true. | Swap the branches, and add a test for both graph types. |
| R-05 | Wrong comparator in fractional knapsack. | `Programming contest Book 00/Greedy Tecnique/Knapsack.cpp`: `compare` divides both values by the second item's weight. | Divide each value by its own weight. |
| R-06 | Comment does not match the call. | `Programming contest Book 00/Graph/BFS.cpp`: the comment says the traversal starts at vertex 0, but `main` calls `bfs(adj, 4)`. | Make the comment and the call agree. |
| R-07 | Name does not match the algorithm. | `Programming contest Book 00/Number Theory/LinearSieve.cpp` names a linear sieve, but the code marks multiples from each prime's square, which is the Sieve of Eratosthenes pattern. (inferred from the code) | Rename the function or the file, and note the algorithm in a comment. |
| R-08 | Duplicate folder with a trailing space. | `Programming contest Book 00/Bit Manupulations/` and a second folder with the same name and a trailing space both hold the same bit-manipulation file. | Keep one folder. Check that no other file refers to the second one. |
| R-09 | Misspelled names. | Folders named Tecnique and Bit Manupulations under `Programming contest Book 00/`. Files named Monotomic Stack, Dequeu, Boubble Sort and Tri, in the same folder tree. | Rename in one pull request. Update the test harness includes in the same change. |
| R-10 | Low test coverage. | The harness checks 16 of 74 snippet files. | Add checks for the most used topics first. |
| R-11 | No automated run of the harness. | No GitHub workflow folder exists in the repo. | Add a CI workflow that compiles the harness with g++ and C++17. |
| R-12 | Editor config points to missing files. | `HTML CSS and JS/.vscode/tsconfig.json` sets the source folder to a `src` folder, and `HTML CSS and JS/.vscode/launch.json` opens an `index.html` page. Neither exists. | Remove the unused config, or add the missing files. |
| R-13 | Promised certificate sources are missing. | `Online Certificates/README.md` names Oracle and Google, but no folder for either exists. | Add the files, or remove the names from the README. |
| R-14 | Stack underflow returns a valid value. | `Programming contest Book 00/Data Structure/Stack.cpp` returns -1 on an empty pop, the same value a user can store. | Return a flag or throw an exception, and document the choice. |
| R-15 | Memory is not freed. | `Programming contest Book 00/TREE/Tri.cpp` and `Programming contest Book 00/TREE/BST.cpp` call `new` without `delete`. | Low impact for short programs. Add a note, or free the nodes at the end of `main`. |
| R-16 | Names with special characters. | Some file names contain apostrophes, parentheses or an asterisk. One example is the Kernighan bit-count file in the Number Theory folder. Shell commands need quoting. | Quote the path in commands. Rename files when convenient. |
