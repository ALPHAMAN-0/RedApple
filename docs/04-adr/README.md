# Architecture Decision Records

This folder records the significant technical decisions of RedApple in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-one-self-contained-program-per-file.md) | One Self-Contained Program per File, Grouped by Topic | accepted | 2025-02-26 |
| [0003](0003-tests-include-programs-unchanged.md) | Tests Include the Programs Unchanged | accepted | 2026-11-25 |
| [0004](0004-standard-cpp17-without-dependencies.md) | Use the C++ Standard Library Only, Targeting C++17 | accepted | 2025-02-26 |
| [0005](0005-console-input-and-output.md) | Programs Use Console Input and Output | accepted | 2025-02-26 |

The dates are the earliest git evidence for each decision. The records were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. The template is in [template.md](template.md).

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and include it in the same commit (or pull request) as the code change.
3. Set `status: accepted` once the change is on `main`, and add a row to this table and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the content of the old ADR.
