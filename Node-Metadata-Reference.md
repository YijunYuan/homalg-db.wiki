# Node metadata reference

The first module documentation comment in each node's Lean file is the authored source of truth. It contains a `yaml node` block followed by standardized Markdown sections. The parser projects these into `nodes.json.authored`; compiled facts go into a separate `derived` object, and repository-wide facts into `global`.

This reference describes commit `553c3187b3f572cb1d6ed2cfcbef94a87f42715a`. Every field and conditional schema branch is also listed in [Schema Field Inventory](Schema-Field-Inventory). Read [Status and Fidelity](Status-and-Fidelity) for derivation rules and [Authoring and Formalization](Authoring-and-Formalization) for the working procedure.

## File layout and YAML rules

The path must be `HomAlg/<DocKey>/<LocalId>.lean`; `id` is `<DocKey>.<LocalId>`, `doc` is `<DocKey>`, and the module is `HomAlg.<DocKey>.<LocalId>`. Imports precede the first `/-! … -/` module comment. Declarations follow it, normally inside `namespace <DocKey>` and ending with `end <DocKey>`.

The first nonblank content inside that comment must be the exact fence `` ```yaml node ``. The YAML mapping ends at its closing fence. Use YAML 1.2: dates and number-like strings should be quoted; tabs, duplicate keys, anchors, aliases, tags and merge keys are rejected. Nested Lean comment delimiters are forbidden anywhere in the node header comment, including quoted prose/code examples.

The authored boundary is [node-header.strict.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/node-header.strict.schema.json). The reusable [node-header.schema.json](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/node-header.schema.json) alone does not reject all extra properties. Do not put `status`, `headline`, `derived`, `global`, timestamps from an export, or the Markdown projection fields into the YAML block.

## A complete synthetic node

This is original teaching text for a fictional `Guide2026` document. It is not a quotation from a real paper and confers no review approval. The header is validated against the strict node schema; registering a real file additionally requires the document, known tags, source inventory, path alignment and normal checks.

````lean
/-!
```yaml node
id: Guide2026.Lem_identity
kind: lemma
doc: Guide2026
title: Reflexivity of natural-number equality
source:
  label: Lemma 1
  number: "1"
  chapter: "1"
  section: "1.1"
  pages: [1]
tags: [basic]
concepts:
  defines: []
  uses: []
deps:
  statement: []
  proof: []
decls: [Guide2026.identity]
fidelity:
  status: faithful
