# System architecture

HomAlgDB is a database of source-faithful mathematical formalizations. A document's mathematical statements, its proof route, the Lean declarations that implement them, and the evidence for reviewing that implementation remain separately inspectable. The website presents those records; it does not infer mathematical completion from a green Lean build alone.

This page describes release commit `553c3187b3f572cb1d6ed2cfcbef94a87f42715a`. Source links throughout this manual are pinned to that commit. Start with [Installation and Quick Start](Installation-and-Quick-Start) for commands, [Authoring and Formalization](Authoring-and-Formalization) for working practice, and [Node Metadata Reference](Node-Metadata-Reference) for the complete authored record.

## Isolated preparation and serial acceptance

The [workflow overlay](Parallel-Workflow) adds three local evidence surfaces:
isolated draft workers, author handoffs frozen before independent review, and
strict input snapshots frozen after completed reports. A worker owns its own
checkout/ledger/build directory; canonical integration and per-node batch
registration remain coordinated transactions. The latter shares one fresh
compile/export while preserving separate current review records. Cooperating
locks and input rechecks detect stale work; they do not make all source files
operating-system read-only. Neither transaction changes the protected approval,
private-source, scope or final session gates.

## The four cooperating components

| Component | Responsibility | Inputs | Outputs |
| --- | --- | --- | --- |
| Lean library, `HomAlg/` | Express the document's constructions and prove its results with the pinned Lean/Mathlib toolchain. | Source-specific node modules; explicitly chosen imports. | Compiled declarations and their kernel-checked terms. |
| Metadata tooling, `tools/homalg/` | Parse authored metadata, enforce contracts and semantic rules, compute status and dependency closure, prepare collaboration changes. | Lean source headers, literature metadata, taxonomy, compiled exporter output, optional PR/private review context. | `nodes.json`, validation findings, the global index, site artifacts, local database projections. |
| Website, `site/` | Browse literature, dependencies, fidelity, search, claims, and conceptual evolution. | Versioned static JSON or the corresponding local HTTP API. | Interactive views; no mathematical approval or source edits. |
| Local orchestration, `homalg-horizon` | Run bounded document tasks, enforce task scope and gates, keep private transcripts/ledger, and expose a local dashboard. | Repository instructions, stage templates, local configuration, task scopes. | Local runs and reports; scoped work; a public-safe status projection when published. |

The orchestration engine is a separate package and repository. The public database does not contain its private conversation history. The website does not require the engine to browse an already generated release. See [Agent Workflows](Agent-Workflows) and [Local Deployment](Local-Deployment).

## Authority: where each fact comes from

| Fact | Authoritative input | Derived representations | Editing rule |
| --- | --- | --- | --- |
| Node identity, source coordinates, declared dependencies, fidelity assertions, source prose | First module documentation comment in `HomAlg/<DocKey>/<LocalId>.lean` | `nodes.json.authored`, index and site copies | Edit the node source, then regenerate. |
| Bibliography, document structure, approved foundation boundary | `literature/<DocKey>/document.yaml` | Index document and site manifest/bundle | Edit the document metadata through the applicable review workflow. |
| Which person holds a document claim | `literature/<DocKey>/claim.yaml` plus claim policy | Effective `ClaimView` in index/site | Use the claim workflow. Runtime progress does not create ownership. |
| Declaration type, actual term references, direct `sorry`, axioms | Compiled Lean environment exported by `HomAlgExport/Main.lean` | Local derived facts and global closure | Change/rebuild Lean; never hand-edit exported facts. |
| Reviewed statement lock | Guarded review command after current report and fresh export | `fidelity.reviewed`, reopening findings, headline | A copied review object is not review evidence. |
| Vocabulary and conceptual relations | `taxonomy/` registries and relation files; `_reviews.yaml` for relation decisions | Index facets, concept lanes and evolution views | Preserve IDs and review provenance; follow maintenance governance. |
| Page transcription evidence | Private page files and their hash-bound transcription/review state | Private workflow gates; public source-derived statements | Never publish the private PDF/page corpus as a site artifact. |
| Completion headline | Joined authored, compiled and review facts | `global.headline`, counts, dashboard/site badges | Derived, not an authored checkbox. |

Several of these inputs are independently authoritative for different questions. A dependency declared by the source remains evidence of the source's route even if the current proof term does not use it. A compiled term is authoritative about what Lean actually uses. A mismatch is a finding to investigate, not permission to discard one side.

## Identifiers and ownership boundaries

`DocKey` identifies a registered source document, for example `Hochschild1945`. A `LocalId` identifies one item within that document, for example `Lem_4_1`. Together they form `Hochschild1945.Lem_4_1`. The file is `HomAlg/Hochschild1945/Lem_4_1.lean`; its module is `HomAlg.Hochschild1945.Lem_4_1`. Principal Lean constants are listed explicitly in `decls`; their names need not be identical to the node ID, but declarations belong to the document namespace.

