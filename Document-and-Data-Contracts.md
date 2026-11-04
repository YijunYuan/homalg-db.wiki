# Document and Data Contracts

This page describes the authored document records, private source manifests, collaboration records, and generated data exchanged by the index and website. It is pinned to commit `553c3187b3f572cb1d6ed2cfcbef94a87f42715a`. Use [Node Metadata Reference](Node-Metadata-Reference) for node headers and local declaration fields, [Status and Fidelity](Status-and-Fidelity) for calculated states, and [HTTP API Reference](HTTP-API-Reference) for transport and query behavior.

**R** means required when its containing object is present; **O** means optional. A default shown in a schema is an annotation, not a promise that the YAML parser inserts a value. All 31 schemas, including every nested property and conditional branch, appear in [Schema Field Inventory](Schema-Field-Inventory). The tables here explain how those fields are used.

## Authored document record

The authoritative public file is `literature/<DocKey>/document.yaml`, validated by [document.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/document.schema.json). Document keys are stable identifiers, not titles: `Guide2026` is valid; changing a title does not rename a document. A `DocKey` begins with an uppercase letter, contains a four-digit year, and follows the exact regular expression in [the shared definitions](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/common.schema.json).

| Field | Presence and type | Meaning and constraints |
|---|---|---|
| `schema_version` | R; integer constant `1` | Authored document contract version. |
| `doc_key` | R; DocKey | Must agree with its directory and node references. |
| `type` | R; enum | `book`, `article`, `thesis`, `lecture-notes`, `preprint`, `chapter`, or `synthetic`. |
| `title` | R; nonempty string | Bibliographic title. |
| `authors` | R; nonempty array | Ordered author objects described below. |
| `year` | R; integer 1800–2100 | Bibliographic year used for document order and timeline positions. This does not establish priority of a mathematical idea. |
| `foundations` | R; array | Explicit document-specific background agreements; the schema allows an empty array. |
| `subtitle` | O; string | Additional title text. |
| `edition` | O; string | Edition label. |
| `first_published` | O; integer 1800–2100 | First publication year, distinct from the selected edition's `year`. |
| `publisher` | O; string | Publisher name. |
| `part_of` | O; DocKey or null | Parent work, when separately registered. |
| `previous_edition` | O; DocKey or null | Registered preceding edition. |
| `identifiers` | O; closed object | Bibliographic identifiers. |
| `journal` | O; closed object | Journal publication data. |
| `series` | O; closed object | Series name and volume. |
| `language` | O; string; schema default `en` | Source language. A non-English document requires the original-language Statement section in each applicable node. The implementation uses `en` when absent. |
| `item_kinds` | O; unique array of Kind values | Source item categories used in planning; does not replace individual node `kind`. |
| `may_import` | O; unique DocKey array | Explicit allowed cross-document imports. A Lean import still needs the corresponding dependency metadata. |
| `structure` | O; array | Authored chapters and sections. These are real source divisions, not inferred mathematical groupings. |
| `pdf` | Conditional; closed object | Required for every non-synthetic document; forbidden for `type: synthetic`. |
| `bibtex` | O; string | Bibliographic export text. Deliberately removed from the site's document bundle. |
| `notes` | O; string | Public document notes; do not put private source text, credentials, or runtime logs here. |
| `early_review` | O; human or agent review record | Evidence that the early statement checkpoint was reviewed. |
| `transcription` | O; closed object | Public transcription conventions; not the private transcription itself. |

Nested bibliographic fields are closed: an unrecognized property is rejected.

| Container | Complete field set |
|---|---|
| `authors[]` | `family` R string; `given` O string; `orcid` O string. The schema does not enforce the ORCID syntax. |
| `identifiers` | `doi`, `arxiv`, `isbn`, `mr`, `zbl` O strings; `url` O URI. |
| `journal` | `name`, `volume`, `issue`, `pages` O strings. Journal `pages` is bibliographic text, not the numeric source-location array on a node. |
| `series` | `name`, `volume` O strings. |
| `structure[]` | `chapter` R string; `title` O string; `pages` O PageRange; `sections` O array. |
| `structure[].sections[]` | Either a string or an object with `id` R string, `title` O string, `pages` O PageRange. Use the object form for scaffold compatibility. |
| PageRange | `first`, `last` R integers. The schema specifies their structure; planning performs ordering/range checks. |
| `transcription` | `conventions` O array of nonempty strings. |

