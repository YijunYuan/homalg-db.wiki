# HomAlgDB Manual

HomAlgDB turns mathematical literature into an inspectable database of source statements, Lean declarations, dependencies, reviews, proof boundaries and concept history. This is the complete English user, contributor, local-agent and operator manual for the implemented system.

**[Open the website](https://yijunyuan.github.io/homalg-db/)** · **[Source repository](https://github.com/YijunYuan/homalg-db)** · **[Install locally](Installation-and-Quick-Start)** · **[CLI command directory](CLI-Reference)** · **[Troubleshooting](Troubleshooting)**

The historical baseline was checked on **November 4, 2026**, against source commit [`553c318`](https://github.com/YijunYuan/homalg-db/tree/553c3187b3f572cb1d6ed2cfcbef94a87f42715a) and HomAlg Horizon fork `0.1.5+homalg.1`. It documents existing behavior, including implementation limits, rather than treating every original requirement as an available feature. [Version and coverage](Manual-Version-and-Coverage) records the compatibility and verification boundary.

The [workflow optimization source update](Manual-Version-and-Coverage#workflow-optimization-overlay) adds isolated workers, frozen author/review handoffs and per-node batch registration. Follow [Parallel Workflow](Parallel-Workflow) for the actual sequence and remaining final gates.

## Choose a starting point

| I want to… | Start here | Then read |
| --- | --- | --- |
| Browse papers, read the Blueprint and interpret node colors | [Website User Guide](Website-User-Guide) | [Status and Fidelity](Status-and-Fidelity) |
| Preview the site on my computer | [Installation and Quick Start](Installation-and-Quick-Start) | [Local Deployment](Local-Deployment) |
| Let a local agent claim and formalize a paper | [Task Claiming and Collaboration](Task-Claiming-and-Collaboration) | [Agent Workflows](Agent-Workflows), [Authoring and Formalization](Authoring-and-Formalization) |
| Coordinate parallel authors and independent reviewers | [Parallel Workflow](Parallel-Workflow) | [CLI Workflow](CLI-Workflow) |
| Know when I personally need to act | [Human Intervention and Reviews](Human-Intervention-and-Reviews) | [Security and Privacy](Security-and-Privacy) |
| Find a command, its options, output or side effects | [CLI Reference](CLI-Reference) | The linked command-category page |
| Integrate with the local service | [HTTP API Reference](HTTP-API-Reference) | [Local Deployment](Local-Deployment), [Data Contracts](Document-and-Data-Contracts) |
| Understand every node/document field | [Node Metadata Reference](Node-Metadata-Reference) | [Document and Data Contracts](Document-and-Data-Contracts), [Schema Field Inventory](Schema-Field-Inventory) |
| Change or deploy the system | [System Architecture](System-Architecture) | [Maintenance and Publishing](Maintenance-and-Publishing), [Configuration Reference](Configuration-Reference) |
| Organize vocabulary or generate concept histories | [Taxonomy and Evolution](Taxonomy-and-Evolution) | [CLI Evolution](CLI-Evolution) |
| Diagnose a failure | [Troubleshooting](Troubleshooting) | The command reference and [Glossary](Glossary) |

## The workflow at a glance

1. **Register and claim.** A document has a stable identity and source record. An authenticated contributor obtains a claim through a PR merged into current main. A pending claim or a local task does not grant ownership.
2. **Prepare private source evidence.** The authorized private literature checkout holds PDFs, page images and transcription evidence. Public Git holds the registered metadata and appropriate source excerpts, not the private PDF library.
3. **Plan and execute local tasks.** The pinned Horizon fork and `homalg plan` coordinate transcription, inventory, source graph, cited statements, source statements and proofs. Each task has a specific write scope and evidence gate.
4. **Review independently.** Routine fidelity, foundation, early-definition and explained-deviation reviews can be completed by genuinely independent agents under the enabled policy. Reports and hashes bind each review to the actual content.
5. **Preserve unresolved mathematics honestly.** A failed proof, cited boundary, changed statement, extra axiom or confirmed source error remains visible. Task completion is not a promise that all theorems are proved.
6. **Validate and submit.** Compiled exports, semantic validation, scope/claim checks, private backup and the submission workflow produce reviewable public changes. Infrastructure and sensitive ownership changes have their own GitHub governance.
7. **Publish and browse.** Main-source validation generates public data, the website and optional data releases. A local SQLite/HTTP service provides another read-only access path to the same kind of snapshot.

Each step has runnable examples and recovery procedures in the chapters below. Examples using `Example2000`, `Example2026`, uppercase identities or session placeholders must be adapted to real records. Examples ending in `--help` are safe syntax previews; they do not execute the illustrated operation.

## How much can an agent do?

An authorized local agent can inspect work, prepare a registration/claim, transcribe and formalize within scope, delegate an independent review, record eligible evidence, validate, back up and submit through the supported workflow. The manual includes concrete coordinator, author and reviewer prompts and the exact commands to use.

The current policy **does not require a human to approve every definition, foundation or routine fidelity review**. Human action remains necessary for unresolved source/mathematical adjudication, protected human decisions, individual public escalation, or GitHub approvals required by repository governance. An operator may also need to provide account access or credentials. The [action matrix](Human-Intervention-and-Reviews#1-decide-who-should-act) explains each case and what an agent must prepare first.

Three records must remain distinct: a **public document claim**, a **local task**, and an **execution lease**. Likewise, **local compilation**, **global proof status**, **source fidelity**, and **GitHub approval** answer different questions. The handbook explains these boundaries wherever they affect a command or displayed result.

## Complete contents

### Getting started and using the site

- [Installation and Quick Start](Installation-and-Quick-Start) — prerequisites, fixture preview, full development setup and pinned engine installation.
- [Website User Guide](Website-User-Guide) — routes, Blueprint controls/legend, node details, search, timelines, claims and downloads.
- [Local Deployment](Local-Deployment) — static builds, Vite development, SQLite/API service, selectors, snapshots and updates.

### Contributor and agent procedures

- [Task Claiming and Collaboration](Task-Claiming-and-Collaboration) — eligibility, dry runs, merged claims, renewal, handover, release and submission.
- [Agent Workflows](Agent-Workflows) — runnable stage sequence, exact completion gates, independent-agent prompts, hooks, scope and recovery.
- [Authoring and Formalization](Authoring-and-Formalization) — source registration, PDF/LFS preparation, transcription, inventory, node creation, Lean and dependencies.
- [Human Intervention and Reviews](Human-Intervention-and-Reviews) — who may act, substantive review reports, locks, foundations, early review and adjudication.

### System, metadata and mathematical meaning

- [System Architecture](System-Architecture) — repositories, authority boundaries, generated artifacts, compiler/index/site pipeline and implementation caveats.
- [Node Metadata Reference](Node-Metadata-Reference) — authored fields, source sections, compiled facts, reviews, auxiliary/cited nodes, relations and examples.
- [Document and Data Contracts](Document-and-Data-Contracts) — bibliography, source/claim/foundation records, private page contracts, global index and public site resources.
- [Status and Fidelity](Status-and-Fidelity) — exact status/headline algorithms, review freshness, proof assumptions, deviations, disputes and counting.
- [Taxonomy and Evolution](Taxonomy-and-Evolution) — tags, concepts, aliases, relations, evidence bundles, provider execution and editorial review.

### Command-line API

The [CLI Reference](CLI-Reference) indexes **70 executable subcommands** and eight command groups in the workflow source overlay; the historical baseline had 59 and six. Every command has syntax, arguments/options, defaults, effects, prerequisites, output behavior, examples and complete captured help.

- [CLI: Pipeline](CLI-Pipeline) — extraction, compiled export, index/site data, SQLite, server and validation.
- [CLI: Authoring](CLI-Authoring) — document/node creation, metadata maintenance, foundations, disputes, fidelity, taxonomy and migration.
- [CLI: Collaboration](CLI-Collaboration) — claim, renew, release, classification, PR policy and submission.
- [CLI: Engine](CLI-Engine) — initialization, doctor, planning, stage/scope checks, blueprint generation and shared builds.
- [CLI: Lifecycle](CLI-Lifecycle) — after-session hook, backup, numeric status, synchronization and explicit escalation.
- [CLI: Literature](CLI-Literature) — source synchronization/addition, page ingestion, landing, review and resolution.
- [CLI: Evolution](CLI-Evolution) — evidence bundles, bounded provider execution, import and protected editorial review.

### Service and schema API

- [HTTP API Reference](HTTP-API-Reference) — every implemented route, search/filter semantics, pagination, neighbors, caching, errors and response contracts.
- [Schema Field Inventory](Schema-Field-Inventory) — directory of **all 31 JSON schemas** and how to read conditional/required fields.
- [Core Schema Reference](Schema-Core-Reference) — exhaustive core, authored, derived, review, vocabulary and private-page schema locations.
- [Site Schema Reference](Schema-Site-Reference) — exhaustive manifest, document, node, graph, search, taxonomy, evolution and health schema locations.

### Operations and support

- [Configuration Reference](Configuration-Reference) — tracked/local/personal settings, environment variables, defaults and precedence.
- [Maintenance and Publishing](Maintenance-and-Publishing) — checks, generated files, CI, ownership gates, deployment, releases, budgets and Wiki upkeep.
- [Security and Privacy](Security-and-Privacy) — private/public boundaries, credentials, reviews, backup, browser/API and diagnostics.
- [Troubleshooting](Troubleshooting) — installation, source/LFS, claims, stages, reviews, builds, synchronization, UI/API, CI and provider failures.
- [Glossary](Glossary) — the system's terminology and distinctions.
- [Manual Version and Coverage](Manual-Version-and-Coverage) — source pins, coverage, verification, known limits and documentation maintenance.
