# Taxonomy and Evolution

Tags classify material; concepts connect mathematical notions across documents; relations assert a specific connection between nodes; evolution summaries explain a selected concept's development with traceable evidence. These layers are authored or reviewed claims. A timeline position, model confidence score, or shared tag is not a Lean proof of equivalence or a historical priority result.

This page describes commit `553c3187b3f572cb1d6ed2cfcbef94a87f42715a`. The pinned registry contains **109 tags and 10 concepts**. Command syntax is covered by the CLI manual; this page explains the contracts, identity rules, evidence boundaries, and generated projections.

## Registry layout and authority

| Path | Authoritative content |
|---|---|
| `taxonomy/tags.yaml` | Controlled tag hierarchy. |
| `taxonomy/concepts.yaml` | Controlled concepts, aliases, parent relationships, and cautiously stated first-known references. |
| `taxonomy/relations/*.yaml` | Relation proposals with provenance. In these files, review is `unreviewed`; authoritative relation decisions are overlaid from the review registry. |
| `taxonomy/relations/_reviews.yaml` | Accepted/rejected relation decisions keyed by canonical relation ID. |
| `taxonomy/evolution/<concept>.yaml` | Versioned summary history, provenance, and summary review state. |
| Node `related` metadata | Author/formalizer relation proposals extracted from node headers. |
| Node `concepts.defines`, `concepts.uses` | Concept membership: introduction/definition versus use. |

The global index combines these sources. Site taxonomy, graph lanes, search facets, and evolution JSON are generated projections; editing a generated graph does not change the registry. See [System Architecture](System-Architecture).

## Tags: complete field reference

[tags.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/tags.schema.json) requires root `schema_version: 1` and `tags` array. Each tag is closed:

| Field | Presence and type | Meaning |
|---|---|---|
| `id` | R; SlugId | Stable machine identifier. |
| `label` | R; string | Human-readable label. |
| `parent` | R; SlugId or null | One parent tag, or null for a root. |
| `description` | O; string | Scope and intended use. |
| `msc` | O; string array | Classification codes matching `^[0-9]{2}[A-Z]?[0-9]{0,2}$`. The pattern is not a lookup against an MSC authority. |
| `merged_into` | O; SlugId or null | Retained alias/tombstone pointing to a surviving tag. |

Nodes require a nonempty unique `tags` array. Existence, parent cycles, and merge cycles are semantic checks beyond the JSON shape. Parent selection controls hierarchical browsing and descendant-tag search, so it should describe the intended taxonomy rather than a particular proof dependency.

The following standalone registry is a valid fictional format example. Do not overwrite the real registry with it.

```yaml
schema_version: 1
tags:
  - id: guide-basics
    label: Guide basics
    parent: null
    description: Synthetic examples used in this manual.
```

## Concepts: complete field reference

[concepts.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/concepts.schema.json) requires root `schema_version: 1` and `concepts` array. A concept is closed:

| Field | Presence and type | Meaning |
|---|---|---|
| `id` | R; SlugId | Stable concept identifier. |
| `name` | R; string | Display name. |
| `aliases` | O; string array | Searchable alternative names, not new identifiers. |
| `description` | O; string | Intended scope of the concept. |
| `parents` | O; SlugId array | Broader concepts. The hierarchy may have multiple parents but must remain acyclic. |
| `related_tags` | O; SlugId array | Existing classification tags. |
| `merged_into` | O; SlugId or null | Canonical surviving concept after a merge. |
| `first_known` | O; closed object | Optional `doc` DocKey, `node` NodeId, `note` string. This is an evidence-bearing historical assertion, not an automatically calculated earliest year. |

The initial ten concepts are `chain-complex`, `homology`, `cohomology`, `exact-sequence`, `chain-homotopy`, `resolution`, `derived-functor`, `ext`, `abelian-category`, and `spectral-sequence`.

```yaml
schema_version: 1
concepts:
  - id: guide-identity
    name: Identity in the synthetic guide
    aliases: [Guide identity]
    description: A fictional concept entry for demonstrating metadata.
    parents: []
    related_tags: [guide-basics]
```

This example intentionally omits `first_known`: a metadata tutorial is not evidence of historical discovery. The index may add `current_bundle_sha256` to a concept projection. That field is forbidden in the authored concept schema and must not be copied back into `concepts.yaml`.

### Defines versus uses

`concepts.defines` marks the node where the source introduces a notion; `concepts.uses` marks an application or discussion of it. Both can be empty. The distinction feeds concept timeline lanes and use counts. It does not authorize substituting another document's definition into the source statement. A cross-document relationship needs explicit evidence and, when a formal comparison is intended, an actual bridge.