### PDF identity and page coordinates

| `pdf` field | Presence and type | Meaning |
|---|---|---|
| `file` | R; string | Selected PDF file location, normally private. Recording a path does not authorize public distribution. |
| `sha256` | R; 64 lowercase hexadecimal characters | Exact PDF bytes. Replacing a PDF requires a deliberate identity update. |
| `license` | R; object | `id` R string and `url` O URI. Bibliographic metadata and source licensing are separate concerns. |
| `pages` | O; integer ≥1 | Physical PDF page count. |
| `page_offset` | O; integer | Conversion used between printed page numbers and physical PDF pages. A printed page plus this offset identifies its physical page. |
| `sources` | O; array | Each source has `kind` R (`publisher`, `arxiv`, `author`, `library`, `other`) and `url` R URI. |

Node `source.pages` refers to printed source pages; private page-image/transcription manifests use padded physical PDF page keys. Verify the offset using the selected PDF instead of assuming the first image is printed page 1. The workflow and privacy rules are described in [Authoring and Formalization](Authoring-and-Formalization) and [Security and Privacy](Security-and-Privacy).

### Foundations

Foundations are an explicit boundary between the source's subject matter and accepted background. A familiar mathlib object is not automatically permitted as a replacement for a definition the source is introducing.

| Foundation field | Presence and type | Meaning |
|---|---|---|
| `notion` | R; string | Background notion being proposed. |
| `mathlib` | R; LeanName array | Exact compiled constants representing that background. |
| `justification` | R; string | Why this document treats it as background. |
| `status` | R; `draft`, `proposed`, `confirmed` | Proposal state. |
| `evidence` | O generally; required for proposed/confirmed; nonempty string | Concrete source evidence. |
| `note` | O; string | Qualification, such as unital versus nonunital conventions. |
| `confirmed_by` | O; Login | Human confirmation identity. Required alternative for a human-confirmed entry. |
| `confirmation` | O; AgentReview | Independent-agent confirmation, including a required `content_sha256`. |

A confirmed entry requires **exactly one** of `confirmed_by` and `confirmation`; an agent confirmation does not masquerade as a human signature. AgentReview requires `kind: agent`, `by`, `status: satisfactory`, `on`, `session`, and `author_session`; a foundation confirmation additionally requires `content_sha256`. `note` is optional. Current policy checks require an independent session and content-bound evidence, beyond merely passing JSON Schema.

The six entries in [foundations-template.yaml](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/taxonomy/foundations-template.yaml) are suggestions: sets/functions; natural numbers/integers; groups/abelian groups; fields; unital rings/modules; linear maps. The rings/modules suggestion explicitly requires checking the source's unit assumptions. Copying this template does not confirm any entry. Its own contract is [foundations-template.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/foundations-template.schema.json): `schema_version: 1`, `entries`, and entry `notion`, `mathlib`, `justification`, with optional `note`.

`early_review` is either `{by, on}` for a human review or an AgentReview record. Never fill either alternative with a fictional reviewer merely to pass a stage gate. [Human Intervention and Reviews](Human-Intervention-and-Reviews) explains the enabled independent-review policy and the remaining escalation boundary.

### Minimal synthetic example

The following is schema-valid, intentionally fictional, and contains no approval or source-completeness claim. It is useful for learning the file format; it is not a registered document until normal repository registration and checks succeed.

