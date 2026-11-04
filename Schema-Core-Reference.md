# Schema Core Reference

[All schema contracts](Schema-Field-Inventory) · [Core schemas](Schema-Core-Reference) · [Site schemas](Schema-Site-Reference)

This reference is generated from the schemas at commit `553c3187b3f572cb1d6ed2cfcbef94a87f42715a`. Read it with [Node Metadata Reference](Node-Metadata-Reference), [Document and Data Contracts](Document-and-Data-Contracts), [Status and Fidelity](Status-and-Fidelity), and [Taxonomy and Evolution](Taxonomy-and-Evolution).

## How to read the tables

- `Required in this object` applies when that containing object/alternative is present. Conditional branches can add requirements. A field can be optional in the reusable base and required by a composed schema.
- `$defs` entries are reusable type definitions, not keys to add to a data file. `{if}`, `{then}`, `{else}`, `{not}`, and `{oneOf …}` are schema annotations in the path column, not literal JSON/YAML member names.
- `[]` means every array item; `<key>` means a keyed map value. References are resolved relative to the schema file containing them. A `null` alternative is distinct from an omitted field.
- A JSON Schema `default` is an annotation. The validator does not insert it into the input. Scaffold defaults and application fallbacks are documented separately.
- Date, date-time, and URI formats are asserted by the local validator. Schema validation is structural; source fidelity, graph acyclicity, declaration existence, claim authority, and review independence also require semantic checks.
- All source links below are pinned. Schemas with no `schema_version` field must not be given an invented version property.

## Contents

