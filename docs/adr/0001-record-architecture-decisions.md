# ADR-0001: Record architecture decisions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is unknown because no file in the repo records when the decision was made.

## Context

RedApple is a collection of study material: C++ snippets, a test file, reference PDFs, course notes and a few web and Pandas files. Its structure and tooling choices are visible only in the files themselves. Before this ADR there was no place that explained why the layout looks the way it does. The root `ARCHITECTURE.md` describes the directory map, but it does not record decisions or their alternatives.

## Decision

We record architecture decisions as numbered Markdown files in `docs/adr/`, using the Nygard format. A new decision gets a new ADR. An accepted ADR is never rewritten; it is superseded by a newer ADR.

## Alternatives Considered

### Alternative 1: Keep decisions inside README.md or ARCHITECTURE.md
- **Pros**: One place that already exists. No new folder.
- **Cons**: No status, no history, and no way to mark a decision as replaced.
- **Why not**: (inferred) The repo has no rule for how such notes change over time, so old choices would be lost when the text is edited.

### Alternative 2: Keep decisions in an external wiki or issue tracker
- **Pros**: Easy to edit in a browser.
- **Cons**: Not versioned with the code. Links can break and the history is outside the repository.
- **Why not**: (inferred) The repo's docs-as-code rule keeps documentation next to the code it describes.

## Consequences

### Positive
- Decisions are versioned with the files they describe.
- Readers can see which decisions are current and which were replaced.

### Negative
- One more folder to keep up to date.
- Authors must write a short ADR for each new decision.

### Risks
- ADRs can drift from the code if a pull request changes a decision without a new ADR.