## Discovery, merges, and maintenance

The taxonomy search checks identifiers, labels/names, descriptions, and concept aliases using case-insensitive substring matching and edit distance at most two. Search before proposing a new ID; near-identical vocabulary fragments filters and timelines.

A merge retains the old entry with `merged_into`, updates node references, repairs parent/related-tag links, and preserves old concept names as aliases of the surviving concept. The resolver rejects duplicate IDs, missing merge targets, and cycles. A target already merged elsewhere cannot serve as a new survivor. Renaming creates a new surviving ID and retains the old one, instead of destroying old references.

The index normalizes tag/concept references for facets and site projections while keeping the authored node payload inspectable. `apply-merges` brings source headers to the canonical vocabulary without changing Lean code or inventing new review evidence.

Vocabulary maintenance remains a protected maintenance change. Independent agents can inspect and report on vocabulary; the enabled fidelity/evolution review policy does not itself grant GitHub ownership approval or permission to auto-approve a taxonomy PR. See [Human Intervention and Reviews](Human-Intervention-and-Reviews).

## Relation kinds and direction

All relations connect NodeIds. Read a relation as “source **type** target.”

| Type | Intended assertion |
|---|---|
| `same_as` | The nodes represent the same identified notion/result in the documented sense. |
| `equivalent_to` | The formulations are mathematically equivalent, with evidence identifying the assumptions and direction(s). |
| `generalizes` | The source is more general than the target. |
| `specializes` | The source is a specialization of the target. Canonicalization reverses this into `generalizes`. |
| `reformulates` | The nodes give different formulations of the documented content. |
| `strengthens` | The source strengthens the target's result. |
| `weakens` | The source weakens the target. Canonicalization reverses this into `strengthens`. |
| `corrects` | The source corrects the target. Preserve the error/correction evidence. |
| `cites` | The source cites the target. Citation alone does not prove equivalence or priority. |
| `precursor_of` | The source is an evidenced precursor of the target. Merely having an earlier year is insufficient. |
| `uses_definition_of` | The source uses a definition represented by the target. |

These are **conceptual/historical relation edges**, distinct from compiler dependency edges. Their review status is independent of node proof status. A relation can have optional `bridge` pointing to a genuine formal bridge, but a relation record does not manufacture that theorem.

### Canonical identity

Canonicalization first reverses `specializes` into `generalizes` and `weakens` into `strengthens`. For symmetric `same_as`, `equivalent_to`, and `reformulates`, the endpoint IDs are sorted lexicographically. Other directions are preserved.

The relation ID is derived from the canonical triple:

```text
digest = first 8 lowercase hex characters of SHA1(source + "|" + type + "|" + target)
file relation ID   = "rel-" + digest
header relation ID = "rel-h-" + digest
```

This short identifier is a stable key, not a cryptographic proof of the relation's truth. Review decisions attach to that identity. Duplicate triples and self-relations are rejected; endpoint existence and chronology checks are separate. A `precursor_of` pointing backward in recorded years, or a citation/correction pointing to a later document, triggers a chronology diagnostic for inspection rather than rewriting history automatically.

## Relation record: every field

[relations.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/relations.schema.json) requires `schema_version: 1` and `relations`. Each shared Relation object has:

| Field | Presence | Meaning |
|---|---|---|
| `id` | R; relation ID | Canonical identity above. |
| `type` | R; RelationType | Assertion kind. |
| `source`, `target` | R; NodeId | Endpoints. |
| `provenance` | R; Provenance | Origin and supporting evidence. |
| `review` | R; Review | Proposal/decision state; file proposals start `unreviewed`. |
| `bridge` | O; NodeId | Actual bridge node, if one exists. |
| `note` | O; string | Additional explanation. |

Provenance is a closed object with the following complete field set:

| Field | Presence/type | Meaning |
|---|---|---|
| `by` | R; `human`, `formalizer`, `llm` | Origin category. It does not imply acceptance. |
| `on` | R; date | Proposal date. |
| `handle` | O; Login | Account identity, when known. |
| `evidence` | O; string | Source-backed explanation. |
| `confidence` | O; number 0–1 | Proposal confidence, not a calibrated probability or a proof. |
| `model`, `provider` | O; strings | Actual generation system when reported. |
| `prompt_version` | O; integer | Prompt template version. |
| `bundle_commit` | O; string | Input index/source revision. |
| `bundle_sha256` | O; SHA-256 | Exact semantic input bundle identity. |
| `run` | O; date-time | Generation-run timestamp. |
| `usage` | O; closed object | Required `input_tokens` and `output_tokens`, both nonnegative integers. |
| `cost_usd`, `max_cost_usd` | O; nonnegative numbers | Recorded cost estimate/bound and authorized run cap. Absence does not mean zero cost. |