- [claim.schema.json](#claimschemajson)
- [common.schema.json](#commonschemajson)
- [concepts.schema.json](#conceptsschemajson)
- [document.schema.json](#documentschemajson)
- [evolution-output.schema.json](#evolution-outputschemajson)
- [evolution.schema.json](#evolutionschemajson)
- [foundations-template.schema.json](#foundations-templateschemajson)
- [index.schema.json](#indexschemajson)
- [inventory.schema.json](#inventoryschemajson)
- [lean-export.schema.json](#lean-exportschemajson)
- [node-header.schema.json](#node-headerschemajson)
- [node-header.strict.schema.json](#node-headerstrictschemajson)
- [nodes-file.schema.json](#nodes-fileschemajson)
- [policy.schema.json](#policyschemajson)
- [relation-reviews.schema.json](#relation-reviewsschemajson)
- [relations.schema.json](#relationsschemajson)
- [retired.schema.json](#retiredschemajson)
- [review-policy.schema.json](#review-policyschemajson)
- [run-status.schema.json](#run-statusschemajson)
- [tags.schema.json](#tagsschemajson)
- [transcription.schema.json](#transcriptionschemajson)

## claim.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/claim.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `doc_key`, `claims`; Additional members: forbidden |
| `$.claims` | Required in this object | array | Maximum items: `1` |
| `$.claims[]` | Each array item | object | Required members: `holder`, `claimed_at`, `expires_at`, `scope`; Additional members: forbidden |
| `$.claims[].agent` | Optional in this object | string | — |
| `$.claims[].claimed_at` | Required in this object | Reference `common.schema.json#/$defs/DateTime` | — |
| `$.claims[].expires_at` | Required in this object | Reference `common.schema.json#/$defs/DateTime` | — |
| `$.claims[].holder` | Required in this object | Reference `common.schema.json#/$defs/Login` | — |
| `$.claims[].pr` | Optional in this object | integer | — |
| `$.claims[].scope` | Required in this object | object | Required members: `chapters`, `sections`; Additional members: forbidden |
| `$.claims[].scope.chapters` | Required in this object | array | — |
| `$.claims[].scope.chapters[]` | Each array item | string | — |
| `$.claims[].scope.note` | Optional in this object | string | — |
| `$.claims[].scope.sections` | Required in this object | array | — |
| `$.claims[].scope.sections[]` | Each array item | string | — |
| `$.doc_key` | Required in this object | Reference `common.schema.json#/$defs/DocKey` | — |
| `$.schema_version` | Required in this object | Exactly `1` | — |

## common.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/common.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | Constraint schema; no independent type restriction | — |
| `$defs.Date` | Reusable definition, not an extra data field | string | Validated format: `"date"` |
| `$defs.DateTime` | Reusable definition, not an extra data field | string | Validated format: `"date-time"` |
| `$defs.DeclKind` | Reusable definition, not an extra data field | One of `"theorem"`, `"def"`, `"abbrev"`, `"instance"`, `"inductive"`, `"structure"`, `"class"`, `"projection"`, `"opaque"`, `"axiom"`, `"ctor"`, `"other"` | — |
| `$defs.DeviationKind` | Reusable definition, not an extra data field | One of `"set-theoretic"`, `"universe"`, `"choice-of-representative"`, `"erratum"`, `"notation"`, `"generality"`, `"proof-route"`, `"algorithmic"`, `"other"` | — |
| `$defs.Dispute` | Reusable definition, not an extra data field | object | Required members: `status`, `kind`, `reason`; Additional members: forbidden; When `confirmed_by` is present, require `confirmed_on` |
| `$defs.Dispute.confirmed_by` | Optional in this object | Reference `#/$defs/Login` | — |
| `$defs.Dispute.confirmed_on` | Optional in this object | Reference `#/$defs/Date` | — |
| `$defs.Dispute.counterexample` | Optional in this object | string | — |
| `$defs.Dispute.inbox` | Optional in this object | string | Pattern: `"^I-[0-9]{4,}$"` |
| `$defs.Dispute.issue` | Optional in this object | integer | Minimum: `1` |
| `$defs.Dispute.kind` | Required in this object | One of `"statement"`, `"proof"` | — |
| `$defs.Dispute.on` | Optional in this object | Reference `#/$defs/Date` | — |
| `$defs.Dispute.opened_by` | Optional in this object | string | — |
| `$defs.Dispute.reason` | Required in this object | string | Minimum length: `1` |
| `$defs.Dispute.resolution` | Optional in this object | object | Required members: `via`, `by`, `on`; Additional members: forbidden |
| `$defs.Dispute.resolution.by` | Required in this object | Reference `#/$defs/Login` | — |
| `$defs.Dispute.resolution.note` | Optional in this object | string | — |
| `$defs.Dispute.resolution.on` | Required in this object | Reference `#/$defs/Date` | — |
| `$defs.Dispute.resolution.via` | Required in this object | One of `"erratum"`, `"proof-route"`, `"withdrawn"` | — |
| `$defs.Dispute.status` | Required in this object | One of `"open"`, `"resolved"` | — |
| `$defs.Dispute {allOf 1}` | allOf alternative/constraint 1 | Constraint schema; no independent type restriction | Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$defs.Dispute {allOf 1} {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$defs.Dispute {allOf 1} {if}.status` | Optional in this object | Exactly `"resolved"` | — |
| `$defs.Dispute {allOf 1} {then}` | then constraint, not a data field | Constraint schema; no independent type restriction | Required members: `resolution` |
| `$defs.Dispute {allOf 1} {else}` | else constraint, not a data field | Constraint schema; no independent type restriction | Must not satisfy the `not` branch below |
| `$defs.Dispute {allOf 1} {else} {not}` | not constraint, not a data field | Constraint schema; no independent type restriction | Required members: `resolution` |
| `$defs.Dispute {allOf 2}` | allOf alternative/constraint 2 | Constraint schema; no independent type restriction | Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$defs.Dispute {allOf 2} {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | Required members: `confirmed_by` |
| `$defs.Dispute {allOf 2} {then}` | then constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$defs.Dispute {allOf 2} {then}.resolution` | Optional in this object | Constraint schema; no independent type restriction | — |
| `$defs.Dispute {allOf 2} {then}.resolution.via` | Optional in this object | One of `"erratum"`, `"proof-route"` | — |
| `$defs.Dispute {allOf 3}` | allOf alternative/constraint 3 | Constraint schema; no independent type restriction | Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$defs.Dispute {allOf 3} {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$defs.Dispute {allOf 3} {if}.kind` | Optional in this object | Exactly `"statement"` | — |
| `$defs.Dispute {allOf 3} {then}` | then constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$defs.Dispute {allOf 3} {then}.resolution` | Optional in this object | Constraint schema; no independent type restriction | — |
| `$defs.Dispute {allOf 3} {then}.resolution.via` | Optional in this object | One of `"erratum"`, `"withdrawn"` | — |
| `$defs.DocKey` | Reusable definition, not an extra data field | string | Pattern: `"^[A-Z][A-Za-z]*[0-9]{4}[A-Za-z0-9]*$"` |
| `$defs.FidelityStatus` | Reusable definition, not an extra data field | One of `"faithful"`, `"foundation"`, `"deviates"` | — |
| `$defs.Generator` | Reusable definition, not an extra data field | object | Required members: `name`, `version`; Additional members: forbidden |
| `$defs.Generator.commit` | Optional in this object | string | — |
| `$defs.Generator.generated_at` | Optional in this object | Reference `#/$defs/DateTime` | — |
| `$defs.Generator.name` | Required in this object | string | — |
| `$defs.Generator.version` | Required in this object | string | — |
| `$defs.Hash64` | Reusable definition, not an extra data field | string | Pattern: `"^[0-9a-f]{16}$"` |
| `$defs.HeadlineStatus` | Reusable definition, not an extra data field | One of `"in-progress"`, `"statement-complete"`, `"proof-complete"`, `"error"` | — |
| `$defs.Kind` | Reusable definition, not an extra data field | One of `"definition"`, `"theorem"`, `"lemma"`, `"proposition"`, `"corollary"`, `"example"`, `"exercise"`, `"remark"`, `"construction"`, `"notation"`, `"axiom"`, `"conjecture"` | — |
| `$defs.LeanName` | Reusable definition, not an extra data field | string | Pattern: `"^[^\\s]+$"` |
| `$defs.LocalId` | Reusable definition, not an extra data field | string | Pattern: `"^[A-Z][A-Za-z0-9]*(_[A-Za-z0-9]+)*$"` |
| `$defs.LocalStatus` | Reusable definition, not an extra data field | One of `"planned"`, `"stated"`, `"proved"` | — |
| `$defs.Login` | Reusable definition, not an extra data field | string | Pattern: `"^[A-Za-z0-9](?:[A-Za-z0-9]&#124;-(?=[A-Za-z0-9])){0,38}$"` |
| `$defs.MathlibRelation` | Reusable definition, not an extra data field | One of `"same"`, `"specialization"`, `"generalization"`, `"variant"`, `"none"` | — |
| `$defs.NodeHeaderFields` | Reusable definition, not an extra data field | object | Required members: `id`, `kind`, `doc`, `source`, `tags`, `deps`, `fidelity` |
| `$defs.NodeHeaderFields.authors_of_formalization` | Optional in this object | array | — |
| `$defs.NodeHeaderFields.authors_of_formalization[]` | Each array item | Reference `#/$defs/Login` | — |
| `$defs.NodeHeaderFields.aux` | Optional in this object | object | Required members: `parent`, `kind`, `reason`; Additional members: forbidden |
| `$defs.NodeHeaderFields.aux.kind` | Required in this object | One of `"lemma"`, `"bridge"`, `"technical"` | — |
| `$defs.NodeHeaderFields.aux.parent` | Required in this object | Reference `#/$defs/NodeId` | — |
| `$defs.NodeHeaderFields.aux.pruned` | Optional in this object | boolean | — |
| `$defs.NodeHeaderFields.aux.reason` | Required in this object | string | — |
| `$defs.NodeHeaderFields.cited` | Optional in this object | object | Required members: `source`, `formulation`; Additional members: forbidden |
| `$defs.NodeHeaderFields.cited.formulation` | Required in this object | One of `"verbatim"`, `"editorial"` | — |
| `$defs.NodeHeaderFields.cited.source` | Required in this object | object | Required members: `kind`; Additional members: forbidden |
| `$defs.NodeHeaderFields.cited.source.doc` | Optional in this object | Reference `#/$defs/DocKey` | — |
| `$defs.NodeHeaderFields.cited.source.kind` | Required in this object | One of `"document"`, `"work"`, `"folklore"` | — |
| `$defs.NodeHeaderFields.cited.source.locator` | Optional in this object | string | — |
| `$defs.NodeHeaderFields.cited.source.ref` | Optional in this object | string | Minimum length: `1` |
| `$defs.NodeHeaderFields.cited.source {allOf 1}` | allOf alternative/constraint 1 | Constraint schema; no independent type restriction | Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$defs.NodeHeaderFields.cited.source {allOf 1} {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$defs.NodeHeaderFields.cited.source {allOf 1} {if}.kind` | Optional in this object | Exactly `"document"` | — |
| `$defs.NodeHeaderFields.cited.source {allOf 1} {then}` | then constraint, not a data field | Constraint schema; no independent type restriction | Required members: `doc` |
| `$defs.NodeHeaderFields.cited.source {allOf 2}` | allOf alternative/constraint 2 | Constraint schema; no independent type restriction | Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$defs.NodeHeaderFields.cited.source {allOf 2} {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$defs.NodeHeaderFields.cited.source {allOf 2} {if}.kind` | Optional in this object | Exactly `"work"` | — |
| `$defs.NodeHeaderFields.cited.source {allOf 2} {then}` | then constraint, not a data field | Constraint schema; no independent type restriction | Required members: `ref` |
| `$defs.NodeHeaderFields.cited.used_at` | Optional in this object | array | — |
| `$defs.NodeHeaderFields.cited.used_at[]` | Each array item | integer | — |
| `$defs.NodeHeaderFields.concepts` | Optional in this object | object | Additional members: forbidden |
| `$defs.NodeHeaderFields.concepts.defines` | Optional in this object | array | — |
| `$defs.NodeHeaderFields.concepts.defines[]` | Each array item | Reference `#/$defs/SlugId` | — |
| `$defs.NodeHeaderFields.concepts.uses` | Optional in this object | array | — |
| `$defs.NodeHeaderFields.concepts.uses[]` | Each array item | Reference `#/$defs/SlugId` | — |
| `$defs.NodeHeaderFields.decls` | Optional in this object | array | Array items must be distinct |
| `$defs.NodeHeaderFields.decls[]` | Each array item | Reference `#/$defs/LeanName` | — |
| `$defs.NodeHeaderFields.deps` | Required in this object | object | Required members: `statement`, `proof`; Additional members: forbidden |
| `$defs.NodeHeaderFields.deps.proof` | Required in this object | array | Array items must be distinct |
| `$defs.NodeHeaderFields.deps.proof[]` | Each array item | Reference `#/$defs/NodeId` | — |
| `$defs.NodeHeaderFields.deps.statement` | Required in this object | array | Array items must be distinct |
| `$defs.NodeHeaderFields.deps.statement[]` | Each array item | Reference `#/$defs/NodeId` | — |
| `$defs.NodeHeaderFields.dispute` | Optional in this object | Reference `#/$defs/Dispute` | — |
| `$defs.NodeHeaderFields.dispute_history` | Optional in this object | array | — |
| `$defs.NodeHeaderFields.dispute_history[]` | Each array item | All listed constraints apply | — |
| `$defs.NodeHeaderFields.dispute_history[] {allOf 1}` | allOf alternative/constraint 1 | Reference `#/$defs/Dispute` | — |
| `$defs.NodeHeaderFields.dispute_history[] {allOf 2}` | allOf alternative/constraint 2 | Constraint schema; no independent type restriction | — |
| `$defs.NodeHeaderFields.dispute_history[] {allOf 2}.status` | Optional in this object | Exactly `"resolved"` | — |
| `$defs.NodeHeaderFields.doc` | Required in this object | Reference `#/$defs/DocKey` | — |
| `$defs.NodeHeaderFields.fidelity` | Required in this object | object | Required members: `status`; Additional members: forbidden; Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$defs.NodeHeaderFields.fidelity.deviations` | Optional in this object | array | — |
| `$defs.NodeHeaderFields.fidelity.deviations[]` | Each array item | object | Required members: `kind`, `what`, `why`; Additional members: forbidden |
| `$defs.NodeHeaderFields.fidelity.deviations[].kind` | Required in this object | Reference `#/$defs/DeviationKind` | — |
| `$defs.NodeHeaderFields.fidelity.deviations[].what` | Required in this object | string | — |
| `$defs.NodeHeaderFields.fidelity.deviations[].why` | Required in this object | string | — |
| `$defs.NodeHeaderFields.fidelity.reviewed` | Optional in this object | object | Required members: `by`, `kind`, `on`, `status`, `decl_hashes`; Additional members: forbidden |
| `$defs.NodeHeaderFields.fidelity.reviewed.by` | Required in this object | Reference `#/$defs/Login` | — |
| `$defs.NodeHeaderFields.fidelity.reviewed.decl_hashes` | Required in this object | object | Additional members: must match the map-value schema below |
| `$defs.NodeHeaderFields.fidelity.reviewed.decl_hashes.<key>` | Each additional map value | object | Required members: `statement_sha256`, `type_hash`, `meaning_hash`; Additional members: forbidden |
| `$defs.NodeHeaderFields.fidelity.reviewed.decl_hashes.<key>.meaning_hash` | Required in this object | Reference `#/$defs/Hash64` | — |
| `$defs.NodeHeaderFields.fidelity.reviewed.decl_hashes.<key>.statement_sha256` | Required in this object | Reference `#/$defs/Sha256` | — |
| `$defs.NodeHeaderFields.fidelity.reviewed.decl_hashes.<key>.type_hash` | Required in this object | Reference `#/$defs/Hash64` | — |
| `$defs.NodeHeaderFields.fidelity.reviewed.kind` | Required in this object | One of `"agent"`, `"human"` | — |
| `$defs.NodeHeaderFields.fidelity.reviewed.note` | Optional in this object | string | — |
| `$defs.NodeHeaderFields.fidelity.reviewed.on` | Required in this object | Reference `#/$defs/Date` | — |
| `$defs.NodeHeaderFields.fidelity.reviewed.session` | Optional in this object | string | — |
| `$defs.NodeHeaderFields.fidelity.reviewed.status` | Required in this object | Exactly `"satisfactory"` | — |
| `$defs.NodeHeaderFields.fidelity.reviewed.author_session` | Optional in this object | string | Minimum length: `1` |
| `$defs.NodeHeaderFields.fidelity.status` | Required in this object | Reference `#/$defs/FidelityStatus` | — |
| `$defs.NodeHeaderFields.fidelity {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$defs.NodeHeaderFields.fidelity {if}.status` | Optional in this object | Exactly `"deviates"` | — |
| `$defs.NodeHeaderFields.fidelity {then}` | then constraint, not a data field | Constraint schema; no independent type restriction | Required members: `deviations` |
| `$defs.NodeHeaderFields.fidelity {then}.deviations` | Required in this object | Constraint schema; no independent type restriction | Minimum items: `1` |
| `$defs.NodeHeaderFields.history` | Optional in this object | array | — |
| `$defs.NodeHeaderFields.history[]` | Each array item | object | Required members: `claim`; Additional members: forbidden |
| `$defs.NodeHeaderFields.history[].claim` | Required in this object | string | — |
| `$defs.NodeHeaderFields.history[].ref` | Optional in this object | string | — |
| `$defs.NodeHeaderFields.id` | Required in this object | Reference `#/$defs/NodeId` | — |
| `$defs.NodeHeaderFields.informal` | Optional in this object | object | Required members: `reason`; Additional members: forbidden |
| `$defs.NodeHeaderFields.informal.reason` | Required in this object | string | Minimum length: `1` |
| `$defs.NodeHeaderFields.kind` | Required in this object | Reference `#/$defs/Kind` | — |
| `$defs.NodeHeaderFields.mathlib` | Optional in this object | object | Required members: `relation`; Additional members: forbidden |
| `$defs.NodeHeaderFields.mathlib.bridge` | Optional in this object | Reference `#/$defs/NodeId` | — |
| `$defs.NodeHeaderFields.mathlib.decls` | Optional in this object | array | — |
| `$defs.NodeHeaderFields.mathlib.decls[]` | Each array item | Reference `#/$defs/LeanName` | — |
| `$defs.NodeHeaderFields.mathlib.note` | Optional in this object | string | — |
| `$defs.NodeHeaderFields.mathlib.relation` | Required in this object | Reference `#/$defs/MathlibRelation` | — |
| `$defs.NodeHeaderFields.nl_proof_source` | Optional in this object | object | Required members: `follows`; Additional members: forbidden |
| `$defs.NodeHeaderFields.nl_proof_source.follows` | Required in this object | One of `"document"`, `"other"`, `"agent"` | — |
| `$defs.NodeHeaderFields.nl_proof_source.ref` | Optional in this object | string | — |
| `$defs.NodeHeaderFields.related` | Optional in this object | array | — |
| `$defs.NodeHeaderFields.related[]` | Each array item | object | Required members: `type`, `target`, `on`; Additional members: forbidden |
| `$defs.NodeHeaderFields.related[].confidence` | Optional in this object | One of `"high"`, `"medium"`, `"low"` | — |
| `$defs.NodeHeaderFields.related[].note` | Optional in this object | string | — |
| `$defs.NodeHeaderFields.related[].on` | Required in this object | Reference `#/$defs/Date` | — |
| `$defs.NodeHeaderFields.related[].target` | Required in this object | Reference `#/$defs/NodeId` | — |
| `$defs.NodeHeaderFields.related[].type` | Required in this object | Reference `#/$defs/RelationType` | — |
| `$defs.NodeHeaderFields.repair` | Optional in this object | object | Required members: `since`, `reason`; Additional members: forbidden |
| `$defs.NodeHeaderFields.repair.reason` | Required in this object | string | — |
| `$defs.NodeHeaderFields.repair.since` | Required in this object | string | — |
| `$defs.NodeHeaderFields.source` | Required in this object | object | Required members: `label`, `pages`; Additional members: forbidden |
| `$defs.NodeHeaderFields.source.appendix` | Optional in this object | string | — |
| `$defs.NodeHeaderFields.source.chapter` | Optional in this object | string | — |
| `$defs.NodeHeaderFields.source.label` | Required in this object | string | Minimum length: `1` |
| `$defs.NodeHeaderFields.source.number` | Optional in this object | string | — |
| `$defs.NodeHeaderFields.source.pages` | Required in this object | array | Minimum items: `1` |
| `$defs.NodeHeaderFields.source.pages[]` | Each array item | integer | Minimum: `1` |
| `$defs.NodeHeaderFields.source.section` | Optional in this object | string | — |
| `$defs.NodeHeaderFields.tags` | Required in this object | array | Minimum items: `1`; Array items must be distinct |
| `$defs.NodeHeaderFields.tags[]` | Each array item | Reference `#/$defs/SlugId` | — |
| `$defs.NodeHeaderFields.title` | Optional in this object | string | — |
| `$defs.NodeId` | Reusable definition, not an extra data field | string | Pattern: `"^[A-Z][A-Za-z]*[0-9]{4}[A-Za-z0-9]*\\.[A-Z][A-Za-z0-9]*(_[A-Za-z0-9]+)*$"` |
| `$defs.PageRange` | Reusable definition, not an extra data field | object | Required members: `first`, `last`; Additional members: forbidden |
| `$defs.PageRange.first` | Required in this object | integer | — |
| `$defs.PageRange.last` | Required in this object | integer | — |
| `$defs.Provenance` | Reusable definition, not an extra data field | object | Required members: `by`, `on`; Additional members: forbidden |
| `$defs.Provenance.bundle_commit` | Optional in this object | string | — |
| `$defs.Provenance.bundle_sha256` | Optional in this object | Reference `#/$defs/Sha256` | — |
| `$defs.Provenance.by` | Required in this object | One of `"human"`, `"formalizer"`, `"llm"` | — |
| `$defs.Provenance.confidence` | Optional in this object | number | Minimum: `0`; Maximum: `1` |
| `$defs.Provenance.cost_usd` | Optional in this object | number | Minimum: `0` |
| `$defs.Provenance.evidence` | Optional in this object | string | — |
| `$defs.Provenance.handle` | Optional in this object | Reference `#/$defs/Login` | — |
| `$defs.Provenance.max_cost_usd` | Optional in this object | number | Minimum: `0` |
| `$defs.Provenance.model` | Optional in this object | string | — |
| `$defs.Provenance.on` | Required in this object | Reference `#/$defs/Date` | — |
| `$defs.Provenance.prompt_version` | Optional in this object | integer | — |
| `$defs.Provenance.provider` | Optional in this object | string | — |
| `$defs.Provenance.run` | Optional in this object | Reference `#/$defs/DateTime` | — |
| `$defs.Provenance.usage` | Optional in this object | object | Required members: `input_tokens`, `output_tokens`; Additional members: forbidden |
| `$defs.Provenance.usage.input_tokens` | Required in this object | integer | Minimum: `0` |
| `$defs.Provenance.usage.output_tokens` | Required in this object | integer | Minimum: `0` |
| `$defs.Relation` | Reusable definition, not an extra data field | object | Required members: `id`, `type`, `source`, `target`, `provenance`, `review`; Additional members: forbidden |
| `$defs.Relation.bridge` | Optional in this object | Reference `#/$defs/NodeId` | — |
| `$defs.Relation.id` | Required in this object | string | Pattern: `"^rel-(h-)?[0-9a-f]{8}$"` |
| `$defs.Relation.note` | Optional in this object | string | — |
| `$defs.Relation.provenance` | Required in this object | Reference `#/$defs/Provenance` | — |
| `$defs.Relation.review` | Required in this object | Reference `#/$defs/Review` | — |
| `$defs.Relation.source` | Required in this object | Reference `#/$defs/NodeId` | — |
| `$defs.Relation.target` | Required in this object | Reference `#/$defs/NodeId` | — |
| `$defs.Relation.type` | Required in this object | Reference `#/$defs/RelationType` | — |
| `$defs.RelationType` | Reusable definition, not an extra data field | One of `"same_as"`, `"equivalent_to"`, `"generalizes"`, `"specializes"`, `"reformulates"`, `"strengthens"`, `"weakens"`, `"corrects"`, `"cites"`, `"precursor_of"`, `"uses_definition_of"` | — |
| `$defs.Review` | Reusable definition, not an extra data field | object | Required members: `status`; Additional members: forbidden |
| `$defs.Review.by` | Optional in this object | Reference `#/$defs/Login` | — |
| `$defs.Review.note` | Optional in this object | string | — |
| `$defs.Review.on` | Optional in this object | Reference `#/$defs/Date` | — |
| `$defs.Review.status` | Required in this object | One of `"unreviewed"`, `"accepted"`, `"rejected"` | — |
| `$defs.Review.kind` | Optional in this object | Exactly `"agent"` | — |
| `$defs.Review.session` | Optional in this object | string | Minimum length: `1` |
| `$defs.Review.author_session` | Optional in this object | string | Minimum length: `1` |
| `$defs.Review.report` | Optional in this object | string | Minimum length: `1` |
| `$defs.Review.report_sha256` | Optional in this object | string | Pattern: `"^[0-9a-f]{64}$"` |
| `$defs.Review.subject_sha256` | Optional in this object | string | Pattern: `"^[0-9a-f]{64}$"` |
| `$defs.Review {allOf 1}` | allOf alternative/constraint 1 | Constraint schema; no independent type restriction | Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$defs.Review {allOf 1} {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | Required members: `kind` |
| `$defs.Review {allOf 1} {if}.kind` | Required in this object | Exactly `"agent"` | — |
| `$defs.Review {allOf 1} {then}` | then constraint, not a data field | Constraint schema; no independent type restriction | Required members: `by`, `on`, `kind`, `session`, `author_session`, `report`, `report_sha256`, `subject_sha256` |
| `$defs.ReviewStatus` | Reusable definition, not an extra data field | One of `"satisfactory"`, `"partial"`, `"mismatch"`, `"unverified"`, `"needs-adjudication"` | — |
| `$defs.Severity` | Reusable definition, not an extra data field | One of `"blocker"`, `"major"`, `"minor"`, `"note"` | — |
| `$defs.Sha256` | Reusable definition, not an extra data field | string | Pattern: `"^[0-9a-f]{64}$"` |
| `$defs.SlugId` | Reusable definition, not an extra data field | string | Pattern: `"^[a-z0-9]+(-[a-z0-9]+)*$"` |
| `$defs.Status` | Reusable definition, not an extra data field | One of `"planned"`, `"stated"`, `"proved-pending-deps"`, `"proved-modulo-citations"`, `"proved"`, `"proved-with-axioms"`, `"disputed"`, `"pruned"` | — |
| `$defs.AgentReview` | Reusable definition, not an extra data field | object | Required members: `kind`, `by`, `status`, `on`, `session`, `author_session`; Additional members: forbidden |
| `$defs.AgentReview.kind` | Required in this object | Exactly `"agent"` | — |
| `$defs.AgentReview.by` | Required in this object | Reference `#/$defs/Login` | — |
| `$defs.AgentReview.status` | Required in this object | Exactly `"satisfactory"` | — |
| `$defs.AgentReview.on` | Required in this object | Reference `#/$defs/Date` | — |
| `$defs.AgentReview.session` | Required in this object | string | Minimum length: `1` |
| `$defs.AgentReview.author_session` | Required in this object | string | Minimum length: `1` |
| `$defs.AgentReview.note` | Optional in this object | string | — |
| `$defs.AgentReview.content_sha256` | Optional in this object | Reference `#/$defs/Sha256` | — |

## concepts.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/concepts.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `concepts`; Additional members: forbidden |
| `$.concepts` | Required in this object | array | — |
| `$.concepts[]` | Each array item | object | Required members: `id`, `name`; Additional members: forbidden |
| `$.concepts[].aliases` | Optional in this object | array | — |
| `$.concepts[].aliases[]` | Each array item | string | — |
| `$.concepts[].description` | Optional in this object | string | — |
| `$.concepts[].first_known` | Optional in this object | object | Additional members: forbidden |
| `$.concepts[].first_known.doc` | Optional in this object | Reference `common.schema.json#/$defs/DocKey` | — |
| `$.concepts[].first_known.node` | Optional in this object | Reference `common.schema.json#/$defs/NodeId` | — |
| `$.concepts[].first_known.note` | Optional in this object | string | — |
| `$.concepts[].id` | Required in this object | Reference `common.schema.json#/$defs/SlugId` | — |
| `$.concepts[].merged_into` | Optional in this object | Exactly one listed alternative | — |
| `$.concepts[].merged_into {oneOf 1}` | oneOf alternative/constraint 1 | null | — |
| `$.concepts[].merged_into {oneOf 2}` | oneOf alternative/constraint 2 | Reference `common.schema.json#/$defs/SlugId` | — |
| `$.concepts[].name` | Required in this object | string | — |
| `$.concepts[].parents` | Optional in this object | array | — |
| `$.concepts[].parents[]` | Each array item | Reference `common.schema.json#/$defs/SlugId` | — |
| `$.concepts[].related_tags` | Optional in this object | array | — |
| `$.concepts[].related_tags[]` | Each array item | Reference `common.schema.json#/$defs/SlugId` | — |
| `$.schema_version` | Required in this object | Exactly `1` | — |

## document.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/document.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `doc_key`, `type`, `title`, `authors`, `year`, `foundations`; Additional members: forbidden; Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$.authors` | Required in this object | array | Minimum items: `1` |
| `$.authors[]` | Each array item | object | Required members: `family`; Additional members: forbidden |
| `$.authors[].family` | Required in this object | string | — |
| `$.authors[].given` | Optional in this object | string | — |
| `$.authors[].orcid` | Optional in this object | string | — |
| `$.bibtex` | Optional in this object | string | — |
| `$.doc_key` | Required in this object | Reference `common.schema.json#/$defs/DocKey` | — |
| `$.early_review` | Optional in this object | Exactly one listed alternative | — |
| `$.early_review {oneOf 1}` | oneOf alternative/constraint 1 | object | Required members: `by`, `on`; Additional members: forbidden |
| `$.early_review {oneOf 1}.by` | Required in this object | Reference `common.schema.json#/$defs/Login` | — |
| `$.early_review {oneOf 1}.on` | Required in this object | Reference `common.schema.json#/$defs/Date` | — |
| `$.early_review {oneOf 2}` | oneOf alternative/constraint 2 | Reference `common.schema.json#/$defs/AgentReview` | — |
| `$.edition` | Optional in this object | string | — |
| `$.first_published` | Optional in this object | integer | Minimum: `1800`; Maximum: `2100` |
| `$.foundations` | Required in this object | array | — |
| `$.foundations[]` | Each array item | object | Required members: `notion`, `mathlib`, `justification`, `status`; Additional members: forbidden |
| `$.foundations[].confirmed_by` | Optional in this object | Reference `common.schema.json#/$defs/Login` | — |
| `$.foundations[].evidence` | Optional in this object | string | Minimum length: `1` |
| `$.foundations[].justification` | Required in this object | string | — |
| `$.foundations[].mathlib` | Required in this object | array | — |
| `$.foundations[].mathlib[]` | Each array item | Reference `common.schema.json#/$defs/LeanName` | — |
| `$.foundations[].note` | Optional in this object | string | — |
| `$.foundations[].notion` | Required in this object | string | — |
| `$.foundations[].status` | Required in this object | One of `"draft"`, `"proposed"`, `"confirmed"` | — |
| `$.foundations[].confirmation` | Optional in this object | All listed constraints apply | — |
| `$.foundations[].confirmation {allOf 1}` | allOf alternative/constraint 1 | Reference `common.schema.json#/$defs/AgentReview` | — |
| `$.foundations[].confirmation {allOf 2}` | allOf alternative/constraint 2 | Constraint schema; no independent type restriction | Required members: `content_sha256` |
| `$.foundations[] {allOf 1}` | allOf alternative/constraint 1 | Constraint schema; no independent type restriction | Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$.foundations[] {allOf 1} {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$.foundations[] {allOf 1} {if}.status` | Optional in this object | One of `"proposed"`, `"confirmed"` | — |
| `$.foundations[] {allOf 1} {then}` | then constraint, not a data field | Constraint schema; no independent type restriction | Required members: `evidence` |
| `$.foundations[] {allOf 2}` | allOf alternative/constraint 2 | Constraint schema; no independent type restriction | Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$.foundations[] {allOf 2} {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$.foundations[] {allOf 2} {if}.status` | Optional in this object | Exactly `"confirmed"` | — |
| `$.foundations[] {allOf 2} {then}` | then constraint, not a data field | Exactly one listed alternative | — |
| `$.foundations[] {allOf 2} {then} {oneOf 1}` | oneOf alternative/constraint 1 | Constraint schema; no independent type restriction | Required members: `confirmed_by`; Must not satisfy the `not` branch below |
| `$.foundations[] {allOf 2} {then} {oneOf 1} {not}` | not constraint, not a data field | Constraint schema; no independent type restriction | Required members: `confirmation` |
| `$.foundations[] {allOf 2} {then} {oneOf 2}` | oneOf alternative/constraint 2 | Constraint schema; no independent type restriction | Required members: `confirmation`; Must not satisfy the `not` branch below |
| `$.foundations[] {allOf 2} {then} {oneOf 2} {not}` | not constraint, not a data field | Constraint schema; no independent type restriction | Required members: `confirmed_by` |
| `$.identifiers` | Optional in this object | object | Additional members: forbidden |
| `$.identifiers.arxiv` | Optional in this object | string | — |
| `$.identifiers.doi` | Optional in this object | string | — |
| `$.identifiers.isbn` | Optional in this object | string | — |
| `$.identifiers.mr` | Optional in this object | string | — |
| `$.identifiers.url` | Optional in this object | string | Validated format: `"uri"` |
| `$.identifiers.zbl` | Optional in this object | string | — |
| `$.item_kinds` | Optional in this object | array | Array items must be distinct |
| `$.item_kinds[]` | Each array item | Reference `common.schema.json#/$defs/Kind` | — |
| `$.journal` | Optional in this object | object | Additional members: forbidden |
| `$.journal.issue` | Optional in this object | string | — |
| `$.journal.name` | Optional in this object | string | — |
| `$.journal.pages` | Optional in this object | string | — |
| `$.journal.volume` | Optional in this object | string | — |
| `$.language` | Optional in this object | string | Schema default annotation: `"en"` |
| `$.may_import` | Optional in this object | array | Array items must be distinct |
| `$.may_import[]` | Each array item | Reference `common.schema.json#/$defs/DocKey` | — |
| `$.notes` | Optional in this object | string | — |
| `$.part_of` | Optional in this object | Exactly one listed alternative | — |
| `$.part_of {oneOf 1}` | oneOf alternative/constraint 1 | null | — |
| `$.part_of {oneOf 2}` | oneOf alternative/constraint 2 | Reference `common.schema.json#/$defs/DocKey` | — |
| `$.pdf` | Optional in this object | object | Required members: `file`, `sha256`, `license`; Additional members: forbidden |
| `$.pdf.file` | Required in this object | string | — |
| `$.pdf.license` | Required in this object | object | Required members: `id`; Additional members: forbidden |
| `$.pdf.license.id` | Required in this object | string | — |
| `$.pdf.license.url` | Optional in this object | string | Validated format: `"uri"` |
| `$.pdf.page_offset` | Optional in this object | integer | — |
| `$.pdf.pages` | Optional in this object | integer | Minimum: `1` |
| `$.pdf.sha256` | Required in this object | Reference `common.schema.json#/$defs/Sha256` | — |
| `$.pdf.sources` | Optional in this object | array | — |
| `$.pdf.sources[]` | Each array item | object | Required members: `kind`, `url`; Additional members: forbidden |
| `$.pdf.sources[].kind` | Required in this object | One of `"publisher"`, `"arxiv"`, `"author"`, `"library"`, `"other"` | — |
| `$.pdf.sources[].url` | Required in this object | string | Validated format: `"uri"` |
| `$.previous_edition` | Optional in this object | Exactly one listed alternative | — |
| `$.previous_edition {oneOf 1}` | oneOf alternative/constraint 1 | null | — |
| `$.previous_edition {oneOf 2}` | oneOf alternative/constraint 2 | Reference `common.schema.json#/$defs/DocKey` | — |
| `$.publisher` | Optional in this object | string | — |
| `$.schema_version` | Required in this object | Exactly `1` | — |
| `$.series` | Optional in this object | object | Additional members: forbidden |
| `$.series.name` | Optional in this object | string | — |
| `$.series.volume` | Optional in this object | string | — |
| `$.structure` | Optional in this object | array | — |
| `$.structure[]` | Each array item | object | Required members: `chapter`; Additional members: forbidden |
| `$.structure[].chapter` | Required in this object | string | — |
| `$.structure[].pages` | Optional in this object | Reference `common.schema.json#/$defs/PageRange` | — |
| `$.structure[].sections` | Optional in this object | array | — |
| `$.structure[].sections[]` | Each array item | Exactly one listed alternative | — |
| `$.structure[].sections[] {oneOf 1}` | oneOf alternative/constraint 1 | string | — |
| `$.structure[].sections[] {oneOf 2}` | oneOf alternative/constraint 2 | object | Required members: `id`; Additional members: forbidden |
| `$.structure[].sections[] {oneOf 2}.id` | Required in this object | string | — |
| `$.structure[].sections[] {oneOf 2}.pages` | Optional in this object | Reference `common.schema.json#/$defs/PageRange` | — |
| `$.structure[].sections[] {oneOf 2}.title` | Optional in this object | string | — |
| `$.structure[].title` | Optional in this object | string | — |
| `$.subtitle` | Optional in this object | string | — |
| `$.title` | Required in this object | string | Minimum length: `1` |
| `$.transcription` | Optional in this object | object | Additional members: forbidden |
| `$.transcription.conventions` | Optional in this object | array | — |
| `$.transcription.conventions[]` | Each array item | string | Minimum length: `1` |
| `$.type` | Required in this object | One of `"book"`, `"article"`, `"thesis"`, `"lecture-notes"`, `"preprint"`, `"chapter"`, `"synthetic"` | — |
| `$.year` | Required in this object | integer | Minimum: `1800`; Maximum: `2100` |
| `$ {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$ {if}.type` | Optional in this object | Exactly `"synthetic"` | — |
| `$ {then}` | then constraint, not a data field | Constraint schema; no independent type restriction | Must not satisfy the `not` branch below |
| `$ {then} {not}` | not constraint, not a data field | Constraint schema; no independent type restriction | Required members: `pdf` |
| `$ {else}` | else constraint, not a data field | Constraint schema; no independent type restriction | Required members: `pdf` |

## evolution-output.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/evolution-output.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `narrative_md`, `proposed_relations`, `stages`, `concept`; Additional members: forbidden |
| `$.concept` | Required in this object | Reference `common.schema.json#/$defs/SlugId` | — |
| `$.narrative_md` | Required in this object | string | — |
| `$.open_questions` | Optional in this object | array | — |
| `$.open_questions[]` | Each array item | string | — |
| `$.proposed_aliases` | Optional in this object | array | — |
| `$.proposed_aliases[]` | Each array item | string | — |
| `$.proposed_relations` | Required in this object | array | — |
| `$.proposed_relations[]` | Each array item | object | Required members: `type`, `source`, `target`, `evidence`; Additional members: forbidden |
| `$.proposed_relations[].confidence` | Optional in this object | number | Minimum: `0`; Maximum: `1` |
| `$.proposed_relations[].evidence` | Required in this object | string | — |
| `$.proposed_relations[].source` | Required in this object | Reference `common.schema.json#/$defs/NodeId` | — |
| `$.proposed_relations[].target` | Required in this object | Reference `common.schema.json#/$defs/NodeId` | — |
| `$.proposed_relations[].type` | Required in this object | Reference `common.schema.json#/$defs/RelationType` | — |
| `$.stages` | Required in this object | array | — |
| `$.stages[]` | Each array item | object | Required members: `period`, `doc`, `nodes`, `change`; Additional members: forbidden |
| `$.stages[].change` | Required in this object | string | — |
| `$.stages[].doc` | Required in this object | Reference `common.schema.json#/$defs/DocKey` | — |
| `$.stages[].nodes` | Required in this object | array | — |
| `$.stages[].nodes[]` | Each array item | Reference `common.schema.json#/$defs/NodeId` | — |
| `$.stages[].period` | Required in this object | string | — |

## evolution.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/evolution.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `concept`, `summaries`; Additional members: forbidden |
| `$.concept` | Required in this object | Reference `common.schema.json#/$defs/SlugId` | — |
| `$.schema_version` | Required in this object | Exactly `1` | — |
| `$.summaries` | Required in this object | array | — |
| `$.summaries[]` | Each array item | object | Required members: `version`, `provenance`, `narrative_md`, `stages`, `review`; Additional members: forbidden |
| `$.summaries[].narrative_md` | Required in this object | string | — |
| `$.summaries[].open_questions` | Optional in this object | array | — |
| `$.summaries[].open_questions[]` | Each array item | string | — |
| `$.summaries[].proposed_aliases` | Optional in this object | array | — |
| `$.summaries[].proposed_aliases[]` | Each array item | string | — |
| `$.summaries[].proposed_relations` | Optional in this object | array | — |
| `$.summaries[].proposed_relations[]` | Each array item | object | Required members: `type`, `source`, `target`; Additional members: forbidden |
| `$.summaries[].proposed_relations[].confidence` | Optional in this object | number | Minimum: `0`; Maximum: `1` |
| `$.summaries[].proposed_relations[].evidence` | Optional in this object | string | — |
| `$.summaries[].proposed_relations[].source` | Required in this object | Reference `common.schema.json#/$defs/NodeId` | — |
| `$.summaries[].proposed_relations[].target` | Required in this object | Reference `common.schema.json#/$defs/NodeId` | — |
| `$.summaries[].proposed_relations[].type` | Required in this object | Reference `common.schema.json#/$defs/RelationType` | — |
| `$.summaries[].provenance` | Required in this object | Reference `common.schema.json#/$defs/Provenance` | — |
| `$.summaries[].review` | Required in this object | Reference `common.schema.json#/$defs/Review` | — |
| `$.summaries[].stages` | Required in this object | array | — |
| `$.summaries[].stages[]` | Each array item | object | Required members: `period`, `doc`, `nodes`, `change`; Additional members: forbidden |
| `$.summaries[].stages[].change` | Required in this object | string | — |
| `$.summaries[].stages[].doc` | Required in this object | Reference `common.schema.json#/$defs/DocKey` | — |
| `$.summaries[].stages[].nodes` | Required in this object | array | — |
| `$.summaries[].stages[].nodes[]` | Each array item | Reference `common.schema.json#/$defs/NodeId` | — |
| `$.summaries[].stages[].period` | Required in this object | string | — |
| `$.summaries[].version` | Required in this object | integer | Minimum: `1` |

## foundations-template.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/foundations-template.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `entries`; Additional members: forbidden |
| `$.entries` | Required in this object | array | — |
| `$.entries[]` | Each array item | object | Required members: `notion`, `mathlib`, `justification`; Additional members: forbidden |
| `$.entries[].justification` | Required in this object | string | Minimum length: `1` |
| `$.entries[].mathlib` | Required in this object | array | Minimum items: `1` |
| `$.entries[].mathlib[]` | Each array item | Reference `common.schema.json#/$defs/LeanName` | — |
| `$.entries[].note` | Optional in this object | string | — |
| `$.entries[].notion` | Required in this object | string | Minimum length: `1` |
| `$.schema_version` | Required in this object | Exactly `1` | — |

## index.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/index.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `generator`, `lean`, `repo_url`, `documents`, `nodes`, `edges`, `document_graph`, `tags`, `concepts`, `relations`, `evolution`, `stats`; Additional members: forbidden |
| `$.concepts` | Required in this object | array | — |
| `$.concepts[]` | Each array item | object | Required members: `id`, `name`; Additional members: forbidden |
| `$.concepts[].aliases` | Optional in this object | array | — |
| `$.concepts[].aliases[]` | Each array item | string | — |
| `$.concepts[].current_bundle_sha256` | Optional in this object | Reference `common.schema.json#/$defs/Sha256` | — |
| `$.concepts[].description` | Optional in this object | string | — |
| `$.concepts[].first_known` | Optional in this object | object | Additional members: forbidden |
| `$.concepts[].first_known.doc` | Optional in this object | Reference `common.schema.json#/$defs/DocKey` | — |
| `$.concepts[].first_known.node` | Optional in this object | Reference `common.schema.json#/$defs/NodeId` | — |
| `$.concepts[].first_known.note` | Optional in this object | string | — |
| `$.concepts[].id` | Required in this object | Reference `common.schema.json#/$defs/SlugId` | — |
| `$.concepts[].merged_into` | Optional in this object | Exactly one listed alternative | — |
| `$.concepts[].merged_into {oneOf 1}` | oneOf alternative/constraint 1 | null | — |
| `$.concepts[].merged_into {oneOf 2}` | oneOf alternative/constraint 2 | Reference `common.schema.json#/$defs/SlugId` | — |
| `$.concepts[].name` | Required in this object | string | — |
| `$.concepts[].parents` | Optional in this object | array | — |
| `$.concepts[].parents[]` | Each array item | Reference `common.schema.json#/$defs/SlugId` | — |
| `$.concepts[].related_tags` | Optional in this object | array | — |
| `$.concepts[].related_tags[]` | Each array item | Reference `common.schema.json#/$defs/SlugId` | — |
| `$.document_graph` | Required in this object | array | — |
| `$.document_graph[]` | Each array item | object | Required members: `from`, `to`, `imports`, `relations`; Additional members: forbidden |
| `$.document_graph[].from` | Required in this object | Reference `common.schema.json#/$defs/DocKey` | — |
| `$.document_graph[].imports` | Required in this object | integer | — |
| `$.document_graph[].relations` | Required in this object | object | Required members: `accepted`, `unreviewed`; Additional members: forbidden |
| `$.document_graph[].relations.accepted` | Required in this object | integer | Minimum: `0` |
| `$.document_graph[].relations.unreviewed` | Required in this object | integer | Minimum: `0` |
| `$.document_graph[].to` | Required in this object | Reference `common.schema.json#/$defs/DocKey` | — |
| `$.documents` | Required in this object | array | — |
| `$.documents[]` | Each array item | object | Required members: `document`, `claim`; Additional members: forbidden |
| `$.documents[].claim` | Required in this object | Reference `#/$defs/ClaimView` | — |
| `$.documents[].document` | Required in this object | Reference `document.schema.json` | — |
| `$.edges` | Required in this object | array | — |
| `$.edges[]` | Each array item | Reference `#/$defs/Edge` | — |
| `$.evolution` | Required in this object | array | — |
| `$.evolution[]` | Each array item | Reference `evolution.schema.json` | — |
| `$.generator` | Required in this object | Reference `common.schema.json#/$defs/Generator` | — |
| `$.lean` | Required in this object | object | Required members: `toolchain`, `mathlib_rev`; Additional members: forbidden |
| `$.lean.mathlib_rev` | Required in this object | string | — |
| `$.lean.toolchain` | Required in this object | string | — |
| `$.nodes` | Required in this object | array | — |
| `$.nodes[]` | Each array item | Reference `#/$defs/IndexNode` | — |
| `$.relations` | Required in this object | array | — |
| `$.relations[]` | Each array item | Reference `common.schema.json#/$defs/Relation` | — |
| `$.repo_url` | Required in this object | string | Validated format: `"uri"` |
| `$.schema_version` | Required in this object | Exactly `1` | — |
| `$.stats` | Required in this object | object | Additional members: allowed |
| `$.tags` | Required in this object | Reference `tags.schema.json#/properties/tags` | — |
| `$.retired` | Optional in this object | Reference `retired.schema.json#/properties/retired` | — |
| `$defs.ClaimView` | Reusable definition, not an extra data field | object | Required members: `state`; Additional members: forbidden |
| `$defs.ClaimView.claimed_at` | Optional in this object | Reference `common.schema.json#/$defs/DateTime` | — |
| `$defs.ClaimView.effective_expires_at` | Optional in this object | Reference `common.schema.json#/$defs/DateTime` | — |
| `$defs.ClaimView.expires_at` | Optional in this object | Reference `common.schema.json#/$defs/DateTime` | — |
| `$defs.ClaimView.holder` | Optional in this object | Reference `common.schema.json#/$defs/Login` | — |
| `$defs.ClaimView.pr` | Optional in this object | integer | — |
| `$defs.ClaimView.run` | Optional in this object | Reference `run-status.schema.json` | — |
| `$defs.ClaimView.scope` | Optional in this object | object | Additional members: allowed |
| `$defs.ClaimView.state` | Required in this object | One of `"unclaimed"`, `"active"`, `"expired"` | — |
| `$defs.Edge` | Reusable definition, not an extra data field | object | Required members: `from`, `to`, `kind`, `declared`, `verified`; Additional members: forbidden |
| `$defs.Edge.declared` | Required in this object | boolean | — |
| `$defs.Edge.from` | Required in this object | Reference `common.schema.json#/$defs/NodeId` | — |
| `$defs.Edge.kind` | Required in this object | One of `"statement"`, `"proof"` | — |
| `$defs.Edge.to` | Required in this object | Reference `common.schema.json#/$defs/NodeId` | — |
| `$defs.Edge.verified` | Required in this object | boolean | — |
| `$defs.GlobalDerived` | Reusable definition, not an extra data field | object | Required members: `status`, `headline`, `decl_axioms`, `dependents`, `closure`, `doc_title`, `doc_year`, `doc_authors`, `rank`, `commit`, `blob_url`, `reopened`; Additional members: forbidden |
| `$defs.GlobalDerived.blob_url` | Required in this object | string | Validated format: `"uri"` |
| `$defs.GlobalDerived.chapter_title` | Optional in this object | string | — |
| `$defs.GlobalDerived.closure` | Required in this object | object | Required members: `blocked_by`; Additional members: forbidden |
| `$defs.GlobalDerived.closure.blocked_by` | Required in this object | array | — |
| `$defs.GlobalDerived.closure.blocked_by[]` | Each array item | Reference `common.schema.json#/$defs/NodeId` | — |
| `$defs.GlobalDerived.commit` | Required in this object | string | — |
| `$defs.GlobalDerived.decl_axioms` | Required in this object | object | Additional members: must match the map-value schema below |
| `$defs.GlobalDerived.decl_axioms.<key>` | Each additional map value | object | Required members: `axioms`, `transitive_sorry`; Additional members: forbidden |
| `$defs.GlobalDerived.decl_axioms.<key>.axioms` | Required in this object | array | — |
| `$defs.GlobalDerived.decl_axioms.<key>.axioms[]` | Each array item | string | — |
| `$defs.GlobalDerived.decl_axioms.<key>.transitive_sorry` | Required in this object | boolean | — |
| `$defs.GlobalDerived.dependents` | Required in this object | array | — |
| `$defs.GlobalDerived.dependents[]` | Each array item | Reference `common.schema.json#/$defs/NodeId` | — |
| `$defs.GlobalDerived.doc_authors` | Required in this object | array | — |
| `$defs.GlobalDerived.doc_authors[]` | Each array item | string | — |
| `$defs.GlobalDerived.doc_title` | Required in this object | string | — |
| `$defs.GlobalDerived.doc_year` | Required in this object | integer | — |
| `$defs.GlobalDerived.headline` | Required in this object | Exactly one listed alternative | — |
| `$defs.GlobalDerived.headline {oneOf 1}` | oneOf alternative/constraint 1 | Reference `common.schema.json#/$defs/HeadlineStatus` | — |
| `$defs.GlobalDerived.headline {oneOf 2}` | oneOf alternative/constraint 2 | null | — |
| `$defs.GlobalDerived.rank` | Required in this object | integer | Minimum: `0` |
| `$defs.GlobalDerived.reopened` | Required in this object | boolean | — |
| `$defs.GlobalDerived.status` | Required in this object | Reference `common.schema.json#/$defs/Status` | — |
| `$defs.IndexNode` | Reusable definition, not an extra data field | object | Required members: `id`, `authored`, `derived`, `global`; Additional members: forbidden |
| `$defs.IndexNode.authored` | Required in this object | Reference `nodes-file.schema.json#/$defs/Authored` | — |
| `$defs.IndexNode.derived` | Required in this object | Reference `nodes-file.schema.json#/$defs/LocalDerived` | — |
| `$defs.IndexNode.global` | Required in this object | Reference `#/$defs/GlobalDerived` | — |
| `$defs.IndexNode.id` | Required in this object | Reference `common.schema.json#/$defs/NodeId` | — |

## inventory.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/inventory.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `doc_key`, `pages`; Additional members: forbidden |
| `$.doc_key` | Required in this object | Reference `common.schema.json#/$defs/DocKey` | — |
| `$.pages` | Required in this object | object | Additional members: must match the map-value schema below; Object keys must match `propertyNames` below |
| `$.pages.<key>` | Each additional map value | object | Required members: `items`, `complete`; Additional members: forbidden |
| `$.pages.<key>.complete` | Required in this object | boolean | — |
| `$.pages.<key>.items` | Required in this object | array | — |
| `$.pages.<key>.items[]` | Each array item | object | Required members: `label`, `disposition`; Additional members: forbidden |
| `$.pages.<key>.items[].disposition` | Required in this object | One of `"node"`, `"informal"`, `"not-an-item"` | — |
| `$.pages.<key>.items[].label` | Required in this object | string | — |
| `$.pages.<key>.items[].node` | Optional in this object | Reference `common.schema.json#/$defs/NodeId` | — |
| `$.pages.<key>.items[].reason` | Optional in this object | string | Minimum length: `1` |
| `$.pages.<key>.items[] {allOf 1}` | allOf alternative/constraint 1 | Constraint schema; no independent type restriction | Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$.pages.<key>.items[] {allOf 1} {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$.pages.<key>.items[] {allOf 1} {if}.disposition` | Optional in this object | One of `"node"`, `"informal"` | — |
| `$.pages.<key>.items[] {allOf 1} {then}` | then constraint, not a data field | Constraint schema; no independent type restriction | Required members: `node` |
| `$.pages.<key>.items[] {allOf 2}` | allOf alternative/constraint 2 | Constraint schema; no independent type restriction | Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$.pages.<key>.items[] {allOf 2} {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$.pages.<key>.items[] {allOf 2} {if}.disposition` | Optional in this object | Exactly `"not-an-item"` | — |
| `$.pages.<key>.items[] {allOf 2} {then}` | then constraint, not a data field | Constraint schema; no independent type restriction | Required members: `reason` |
| `$.pages {propertyNames}` | propertyNames constraint, not a data field | Constraint schema; no independent type restriction | Pattern: `"^[0-9]{4}$"` |
| `$.schema_version` | Required in this object | Exactly `1` | — |

## lean-export.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/lean-export.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `generator`, `toolchain`, `mathlib_rev`, `modules`; Additional members: forbidden |
| `$.external_constants` | Optional in this object | object | Compiled environment lookup for declared Mathlib counterparts and foundations, including names not used by a declaration.; Additional members: must match the map-value schema below |
| `$.external_constants.<key>` | Each additional map value | object | Required members: `exists`, `module`; Additional members: forbidden |
| `$.external_constants.<key>.exists` | Required in this object | boolean | — |
| `$.external_constants.<key>.module` | Required in this object | string, null | — |
| `$.generator` | Required in this object | Reference `common.schema.json#/$defs/Generator` | — |
| `$.mathlib_rev` | Required in this object | string | — |
| `$.modules` | Required in this object | array | — |
| `$.modules[]` | Each array item | object | Required members: `module`, `node_id`, `decls`; Additional members: forbidden |
| `$.modules[].decls` | Required in this object | array | — |
| `$.modules[].decls[]` | Each array item | Reference `#/$defs/Decl` | — |
| `$.modules[].module` | Required in this object | string | — |
| `$.modules[].node_id` | Required in this object | Exactly one listed alternative | — |
| `$.modules[].node_id {oneOf 1}` | oneOf alternative/constraint 1 | Reference `common.schema.json#/$defs/NodeId` | — |
| `$.modules[].node_id {oneOf 2}` | oneOf alternative/constraint 2 | null | — |
| `$.toolchain` | Required in this object | string | — |
| `$defs.Decl` | Reusable definition, not an extra data field | object | Required members: `name`, `kind`, `type`, `type_hash`, `meaning_hash`, `is_prop`, `hollow`, `axioms`, `direct_sorry`, `transitive_sorry`, `type_uses_nodes`, `value_uses_nodes`, `type_uses_external`, `value_uses_external`, `type_uses_external_truncated`, `value_uses_external_truncated`; Additional members: forbidden |
| `$defs.Decl.axioms` | Required in this object | array | — |
| `$defs.Decl.axioms[]` | Each array item | string | — |
| `$defs.Decl.direct_sorry` | Required in this object | boolean | — |
| `$defs.Decl.docstring` | Optional in this object | string | — |
| `$defs.Decl.hollow` | Required in this object | boolean | — |
| `$defs.Decl.instance_type_uses_own_doc` | Optional in this object | boolean | — |
| `$defs.Decl.is_global_instance` | Optional in this object | boolean | — |
| `$defs.Decl.is_prop` | Required in this object | boolean | — |
| `$defs.Decl.kind` | Required in this object | Reference `common.schema.json#/$defs/DeclKind` | — |
| `$defs.Decl.line` | Optional in this object | integer | Minimum: `1` |
| `$defs.Decl.meaning_hash` | Required in this object | Reference `common.schema.json#/$defs/Hash64` | — |
| `$defs.Decl.name` | Required in this object | Reference `common.schema.json#/$defs/LeanName` | — |
| `$defs.Decl.packaged_fields` | Optional in this object | array | — |
| `$defs.Decl.packaged_fields[]` | Each array item | object | Required members: `binder`, `structure`, `field`; Additional members: forbidden |
| `$defs.Decl.packaged_fields[].binder` | Required in this object | integer | Minimum: `0` |
| `$defs.Decl.packaged_fields[].field` | Required in this object | Reference `common.schema.json#/$defs/LeanName` | — |
| `$defs.Decl.packaged_fields[].structure` | Required in this object | Reference `common.schema.json#/$defs/LeanName` | — |
| `$defs.Decl.transitive_sorry` | Required in this object | boolean | — |
| `$defs.Decl.type` | Required in this object | string | — |
| `$defs.Decl.type_hash` | Required in this object | Reference `common.schema.json#/$defs/Hash64` | — |
| `$defs.Decl.type_sha256` | Optional in this object | Reference `common.schema.json#/$defs/Sha256` | — |
| `$defs.Decl.type_uses_external` | Required in this object | array | — |
| `$defs.Decl.type_uses_external[]` | Each array item | string | — |
| `$defs.Decl.type_uses_external_truncated` | Required in this object | boolean | — |
| `$defs.Decl.type_uses_nodes` | Required in this object | array | — |
| `$defs.Decl.type_uses_nodes[]` | Each array item | Reference `common.schema.json#/$defs/NodeId` | — |
| `$defs.Decl.value_uses_external` | Required in this object | array | — |
| `$defs.Decl.value_uses_external[]` | Each array item | string | — |
| `$defs.Decl.value_uses_external_truncated` | Required in this object | boolean | — |
| `$defs.Decl.value_uses_nodes` | Required in this object | array | — |
| `$defs.Decl.value_uses_nodes[]` | Each array item | Reference `common.schema.json#/$defs/NodeId` | — |
| `$defs.LocalDecl` | Reusable definition, not an extra data field | object | The per-declaration record committed in nodes.json: Decl minus the transitive fields (axioms, transitive_sorry), plus type_sha256 computed by homalg.; Required members: `name`, `kind`, `type`, `type_sha256`, `type_hash`, `meaning_hash`, `is_prop`, `hollow`, `direct_sorry`, `type_uses_nodes`, `value_uses_nodes`, `type_uses_external`, `value_uses_external`, `type_uses_external_truncated`, `value_uses_external_truncated`; Additional members: forbidden |
| `$defs.LocalDecl.direct_sorry` | Required in this object | boolean | — |
| `$defs.LocalDecl.docstring` | Optional in this object | string | — |
| `$defs.LocalDecl.hollow` | Required in this object | boolean | — |
| `$defs.LocalDecl.is_prop` | Required in this object | boolean | — |
| `$defs.LocalDecl.kind` | Required in this object | Reference `common.schema.json#/$defs/DeclKind` | — |
| `$defs.LocalDecl.line` | Optional in this object | integer | Minimum: `1` |
| `$defs.LocalDecl.meaning_hash` | Required in this object | Reference `common.schema.json#/$defs/Hash64` | — |
| `$defs.LocalDecl.name` | Required in this object | Reference `common.schema.json#/$defs/LeanName` | — |
| `$defs.LocalDecl.type` | Required in this object | string | — |
| `$defs.LocalDecl.type_hash` | Required in this object | Reference `common.schema.json#/$defs/Hash64` | — |
| `$defs.LocalDecl.type_sha256` | Required in this object | Reference `common.schema.json#/$defs/Sha256` | — |
| `$defs.LocalDecl.type_uses_external` | Required in this object | array | — |
| `$defs.LocalDecl.type_uses_external[]` | Each array item | string | — |
| `$defs.LocalDecl.type_uses_external_truncated` | Required in this object | boolean | — |
| `$defs.LocalDecl.type_uses_nodes` | Required in this object | array | — |
| `$defs.LocalDecl.type_uses_nodes[]` | Each array item | Reference `common.schema.json#/$defs/NodeId` | — |
| `$defs.LocalDecl.value_uses_external` | Required in this object | array | — |
| `$defs.LocalDecl.value_uses_external[]` | Each array item | string | — |
| `$defs.LocalDecl.value_uses_external_truncated` | Required in this object | boolean | — |
| `$defs.LocalDecl.value_uses_nodes` | Required in this object | array | — |
| `$defs.LocalDecl.value_uses_nodes[]` | Each array item | Reference `common.schema.json#/$defs/NodeId` | — |

## node-header.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/node-header.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | Reference `common.schema.json#/$defs/NodeHeaderFields` | — |

## node-header.strict.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/node-header.strict.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | All listed constraints apply | Unevaluated members: forbidden |
| `$ {allOf 1}` | allOf alternative/constraint 1 | Reference `common.schema.json#/$defs/NodeHeaderFields` | — |

## nodes-file.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/nodes-file.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `generator`, `doc_key`, `lean`, `nodes`; Additional members: forbidden |
| `$.doc_key` | Required in this object | Reference `common.schema.json#/$defs/DocKey` | — |
| `$.generator` | Required in this object | All listed constraints apply | — |
| `$.generator.commit` | Optional in this object | Forbidden |  |
| `$.generator.generated_at` | Optional in this object | Forbidden |  |
| `$.generator {allOf 1}` | allOf alternative/constraint 1 | Reference `common.schema.json#/$defs/Generator` | — |
| `$.lean` | Required in this object | object | Required members: `toolchain`, `mathlib_rev`; Additional members: forbidden |
| `$.lean.mathlib_rev` | Required in this object | string | — |
| `$.lean.toolchain` | Required in this object | string | — |
| `$.nodes` | Required in this object | array | — |
| `$.nodes[]` | Each array item | Reference `#/$defs/Node` | — |
| `$.schema_version` | Required in this object | Exactly `1` | — |
| `$defs.Authored` | Reusable definition, not an extra data field | All listed constraints apply | Required members: `statement_md`; Unevaluated members: forbidden |
| `$defs.Authored.description_md` | Optional in this object | string | — |
| `$defs.Authored.history_md` | Optional in this object | string | — |
| `$defs.Authored.notes_md` | Optional in this object | string | — |
| `$defs.Authored.proof_md` | Optional in this object | string | — |
| `$defs.Authored.statement_corrected_md` | Optional in this object | string | — |
| `$defs.Authored.statement_md` | Required in this object | string | Minimum length: `1` |
| `$defs.Authored.statement_original_md` | Optional in this object | string | — |
| `$defs.Authored {allOf 1}` | allOf alternative/constraint 1 | Reference `common.schema.json#/$defs/NodeHeaderFields` | — |
| `$defs.DepsPair` | Reusable definition, not an extra data field | object | Required members: `statement`, `proof`; Additional members: forbidden |
| `$defs.DepsPair.proof` | Required in this object | array | — |
| `$defs.DepsPair.proof[]` | Each array item | Reference `common.schema.json#/$defs/NodeId` | — |
| `$defs.DepsPair.statement` | Required in this object | array | — |
| `$defs.DepsPair.statement[]` | Each array item | Reference `common.schema.json#/$defs/NodeId` | — |
| `$defs.LocalDerived` | Reusable definition, not an extra data field | object | Required members: `local_status`, `decl_info`, `verified_deps`, `declared_deps`, `deps_diff`, `imports`, `sorry_count_text`, `file`; Additional members: forbidden |
| `$defs.LocalDerived.decl_info` | Required in this object | array | — |
| `$defs.LocalDerived.decl_info[]` | Each array item | Reference `lean-export.schema.json#/$defs/LocalDecl` | — |
| `$defs.LocalDerived.declared_deps` | Required in this object | Reference `#/$defs/DepsPair` | — |
| `$defs.LocalDerived.deps_diff` | Required in this object | object | Required members: `declared_not_verified`, `verified_not_declared`; Additional members: forbidden |
| `$defs.LocalDerived.deps_diff.declared_not_verified` | Required in this object | Reference `#/$defs/DepsPair` | — |
| `$defs.LocalDerived.deps_diff.verified_not_declared` | Required in this object | array | — |
| `$defs.LocalDerived.deps_diff.verified_not_declared[]` | Each array item | Reference `common.schema.json#/$defs/NodeId` | — |
| `$defs.LocalDerived.file` | Required in this object | object | Required members: `path`, `lines`, `sha256`; Additional members: forbidden |
| `$defs.LocalDerived.file.lines` | Required in this object | integer | Minimum: `1` |
| `$defs.LocalDerived.file.path` | Required in this object | string | — |
| `$defs.LocalDerived.file.sha256` | Required in this object | Reference `common.schema.json#/$defs/Sha256` | — |
| `$defs.LocalDerived.imports` | Required in this object | object | Required members: `nodes`, `mathlib`; Additional members: forbidden |
| `$defs.LocalDerived.imports.mathlib` | Required in this object | array | — |
| `$defs.LocalDerived.imports.mathlib[]` | Each array item | string | — |
| `$defs.LocalDerived.imports.nodes` | Required in this object | array | — |
| `$defs.LocalDerived.imports.nodes[]` | Each array item | Reference `common.schema.json#/$defs/NodeId` | — |
| `$defs.LocalDerived.local_status` | Required in this object | Reference `common.schema.json#/$defs/LocalStatus` | — |
| `$defs.LocalDerived.sorry_count_text` | Required in this object | integer | Minimum: `0` |
| `$defs.LocalDerived.verified_deps` | Required in this object | Reference `#/$defs/DepsPair` | — |
| `$defs.Node` | Reusable definition, not an extra data field | object | Required members: `id`, `authored`, `derived`; Additional members: forbidden |
| `$defs.Node.authored` | Required in this object | Reference `#/$defs/Authored` | — |
| `$defs.Node.derived` | Required in this object | Exactly one listed alternative | — |
| `$defs.Node.derived {oneOf 1}` | oneOf alternative/constraint 1 | null | — |
| `$defs.Node.derived {oneOf 2}` | oneOf alternative/constraint 2 | Reference `#/$defs/LocalDerived` | — |
| `$defs.Node.id` | Required in this object | Reference `common.schema.json#/$defs/NodeId` | — |

## policy.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/policy.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `claim_ttl_days`, `claim_activity_grace_days`, `max_active_claims_per_holder`, `claimed_at_window_hours`, `claim_pr_max_age_days`; Additional members: forbidden |
| `$.claim_activity_grace_days` | Required in this object | integer | Minimum: `1` |
| `$.claim_pr_max_age_days` | Required in this object | integer | Minimum: `1` |
| `$.claim_ttl_days` | Required in this object | integer | Minimum: `1` |
| `$.claimed_at_window_hours` | Required in this object | integer | Minimum: `1` |
| `$.max_active_claims_per_holder` | Required in this object | integer | Minimum: `1` |
| `$.schema_version` | Required in this object | Exactly `1` | — |

## relation-reviews.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/relation-reviews.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `reviews`; Additional members: forbidden |
| `$.reviews` | Required in this object | object | Additional members: must match the map-value schema below; Object keys must match `propertyNames` below |
| `$.reviews.<key>` | Each additional map value | object | Required members: `status`, `by`, `on`; Additional members: forbidden |
| `$.reviews.<key>.by` | Required in this object | Reference `common.schema.json#/$defs/Login` | — |
| `$.reviews.<key>.note` | Optional in this object | string | — |
| `$.reviews.<key>.on` | Required in this object | Reference `common.schema.json#/$defs/Date` | — |
| `$.reviews.<key>.status` | Required in this object | One of `"accepted"`, `"rejected"` | — |
| `$.reviews.<key>.kind` | Optional in this object | Exactly `"agent"` | — |
| `$.reviews.<key>.session` | Optional in this object | string | Minimum length: `1` |
| `$.reviews.<key>.author_session` | Optional in this object | string | Minimum length: `1` |
| `$.reviews.<key>.report` | Optional in this object | string | Minimum length: `1` |
| `$.reviews.<key>.report_sha256` | Optional in this object | string | Pattern: `"^[0-9a-f]{64}$"` |
| `$.reviews.<key>.subject_sha256` | Optional in this object | string | Pattern: `"^[0-9a-f]{64}$"` |
| `$.reviews.<key> {allOf 1}` | allOf alternative/constraint 1 | Constraint schema; no independent type restriction | Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$.reviews.<key> {allOf 1} {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | Required members: `kind` |
| `$.reviews.<key> {allOf 1} {if}.kind` | Required in this object | Exactly `"agent"` | — |
| `$.reviews.<key> {allOf 1} {then}` | then constraint, not a data field | Constraint schema; no independent type restriction | Required members: `by`, `on`, `kind`, `session`, `author_session`, `report`, `report_sha256`, `subject_sha256` |
| `$.reviews {propertyNames}` | propertyNames constraint, not a data field | Constraint schema; no independent type restriction | Pattern: `"^rel-(h-)?[0-9a-f]{8}$"` |
| `$.schema_version` | Required in this object | Exactly `1` | — |

## relations.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/relations.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `relations`; Additional members: forbidden |
| `$.relations` | Required in this object | array | — |
| `$.relations[]` | Each array item | Reference `common.schema.json#/$defs/Relation` | — |
| `$.schema_version` | Required in this object | Exactly `1` | — |

## retired.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/retired.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `retired`; Additional members: forbidden |
| `$.retired` | Required in this object | array | — |
| `$.retired[]` | Each array item | object | Required members: `id`, `kind`, `on`, `by`, `reason`; Additional members: forbidden |
| `$.retired[].by` | Required in this object | Reference `common.schema.json#/$defs/Login` | — |
| `$.retired[].id` | Required in this object | Reference `common.schema.json#/$defs/NodeId` | — |
| `$.retired[].kind` | Required in this object | One of `"pruned"`, `"merged"`, `"moved"` | — |
| `$.retired[].merged_into` | Optional in this object | Reference `common.schema.json#/$defs/NodeId` | — |
| `$.retired[].moved_to` | Optional in this object | Reference `common.schema.json#/$defs/NodeId` | — |
| `$.retired[].on` | Required in this object | Reference `common.schema.json#/$defs/Date` | — |
| `$.retired[].reason` | Required in this object | string | Minimum length: `1` |
| `$.retired[] {allOf 1}` | allOf alternative/constraint 1 | Constraint schema; no independent type restriction | Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$.retired[] {allOf 1} {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$.retired[] {allOf 1} {if}.kind` | Optional in this object | Exactly `"moved"` | — |
| `$.retired[] {allOf 1} {then}` | then constraint, not a data field | Constraint schema; no independent type restriction | Required members: `moved_to` |
| `$.retired[] {allOf 2}` | allOf alternative/constraint 2 | Constraint schema; no independent type restriction | Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$.retired[] {allOf 2} {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$.retired[] {allOf 2} {if}.kind` | Optional in this object | Exactly `"merged"` | — |
| `$.retired[] {allOf 2} {then}` | then constraint, not a data field | Constraint schema; no independent type restriction | Required members: `merged_into` |
| `$.schema_version` | Required in this object | Exactly `1` | — |

## review-policy.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/review-policy.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `allow_independent_agent_reviews`; Additional members: forbidden |
| `$.schema_version` | Required in this object | Exactly `1` | — |
| `$.allow_independent_agent_reviews` | Required in this object | boolean | — |

## run-status.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/run-status.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `doc_key`, `holder`, `generated_at`, `scope_chapters`, `counts`, `stages`, `last_check`, `open_for_human`; Additional members: forbidden |
| `$.counts` | Required in this object | object | Required members: `items_total`, `planned`, `stated`, `locked`, `proved`, `proved_modulo_citations`, `proved_pending_deps`, `proved_with_axioms`, `disputed`, `informal`, `aux_total`, `aux_proved`, `pruned`, `cited_total`, `pages_total`, `pages_reviewed`, `headline`, `aux_headline`, `cited_headline`; Additional members: forbidden |
| `$.counts.aux_headline` | Required in this object | object | Required members: `in_progress`, `statement_complete`, `proof_complete`, `error`; Additional members: forbidden |
| `$.counts.aux_headline.error` | Required in this object | integer | Minimum: `0` |
| `$.counts.aux_headline.in_progress` | Required in this object | integer | Minimum: `0` |
| `$.counts.aux_headline.proof_complete` | Required in this object | integer | Minimum: `0` |
| `$.counts.aux_headline.statement_complete` | Required in this object | integer | Minimum: `0` |
| `$.counts.aux_proved` | Required in this object | integer | Minimum: `0` |
| `$.counts.aux_total` | Required in this object | integer | Minimum: `0` |
| `$.counts.cited_headline` | Required in this object | object | Required members: `in_progress`, `statement_complete`, `proof_complete`, `error`; Additional members: forbidden |
| `$.counts.cited_headline.error` | Required in this object | integer | Minimum: `0` |
| `$.counts.cited_headline.in_progress` | Required in this object | integer | Minimum: `0` |
| `$.counts.cited_headline.proof_complete` | Required in this object | integer | Minimum: `0` |
| `$.counts.cited_headline.statement_complete` | Required in this object | integer | Minimum: `0` |
| `$.counts.cited_total` | Required in this object | integer | Minimum: `0` |
| `$.counts.disputed` | Required in this object | integer | Minimum: `0` |
| `$.counts.headline` | Required in this object | object | Required members: `in_progress`, `statement_complete`, `proof_complete`, `error`; Additional members: forbidden |
| `$.counts.headline.error` | Required in this object | integer | Minimum: `0` |
| `$.counts.headline.in_progress` | Required in this object | integer | Minimum: `0` |
| `$.counts.headline.proof_complete` | Required in this object | integer | Minimum: `0` |
| `$.counts.headline.statement_complete` | Required in this object | integer | Minimum: `0` |
| `$.counts.informal` | Required in this object | integer | Minimum: `0` |
| `$.counts.items_total` | Required in this object | integer | Minimum: `0` |
| `$.counts.locked` | Required in this object | integer | Minimum: `0` |
| `$.counts.pages_reviewed` | Required in this object | integer | Minimum: `0` |
| `$.counts.pages_total` | Required in this object | integer | Minimum: `0` |
| `$.counts.planned` | Required in this object | integer | Minimum: `0` |
| `$.counts.proved` | Required in this object | integer | Minimum: `0` |
| `$.counts.proved_modulo_citations` | Required in this object | integer | Minimum: `0` |
| `$.counts.proved_pending_deps` | Required in this object | integer | Minimum: `0` |
| `$.counts.proved_with_axioms` | Required in this object | integer | Minimum: `0` |
| `$.counts.pruned` | Required in this object | integer | Minimum: `0` |
| `$.counts.stated` | Required in this object | integer | Minimum: `0` |
| `$.doc_key` | Required in this object | Reference `common.schema.json#/$defs/DocKey` | — |
| `$.generated_at` | Required in this object | Reference `common.schema.json#/$defs/DateTime` | — |
| `$.holder` | Required in this object | Reference `common.schema.json#/$defs/Login` | — |
| `$.last_check` | Required in this object | object | Required members: `result`, `at`; Additional members: forbidden |
| `$.last_check.at` | Required in this object | Exactly one listed alternative | — |
| `$.last_check.at {oneOf 1}` | oneOf alternative/constraint 1 | null | — |
| `$.last_check.at {oneOf 2}` | oneOf alternative/constraint 2 | Reference `common.schema.json#/$defs/DateTime` | — |
| `$.last_check.result` | Required in this object | One of `"green"`, `"red"`, `"none"` | — |
| `$.open_for_human` | Required in this object | integer | Minimum: `0` |
| `$.schema_version` | Required in this object | Exactly `1` | — |
| `$.scope_chapters` | Required in this object | array | — |
| `$.scope_chapters[]` | Each array item | string | Pattern: `"^[A-Za-z0-9.]{1,16}$"` |
| `$.stages` | Required in this object | object | Additional members: must match the map-value schema below; Object keys must match `propertyNames` below |
| `$.stages.<key>` | Each additional map value | object | Required members: `done`, `total`; Additional members: forbidden |
| `$.stages.<key>.done` | Required in this object | integer | Minimum: `0` |
| `$.stages.<key>.total` | Required in this object | integer | Minimum: `0` |
| `$.stages {propertyNames}` | propertyNames constraint, not a data field | One of `"T"`, `"INV"`, `"DAG"`, `"CITED"`, `"STMT"`, `"E"`, `"PROOF"` | — |

## tags.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/tags.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `tags`; Additional members: forbidden |
| `$.schema_version` | Required in this object | Exactly `1` | — |
| `$.tags` | Required in this object | array | — |
| `$.tags[]` | Each array item | object | Required members: `id`, `label`, `parent`; Additional members: forbidden |
| `$.tags[].description` | Optional in this object | string | — |
| `$.tags[].id` | Required in this object | Reference `common.schema.json#/$defs/SlugId` | — |
| `$.tags[].label` | Required in this object | string | — |
| `$.tags[].merged_into` | Optional in this object | Exactly one listed alternative | — |
| `$.tags[].merged_into {oneOf 1}` | oneOf alternative/constraint 1 | null | — |
| `$.tags[].merged_into {oneOf 2}` | oneOf alternative/constraint 2 | Reference `common.schema.json#/$defs/SlugId` | — |
| `$.tags[].msc` | Optional in this object | array | — |
| `$.tags[].msc[]` | Each array item | string | Pattern: `"^[0-9]{2}[A-Z]?[0-9]{0,2}$"` |
| `$.tags[].parent` | Required in this object | Exactly one listed alternative | — |
| `$.tags[].parent {oneOf 1}` | oneOf alternative/constraint 1 | null | — |
| `$.tags[].parent {oneOf 2}` | oneOf alternative/constraint 2 | Reference `common.schema.json#/$defs/SlugId` | — |

## transcription.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/transcription.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `doc_key`, `pdf_sha256`, `pages`; Additional members: forbidden |
| `$.doc_key` | Required in this object | Reference `common.schema.json#/$defs/DocKey` | — |
| `$.pages` | Required in this object | object | Additional members: must match the map-value schema below; Object keys must match `propertyNames` below |
| `$.pages.<key>` | Each additional map value | object | Required members: `status`; Additional members: forbidden; Conditional: test `if`; apply `then` on a match, otherwise `else` (branches below) |
| `$.pages.<key>.file_sha256` | Optional in this object | Reference `common.schema.json#/$defs/Sha256` | — |
| `$.pages.<key>.reviews` | Optional in this object | array | — |
| `$.pages.<key>.reviews[]` | Each array item | object | Required members: `status`, `by`, `at`, `file_sha256`; Additional members: forbidden |
| `$.pages.<key>.reviews[].at` | Required in this object | Reference `common.schema.json#/$defs/DateTime` | — |
| `$.pages.<key>.reviews[].by` | Required in this object | string | — |
| `$.pages.<key>.reviews[].file_sha256` | Required in this object | Reference `common.schema.json#/$defs/Sha256` | — |
| `$.pages.<key>.reviews[].findings` | Optional in this object | array | — |
| `$.pages.<key>.reviews[].findings[]` | Each array item | object | Required members: `kind`, `where`, `severity`; Additional members: forbidden |
| `$.pages.<key>.reviews[].findings[].kind` | Required in this object | One of `"sign"`, `"index"`, `"relation"`, `"quantifier"`, `"omission"`, `"footnote"`, `"page-break"`, `"illegible"`, `"other"` | — |
| `$.pages.<key>.reviews[].findings[].note` | Optional in this object | string | — |
| `$.pages.<key>.reviews[].findings[].severity` | Required in this object | Reference `common.schema.json#/$defs/Severity` | — |
| `$.pages.<key>.reviews[].findings[].where` | Required in this object | string | — |
| `$.pages.<key>.reviews[].kind` | Optional in this object | One of `"agent"`, `"human"` | — |
| `$.pages.<key>.reviews[].status` | Required in this object | Reference `common.schema.json#/$defs/ReviewStatus` | — |
| `$.pages.<key>.status` | Required in this object | One of `"todo"`, `"transcribed"`, `"reviewed"`, `"disputed"` | — |
| `$.pages.<key>.transcribed_by` | Optional in this object | object | Required members: `session`, `at`; Additional members: forbidden |
| `$.pages.<key>.transcribed_by.at` | Required in this object | Reference `common.schema.json#/$defs/DateTime` | — |
| `$.pages.<key>.transcribed_by.engine` | Optional in this object | string | — |
| `$.pages.<key>.transcribed_by.model` | Optional in this object | string | — |
| `$.pages.<key>.transcribed_by.session` | Required in this object | string | — |
| `$.pages.<key> {if}` | if constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$.pages.<key> {if}.status` | Optional in this object | Exactly `"reviewed"` | — |
| `$.pages.<key> {then}` | then constraint, not a data field | Constraint schema; no independent type restriction | Required members: `file_sha256`, `transcribed_by`, `reviews` |
| `$.pages.<key> {then}.reviews` | Required in this object | Constraint schema; no independent type restriction | Minimum items: `1`; Array must contain at least one item matching `contains` below unless explicitly changed by minContains |
| `$.pages.<key> {then}.reviews {contains}` | contains constraint, not a data field | Constraint schema; no independent type restriction | — |
| `$.pages.<key> {then}.reviews {contains}.status` | Optional in this object | Exactly `"satisfactory"` | — |
| `$.pages {propertyNames}` | propertyNames constraint, not a data field | Constraint schema; no independent type restriction | Pattern: `"^[0-9]{4}$"` |
| `$.pdf_sha256` | Required in this object | Reference `common.schema.json#/$defs/Sha256` | — |
| `$.schema_version` | Required in this object | Exactly `1` | — |