```

## Statement

For every natural number $n$, $n=n$.

## Proof

The equality is reflexive.

## Description

A synthetic example of one source item and one principal declaration.
-/

namespace Guide2026

/-- **Lemma 1**. Reflexivity proves the equality stated in the synthetic source. -/
theorem identity (n : Nat) : n = n := rfl

end Guide2026
````

## Top-level authored fields

`R` means required by the strict schema. `O` means structurally optional; conditional or semantic requirements are stated separately. No validator silently inserts omitted values.

| Field | Presence/type | Meaning and operational rule |
| --- | --- | --- |
| `id` | R, `NodeId` | Permanent identity. Must match path and document; retired IDs cannot be reused. |
| `kind` | R, enum | Mathematical role of the source item, not its current proof status. Values below. |
| `doc` | R, `DocKey` | Registered source document containing the node. |
| `title` | O, string | Short descriptive human title. Current graph cards prefer this title and wrap it; source numbering remains in details. If absent, presentation falls back to the source label. |
| `source` | R, object | Printed source label and location; full field reference below. |
| `tags` | R, nonempty distinct `SlugId[]` | Controlled topical tags. IDs must exist in the registry; use at least one. |
| `concepts` | O, object | `defines` and `uses` concept identifiers. These are semantic links, not synonyms for tags. |
| `deps` | R, object | Source-declared statement/proof dependency arrays; both arrays required even when empty. |
| `decls` | O in schema, distinct `LeanName[]` | All principal declarations implementing the node. **Write this explicitly:** scaffold uses `[]`, and downstream index/site code expects the member. |
| `fidelity` | R, object | Authored source-alignment classification, deviations and guarded statement lock. |
| `mathlib` | O, object | Library counterpart relationship; metadata does not authorize substituting the counterpart. |
| `aux` | O, conditionally required object | Mandatory for `Aux_*` and `Bridge_*`; forbidden by semantic classification on ordinary/cited nodes. |
| `cited` | O, conditionally required object | Mandatory for `Cited_*`; provenance for an external result used by this source. |
| `informal` | O, object | Explicit reason the inventoried occurrence is retained without a formal statement. Presence suppresses the completion headline. |
| `related` | O, array | Authored conceptual/historical links, converted into permanent header-origin relations. These are not proof dependencies. |
| `history` | O, array | Structured historical claims with optional bibliographic references. Distinct from the prose History section. |
| `nl_proof_source` | O, object | Attribution for the natural-language proof route: document, other source, or agent. |
| `authors_of_formalization` | O, `Login[]` | Contributor handles; first handle supplies optional provenance for header-origin relations. |
| `dispute` | O, object | Current mathematical/source disagreement, possibly owner-confirmed. |
| `dispute_history` | O, array | Resolved dispute records retained append-only. Each record must have `status: resolved`. |
| `repair` | O, object | Explicit repair marker; its presence drives `needs_repair`, independently of proof/fidelity status. |

`kind` accepts exactly `definition`, `theorem`, `lemma`, `proposition`, `corollary`, `example`, `exercise`, `remark`, `construction`, `notation`, `axiom`, `conjecture`. A kind is not inferred from an ID prefix and cannot be changed merely to bypass a theorem's obligations.

Common identifier forms:

| Type | Rule |
| --- | --- |
| `DocKey` | `^[A-Z][A-Za-z]*[0-9]{4}[A-Za-z0-9]*$`; document-year agreement is also checked. |
| `LocalId` | `^[A-Z][A-Za-z0-9]*(_[A-Za-z0-9]+)*$`. |
| `NodeId` | A `DocKey`, one dot, then a `LocalId`. |
| `SlugId` | Lowercase controlled-vocabulary slug; exact pattern in the common-schema inventory. |
| `LeanName` | Nonempty, whitespace-free declaration name. Compiled existence/module ownership is checked separately. |
| `Login` | GitHub-style handle, 1–39 characters, constrained alphanumeric/hyphen grammar. |

## Source coordinates

| Field | Presence/type | Meaning |
| --- | --- | --- |
| `source.label` | R, nonempty string | Source-facing label, such as `Lemma 4.1` or an explicit unnumbered/page label. Ordinary source labels must be unique within the document. |
| `source.pages` | R, nonempty array of integers ≥1 | **Printed** page numbers, including all pages of a continuing proof. Not zero-based image indexes. |
| `source.number` | O, string | Printed item number; quote `"4.1"` so YAML does not turn it into a number. |
| `source.chapter` | O, string | Authored source chapter coordinate, e.g. `"4"`; scaffold requires a matching entry when document structure is declared. |
| `source.section` | O, string | Section coordinate inside that chapter. Omit it if the declared chapter has no sections. |
| `source.appendix` | O, string | Appendix locator when applicable; separate from `chapter`/`section`. |

For a document PDF, the one-based PDF page is `printed page + pdf.page_offset`. Inventory/transcription maps use zero-padded **PDF page** keys such as `"0002"`; do not copy those strings into `source.pages`. See [Document and Data Contracts](Document-and-Data-Contracts#pdf-identity-and-page-coordinates).

## Dependencies, concepts and principal declarations

| Field | Presence/type | Meaning |
| --- | --- | --- |
| `deps.statement` | R within `deps`, distinct `NodeId[]` | Source constructions/results needed to state the item. |
| `deps.proof` | R within `deps`, distinct `NodeId[]` | Source steps used by its proof. Retain them even if the current Lean implementation bypasses them. |
| `concepts.defines` | O, `SlugId[]` | Concepts whose definition/formulation occurs at this item. |
| `concepts.uses` | O, `SlugId[]` | Concepts used by this item. |
| `decls[]` | Distinct `LeanName` | Fully qualified principal constant. The exporter follows same-module helpers, so hiding `sorry` in a helper does not make a principal declaration proved. |

A dependency ID is a node, not a Lean constant or a Mathlib module. Imports permit elaboration; declared dependencies explain the source route; verified dependencies describe compiled usage. They are intentionally distinct. Node and cross-document dependency graphs must be acyclic. `document.may_import` controls permitted cross-document source imports.

A declaration's compiled type contributes statement dependencies. The value of a proposition contributes proof dependencies; the value of a non-proposition construction contributes statement dependencies. A node appearing on both verified sides is retained on the statement side. For declarations in the same module, traversal expands the helper's type/value instead of inventing a self-edge. Cross-module HomAlg references become node IDs.

## Fidelity and statement locks

| Field | Presence/type | Meaning |
| --- | --- | --- |
| `fidelity.status` | R, `faithful` / `foundation` / `deviates` | Source construction preserved; approved background alias; or explicit divergence. |
| `fidelity.deviations` | Required and nonempty when status is `deviates` | One record per explainable deviation. It may exist under other statuses structurally, but classification must remain honest. |
| `deviations[].kind` | R, enum | One of the deviation kinds below. |
| `deviations[].what` | R, string | What differs from the source. Semantic checks require nonblank content. |
| `deviations[].why` | R, string | Why the difference is necessary or justified. Semantic checks require nonblank content. |
| `fidelity.reviewed` | O, guarded object | Current satisfactory statement lock; produced after actual review and a fresh export. |
| `reviewed.by` | R, `Login` | Reviewer identity. |
| `reviewed.kind` | R, `agent` / `human` | Actual review provenance, never a cosmetic label. |
| `reviewed.on` | R, date | Date of the review lock. |
| `reviewed.status` | R, constant `satisfactory` | Only satisfactory evidence can be stored as this lock. Partial/mismatch findings remain in review reports. |
| `reviewed.decl_hashes` | R, declaration-name map | Exact principal-declaration set and hashes bound by review. |
| `decl_hashes.<name>.statement_sha256` | R, 64 lowercase hex | Source-level statement/context hash. |
| `decl_hashes.<name>.type_hash` | R, 16 lowercase hex | Compiled type hash. |
| `decl_hashes.<name>.meaning_hash` | R, 16 lowercase hex | Semantic dependency hash. |
| `reviewed.session` | O structurally, required by agent workflow | Actual reviewer session. |
| `reviewed.author_session` | O, nonempty string | Actual author session under independent-agent policy; must differ from reviewer session. |
| `reviewed.note` | O, string | Additional review explanation. |

Deviation kinds are `set-theoretic`, `universe`, `choice-of-representative`, `erratum`, `notation`, `generality`, `proof-route`, `algorithmic`, and `other`. A choice-of-representative change needs a comparison; an erratum preserves the original and adds a corrected statement; a proof-route change explains the bypassed source steps. These labels do not waive mathematical obligations.

The lock does not encode every review-report finding. The latest source-fidelity report must be satisfactory and include a verdict/comparison table. An honesty report is required when applicable, including structure/class/instance authoring. An agent cannot overwrite an existing human lock or lock an unresolved open dispute. Enabled independent-agent policy permits routine reviews with actual distinct sessions; it does not fabricate a human approval or approve a protected PR. See [Human Intervention and Reviews](Human-Intervention-and-Reviews).

## Mathlib, auxiliaries and bridges

| Field | Presence/type | Meaning |
| --- | --- | --- |
| `mathlib.relation` | R within `mathlib` | `same`, `specialization`, `generalization`, `variant`, or `none`. This records the source item's relationship to the named counterpart. |
| `mathlib.decls` | O, `LeanName[]` | Existing external counterpart declarations; unused names are checked through compiled environment lookups too. |
| `mathlib.bridge` | O, `NodeId` | Explicit bridge node whose parent is this source node. |
| `mathlib.note` | O, string | Explain hypotheses, representation differences, and relationship direction. |
| `aux.parent` | R within `aux`, `NodeId` | A different existing node in the same document. |
| `aux.kind` | R, `lemma` / `bridge` / `technical` | `bridge` iff the identifier begins `Bridge_`; other auxiliary identifiers begin `Aux_`. |
| `aux.reason` | R, string | Why this extra item is needed. |
| `aux.pruned` | O, boolean | In-place pruning marker. Absence behaves as false in status computation; pruning does not erase identity. |

A foundation node must refer to declared document foundation counterparts with `mathlib.relation: same`, have an authorized lock, and only recall the background using the supported abbreviation/notation/variable forms. It is not a route for replacing a source-defined construction wholesale.

A bridge must have compiled use of its parent. For the `_mathlib` endpoint convention it must also use at least one of the parent's declared Mathlib counterparts; for a document endpoint it must use that other document's node. This is a mechanical witness requirement, not an automatic judgment that the claimed equivalence is mathematically adequate.

Do not attach `aux` to a cited result. Do not convert an unfinished internal theorem into `Cited_*` to remove an internal blocker. See [Status and Fidelity](Status-and-Fidelity#detailed-global-status-exact-precedence).

## Cited-result provenance

| Field | Presence/type | Meaning |
| --- | --- | --- |
| `cited.source.kind` | R | `document` for another registered source; `work` for a bibliographic reference outside the registry; `folklore` for explicit folklore provenance. |
| `cited.source.doc` | Required when kind is `document` | Registered `DocKey`. |
| `cited.source.ref` | Required when kind is `work`; nonempty string | Bibliographic identification. May provide explanatory provenance for other kinds too. |
| `cited.source.locator` | O, string | Theorem, section, page, or other precise source locator. |
| `cited.formulation` | R | `verbatim` or `editorial`. Editorial Statement prose must start with `[Editorial]`. |
| `cited.used_at` | O in schema, required by semantic rule | Printed pages where the current document invokes the result. Must be nonempty and equal `source.pages`. |

The external cited theorem's own page belongs in `locator`, not in `used_at`. A cited node can retain a named `sorry` when its external proof is outside the source's scope. The boundary remains visible in detailed status and blockers.

## Informal items, attribution, history and repair

| Field | Presence/type | Meaning |
| --- | --- | --- |
| `informal.reason` | R within `informal`, nonempty string | Why the source occurrence is recorded informally. This is an explicit disposition, not a silent omission. |
| `nl_proof_source.follows` | R | `document`, `other`, or `agent`; states whose natural-language proof is being followed. |
| `nl_proof_source.ref` | O | Citation/explanation for the alternate route. |
| `history[].claim` | R, string | Historical assertion to be attributed and assessed. |
| `history[].ref` | O, string | Supporting reference. |
| `repair.since` | R, string | Marker identifying when/why repair became necessary; the schema does not restrict it to an ISO date. |
| `repair.reason` | R, string | Description of the required repair. |

`repair` does not itself change the mathematical status. `informal` suppresses the headline, but the occurrence remains counted among source items when it is neither auxiliary nor cited. Both distinctions matter when comparing total source inventory with headline sums.

## Header-origin conceptual relations

| Field | Presence/type | Meaning |
| --- | --- | --- |
| `related[].type` | R, relation enum | The conceptual/historical relationship. |
| `related[].target` | R, `NodeId` | Other endpoint. |
| `related[].on` | R, date | Date of the relation assertion. |
| `related[].confidence` | O in schema; supply explicitly | `high`, `medium`, `low`, projected to 0.9, 0.6, 0.3. The loader expects it. |
| `related[].note` | O, string | Evidence and qualifications. |

The source endpoint is this node. Canonicalization generates `rel-h-<8 hex>` and starts the relation unreviewed. Acceptance/rejection belongs in the relation review registry, not the header. Allowed types, inverse orientation, alias handling and review provenance are fully described in [Taxonomy and Evolution](Taxonomy-and-Evolution#relation-kinds-and-direction).

## Disputes and retained history

| Field | Presence/type | Meaning |
| --- | --- | --- |
| `dispute.status` | R | `open` or `resolved`. |
| `dispute.kind` | R | `statement` or `proof`. |
| `dispute.reason` | R, nonempty string | Concrete mathematical/source disagreement. |
| `dispute.counterexample` | O, string | Counterexample evidence or a reference to it. |
| `dispute.opened_by` | O, string | Reporter/session attribution. |
| `dispute.on` | O, date | Opening date. |
| `dispute.inbox` | O, `I-` plus at least four digits | Local escalation item, not a GitHub issue number. |
| `dispute.issue` | O, integer ≥1 | Associated GitHub issue if one exists; opening a dispute need not publish one. |
| `dispute.confirmed_by` | O, `Login` | Actual owner/human confirmation that the source has the reported error. Requires `confirmed_on`. |
| `dispute.confirmed_on` | O, date | Confirmation date. |
| `dispute.resolution` | Required iff resolved; forbidden while open | How the disagreement was concluded. |
| `resolution.via` | R | `erratum`, `proof-route`, or `withdrawn`, subject to restrictions below. |
| `resolution.by` | R, `Login` | Adjudicating identity. |
| `resolution.on` | R, date | Resolution date. |
| `resolution.note` | O, string | Rationale and evidence. |

For a statement dispute, the permitted routes are `erratum` or `withdrawn`. A confirmed dispute cannot be withdrawn; therefore a confirmed statement error requires an erratum route if resolved. A proof-route resolution requires a proof dispute and an explicit proof-route deviation. Erratum resolution requires an erratum deviation; a statement erratum also requires Statement (corrected). The original report and confirmation remain in the current record or append-only `dispute_history`.

An open dispute must be synchronized with `STATEMENT-DISPUTED:` or `PROOF-DISPUTED:` in the primary declaration docstring. A resolved/absent dispute must not leave an active marker. Only actual guarded confirmation can create a confirmed error; agents must not manufacture it. A raised dispute is not automatically a red source-error headline.

## Standard prose sections and generated Markdown fields

Use only these headings, in this order. Optional headings may be omitted; present headings cannot be duplicated. Fenced code inside a section does not introduce a new section.

| Heading | Generated field | Requirement and purpose |
| --- | --- | --- |
| `## Statement` | `statement_md` | Always required and nonempty. Preserve the source statement with semantics-preserving typesetting/editorial brackets. |
| `## Statement (original)` | `statement_original_md` | Required when document language is not `en`; retain original-language wording. |
| `## Statement (corrected)` | `statement_corrected_md` | Corrected assertion, explicitly separated from a retained erroneous original; required for a resolved statement erratum. |
| `## Proof` | `proof_md` | Required for `theorem`, `lemma`, `proposition`, `corollary`, `example`, `exercise`; preserve/attribute the natural-language route. |
| `## Description` | `description_md` | Always required and nonempty; explain the item's role. |
| `## Formalization notes` | `notes_md` | Representation choices, resource-budget explanations and implementation context. |
| `## History` | `history_md` | Attributed historical discussion; distinct from structured `history[]`. |

