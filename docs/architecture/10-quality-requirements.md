# 10. Quality Requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality of RedApple"] --> L["Learnability"]
    Q --> C["Correctness of examples"]
    Q --> P["Portability"]
    Q --> M["Maintainability"]
    L --> L1["One idea per file"]
    L --> L2["Console prompts for every program"]
    C --> C1["Tested snippets give expected results"]
    P --> P1["Standard library only"]
    P --> P2["C++17 in the documented command"]
    M --> M1["Topic folders"]
    M --> M2["No empty or misnamed files"]
```

## Quality scenarios

The targets below are inferred from the repo's purpose. The repo does not state numeric targets. No measurement has been recorded.

| ID | Quality | Scenario | Measure | Current state |
|----|---------|----------|---------|---------------|
| QS-01 | Learnability | A learner compiles one snippet with one command. | Command works without other files. (inferred target) | Command is documented in `README.md`. Not run while writing this set. |
| QS-02 | Correctness | A developer runs the test harness after a change. | Exit code 0 and all 43 checks pass. | The harness exists. Its result is not recorded in the repo. |
| QS-03 | Portability | A learner builds the harness with a stock C++17 compiler. | Builds with no extra library. | The code uses only standard headers. Not verified on any compiler. |
| QS-04 | Honesty of content | A reader checks which snippets are real. | Every empty file is listed in the docs. | 14 snippet files are empty or whitespace only. They are listed in [5. Building block view](05-building-block-view.md) and in [11. Risks and technical debt](11-risks-and-technical-debt.md). |

## Test coverage

| Measure | Value |
|---------|-------|
| Snippet files | 74 |
| Snippet files checked by the harness | 16 |
| Checks in the harness | 43 |
| Snippet files with no automated check | 58 |

Counts come from a static reading of the file tree and the test file. They are not a coverage tool result.
