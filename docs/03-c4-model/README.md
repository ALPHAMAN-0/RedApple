# C4 Model

The C4 model shows the architecture as maps at different zoom levels, from the whole system down to its parts. These pages are the single source of the diagrams: [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The repository as one box, its people and the external tools it uses | Everyone |
| 2 | [Container](02-container.md) | The runnable and stored parts: snippet programs, test harness, files | Technical readers |
| 3 | [Component](03-component.md) | The parts inside the test harness | Developers |
| 4 | [Code](04-code.md) | Classes or entities of one component, only where useful | Developers |
| + | [Deployment](05-deployment.md) | Where the containers run | Developers |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element has a name, a type in brackets, a technology (for containers and components) and a one-line responsibility.
2. Every arrow has a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that gives its level and scope.
4. A diagram has about 20 elements at most.
5. Names are the same in every level, in arc42, in the ADRs and in the RTM. The names are listed in the glossary in [arc42 section 12](../02-arc42/12-glossary.md).
6. Only what exists in the code or its configuration is drawn. Platform behaviour that the code relies on is marked `(inferred)`.

**Evidence:** `README.md`, `ARCHITECTURE.md`, `tests/contest_book_tests.cpp`, `HTML CSS and JS/.vscode/tasks.json`
