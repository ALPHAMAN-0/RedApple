# ADR-0005: Programs use console input and output

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is unknown because no file in the repo records when the decision was made.

## Context

The snippets are meant to be run, changed and experimented with by a learner. Most of them are short. Many use `cin` to read values and `cout` to print results, and they print English prompts such as "Enter a size" or "how many words are there?". Some snippets hard-code their sample data instead, for example the graph in `Programming contest Book 00/Graph/BFS.cpp`.

## Decision

Each program reads its input from standard input and writes its results to standard output. Prompts are printed to the same console. No program reads or writes files, opens sockets or shows a window.

## Alternatives Considered

### Alternative 1: Read input from files
- **Pros**: Easy to repeat the same input.
- **Cons**: Learners need extra files to run each example.
- **Why not**: (inferred) No input files exist in the repo.

### Alternative 2: Build a graphical interface
- **Pros**: Easier to see visual results, such as tree shapes.
- **Cons**: Much more code. Needs a GUI library, which conflicts with ADR-0004.
- **Why not**: (inferred) The repo has no GUI code.

### Alternative 3: Hard-code sample data and print the result
- **Pros**: Runs with no typing.
- **Cons**: The learner has to edit the source to try another case.
- **Why not**: Some snippets already do this (for example the BFS graph). This is a mixed practice and is not forbidden, but it is not the main pattern.

## Consequences

### Positive
- Every program can be run from a terminal in the same way.
- The tests can call the same functions without reading the console.

### Negative
- Input checks are not consistent. Some programs reject bad input, and others do not.
- Most programs have no automated check of their output.

### Risks
- A program that reads a value that is never entered can loop or print wrong results. This is not checked by any test.
