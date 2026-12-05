# 4. Solution Strategy

The repository reaches its goal, clear study examples that run, with a few plain choices. Each choice links to its record.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Each example is small and separate | One topic folder per area, one `.cpp` file per algorithm | [ADR-0002](../04-adr/0002-one-self-contained-program-per-file.md) |
| Little or nothing to install | C++ with standard headers only | [ADR-0004](../04-adr/0004-standard-cpp17-without-dependencies.md) |
| Every example runs the same way | Console input and output with English prompts | [ADR-0005](../04-adr/0005-console-input-and-output.md) |
| Tests run the real code | The test file includes selected snippets and renames their `main` | [ADR-0003](../04-adr/0003-tests-include-programs-unchanged.md) |
| Quality goal 2, correct examples | Plain harness with a `CHECK` macro, no test framework | [ADR-0003](../04-adr/0003-tests-include-programs-unchanged.md) |
| Quality goal 4, maintainability | Topic folders and one file per algorithm | [ADR-0002](../04-adr/0002-one-self-contained-program-per-file.md) |
| Decisions are kept | Numbered ADRs in `docs/04-adr/` | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Build | No build system. Each file is compiled by hand or from the editor. | [ADR-0002](../04-adr/0002-one-self-contained-program-per-file.md) |

## Strategy in short

1. Keep each example small and separate.
2. Use only the standard library, so any C++ compiler can build it.
3. Read and write through the console, so every example works the same way.
4. Test a subset of examples with a plain harness, and say which ones are not tested.

## Not chosen

- A web front end or a server: not present in the code.
- A test framework: not used, to avoid a dependency ([ADR-0003](../04-adr/0003-tests-include-programs-unchanged.md)).

The decomposition is in [section 5](05-building-block-view.md) and the full list of decisions is in [section 9](09-architecture-decisions.md).

**Evidence:** `README.md`, `tests/contest_book_tests.cpp`, `Programming contest Book 00/`, `HTML CSS and JS/.vscode/tasks.json`
