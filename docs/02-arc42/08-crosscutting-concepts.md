# 8. Crosscutting Concepts

Concepts that affect several snippets. Each one is based on source files named below.

## Authentication and authorisation

Not applicable: no users, accounts or access checks exist in the code.

## Persistence

Not applicable: data lives in memory while a program runs. The snippets write nothing to a file, database or cache. The trie, the stack and the binary search tree are built from input on each run.

## Input validation

Validation is not consistent across snippets. Examples:

- `Programming contest Book 00/Advance/Sliding Window Technique.cpp` rejects a window size outside the array range and prints a message.
- `Programming contest Book 00/Dynamic Programming/Subset Sum.cpp` refuses negative numbers and a negative sum, with a message.
- `Programming contest Book 00/TREE/Tri.cpp` skips a word that has a character outside `a` to `z`, and prints a message.
- Most other snippets read values with `cin` and do not check them.

## Error handling

- `Programming contest Book 00/Data Structure/Stack.cpp` prints a message to the error stream on underflow and returns -1. The value -1 can also be a stored number, so a caller cannot tell the two apart (R-14).
- Most other snippets print a message to standard output and return from the function.
- No exceptions are used in the files read.

## Logging

Not applicable: no logging library or log file exists. Output goes to the console only.

## Naming

- Folder and file names use mixed case, spaces and some misspellings. They are kept as they are (R-09).
- Functions and classes follow the style of each file. For example `Linear_Sieve` in `Programming contest Book 00/Number Theory/LinearSieve.cpp`.

## Memory

`Programming contest Book 00/TREE/BST.cpp` and `Programming contest Book 00/TREE/Tri.cpp` allocate nodes with `new` and never call `delete`. The programs end soon after, so the effect is small (R-15). The linked-list snippets do call `delete`.

## Internationalisation

Not applicable beyond one rule: all prompts and messages are in English. No translation or locale support exists.

## Configuration

Not applicable: the snippets have no configuration files. The files in `HTML CSS and JS/.vscode/` configure the editor only.

## Testing

The harness in `tests/contest_book_tests.cpp` checks 16 snippets. Its checks cover stack, queue and deque behaviour, monotonic stacks, three search algorithms, the linear sieve, array rotation on tiny arrays, GCD and LCM, the trie, subset sum input refusal, Kadane's algorithm and prefix sums. See [ADR-0003](../04-adr/0003-tests-include-programs-unchanged.md) and [RTM](../05-rtm/README.md#coverage-summary).

**Evidence:** `tests/contest_book_tests.cpp`, `Programming contest Book 00/Data Structure/Stack.cpp`, `Programming contest Book 00/TREE/Tri.cpp`, `Programming contest Book 00/TREE/BST.cpp`, `Programming contest Book 00/Dynamic Programming/Subset Sum.cpp`, `Programming contest Book 00/Advance/Sliding Window Technique.cpp`