Header `related[]` uses `type`, `target`, `on`, optional `confidence` (`high`, `medium`, `low`), and optional `note`. The loader converts these confidence labels to 0.9, 0.6, and 0.3, uses the current node as source, and records formalizer provenance. **Implementation caveat:** confidence is schema-optional but the current loader directly accesses it; supply it explicitly.

## Relation and summary review

The common Review shape requires `status`: `unreviewed`, `accepted`, or `rejected`. Optional general fields are `by` Login, `on` date, and `note`. For explicit agent review, `kind` is `agent`, and `by`, `on`, `session`, `author_session`, `report`, `report_sha256`, and `subject_sha256` all become required. Sessions/report are nonempty strings; the hashes are SHA-256.

`taxonomy/relations/_reviews.yaml` requires `schema_version: 1` and `reviews`, a map keyed by `rel-xxxxxxxx` or `rel-h-xxxxxxxx`. Each decision requires `status` (`accepted`/`rejected`), `by`, and `on`, plus the same conditional agent fields. Raw proposal files do not become accepted merely because their author changes `review`; the loader overlays the authoritative review registry.

Independent-agent acceptance under the enabled policy requires a real public review report. The report must have matching session provenance and exactly the expected `Subject`, `Subject-sha256`, `Verdict`, and `Assertions-checked: yes`. Bundle-backed subjects also require the exact `Bundle-sha256`. `Source-evidence` must identify actual evidence. Private/build/runtime locations cannot stand in for a public report. The stored report hash and subject hash detect later changes; the subject hash excludes only the mutable `review` field.

The reviewer must inspect assertions, assumptions, endpoints, and source evidence. A satisfactory model self-evaluation is not independent review. Rejected relations remain useful negative evidence and should not be resubmitted indefinitely with a new ID. A review of a conceptual relation is not a formal equivalence proof, a source-fidelity lock, or GitHub CODEOWNER approval.

## Evolution input bundles

`build_bundle` starts from a current global index and a canonical concept ID. The bundle includes:

| Field | Contents |
|---|---|
| `schema_version` | Bundle version `1`. |
| `concept` | Canonical authored concept record, without generated `current_bundle_sha256`. |
| `documents` | Full document records for member nodes, sorted by year and key. |
| `nodes` | Concept-linked nodes, sorted by year/document/ID. Each carries `id`, `doc`, `year`, `kind`, `label`, `statement_md`, `description_md`, compiled `lean_type`, `fidelity`, `mathlib`, and original-language statement when present. |
| `relations` | Accepted **and rejected** relations whose endpoints are both in the bundle. Unreviewed proposals are not promoted to trusted input. |
| `summaries` | Previous versions for context. |
| `commit`, `generated_at` | Traceability metadata. |
| `prompt_version` | Selected versioned template. |
| `bundle_sha256` | Hash described below. |
| `prompt` | Optional rendered prompt containing the output schema, shared definitions, and bundle. |

Membership includes both concept definitions and uses. The input is not a full copy of every paper or every proof; the summary must respect the evidence actually supplied. A document with no source-backed concept membership does not belong to the bundle merely because a model recalls it.

### Semantic hash and staleness

The hash is SHA-256 of canonical UTF-8 JSON containing exactly `concept`, `documents`, `nodes`, and `relations`: sorted keys, no whitespace padding, Unicode preserved. It excludes prior summaries, the prompt, generation timestamp, commit label, and derived bundle hashes. Consequently regenerating an unchanged bundle does not make its own summary stale merely by adding a timestamp or previous summary.

The index adds `current_bundle_sha256` to its concept projection. A summary is stale when its recorded `provenance.bundle_sha256` differs from the current semantic hash. Missing prior hash also means the existing summary cannot be established current. Staleness is independent of accepted/rejected review status: an accepted historical summary can become stale after source inputs change.

The authored `evolution.schema.json` does **not** contain `stale`; strict authored files must not acquire it. The site evolution schema requires `stale` on each projected summary and includes the current bundle hash. This placement is a deliberate implemented contract distinction, even where older prose requirements suggested storing stale state in authored YAML.

## Model output and stored summary fields

The standalone [evolution-output.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/evolution-output.schema.json) requires `concept`, `narrative_md`, `stages`, and `proposed_relations`. It optionally accepts `proposed_aliases` and `open_questions`, both string arrays. It does not accept a provider-invented review or version.