```yaml
schema_version: 1
doc_key: Guide2026
type: synthetic
title: A small synthetic guide
authors:
  - family: Example
    given: Fictional
year: 2026
language: en
foundations: []
structure:
  - chapter: "1"
    title: Elementary identities
    pages: {first: 1, last: 1}
    sections:
      - id: "1.1"
        title: Identity
        pages: {first: 1, last: 1}
```

## Inventory and transcription

These records answer different questions: inventory records which source items a page contains; transcription records which private text bytes were read and reviewed. A reviewed transcription does not imply every source item has a faithful Lean statement.

### Inventory contract

[inventory.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/inventory.schema.json) defines `schema_version: 1`, `doc_key`, and `pages`, all required. `pages` maps exactly four-digit page keys to closed objects with `complete` R boolean and `items` R array.

Each item has:

| Field | Presence | Meaning |
|---|---|---|
| `label` | R string | Exact identifying source label. |
| `disposition` | R enum | `node`, `informal`, or `not-an-item`. |
| `node` | Required for `node` and `informal`; NodeId | Registered item to which the page inventory points. |
| `reason` | Required for `not-an-item`; nonempty string | Why the marked material is not a mathematical item. Optional for the other dispositions. |

The schema alone does not prove coverage or justify a `not-an-item` decision. [Inventory validation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/checks/inventory_valid.py) checks cross-file relationships and stage coverage.

```yaml
schema_version: 1
doc_key: Guide2026
pages:
  "0001":
    complete: false
    items:
      - label: Lemma 1
        disposition: node
        node: Guide2026.Lem_identity
```

This is a format example linked to the fictional node in [Node Metadata Reference](Node-Metadata-Reference), not evidence that a real page has been reviewed.

### Private transcription contract

[transcription.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/transcription.schema.json) requires `schema_version: 1`, `doc_key`, `pdf_sha256`, and `pages`. Page keys are four digits. A page has `status` R (`todo`, `transcribed`, `reviewed`, `disputed`) and optional `file_sha256`, `transcribed_by`, and `reviews`.

| Nested record | Complete fields |
|---|---|
| `transcribed_by` | `session` R string, `at` R date-time; `engine`, `model` O strings. |
| `reviews[]` | `status` R ReviewStatus, `by` R string, `at` R date-time, `file_sha256` R SHA-256; `kind` O `agent`/`human`; `findings` O array. |
| `findings[]` | `kind` R enum, `where` R string, `severity` R enum; `note` O string. |

ReviewStatus is `satisfactory`, `partial`, `mismatch`, `unverified`, or `needs-adjudication`. Finding kinds are `sign`, `index`, `relation`, `quantifier`, `omission`, `footnote`, `page-break`, `illegible`, `other`. Severities are `blocker`, `major`, `minor`, `note`.

A `reviewed` page requires `file_sha256`, `transcribed_by`, and at least one review with `status: satisfactory`. Runtime reconciliation also checks current file bytes and review independence. Editing reviewed text invalidates the old byte-bound evidence; copying a satisfactory review to different text is not review. Private manifests and images are excluded from public index/site data. Public status publishes only whitelisted page totals and reviewed totals.

## Claims and public progress

`literature/<DocKey>/claim.yaml` is the authored claim record. [claim.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/claim.schema.json) requires `schema_version: 1`, `doc_key`, and `claims`. `claims` contains **at most one** object; `[]` means unclaimed.

| Claim field | Presence and type | Meaning |
|---|---|---|
| `holder` | R; Login | Claim holder. |
| `claimed_at` | R; date-time | Claim start with an explicit time zone. |
| `expires_at` | R; date-time | Authored base expiry. |
| `scope` | R; closed object | `chapters` R string array, `sections` R string array, `note` O string. |
| `agent` | O; string | Informational agent label. |
| `pr` | O; integer | Optional PR metadata; operational PR identity is checked separately. |

```yaml
schema_version: 1
doc_key: Guide2026
claims: []
```

No real account is claimed by this example. Commands, concurrent claims, renewal, takeover, release, and submission are documented in [Task Claiming and Collaboration](Task-Claiming-and-Collaboration).

