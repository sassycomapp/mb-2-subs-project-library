---
title: "README"
updated: "2026-12-26"
doc-id: "mb-63480a27"
---
# Mybizz-Subs (mb-2-subs) — Project Library

The project library of Mybizz-Subs (`mb-2-subs`), the Mybizz platform for businesses whose income is recurring memberships and subscriptions. It holds every document, decision and PDLF record of the project, and is the GBrain source `mb-2-subs-project-library`. It holds no application code: the code is in `mb-2-subs-app1`, `mb-2-subs-app2`, `mb-2-subs-app3` and `mb-2-subs-deploy`, in the folders beside it.

The repository is public. No secret, key or client data is ever committed to it.

## Start here

| Document | What it holds |
|---|---|
| `AGENTS.md` | The rules every agent follows in this library |
| [[[mb-2-subs-project-library:docs-local/mb-2-subs-concept]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/docs-local/mb-2-subs-concept.md) | What Mybizz-Subs is, who it serves, its hard rules and its price |
| [[[mb-2-subs-project-library:docs-local/mb-2-subs-architecture-reference]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/docs-local/mb-2-subs-architecture-reference.md) | The architecture decisions and facts that govern the build: the build standard |
| [[[mb-2-subs-project-library:docs-local/mb-2-subs-architecture-explainer]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/docs-local/mb-2-subs-architecture-explainer.md) | How Mybizz-Subs is built and why, in plain language |

## Folders

| Folder | What it holds |
|---|---|
| `adr-local\` | Decisions about the project as a whole. A decision about one feature is in that feature's folder |
| `assets-local\` | The source files of the brand: logos, images and fonts |
| `docs\` | `agents\`: the configuration of the Matt Pocock skills |
| `docs-local\` | The project's own working documents, listed above; the design folder of every run in `design\`; the documents of each release in `releases\` |
| `docs-standard-local\` | The standard documents every project keeps, modelled on `project-library-global\docs-standard-global\` |
| `features\` | The project's own features and its adaptations of shared features, one folder each |
| `guides-local\` | The client-facing guides and the video scripts |
| `legal-local\` | The default clauses the clause builder offers the client, and Mybizz's agreements with the client: blank texts only, never a signed agreement or a client's details |
| `pdlf-outputs\` | One folder per PDLF step (`a01` to `f46`): the Step Receipt, the test evidence and a copy of every output |
| `pdlf-tickets\` | The build tickets, one markdown file each |
| `planned-work\` | The project's planned work, one file per task, each stating why it waits and what releases it. A finished task's file is deleted |
| `policy-local\` | Policies that belong to this project only |
| `pre-project\` | The three pre-project files of a new application |
| `prompts-local\` | Prompts that belong to this project only |
| `reference-platform-local\` | A reference platform's source code, documentation and notes. Never committed |
| `reports-local\` | Reports from skills run outside a PDLF step, one folder per skill family |
| `sessions\` | Session pages written at close-out |
| `specifications-local\` | Specifications that belong to this project only |
| `standard-operating-procedures-local\` | Procedures that belong to this project only |
| `temp\` | Temporary files. Never committed |
| `templates-local\` | Templates that belong to this project only |
| `wip\` | Work not yet in its permanent place |

## How this library is worked on

Claude Code works on the project in its workspace, `Projects-Subs`, which loads `AGENTS.md`. PDLF runs from `C:\pdlf` and writes here only what belongs to this project. A PDLF run saves the project's own repositories with `pdlf-commit.sh`; every other commit is David's.

The features each project uses are in [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md). How feature folders are organised is in [[[default:docs-standard-global/docstd-feature-organisation]]](C:/dev/project-library-global/docs-standard-global/docstd-feature-organisation.md).
