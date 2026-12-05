# 4. Solution Strategy

The repo solves its goal, clear study examples that run, with a few plain choices. Each choice links to its ADR.

| Area | Choice | Why (short) | Record |
|------|--------|-------------|--------|
| Structure | One topic folder per area, one `.cpp` file per algorithm | Learners can open and run one file. | [ADR-0002](../adr/0002-one-self-contained-program-per-file.md) |
| Language | C++ with standard headers only | Needs no install beyond a compiler. | [ADR-0004](../adr/0004-standard-cpp17-without-dependencies.md) |
| Interface | Console input and output with English prompts | Simple to run and to read. | [ADR-0005](../adr/0005-console-input-and-output.md) |
| Testing | Test file includes selected snippets and renames their `main` | Tests run the real code, not copies. | [ADR-0003](../adr/0003-tests-include-programs-unchanged.md) |
| Decisions | Numbered ADRs in `docs/adr/` | Decisions are versioned with the code. | [ADR-0001](../adr/0001-record-architecture-decisions.md) |
| Build | No build system. Compile each file by hand or from the editor. | No manifest exists to drive a build tool. | [ADR-0002](../adr/0002-one-self-contained-program-per-file.md) |

## Strategy in short

1. Keep each example small and separate.
2. Use only the standard library, so any C++ compiler can build it.
3. Read and write through the console, so every example works the same way.
4. Test a subset of examples with a plain harness, and say which ones are not tested.

## Not chosen

- A web front end or a server: not present in the code.
- A test framework: not used, to avoid a dependency. See [ADR-0003](../adr/0003-tests-include-programs-unchanged.md).

See also [5. Building block view](05-building-block-view.md) for the parts, and [9. Architecture decisions](09-architecture-decisions.md) for the full list.