| Nested field | Required data |
|---|---|
| `stages[]` | `period` string, `doc` DocKey, `nodes` NodeId array, `change` string. |
| `proposed_relations[]` | `type`, `source`, `target`, and `evidence`; optional `confidence` number 0–1. |

The stored [evolution.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/evolution.schema.json) requires `schema_version: 1`, `concept`, and `summaries`. Each version requires `version` integer ≥1, `provenance`, `narrative_md`, `stages`, and `review`. Optional fields are `proposed_relations`, `proposed_aliases`, and `open_questions`. Stored proposed relation entries have required `type`, `source`, `target` with optional `evidence` and `confidence`; import of fresh model output uses the stricter output contract requiring evidence.

The following schema-valid output deliberately makes no new relation claim. It is fictional and can only be semantically imported with a matching synthetic bundle containing the mentioned node and document.

```json
{
  "concept": "guide-identity",
  "narrative_md": "Guide2026.Lem_identity states a reflexive identity in the synthetic guide. This single example provides no evidence for a historical development claim.",
  "stages": [
    {
      "period": "2026 (synthetic)",
      "doc": "Guide2026",
      "nodes": ["Guide2026.Lem_identity"],
      "change": "The guide records the identity statement."
    }
  ],
  "proposed_relations": [],
  "proposed_aliases": [],
  "open_questions": ["No cross-document comparison has been supplied."]
}
```

## Import and acceptance lifecycle

1. Build a current index and concept bundle.
2. Obtain a source-grounded output, preserving actual provenance. An interactive session with an unreported model must not be labeled as a measured provider API run.
3. Validate the output schema, concept equality, bundle hash, every mentioned NodeId, stage document membership, and relation endpoints. Textual NodeId mentions are checked as well as structured arrays. Self-relations are rejected.
4. Append the next summary version with `review: {status: unreviewed}`. Add only previously unknown canonical relation triples to the dated LLM relation file; existing accepted, unreviewed, and rejected triples are all respected.
5. Review the summary and relations independently. Summary acceptance does not automatically accept every proposed relation or install proposed aliases.
6. Regenerate the index/site. The site displays review and staleness rather than silently treating every generated narrative as approved history.

Version allocation and relation appends use a local file lock. Changes are validated before writing, and completed file replacements are rolled back if a later replacement fails. This protects against partial imports; it does not make a model's assertions true.

## Optional paid provider execution

Provider execution is an explicit local action and is disabled in CI. The runner requires a finite positive `max_cost`; it reserves a conservative upper bound for each request against the cumulative run cap **before** sending it. The input estimate uses UTF-8 byte size, serialized schema overhead, and framing allowance rather than a character/4 guess. Output is bounded by `max_tokens`; unknown model prices require explicit input/output prices together.

The runner does not automatically retry an ambiguous failed request, because the request may already have incurred a charge. It validates reported token usage and refuses import if the provider exceeds the reserved bounds. Full reservations remain allocated for later requests in the same run, even when measured usage is lower. `cost_usd` in imported provenance is a conservative usage-based bound, not an independently reconciled billing invoice.

Model defaults, price tables, and provider limits in this pinned repository are historical implementation data, not a claim about current service availability or pricing. Verify the selected provider's official current documentation before authorizing a new paid run. Credentials and personal configuration stay outside public metadata. The complete command flags are in the CLI manual and the security boundary is in [Security and Privacy](Security-and-Privacy).

## Reading timelines honestly

- A lane year comes from registered bibliography; it does not prove the first occurrence of a notion.
- A defining node and a using node have distinct roles. Many uses do not establish a new definition.
- Accepted, unreviewed, rejected, and stale are different states. Rejection is preserved as negative evidence; stale acceptance needs renewed source checking.
- A `same_as` or `equivalent_to` narrative relation may be evidence-backed without having a Lean bridge. The detail must make the available evidence clear.
- A summary must distinguish changes in notation, assumptions, generality, and proof method. Similar titles or shared terminology alone do not establish equivalence.
- Proposed aliases remain proposals until controlled-vocabulary maintenance accepts them.

## Pinned implementation references

[Tags](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/taxonomy/tags.yaml), [concepts](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/taxonomy/concepts.yaml), [taxonomy search/merge](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/taxonomy.py), [canonical relations and review overlay](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/relations.py), [bundle construction/hash](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/evolution/bundle.py), [import validation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/evolution/importer.py), [independent review evidence](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/evolution/reviews.py), [cost reservations](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/evolution/runner.py), [evolution checks](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/checks/evolution_valid.py), [design and real rehearsal record](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/docs/EVOLUTION.md), [complete schema inventory](Schema-Field-Inventory).
