---
status: accepted
date: 2025-02-26
decision-makers: project maintainers
---

# Programs Use Console Input and Output

## Context and Problem Statement

The snippets are meant to be run, changed and tried by a learner. Most are short. How should a program receive its input and show its results so that every program works the same way?

## Decision Drivers

* Every program runs from a terminal in the same way.
* A learner can type a different input without editing the file.
* The test harness can call the same functions without the console.

## Considered Options

* Standard input and standard output, with English prompts
* Read input from files
* A graphical interface
* Hard-coded sample data in the source

## Decision Outcome

Chosen option: "Standard input and standard output, with English prompts", because it is the simplest way for a learner to run any snippet, and it needs no extra library (see [ADR-0004](0004-standard-cpp17-without-dependencies.md)).

### Consequences

* Good, because every program can be run from a terminal the same way.
* Good, because the tests can call the same functions without reading the console.
* Bad, because input checks are not consistent. Some programs reject bad input, and others do not (see [arc42 section 8](../02-arc42/08-crosscutting-concepts.md#input-validation)).
* Bad, because most programs have no automated check of their output.

### Confirmation

The programs use `cin` and `cout`, and they print English prompts such as "Enter a size". No snippet opens a file, a socket or a window (checked by reading the files and by searching for file-stream and GUI headers). Some snippets hard-code sample data instead, for example the graph in `Programming contest Book 00/Graph/BFS.cpp`. That is a mixed practice that is not forbidden.

## Pros and Cons of the Options

### Read input from files

* Good, because the same input can be repeated.
* Bad, because a learner needs extra files for each example, and no input files exist in the repository (inferred).

### A graphical interface

* Good, because visual results, such as tree shapes, are easier to see.
* Bad, because it needs a GUI library, which conflicts with ADR-0004 (inferred). The repository has no GUI code.

### Hard-coded sample data

* Good, because the program runs with no typing.
* Bad, because the learner must edit the source to try another case. Some snippets already do this, so it is a mixed practice (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Programming contest Book 00/Number Theory/LinearSieve.cpp`, `Programming contest Book 00/Graph/BFS.cpp`, `Programming contest Book 00/Data Structure/Stack.cpp` (first added in commit `1c15eba`, 2025-02-26). The original reasoning was not recorded; points marked (inferred) are reconstructed.