TODO-prefixed scaffold prose produces warnings, not completed source transcription. The exact theorem-like set above excludes `conjecture` and `axiom`; do not infer a Proof-section requirement merely from a natural-language category name. Semantic/provenance requirements still apply.

`nodes.json.authored` contains these recognized prose fields plus the header. `statement_md` is schema-required; other prose-section requirements are imposed by semantic validation. Text mentioning a node can use the project's recognized node-link syntax; Markdown/KaTeX diagnostics are part of the site health output.

## Generated local node record

The committed file has `schema_version`, `generator`, `doc_key`, `lean`, and `nodes`. Each node has `id`, `authored`, and `derived`. `derived` is initially null; after export every field below is required. No global closure is stored here.

| `derived` field | Meaning |
| --- | --- |
| `local_status` | `planned`, `stated`, or `proved`, based on principal declarations and direct compiled `sorry`. |
| `decl_info` | Local declaration records for found principal declarations; fields listed below. |
| `verified_deps.statement`, `.proof` | Compiled-use projection, with statement classification taking precedence. |
| `declared_deps.statement`, `.proof` | Sorted/deduplicated authored dependency lists. |
| `deps_diff.declared_not_verified.statement` | Declared statement dependencies absent from verified statement dependencies. |
| `deps_diff.declared_not_verified.proof` | Declared proof dependencies absent from both verified sides. |
| `deps_diff.verified_not_declared` | Any verified dependency absent from both authored lists. |
| `imports.nodes` | Direct imports of individual `HomAlg.DocKey.LocalId` modules, represented as node IDs. |
| `imports.mathlib` | Direct specific Mathlib module imports. |
| `sorry_count_text` | Lexical `sorry`/`admit` token count after comments/literals are masked; diagnostic, not proof completion. |
| `file.path` | Repository-relative Lean source path. |
| `file.lines` | Source line count, minimum 1. |
| `file.sha256` | SHA-256 of the full source bytes. |