The policy file [taxonomy/policy.yaml](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/taxonomy/policy.yaml) is a closed object with required `schema_version: 1` and five positive-integer controls:

| Field | Pinned value | Meaning |
|---|---:|---|
| `claim_ttl_days` | 90 | Base claim duration. |
| `claim_activity_grace_days` | 14 | Valid ongoing activity can extend effective expiry. |
| `max_active_claims_per_holder` | 2 | Active claim limit. |
| `claimed_at_window_hours` | 24 | Allowed acquisition timestamp window. |
| `claim_pr_max_age_days` | 7 | Claim PR freshness limit. |

The generated ClaimView has required `state` (`unclaimed`, `active`, `expired`), and optional `holder`, `claimed_at`, `expires_at`, `effective_expires_at`, `scope`, `pr`, and `run`. The last is the numeric run-status record below. Its schema permits an open `scope` object; the producer uses the authored claim shape.

Effective expiry is calculated by [claims.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/claims.py), not by simply choosing the newest status timestamp. Valid status records must match the holder and document, pass the run-status schema, occur no earlier than the claim, and not be over ten minutes in the future. Slightly future timestamps are clamped to now. Starting at authored expiry, only a status published before or at the then-current expiry may extend it by the grace period. A later publication cannot revive an already broken activity chain. An active claim may expose its latest accepted run; expired claims do not expose that run as active progress.

### Run-status contract

[run-status.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/run-status.schema.json) is the public whitelist. Every top-level field is required:

| Field | Shape |
|---|---|
| `schema_version` | Constant `1`. |
| `doc_key`, `holder` | DocKey and Login. |
| `generated_at` | Date-time. |
| `scope_chapters` | Array of short chapter identifiers matching `^[A-Za-z0-9.]{1,16}$`. |
| `counts` | Closed nonnegative integer counters and three headline-count objects. |
| `stages` | Optional keys from `T`, `INV`, `DAG`, `CITED`, `STMT`, `E`, `PROOF`; each value requires nonnegative `done` and `total`. |
| `last_check` | Required `result`: `green`, `red`, `none`; required `at`: date-time or null. |
| `open_for_human` | Nonnegative count of currently open human-directed inbox items. |

`counts` requires every one of: `items_total`, `planned`, `stated`, `locked`, `proved`, `proved_modulo_citations`, `proved_pending_deps`, `proved_with_axioms`, `disputed`, `informal`, `aux_total`, `aux_proved`, `pruned`, `cited_total`, `pages_total`, `pages_reviewed`, `headline`, `aux_headline`, `cited_headline`. Each headline object requires `in_progress`, `statement_complete`, `proof_complete`, `error`. These runtime keys use **underscores**; index/site headline keys use **hyphens**. Detailed counters are not interchangeable with headline counters.

