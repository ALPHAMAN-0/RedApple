# RedApple documentation

This folder documents the RedApple repository. The repo is a collection of C++ study snippets, a test harness, and reference material. The docs describe what the code does, where it lives, and why it is built that way.

## What is in this folder

| Folder or file | Holds |
|----------------|-------|
| [architecture/](architecture/README.md) | The arc42 architecture documentation, in twelve sections. |
| [adr/](adr/README.md) | Architecture decision records. Each file records one decision. The template is in [adr/template.md](adr/template.md). |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | The requirements traceability matrix. It links each requirement to its design, code and tests. |

## Docs as code

These rules apply to every change in this repo:

1. Docs live in the repo, next to the code they describe. They are Markdown files, and diagrams are written in Mermaid so that they render on GitHub.
2. A change to the code and the docs that describe it go in the same pull request.
3. A new architectural decision gets a new ADR in `docs/adr/`. An accepted ADR is never rewritten. To change a decision, write a new ADR that supersedes the old one.
4. The requirements traceability matrix gets one row for every new requirement.
5. Docs must not contain secrets. Environment variable names may appear, but their values may not.

## Status of this docs set

Written on 2026-12-05 from a static reading of the files. Nothing was compiled, run or tested while writing. The test harness result is not recorded here. The root `ARCHITECTURE.md`, `CLAUDE.md` and the root `README.md` are not changed by this docs set.
