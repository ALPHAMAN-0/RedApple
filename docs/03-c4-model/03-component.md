# C4 Level 3: Component, inside the Test Harness

This diagram zooms into the test harness, the only container with meaningful internal structure. It is for developers who change or extend the checks.

## Test Harness

```mermaid
flowchart TB
    snippets["<b>Contest Snippets</b><br/>[Container: C++17 programs]"]
    subgraph harnessBoundary ["Test Harness [Container: C++17 test program]"]
        includes["<b>Snippet Includes</b><br/>[Component: namespaced #include]<br/>Pulls in 16 snippets with main renamed to programMain"]
        check["<b>Check Macro</b><br/>[Component: CHECK macro]<br/>Counts checks and failures and prints the line of each failure"]
        capture["<b>Output Capture</b><br/>[Component: printed helper]<br/>Redirects cout to a string for message checks"]
        tests["<b>Test Functions</b><br/>[Component: nine static functions]<br/>Call the snippets and compare results with CHECK"]
        runner["<b>Test Runner</b><br/>[Component: main]<br/>Runs all test functions and prints N/M checks passed"]
    end

    includes -->|"Provides functions to<br/>[C++ namespaces]"| tests
    tests -->|"Records each result with<br/>[CHECK]"| check
    tests -->|"Captures printed text with<br/>[cout redirect]"| capture
    runner -->|"Calls each test function<br/>[function call]"| tests
    includes -->|"Includes unchanged code from<br/>[#include]"| snippets

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class snippets c4container
    class includes,check,capture,tests,runner c4component
    style harnessBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Snippet Includes | Component | `#define main programMain`, namespaces | Includes 16 snippet files unchanged, each in its own namespace. Source: `tests/contest_book_tests.cpp` lines 28 to 73. |
| Check Macro | Component | `CHECK(cond)` | Increments the check count and reports a failure with its line number. |
| Output Capture | Component | `std::streambuf` swap | Collects what a program printed, so messages can be checked. |
| Test Functions | Component | Nine `static void test...()` functions | Compare each snippet's results with expected values. |
| Test Runner | Component | `int main()` | Runs the nine test functions, prints the pass count, returns 1 if any check failed. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Snippet Includes | Test Functions | Provides the snippet functions | Namespaces |
| Test Functions | Check Macro | Records each result | `CHECK` |
| Test Functions | Output Capture | Checks printed messages | `cout` redirect |
| Test Runner | Test Functions | Runs every test in order | Function call |
| Snippet Includes | Contest Snippets | Reads the snippet source | `#include` |

**Evidence:** `tests/contest_book_tests.cpp`

## Other containers

No component diagram for Contest Snippets: each file is a stand-alone program with its own `main()`, so its structure is the file itself and the topic folders are listed in [arc42 section 5](../02-arc42/05-building-block-view.md).

No component diagram for Editor Configuration, Web Course Files or Reference Files: they are configuration or static files with no internal modules.