The source document's chapter and section coordinates are metadata, not subdirectories. All node files for a document share one flat directory. Kind-specific prefixes distinguish a lemma and a theorem carrying the same printed number. Unnumbered source items receive descriptive stable identifiers and unique source labels.

There are four distinct node roles:

| Role | Identity/metadata convention | Purpose |
| --- | --- | --- |
| Source item | Ordinary `LocalId`; no `aux` or `cited` classification | A definition, theorem, remark, construction, or other inventoried occurrence in the source. |
| Auxiliary | `Aux_*` with `aux.parent`, non-bridge `aux.kind`, and reason | A supporting lemma or technical step introduced for the formalization. |
| Bridge | `Bridge_*`, `aux.kind: bridge`, and a parent | An explicit mathematical comparison between the source construction and another document/Mathlib counterpart. |
| Cited boundary | `Cited_*` with `cited` provenance | A result invoked by the document but not proved there. Its unresolved proof remains visible as a cited boundary. |

A node may have several principal declarations. Conversely, a helper constant in a node file is not automatically a separately inventoried source item. Substantial supporting mathematics should receive its own appropriately classified node. Merged node identifiers cannot be recycled: [retirement records](Document-and-Data-Contracts#review-policy-and-retirement-contracts) retain the old identity and explanation.

## Repository map

| Path | Purpose | Public or local? |
| --- | --- | --- |
| `HomAlg/<DocKey>/*.lean` | Authored node modules, source prose, Lean implementation. | Public. |
| `HomAlg/<DocKey>.lean`, `HomAlg.lean` | Generated import roots. Source items and bridges appear in document roots; auxiliaries and cited nodes are normally imported by their users. | Public, generated. |
| `HomAlgExport/Main.lean` | Environment exporter, canonical type display, structural hashes, and declaration reference collection. | Public tool source. |
| `literature/<DocKey>/document.yaml` | Bibliography, foundations and chapter structure. | Public. |
| `literature/<DocKey>/claim.yaml` | At most one recorded claim. | Public. |
| `literature/<DocKey>/nodes.json` | Stable authored and document-local derived projection. | Public, generated. |
| `literature/<DocKey>/inventory.yaml` | Page-level occurrence inventory and explicit dispositions. | Public source metadata. |
| `literature/<DocKey>/reviews/*.md` | Actual independent fidelity/honesty reports and adjudication evidence. | Public evidence, reviewed for source/privacy policy. |
| `literature/<DocKey>/retired.yaml` | Permanent tombstones and replacement chains. | Public. |
| `literature/.private/`, `references/`, `.archon-horizon/` | Private source checkout, page files, local engine state and runs. | Local/private; do not include in public Git or releases. |
| `taxonomy/` | Tags, concepts, relations, review registry and evolution summaries. | Public authored metadata. |
| `horizon/` | Project engine configuration, templates, tracked review policy. | Public configuration; not a credential store. |
| `schema/` | All 31 Draft 2020-12 JSON Schema contracts. | Public. |
| `build/` | Raw exports, global index, temporary data and diagnostics. | Disposable/ignored unless a specific export is deliberately published. |
| `site/src/data/types.ts` | TypeScript projection generated from the schemas. | Public, generated. |
| `site/fixtures/data/` | Generated, explicitly synthetic fixture payloads. | Public test data, not production sample injection. |

See [Security and Privacy](Security-and-Privacy) for the exact public/private boundary and [Maintenance and Publishing](Maintenance-and-Publishing) for release artifacts.

## The data pipeline

```mermaid
flowchart LR
  H[Lean headers and prose] --> E[extract]
  H --> R[gen-roots]
  R --> L[Lean build and export]
  E --> N[nodes.json authored]
  L --> D[nodes.json local derived]
  N --> I[global index]
  D --> I
  B[document and claim metadata] --> I
  T[taxonomy relations reviews] --> I
  X[raw export closure facts] --> I
  I --> S[site-data and prerender]
  S --> W[static website]
  S --> Q[SQLite and HTTP API]
```

1. `gen-roots` derives deterministic import roots from the node set.
2. `extract` parses the authored header and recognized prose sections. It preserves an existing `derived` object; a new node initially has `derived: null`.
3. `export-lean` builds and exports under the shared workspace lock. It replaces document-local derived facts while preserving already extracted authored records. Run extraction before exporting changed metadata, and run freshness validation afterward.
4. `index` requires populated local derived records and compatible raw exports. It joins documents, constructs node/document dependency DAGs, computes blockers, axioms, reopening, ranks, counts, effective relation reviews and concept bundle hashes.
5. `site-data` projects the index into manifest/document/node/search/taxonomy/evolution contracts. Prerender adds optional syntax highlighting, search indexes and graph positions; the browser can perform supported fallback work.
6. The static site and local API expose the same semantic data. Their storage and request strategies differ; their proof-status meanings do not.

An import is not a verified dependency by itself. Verified dependencies come from compiled expressions. Node roots do not hide orphan auxiliaries from export: the exporter command explicitly enumerates all selected node modules as well as document roots.

## Reproducibility and hashes

Committed `nodes.json` files contain no generator commit or generation timestamp. Their local projection excludes global axiom closure, transitive `sorry`, package-assumption diagnostics and global instance metadata. Those facts belong to the raw/global stages so unrelated imported work does not make every document-local file volatile.

Generated JSON uses UTF-8, sorted keys, two-space indentation and a final newline. Writes are atomic; unchanged output is not rewritten. `generator.version` is a string even when the internal generator counter is numeric. A source path/hash records the actual file bytes consumed by the exporter, and export refuses detected source changes during the build window.

Do not confuse these hashes:

| Hash | What it binds |
| --- | --- |
| File `sha256` | Raw file/PDF/transcription bytes, depending on the containing contract. |
| Review `statement_sha256` | Normalized source-level principal statement/context used by statement locking. |
| `type_hash` | Lean expression hash of the compiled type, represented as 16 lowercase hexadecimal characters. It is not a theorem of definitional equality. |
| `meaning_hash` | Compiled semantic content and relevant definition dependencies. |
| `type_sha256` | SHA-256 of the canonical displayed type string in the local declaration projection. |
| `bundle_sha256` | Canonical evolution evidence core, not an API conversation or its invoice. |
| `graph_hash`, `search_hash` | Content-addressed presentation/search payload identities; not proof certificates. |

Detailed field contracts and required lengths appear in [Schema Field Inventory](Schema-Field-Inventory).

## Validation layers and honest limits

Schemas catch malformed fields, unknown properties, enum violations and formats. Semantic checks add identity/path alignment, source inventory coverage, known vocabulary, graph acyclicity, declaration existence, bridge witnesses, citation evidence, source-proof-route fidelity, review freshness and collaboration policy. Compiled Lean checks mathematical term acceptance under its actual assumptions; source and honesty reviews check whether those assumptions and statements are the intended ones.

Unavailable private-source, compiled or PR context is reported as skipped coverage. A zero-error local command with skipped checks is not equivalent to a reviewed PR, nor is a successful build a source-fidelity approval. See [Status and Fidelity](Status-and-Fidelity) for the exact priority rules and [Human Intervention and Reviews](Human-Intervention-and-Reviews) for the approval boundaries.

## Repeated reads within one operation

The [planning follow-up](Manual-Version-and-Coverage#planning-and-status-history-follow-up)
reuses two kinds of input in the companion HomAlg tooling. In one validation
`Context`, each document's already-fetched status ref is resolved to an immutable
commit object ID and its schema-valid publication history is read once. A missing
ref remains absent for that context. A new context reads the then-available ref
with its own schema store. This is local Git reading, with no network fetch or
persistent/process-wide cache. Each node still receives the applicable scope
test; claim, policy, evaluation time and effective expiry are evaluated from the
current context inputs, not reused as cached decisions.

Within one `unlocked_tasks` call, authored node headers and inventory occurrence
ranks are read once. Each proposal still selects its own primary, cited and
immediate auxiliary nodes and sorts that selection by the same source-order
rules. All task kinds retain their `node_ids` and rendered objectives. A new
planning call, or a standalone `scope_nodes` call, reads the inputs again.

These in-memory inputs are separate from author/review handoffs and compiled
exports. Task evaluation, fast/full validation, transcription reconciliation,
proof deferral, review gates and all three export input snapshots remain in
place. An input reused during one operation is not a cached acceptance verdict.

## Implementation caveats at this release

- The reusable `node-header.schema.json` is intentionally not the strict authored boundary. Normal parsing/validation uses `node-header.strict.schema.json`, which forbids unevaluated fields.
- A schema `default` is not automatic data insertion. In particular, include explicit `decls`, dependency arrays and relation confidence as recommended by the field reference; some downstream code assumes fields that the reusable schema leaves optional.
- The convention document's sentence about global instances should not be interpreted as the executable predicate. The compiled `instance-scope` rule rejects a **global instance whose resulting type has no constant owned by its document**. Local/scoped declarations and source-specific instances must still satisfy all other Lean/style/fidelity rules. This manual describes the implemented check rather than reversing its condition.
- A concept relation, similarity label, bridge pointer or evolution narrative is not itself a Lean proof. Inspect actual bridge declarations and review evidence where mathematical equivalence matters.

## Pinned implementation references

- [Architecture notes](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/docs/ARCHITECTURE.md), [formalization conventions](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/docs/CONVENTIONS.md).
- [Header parser](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/headers.py), [extractor](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/extract.py), [Lean export adapter](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/leanexport.py), [Lean exporter](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/HomAlgExport/Main.lean).
- [Global index](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/index.py), [status derivation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/status.py), [site projection](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/sitedata.py).
- [Compiled semantic checks](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/checks/lean_rules.py), [schema loader and format validation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/schemas.py).
