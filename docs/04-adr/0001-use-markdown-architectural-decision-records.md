---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this repository were not written down, so the reasons behind the current layout are hard to recover. The root `ARCHITECTURE.md` maps the directories but does not record decisions or their alternatives. How should decisions be recorded so they stay next to the files they describe and are easy to review?

## Decision Drivers

* Decisions must stay in the repository, versioned with the files they describe.
* A reader must see the options and the reasons, not only the result.
* The format must be plain Markdown that renders on GitHub.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs in `docs/adr/`
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown in the repository, it is reviewed with the code, and its structure records options and trade-offs, not only the outcome.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because a new reader can see why the layout is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

The ADR index in [README.md](README.md) lists every record, and [arc42 section 9](../02-arc42/09-architecture-decisions.md) links to each one. A change to the layout that has no matching ADR is a review finding.

## Pros and Cons of the Options

### Nygard-style ADRs in `docs/adr/`

* Good, because the earlier record of this decision used this format, so no content is lost.
* Bad, because it has no front matter for status or date, which makes the index harder to keep correct (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit in a browser.
* Bad, because it is not versioned with the code and its links can break (inferred).

### No written records

* Good, because nothing needs to be written.
* Bad, because the reasons for the layout are lost over time (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `docs/adr/` (added in commit `d0c4605`), `ARCHITECTURE.md`. This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed. MADR: https://adr.github.io/madr/
