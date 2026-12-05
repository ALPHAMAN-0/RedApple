# Architecture Decision Records

This folder holds the architecture decision records (ADRs) for the RedApple repository. Each ADR explains one decision, the alternatives, and the consequences. The format follows Michael Nygard's style. See [ADR-0001](0001-record-architecture-decisions.md) for why we keep ADRs, and [template.md](template.md) for the blank form.

Rules:
- A new decision gets a new ADR with the next number.
- An accepted ADR is not rewritten. To change a decision, write a new ADR that supersedes it and update the old status line.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | unknown |
| [0002](0002-one-self-contained-program-per-file.md) | One self-contained program per file, grouped by topic | accepted | unknown |
| [0003](0003-tests-include-programs-unchanged.md) | Tests include the programs unchanged | accepted | unknown |
| [0004](0004-standard-cpp17-without-dependencies.md) | Use the C++ standard library only, targeting C++17 | accepted | unknown |
| [0005](0005-console-input-and-output.md) | Programs use console input and output | accepted | unknown |

The dates are unknown because no file in the repo records when each decision was made. The ADRs were reconstructed from the code on 2026-12-05.
