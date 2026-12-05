# arc42: architecture of RedApple

RedApple is a study repository. It holds 74 stand-alone C++ snippet files grouped by topic, a test harness that checks 16 of them, reference PDFs and notes, and a few web, Pandas and certificate files. There is no server, no database and no build system. Each program is compiled by hand or from the editor and runs in a terminal. The diagrams are in [C4 model](../03-c4-model/README.md) and the decisions are in [ADR](../04-adr/README.md).

| § | Section | Summary for RedApple |
|---|---------|----------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | The study purpose, key features, five quality goals and stakeholder roles. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Standard C++ library only, C++17 target, console I/O, no CI. |
| 3 | [Context and scope](03-context-and-scope.md) | The learner, the maintainer, the compiler and VS Code. No network or data interfaces. |
| 4 | [Solution strategy](04-solution-strategy.md) | One file per algorithm, standard library only, console I/O, a plain test harness. |
| 5 | [Building block view](05-building-block-view.md) | The topic folders, the test harness, the editor config, the web files and the reference files. |
| 6 | [Runtime view](06-runtime-view.md) | Three ways code runs: one snippet, the test harness, and the editor build task. |
| 7 | [Deployment view](07-deployment-view.md) | Runs on the learner's machine. Build commands from the README. No hosting. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Console I/O, in-memory data, uneven input checks, error reporting, testing. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Index of the five ADRs. |
| 10 | [Quality requirements](10-quality-requirements.md) | Learnability, correctness of examples, portability, and honest content. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Empty files, known defects in several snippets, low test coverage, and missing CI. |
| 12 | [Glossary](12-glossary.md) | Algorithm and data-structure terms used in the repository, plus the docs terms. |

## Quick tour

Read §1 for the purpose, §3 for the context, §4 for the strategy and §5 for the parts. The C4 pages [Level 1](../03-c4-model/01-system-context.md) and [Level 2](../03-c4-model/02-container.md) show the same parts as diagrams. The requirements are in the [RTM](../05-rtm/README.md).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `Programming contest Book 00/`, `tests/contest_book_tests.cpp`