### Every local declaration field

| Field | Presence | Meaning |
| --- | --- | --- |
| `name` | R | Fully qualified Lean constant. |
| `kind` | R | Exporter declaration kind; enum below. |
| `type` | R | Canonical printed Lean type string, with controlled built-in printers/full names. It is display/search material, not the structural type hash. |
| `type_sha256` | R | SHA-256 of that type string. |
| `type_hash`, `meaning_hash` | R | Structural type and semantic dependency hashes (16 lowercase hex). |
| `is_prop` | R, boolean | Whether the declaration is proposition-valued; determines statement/proof dependency classification. |
| `hollow` | R, boolean | Data-valued missing implementation detected through same-module data helpers. |
| `direct_sorry` | R, boolean | Missing proof/implementation introduced within this module's principal/helper traversal. |
| `type_uses_nodes`, `value_uses_nodes` | R, `NodeId[]` | Cross-module project uses from interface/type and value. |
| `type_uses_external`, `value_uses_external` | R, string arrays | Non-project constant references from each side. Each displayed list is capped at 200 entries. |
| `type_uses_external_truncated`, `value_uses_external_truncated` | R, boolean | Whether the corresponding complete list exceeded the cap. Do not interpret a capped list as exhaustive. |
| `line` | O, integer ≥1 | Source declaration location if available. |
| `docstring` | O, string | Exported declaration documentation if available. |