`last_check` reflects the recorded local validation result, not GitHub CI or the truth of every source assertion. Public status does not include private prompts, source transcripts, agent logs, reviewer discussion, or model credentials. See [Status and Fidelity](Status-and-Fidelity#public-progress-and-counting).

## Review-policy and retirement contracts

[horizon/review-policy.yaml](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/horizon/review-policy.yaml) is validated by [review-policy.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/review-policy.schema.json). Its only fields are required `schema_version: 1` and `allow_independent_agent_reviews` boolean. The pinned repository explicitly enables independent agent review. This does not grant GitHub CODEOWNER approval, permit arbitrary vocabulary changes, or resolve a mathematical/source disagreement by fiat.

[retired.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/retired.schema.json) defines `schema_version: 1` and `retired`, both required. Each record requires `id` NodeId, `kind` (`pruned`, `merged`, `moved`), `on` date, `by` Login, and nonempty `reason`. `merged_into` is required for `merged`; `moved_to` is required for `moved`. Those target fields use NodeId. `pruned` records have no required destination.

Retirement preserves the history of an identifier without pretending the old node is still live. The resolver rejects cycles and duplicate records, follows a chain to a live destination when possible, and displays a tombstone when a node was pruned or no current destination exists. Live IDs may not be simultaneously retired. Relations may resolve old endpoints to current ones while retaining their original relation/review identity. The index and site manifest optionally publish `retired`; see [retired.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/retired.py).

## Generated data contracts

Generated records are reproducible projections. Do not manually edit a derived status, hash, edge, coordinate, or source URL to repair an upstream problem. Repair the authoritative source or generator input and regenerate it.

### Raw Lean export

[lean-export.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/lean-export.schema.json) requires `generator`, `toolchain`, `mathlib_rev`, and `modules`. There is **no** root `schema_version` field. `generator` has required `name`, `version`; optional `commit`, `generated_at`. `modules[]` requires `module` string, `node_id` NodeId or null, and `decls` array. Optional `external_constants` maps names to `{exists: boolean, module: string | null}`, both fields required.

Raw declaration fields are exhaustively described in [Node Metadata Reference](Node-Metadata-Reference#generated-local-node-record): identity/type/kind, proposition flag, direct and transitive sorry evidence, type and meaning hashes, axioms, compiled uses, truncation flags, and optional source/docstring/package/global-instance diagnostics. The export is compiler evidence; it does not decide whether a statement faithfully represents a printed source.

### Committed local node files

`literature/<DocKey>/nodes.json` requires `schema_version: 1`, `generator`, `doc_key`, `lean`, and `nodes`. Its generator requires `name`, `version` and deliberately disallows commit/time fields to avoid changing committed data on every run. `lean` requires `toolchain`, `mathlib_rev`. Each node requires `id`, `authored`, and `derived`; `derived` may be null before compilation. The authored object combines header metadata with extracted Markdown sections. It is closed, and `statement_md` is required. The full `LocalDerived` and `LocalDecl` tables are on [Node Metadata Reference](Node-Metadata-Reference).

### Global index

[index.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/index.schema.json) requires `schema_version: 1`, `generator`, `lean`, `repo_url`, `documents`, `nodes`, `edges`, `document_graph`, `tags`, `concepts`, `relations`, `evolution`, and `stats`. Optional `retired` carries retirement records. The generator permits commit and generation time; `repo_url` is a URI; `stats` is intentionally an open object.

| Global field | Meaning |
|---|---|
| `documents[]` | Required `document` authored record and `claim` generated ClaimView. |
| `nodes[]` | Required `id`, `authored`, non-null local `derived`, and computed `global`. |
| `edges[]` | Required `from`, `to`, `kind` (`statement`/`proof`), `declared`, `verified`. Endpoints are NodeIds. |
| `document_graph[]` | Required `from`, `to` DocKeys, integer `imports`, and `relations` counts with `accepted` and `unreviewed`. |
| `tags` | Taxonomy tag entries. |
| `concepts` | Concept entries plus optional generated `current_bundle_sha256`. This extra field is not authored in `concepts.yaml`. |
| `relations` | Canonical, review-overlaid relation records. |
| `evolution` | Authored concept summary histories. |
| `stats` | Aggregated counts/facets; open for additional metrics. |

Every node's `global` object requires:

| Field | Meaning |
|---|---|
| `status`, `headline` | Detailed state and headline/null, using the algorithm in [Status and Fidelity](Status-and-Fidelity). |
| `decl_axioms` | Map from declaration name to required `axioms` string array and `transitive_sorry` boolean. |
| `dependents` | Immediate reverse-dependency NodeIds. |
| `closure` | Required `blocked_by` NodeId array: transitive dependency nodes whose local state is stated. |
| `doc_title`, `doc_year`, `doc_authors` | Search/display projection of document title, year, and author family names. |
| `rank` | Nonnegative dependency depth within the same document. |
| `commit`, `blob_url` | Source commit and URI for reproducible browsing. |
| `reopened` | Whether prior fidelity evidence is stale for current inputs. |
| `chapter_title` | Optional authored chapter title. |

The index joins declared and compiler-observed dependency edges. A missing target or a dependency cycle is an error; it does not silently become an external link. Stored `from` is the **dependent**, `to` the **prerequisite**. The visual blueprint points the arrow from prerequisite to dependent. The distinction matters when writing SQL, graph clients, or exporters.

### Site manifest

[site/manifest.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/manifest.schema.json) describes the small discovery document. Required root fields are `schema_version: 1`, `generator`, `commit`, `repo_url`, `pages_base`, `lean`, `documents`, `tags_count`, `concepts_count`, `relations_count`, `index_file`, `global_graph_file`, `global_dag_files`, `search_hash`, `prerender`, `budgets_ok`, and `health`. Optional fields are `search_index_file` and `retired`.

`documents[]` requires `key`, `title`, `year`, `authors` (family required, given optional), `type`, `language`, `headline_counts`, `aux_headline_counts`, `cited_headline_counts`, `node_counts`, `items_total`, `aux_total`, `fidelity_counts`, `claim`, `graph_hash`, and `files`. `files` requires `document` and `search_shard` paths; `search_index` is optional. Count objects follow the shared definitions; the full enum-key tables are in [Schema Field Inventory](Schema-Field-Inventory).

`global_dag_files[]` requires `from`, `to` integer years and `file`. `prerender` requires booleans `shiki`, `search_index`, `layout`, with optional `layout_failed` DocKey array and `search_options_hash` SHA-256. `health` requires numeric `summaries_stale`, `llm_relations_unreviewed`, `deps_mismatch`, `needs_repair`, `disputed`, and `markdown_findings`. `budgets_ok` reports build-budget outcome; it is not proof of performance on every device.

Consumers resolve manifest-relative paths and verify the manifest commit when comparing deployments. Content-hashed artifacts and search hashes support cache invalidation; a cached layout additionally depends on the layout options/version hash. See [Website User Guide](Website-User-Guide) and [Local Deployment](Local-Deployment).

### Node summary and detail

The shared NodeSummary is the lightweight graph/search/list object. Every field below is required unless marked O:

| Group | Fields |
|---|---|
| Identity/source | `id`, `local_id`, `doc`, `kind`, `label`, `pages`; O `title`, `chapter`, `section`. |
| State | `headline` (nullable), `status`, `local_status`, `fidelity_status`, `reviewed`, `reopened`. |
| Flags | `is_aux`, `has_mathlib`, `disputed`, `needs_repair`, `deps_mismatch`; O `aux_kind`, `aux_parent`, `mathlib_relation`. |
| Facets/content | `tags`, `concepts_defines`, `concepts_uses`, `statement_first_line`, `decl_names`, `rank`. |

`reviewed` records the presence of review metadata; read it with `reopened` to determine whether it is current. `needs_repair` is metadata presence, `disputed` means an open dispute, and `deps_mismatch` reflects the computed difference between declared and verified dependencies. `statement_first_line` is a short excerpt, not the complete statement.

NodeRef is an intentionally smaller object with exactly required `id`, `label`, `headline`, `status`, and `doc`.

[site/node-record.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/node-record.schema.json) requires `summary`, `authored`, `derived`, `global`, `dependencies`, `dependents`, `relations`, `lean`, and `links`. `dependencies` requires `statement` and `proof` arrays of NodeRef; `dependents` is a NodeRef array. `lean` requires `source_text`, with optional pre-rendered `signature_html` and `source_html`. `links` requires URI fields `github_blob` and `github_blame`. It has no root `schema_version`.

### Document bundle and graph contracts

[site/document-bundle.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/document-bundle.schema.json) requires `schema_version: 1`, `document`, `chapters`, `nodes`, `edges`, and `external_nodes`; `layout` is optional and may be null. `document` is the authored record with `bibtex` forbidden. `nodes` contains NodeSummary, `external_nodes` NodeRef, and `edges` the shared dependency edge type.

Each chapter requires `chapter`, `sections`, and `node_ids`, with optional `title`. A layout object requires `view: aux-collapsed`, `nodes` mapping NodeIds to `{x, y}` points, and `options_hash` (16 hexadecimal characters). These are coordinates for a specific graph view and layout version, not immutable mathematical metadata. A client must not reuse incompatible coordinates for a changed visible graph.

[site/global-graph.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/global-graph.schema.json) requires:

- `documents[]`: `doc_key`, `year`, `x`, `y`, `counts` (open map of nonnegative integer counts).
- `document_edges[]`: `from`, `to`, `imports`, `relations` (`accepted`, `unreviewed`), with optional `via_aux`.
- `concepts[]`: `id`, `lanes`, `arcs`. Each lane requires `doc`, `year`, `defines`, `uses_count`. Each defining node requires `id`, `label`, `headline`, `status`, `doc`, `x`, `y`. Each arc requires `type`, `source`, `target`, `review_status` (`accepted`/`unreviewed`).

[site/global-dag.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/global-dag.schema.json) requires `range` (exactly two integer years), `nodes`, `edges`. A node requires `id`, `doc`, `year`, `kind`, `headline`, `status`, `x`, `y`. An edge requires `from`, `to`, `verified`; optional `via_aux`, `relation`, and `review_status` distinguish dependency and concept-relation overlays. Rejected relations are not presented as accepted graph connections.

### Search, taxonomy, health, and evolution payloads

| Contract | Complete top-level shape and meaning |
|---|---|
| [site/search](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/search.schema.json) | Root array of SearchRecord. Required fields: `id`, `doc`, `doc_title`, `local_id`, `kind`, `headline`, `status`, `fidelity`, `has_mathlib`, `is_aux`, `title`, `label`, `tags`, `concepts`, `year`, `authors`, `chapter`, `decl_names`, `statement_text`, `description_text`. The last two have maximum length 300. Missing optional source text is projected as the appropriate empty value; search text is not the complete proof. |
| [site/taxonomy](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/taxonomy.schema.json) | Required `tags`, `concepts`, `relations`. Concepts use the index projection, including current bundle hashes when available. |
| [site/health](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/health.schema.json) | Required `markdown_findings` and `per_doc`. Each finding requires `where` (NodeId or SlugId), `field`, `rule`, `message`. Each document's counters require `markdown_findings`, `deps_mismatch`, `needs_repair`, `disputed`. |
| [site/evolution](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/evolution.schema.json) | Required `concept`, `current_bundle_sha256`, `summaries`. Each summary extends the authored summary with required `stale`; there is no root schema_version. See [Taxonomy and Evolution](Taxonomy-and-Evolution). |

## Implementation caveats

- Several contracts intentionally differ: raw export, individual node detail, search arrays, and some graph/evolution payloads do not accept a root `schema_version`; do not add one by convention.
- `structure[].sections` allows strings in JSON Schema, but the scaffold expects section objects. Use `{id: ..., title: ...}` when the document will be scaffolded.
- Optional authored `decls` and `related[].confidence` have stronger practical requirements in current consumers; see [Node Metadata Reference](Node-Metadata-Reference#implementation-caveats).
- Public run `counts.informal` is currently obtained from detailed global statuses, whose enum has no `informal`. It therefore does not mirror the index's metadata-based `node_counts.informal`. Use the index/manifest for that distinction; do not interpret a runtime zero as evidence that no informal items exist.
- JSON Schema validates structure, formats, and conditional fields. It cannot establish truthful source evidence, reviewer independence, ownership, identifier membership, acyclicity, or actual compiled declarations. Those checks belong to the validation and workflow code.

## Pinned implementation references

[Schema loader](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/schemas.py), [document/scaffold logic](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/scaffold.py), [global index](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/index.py), [site projection](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/sitedata.py), [claim expiry](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/claims.py), [numeric status publication](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/publishing.py), [runtime state](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/runtime_state.py), [transcription reconciliation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/transcription.py), [review policy](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/review_policy.py), [schema field appendix](Schema-Field-Inventory).
