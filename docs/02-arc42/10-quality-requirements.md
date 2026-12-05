# 10. Quality Requirements

The quality goals from [section 1](01-introduction-and-goals.md) become scenarios here. The repository states no numeric targets, so the measures are either taken from the repository or marked `Target not defined`. The requirement IDs point to the [RTM](../05-rtm/README.md#non-functional-requirements).

## Quality tree

```mermaid
flowchart LR
    Q["Quality of RedApple"] --> L["Usability: learnability"]
    Q --> C["Functional correctness"]
    Q --> P["Portability"]
    Q --> M["Maintainability"]
    Q --> H["Honest content"]
    L --> QS1["QS-01"]
    C --> QS2["QS-02"]
    C --> QS3["QS-03"]
    P --> QS4["QS-04"]
    M --> QS5["QS-05"]
    H --> QS6["QS-06"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Learnability | A learner compiles one snippet with one command. | Target not defined. The README gives the command, which was not run here. | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-02 | Correctness | A developer runs the harness after a change. | Exit code 0 and every check passes. The result is not recorded in the repository. | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-03 | Correctness | A reader checks the tiny-array cases (empty and one-element input). | Covered by the harness after commit `8565284`. | FR-05, FR-07 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-04 | Portability | A learner builds the harness with a stock C++17 compiler. | Builds with no extra library. Not verified on any compiler. | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-05 | Maintainability | A reader finds the snippet for a topic. | Topic folder named in the README. Target not defined. | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-06 | Honesty of content | A reader checks which snippets are real. | Every empty file is listed in this docs set. 14 snippet files are empty. | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Test coverage

| Measure | Value |
|---------|-------|
| Snippet files | 74 |
| Snippet files checked by the harness | 16 |
| Checks in the harness | 43 |
| Snippet files with no automated check | 58 |

Counts come from a static reading of the file tree and the test file. They are not a coverage-tool result.

**Evidence:** `tests/contest_book_tests.cpp`, `README.md`, `Programming contest Book 00/`
