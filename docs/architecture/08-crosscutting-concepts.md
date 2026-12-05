# 8. Crosscutting Concepts

## Authentication and authorisation

Not applicable: no users, accounts or access checks exist in the code.

## Persistence

Not applicable: all data lives in memory while a program runs. No file, database or cache is written by the snippets. The trie, the stack and the binary search tree are built from input each run.

## Input validation

Validation is not consistent across snippets. Examples observed in the files read:

- `Programming contest Book 00/Advance/Sliding Window Technique.cpp`: rejects a window size outside the array range with a message.
- `Programming contest Book 00/Dynamic Programming/Subset Sum.cpp`: refuses negative numbers and a negative sum with a message.
- `Programming contest Book 00/TREE/Tri.cpp`: skips a word that has a character outside a to z, and prints a message.
- Other snippets read values with `cin` and do not check them.

## Error handling

- The stack class in `Programming contest Book 00/Data Structure/Stack.cpp` prints a message to the error stream on underflow and returns -1. The value -1 is also a valid stored number, so a caller cannot tell the two apart.
- Most other snippets print a message to standard output and return from the function.
- No exceptions are used in the files read.

## Logging

Not applicable: no logging library or log file exists. Results and messages go to the console only.

## Naming

- Folder and file names use mixed case, spaces and some misspellings. They are kept as they are. See [11. Risks and technical debt](11-risks-and-technical-debt.md).
- Functions and classes follow the style of each file. Some use camel case, others use Pascal case or snake case. Example: `Linear_Sieve` in `Programming contest Book 00/Number Theory/LinearSieve.cpp`.

## Memory

Several snippets allocate nodes with `new` and do not free them. The programs end soon after, so the effect is small, but the pattern is visible in `Programming contest Book 00/TREE/Tri.cpp` and `Programming contest Book 00/TREE/BST.cpp`.

## Internationalisation

Not applicable: all prompts and messages are in English. No translation or locale support exists.

## Configuration

Not applicable: the snippets have no configuration files. The editor settings in `HTML CSS and JS/.vscode/` are for the editor only.

## Testing

The harness in `tests/contest_book_tests.cpp` checks 16 snippets. See [ADR-0003](../adr/0003-tests-include-programs-unchanged.md).