Declaration kinds are `theorem`, `def`, `abbrev`, `instance`, `inductive`, `structure`, `class`, `projection`, `opaque`, `axiom`, `ctor`, `other`.

The raw export shares these declaration fields, except that `type_sha256` is optional there and mandatory in the local projection. It additionally has:

| Raw-only field | Presence | Meaning |
| --- | --- | --- |
| `axioms` | R; string array | Axioms in the declaration's compiled closure. |
| `transitive_sorry` | R; boolean | Whether that closure contains `sorryAx`. |
| `packaged_fields` | O; array | Assumption-package diagnostics. Each closed item requires `binder` (integer ≥0), `structure` (LeanName), and `field` (LeanName), identifying a proposition-valued field carried by an input package. |
| `is_global_instance` | O; boolean | Whether the exported declaration is registered as a global instance. |
| `instance_type_uses_own_doc` | O; boolean | Whether its resulting instance type uses a constant owned by its document. The compiled instance-scope check consumes this with the previous flag. |

Those extra fields do **not** belong in `LocalDecl`. Raw module records include module name, node ID or null, and declarations; the optional `external_constants` map reports compiled existence/module for foundation and counterpart names even when no term uses them. Full raw/global/site field references are in [Document and Data Contracts](Document-and-Data-Contracts#generated-data-contracts).

## Implementation caveats

- `decls` is optional in the reusable schema, but index and site projection access it directly. The scaffold includes it; manual authors should always write it, using `[]` for planned/informal nodes. The parser does not insert it.
- `related[].confidence` is schema-optional but accessed directly by the relation loader. Supply it explicitly.
- `cited.used_at` is schema-optional but semantically required and must equal `source.pages`.
- `fidelity.reviewed.session` and `author_session` are not universally schema-required; the actual review policy/commands impose the relevant provenance rules. Structural validation is not authorization.
- `decls: []` plus no textual `sorry` is a planned item, not a proved one. A theorem proved from an unresolved cited theorem can be locally proved while retaining a cited boundary globally.

## Pinned implementation references

[Common authored fields and enums](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/common.schema.json), [local node-file schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/nodes-file.schema.json), [raw/local declaration schemas](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/lean-export.schema.json), [header parser](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/headers.py), [scaffold](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/scaffold.py), [section checks](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/checks/header_sections.py), [source/auxiliary/citation checks](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/checks/text_rules.py), [compiled checks](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/checks/lean_rules.py), [dispute/provenance checks](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/checks/evidence_rules.py), [review locking](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/review.py).
