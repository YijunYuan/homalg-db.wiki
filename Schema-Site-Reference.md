# Schema Site Reference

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

- [site/common.schema.json](#sitecommonschemajson)
- [site/document-bundle.schema.json](#sitedocument-bundleschemajson)
- [site/evolution.schema.json](#siteevolutionschemajson)
- [site/global-dag.schema.json](#siteglobal-dagschemajson)
- [site/global-graph.schema.json](#siteglobal-graphschemajson)
- [site/health.schema.json](#sitehealthschemajson)
- [site/manifest.schema.json](#sitemanifestschemajson)
- [site/node-record.schema.json](#sitenode-recordschemajson)
- [site/search.schema.json](#sitesearchschemajson)
- [site/taxonomy.schema.json](#sitetaxonomyschemajson)

## site/common.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/common.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | Constraint schema; no independent type restriction | — |
| `$defs.ClaimView` | Reusable definition, not an extra data field | Reference `../index.schema.json#/$defs/ClaimView` | — |
| `$defs.Edge` | Reusable definition, not an extra data field | Reference `../index.schema.json#/$defs/Edge` | — |
| `$defs.FidelityCounts` | Reusable definition, not an extra data field | object | Required members: `faithful`, `foundation`, `deviates`, `reviewed`; Additional members: forbidden |
| `$defs.FidelityCounts.deviates` | Required in this object | integer | Minimum: `0` |
| `$defs.FidelityCounts.faithful` | Required in this object | integer | Minimum: `0` |
| `$defs.FidelityCounts.foundation` | Required in this object | integer | Minimum: `0` |
| `$defs.FidelityCounts.reviewed` | Required in this object | integer | Minimum: `0` |
| `$defs.HeadlineCounts` | Reusable definition, not an extra data field | object | Required members: `in-progress`, `statement-complete`, `proof-complete`, `error`; Additional members: forbidden |
| `$defs.HeadlineCounts.error` | Required in this object | integer | Minimum: `0` |
| `$defs.HeadlineCounts.in-progress` | Required in this object | integer | Minimum: `0` |
| `$defs.HeadlineCounts.proof-complete` | Required in this object | integer | Minimum: `0` |
| `$defs.HeadlineCounts.statement-complete` | Required in this object | integer | Minimum: `0` |
| `$defs.NodeCounts` | Reusable definition, not an extra data field | object | Required members: `planned`, `informal`, `stated`, `proved-pending-deps`, `proved-modulo-citations`, `cited`, `proved`, `proved-with-axioms`, `disputed`, `pruned`; Additional members: forbidden |
| `$defs.NodeCounts.cited` | Required in this object | integer | Minimum: `0` |
| `$defs.NodeCounts.disputed` | Required in this object | integer | Minimum: `0` |
| `$defs.NodeCounts.informal` | Required in this object | integer | Minimum: `0` |
| `$defs.NodeCounts.planned` | Required in this object | integer | Minimum: `0` |
| `$defs.NodeCounts.proved` | Required in this object | integer | Minimum: `0` |
| `$defs.NodeCounts.proved-modulo-citations` | Required in this object | integer | Minimum: `0` |
| `$defs.NodeCounts.proved-pending-deps` | Required in this object | integer | Minimum: `0` |
| `$defs.NodeCounts.proved-with-axioms` | Required in this object | integer | Minimum: `0` |
| `$defs.NodeCounts.pruned` | Required in this object | integer | Minimum: `0` |
| `$defs.NodeCounts.stated` | Required in this object | integer | Minimum: `0` |
| `$defs.NodeRef` | Reusable definition, not an extra data field | object | Required members: `id`, `label`, `headline`, `status`, `doc`; Additional members: forbidden |
| `$defs.NodeRef.doc` | Required in this object | Reference `../common.schema.json#/$defs/DocKey` | — |
| `$defs.NodeRef.headline` | Required in this object | Exactly one listed alternative | — |
| `$defs.NodeRef.headline {oneOf 1}` | oneOf alternative/constraint 1 | Reference `../common.schema.json#/$defs/HeadlineStatus` | — |
| `$defs.NodeRef.headline {oneOf 2}` | oneOf alternative/constraint 2 | null | — |
| `$defs.NodeRef.id` | Required in this object | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$defs.NodeRef.label` | Required in this object | string | — |
| `$defs.NodeRef.status` | Required in this object | Reference `../common.schema.json#/$defs/Status` | — |
| `$defs.NodeSummary` | Reusable definition, not an extra data field | object | Required members: `id`, `local_id`, `doc`, `kind`, `label`, `pages`, `headline`, `status`, `local_status`, `fidelity_status`, `reviewed`, `reopened`, `is_aux`, `has_mathlib`, `disputed`, `needs_repair`, `deps_mismatch`, `tags`, `concepts_defines`, `concepts_uses`, `statement_first_line`, `decl_names`, `rank`; Additional members: forbidden |
| `$defs.NodeSummary.aux_kind` | Optional in this object | One of `"lemma"`, `"bridge"`, `"technical"` | — |
| `$defs.NodeSummary.aux_parent` | Optional in this object | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$defs.NodeSummary.chapter` | Optional in this object | string | — |
| `$defs.NodeSummary.concepts_defines` | Required in this object | array | — |
| `$defs.NodeSummary.concepts_defines[]` | Each array item | Reference `../common.schema.json#/$defs/SlugId` | — |
| `$defs.NodeSummary.concepts_uses` | Required in this object | array | — |
| `$defs.NodeSummary.concepts_uses[]` | Each array item | Reference `../common.schema.json#/$defs/SlugId` | — |
| `$defs.NodeSummary.decl_names` | Required in this object | array | — |
| `$defs.NodeSummary.decl_names[]` | Each array item | Reference `../common.schema.json#/$defs/LeanName` | — |
| `$defs.NodeSummary.deps_mismatch` | Required in this object | boolean | — |
| `$defs.NodeSummary.disputed` | Required in this object | boolean | — |
| `$defs.NodeSummary.doc` | Required in this object | Reference `../common.schema.json#/$defs/DocKey` | — |
| `$defs.NodeSummary.fidelity_status` | Required in this object | Reference `../common.schema.json#/$defs/FidelityStatus` | — |
| `$defs.NodeSummary.has_mathlib` | Required in this object | boolean | — |
| `$defs.NodeSummary.headline` | Required in this object | Exactly one listed alternative | — |
| `$defs.NodeSummary.headline {oneOf 1}` | oneOf alternative/constraint 1 | Reference `../common.schema.json#/$defs/HeadlineStatus` | — |
| `$defs.NodeSummary.headline {oneOf 2}` | oneOf alternative/constraint 2 | null | — |
| `$defs.NodeSummary.id` | Required in this object | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$defs.NodeSummary.is_aux` | Required in this object | boolean | — |
| `$defs.NodeSummary.kind` | Required in this object | Reference `../common.schema.json#/$defs/Kind` | — |
| `$defs.NodeSummary.label` | Required in this object | string | — |
| `$defs.NodeSummary.local_id` | Required in this object | Reference `../common.schema.json#/$defs/LocalId` | — |
| `$defs.NodeSummary.local_status` | Required in this object | Reference `../common.schema.json#/$defs/LocalStatus` | — |
| `$defs.NodeSummary.mathlib_relation` | Optional in this object | Reference `../common.schema.json#/$defs/MathlibRelation` | — |
| `$defs.NodeSummary.needs_repair` | Required in this object | boolean | — |
| `$defs.NodeSummary.pages` | Required in this object | array | — |
| `$defs.NodeSummary.pages[]` | Each array item | integer | Minimum: `1` |
| `$defs.NodeSummary.rank` | Required in this object | integer | Minimum: `0` |
| `$defs.NodeSummary.reopened` | Required in this object | boolean | — |
| `$defs.NodeSummary.reviewed` | Required in this object | boolean | — |
| `$defs.NodeSummary.section` | Optional in this object | string | — |
| `$defs.NodeSummary.statement_first_line` | Required in this object | string | Maximum length: `160` |
| `$defs.NodeSummary.status` | Required in this object | Reference `../common.schema.json#/$defs/Status` | — |
| `$defs.NodeSummary.tags` | Required in this object | array | — |
| `$defs.NodeSummary.tags[]` | Each array item | Reference `../common.schema.json#/$defs/SlugId` | — |
| `$defs.NodeSummary.title` | Optional in this object | string | — |
| `$defs.Point` | Reusable definition, not an extra data field | object | Required members: `x`, `y`; Additional members: forbidden |
| `$defs.Point.x` | Required in this object | number | — |
| `$defs.Point.y` | Required in this object | number | — |
| `$defs.SearchRecord` | Reusable definition, not an extra data field | object | Required members: `id`, `doc`, `doc_title`, `local_id`, `kind`, `headline`, `status`, `fidelity`, `has_mathlib`, `is_aux`, `title`, `label`, `tags`, `concepts`, `year`, `authors`, `chapter`, `decl_names`, `statement_text`, `description_text`; Additional members: forbidden |
| `$defs.SearchRecord.authors` | Required in this object | array | — |
| `$defs.SearchRecord.authors[]` | Each array item | string | — |
| `$defs.SearchRecord.chapter` | Required in this object | string | — |
| `$defs.SearchRecord.concepts` | Required in this object | array | — |
| `$defs.SearchRecord.concepts[]` | Each array item | Reference `../common.schema.json#/$defs/SlugId` | — |
| `$defs.SearchRecord.decl_names` | Required in this object | array | — |
| `$defs.SearchRecord.decl_names[]` | Each array item | Reference `../common.schema.json#/$defs/LeanName` | — |
| `$defs.SearchRecord.description_text` | Required in this object | string | Maximum length: `300` |
| `$defs.SearchRecord.doc` | Required in this object | Reference `../common.schema.json#/$defs/DocKey` | — |
| `$defs.SearchRecord.doc_title` | Required in this object | string | — |
| `$defs.SearchRecord.fidelity` | Required in this object | Reference `../common.schema.json#/$defs/FidelityStatus` | — |
| `$defs.SearchRecord.has_mathlib` | Required in this object | boolean | — |
| `$defs.SearchRecord.headline` | Required in this object | Exactly one listed alternative | — |
| `$defs.SearchRecord.headline {oneOf 1}` | oneOf alternative/constraint 1 | Reference `../common.schema.json#/$defs/HeadlineStatus` | — |
| `$defs.SearchRecord.headline {oneOf 2}` | oneOf alternative/constraint 2 | null | — |
| `$defs.SearchRecord.id` | Required in this object | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$defs.SearchRecord.is_aux` | Required in this object | boolean | — |
| `$defs.SearchRecord.kind` | Required in this object | Reference `../common.schema.json#/$defs/Kind` | — |
| `$defs.SearchRecord.label` | Required in this object | string | — |
| `$defs.SearchRecord.local_id` | Required in this object | Reference `../common.schema.json#/$defs/LocalId` | — |
| `$defs.SearchRecord.statement_text` | Required in this object | string | Maximum length: `300` |
| `$defs.SearchRecord.status` | Required in this object | Reference `../common.schema.json#/$defs/Status` | — |
| `$defs.SearchRecord.tags` | Required in this object | array | — |
| `$defs.SearchRecord.tags[]` | Each array item | Reference `../common.schema.json#/$defs/SlugId` | — |
| `$defs.SearchRecord.title` | Required in this object | string | — |
| `$defs.SearchRecord.year` | Required in this object | integer | — |

## site/document-bundle.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/document-bundle.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `document`, `chapters`, `nodes`, `edges`, `external_nodes`; Additional members: forbidden |
| `$.chapters` | Required in this object | array | — |
| `$.chapters[]` | Each array item | object | Required members: `chapter`, `sections`, `node_ids`; Additional members: forbidden |
| `$.chapters[].chapter` | Required in this object | string | — |
| `$.chapters[].node_ids` | Required in this object | array | — |
| `$.chapters[].node_ids[]` | Each array item | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$.chapters[].sections` | Required in this object | Reference `../document.schema.json#/properties/structure/items/properties/sections` | — |
| `$.chapters[].title` | Optional in this object | string | — |
| `$.document` | Required in this object | All listed constraints apply | — |
| `$.document.bibtex` | Optional in this object | Forbidden |  |
| `$.document {allOf 1}` | allOf alternative/constraint 1 | Reference `../document.schema.json` | — |
| `$.edges` | Required in this object | array | — |
| `$.edges[]` | Each array item | Reference `common.schema.json#/$defs/Edge` | — |
| `$.external_nodes` | Required in this object | array | — |
| `$.external_nodes[]` | Each array item | Reference `common.schema.json#/$defs/NodeRef` | — |
| `$.layout` | Optional in this object | Exactly one listed alternative | — |
| `$.layout {oneOf 1}` | oneOf alternative/constraint 1 | object | Required members: `view`, `nodes`, `options_hash`; Additional members: forbidden |
| `$.layout {oneOf 1}.nodes` | Required in this object | object | Additional members: must match the map-value schema below; Object keys must match `propertyNames` below |
| `$.layout {oneOf 1}.nodes.<key>` | Each additional map value | Reference `common.schema.json#/$defs/Point` | — |
| `$.layout {oneOf 1}.nodes {propertyNames}` | propertyNames constraint, not a data field | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$.layout {oneOf 1}.options_hash` | Required in this object | Reference `../common.schema.json#/$defs/Hash64` | — |
| `$.layout {oneOf 1}.view` | Required in this object | Exactly `"aux-collapsed"` | — |
| `$.layout {oneOf 2}` | oneOf alternative/constraint 2 | null | — |
| `$.nodes` | Required in this object | array | — |
| `$.nodes[]` | Each array item | Reference `common.schema.json#/$defs/NodeSummary` | — |
| `$.schema_version` | Required in this object | Exactly `1` | — |

## site/evolution.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/evolution.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `concept`, `current_bundle_sha256`, `summaries`; Additional members: forbidden |
| `$.concept` | Required in this object | Reference `../common.schema.json#/$defs/SlugId` | — |
| `$.current_bundle_sha256` | Required in this object | Reference `../common.schema.json#/$defs/Sha256` | — |
| `$.summaries` | Required in this object | array | — |
| `$.summaries[]` | Each array item | object | Required members: `version`, `provenance`, `narrative_md`, `stages`, `review`, `stale`; Additional members: forbidden |
| `$.summaries[].narrative_md` | Required in this object | string | — |
| `$.summaries[].open_questions` | Optional in this object | array | — |
| `$.summaries[].open_questions[]` | Each array item | string | — |
| `$.summaries[].proposed_aliases` | Optional in this object | array | — |
| `$.summaries[].proposed_aliases[]` | Each array item | string | — |
| `$.summaries[].proposed_relations` | Optional in this object | array | — |
| `$.summaries[].proposed_relations[]` | Each array item | object | Required members: `type`, `source`, `target`; Additional members: forbidden |
| `$.summaries[].proposed_relations[].confidence` | Optional in this object | number | Minimum: `0`; Maximum: `1` |
| `$.summaries[].proposed_relations[].evidence` | Optional in this object | string | — |
| `$.summaries[].proposed_relations[].source` | Required in this object | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$.summaries[].proposed_relations[].target` | Required in this object | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$.summaries[].proposed_relations[].type` | Required in this object | Reference `../common.schema.json#/$defs/RelationType` | — |
| `$.summaries[].provenance` | Required in this object | Reference `../common.schema.json#/$defs/Provenance` | — |
| `$.summaries[].review` | Required in this object | Reference `../common.schema.json#/$defs/Review` | — |
| `$.summaries[].stages` | Required in this object | array | — |
| `$.summaries[].stages[]` | Each array item | object | Required members: `period`, `doc`, `nodes`, `change`; Additional members: forbidden |
| `$.summaries[].stages[].change` | Required in this object | string | — |
| `$.summaries[].stages[].doc` | Required in this object | Reference `../common.schema.json#/$defs/DocKey` | — |
| `$.summaries[].stages[].nodes` | Required in this object | array | — |
| `$.summaries[].stages[].nodes[]` | Each array item | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$.summaries[].stages[].period` | Required in this object | string | — |
| `$.summaries[].stale` | Required in this object | boolean | — |
| `$.summaries[].version` | Required in this object | integer | Minimum: `1` |

## site/global-dag.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/global-dag.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `range`, `nodes`, `edges`; Additional members: forbidden |
| `$.edges` | Required in this object | array | — |
| `$.edges[]` | Each array item | object | Required members: `from`, `to`, `verified`; Additional members: forbidden |
| `$.edges[].from` | Required in this object | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$.edges[].relation` | Optional in this object | Reference `../common.schema.json#/$defs/RelationType` | — |
| `$.edges[].review_status` | Optional in this object | One of `"accepted"`, `"unreviewed"` | — |
| `$.edges[].to` | Required in this object | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$.edges[].verified` | Required in this object | boolean | — |
| `$.edges[].via_aux` | Optional in this object | boolean | — |
| `$.nodes` | Required in this object | array | — |
| `$.nodes[]` | Each array item | object | Required members: `id`, `doc`, `year`, `kind`, `headline`, `status`, `x`, `y`; Additional members: forbidden |
| `$.nodes[].doc` | Required in this object | Reference `../common.schema.json#/$defs/DocKey` | — |
| `$.nodes[].headline` | Required in this object | Exactly one listed alternative | — |
| `$.nodes[].headline {oneOf 1}` | oneOf alternative/constraint 1 | Reference `../common.schema.json#/$defs/HeadlineStatus` | — |
| `$.nodes[].headline {oneOf 2}` | oneOf alternative/constraint 2 | null | — |
| `$.nodes[].id` | Required in this object | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$.nodes[].kind` | Required in this object | Reference `../common.schema.json#/$defs/Kind` | — |
| `$.nodes[].status` | Required in this object | Reference `../common.schema.json#/$defs/Status` | — |
| `$.nodes[].x` | Required in this object | number | — |
| `$.nodes[].y` | Required in this object | number | — |
| `$.nodes[].year` | Required in this object | integer | — |
| `$.range` | Required in this object | array | Minimum items: `2`; Maximum items: `2` |
| `$.range[]` | Each array item | Forbidden |  |
| `$.range[0]` | Tuple position | integer | — |
| `$.range[1]` | Tuple position | integer | — |

## site/global-graph.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/global-graph.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `documents`, `document_edges`, `concepts`; Additional members: forbidden |
| `$.concepts` | Required in this object | array | — |
| `$.concepts[]` | Each array item | object | Required members: `id`, `lanes`, `arcs`; Additional members: forbidden |
| `$.concepts[].arcs` | Required in this object | array | — |
| `$.concepts[].arcs[]` | Each array item | object | Required members: `type`, `source`, `target`, `review_status`; Additional members: forbidden |
| `$.concepts[].arcs[].review_status` | Required in this object | One of `"accepted"`, `"unreviewed"` | — |
| `$.concepts[].arcs[].source` | Required in this object | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$.concepts[].arcs[].target` | Required in this object | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$.concepts[].arcs[].type` | Required in this object | Reference `../common.schema.json#/$defs/RelationType` | — |
| `$.concepts[].id` | Required in this object | Reference `../common.schema.json#/$defs/SlugId` | — |
| `$.concepts[].lanes` | Required in this object | array | — |
| `$.concepts[].lanes[]` | Each array item | object | Required members: `doc`, `year`, `defines`, `uses_count`; Additional members: forbidden |
| `$.concepts[].lanes[].defines` | Required in this object | array | — |
| `$.concepts[].lanes[].defines[]` | Each array item | object | Required members: `id`, `label`, `headline`, `status`, `doc`, `x`, `y`; Additional members: forbidden |
| `$.concepts[].lanes[].defines[].doc` | Required in this object | Reference `../common.schema.json#/$defs/DocKey` | — |
| `$.concepts[].lanes[].defines[].headline` | Required in this object | Exactly one listed alternative | — |
| `$.concepts[].lanes[].defines[].headline {oneOf 1}` | oneOf alternative/constraint 1 | Reference `../common.schema.json#/$defs/HeadlineStatus` | — |
| `$.concepts[].lanes[].defines[].headline {oneOf 2}` | oneOf alternative/constraint 2 | null | — |
| `$.concepts[].lanes[].defines[].id` | Required in this object | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$.concepts[].lanes[].defines[].label` | Required in this object | string | — |
| `$.concepts[].lanes[].defines[].status` | Required in this object | Reference `../common.schema.json#/$defs/Status` | — |
| `$.concepts[].lanes[].defines[].x` | Required in this object | number | — |
| `$.concepts[].lanes[].defines[].y` | Required in this object | number | — |
| `$.concepts[].lanes[].doc` | Required in this object | Reference `../common.schema.json#/$defs/DocKey` | — |
| `$.concepts[].lanes[].uses_count` | Required in this object | integer | Minimum: `0` |
| `$.concepts[].lanes[].year` | Required in this object | integer | — |
| `$.document_edges` | Required in this object | array | — |
| `$.document_edges[]` | Each array item | object | Required members: `from`, `to`, `imports`, `relations`; Additional members: forbidden |
| `$.document_edges[].from` | Required in this object | Reference `../common.schema.json#/$defs/DocKey` | — |
| `$.document_edges[].imports` | Required in this object | integer | Minimum: `0` |
| `$.document_edges[].relations` | Required in this object | object | Required members: `accepted`, `unreviewed`; Additional members: forbidden |
| `$.document_edges[].relations.accepted` | Required in this object | integer | Minimum: `0` |
| `$.document_edges[].relations.unreviewed` | Required in this object | integer | Minimum: `0` |
| `$.document_edges[].to` | Required in this object | Reference `../common.schema.json#/$defs/DocKey` | — |
| `$.document_edges[].via_aux` | Optional in this object | boolean | — |
| `$.documents` | Required in this object | array | — |
| `$.documents[]` | Each array item | object | Required members: `doc_key`, `year`, `x`, `y`, `counts`; Additional members: forbidden |
| `$.documents[].counts` | Required in this object | object | Additional members: must match the map-value schema below |
| `$.documents[].counts.<key>` | Each additional map value | integer | Minimum: `0` |
| `$.documents[].doc_key` | Required in this object | Reference `../common.schema.json#/$defs/DocKey` | — |
| `$.documents[].x` | Required in this object | number | — |
| `$.documents[].y` | Required in this object | number | — |
| `$.documents[].year` | Required in this object | integer | — |

## site/health.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/health.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `markdown_findings`, `per_doc`; Additional members: forbidden |
| `$.markdown_findings` | Required in this object | array | — |
| `$.markdown_findings[]` | Each array item | object | Required members: `where`, `field`, `rule`, `message`; Additional members: forbidden |
| `$.markdown_findings[].field` | Required in this object | string | — |
| `$.markdown_findings[].message` | Required in this object | string | — |
| `$.markdown_findings[].rule` | Required in this object | string | — |
| `$.markdown_findings[].where` | Required in this object | Exactly one listed alternative | — |
| `$.markdown_findings[].where {oneOf 1}` | oneOf alternative/constraint 1 | Reference `../common.schema.json#/$defs/NodeId` | — |
| `$.markdown_findings[].where {oneOf 2}` | oneOf alternative/constraint 2 | Reference `../common.schema.json#/$defs/SlugId` | — |
| `$.per_doc` | Required in this object | object | Additional members: must match the map-value schema below; Object keys must match `propertyNames` below |
| `$.per_doc.<key>` | Each additional map value | object | Required members: `markdown_findings`, `deps_mismatch`, `needs_repair`, `disputed`; Additional members: forbidden |
| `$.per_doc.<key>.deps_mismatch` | Required in this object | integer | Minimum: `0` |
| `$.per_doc.<key>.disputed` | Required in this object | integer | Minimum: `0` |
| `$.per_doc.<key>.markdown_findings` | Required in this object | integer | Minimum: `0` |
| `$.per_doc.<key>.needs_repair` | Required in this object | integer | Minimum: `0` |
| `$.per_doc {propertyNames}` | propertyNames constraint, not a data field | Reference `../common.schema.json#/$defs/DocKey` | — |

## site/manifest.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/manifest.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `schema_version`, `generator`, `commit`, `repo_url`, `pages_base`, `lean`, `documents`, `tags_count`, `concepts_count`, `relations_count`, `index_file`, `global_graph_file`, `global_dag_files`, `search_hash`, `prerender`, `budgets_ok`, `health`; Additional members: forbidden |
| `$.budgets_ok` | Required in this object | boolean | — |
| `$.commit` | Required in this object | string | — |
| `$.concepts_count` | Required in this object | integer | Minimum: `0` |
| `$.documents` | Required in this object | array | — |
| `$.documents[]` | Each array item | object | Required members: `doc_key`, `title`, `year`, `authors`, `type`, `language`, `headline_counts`, `aux_headline_counts`, `cited_headline_counts`, `node_counts`, `items_total`, `aux_total`, `fidelity_counts`, `claim`, `graph_hash`, `files`; Additional members: forbidden |
| `$.documents[].authors` | Required in this object | array | — |
| `$.documents[].authors[]` | Each array item | object | Required members: `family`; Additional members: forbidden |
| `$.documents[].authors[].family` | Required in this object | string | — |
| `$.documents[].authors[].given` | Optional in this object | string | — |
| `$.documents[].aux_headline_counts` | Required in this object | Reference `common.schema.json#/$defs/HeadlineCounts` | — |
| `$.documents[].aux_total` | Required in this object | integer | Minimum: `0` |
| `$.documents[].cited_headline_counts` | Required in this object | Reference `common.schema.json#/$defs/HeadlineCounts` | — |
| `$.documents[].claim` | Required in this object | Reference `common.schema.json#/$defs/ClaimView` | — |
| `$.documents[].doc_key` | Required in this object | Reference `../common.schema.json#/$defs/DocKey` | — |
| `$.documents[].fidelity_counts` | Required in this object | Reference `common.schema.json#/$defs/FidelityCounts` | — |
| `$.documents[].files` | Required in this object | object | Required members: `document`, `search_shard`; Additional members: forbidden |
| `$.documents[].files.document` | Required in this object | string | — |
| `$.documents[].files.search_shard` | Required in this object | string | — |
| `$.documents[].files.search_index` | Optional in this object | string | Optional per-document MiniSearch index used when the global index exceeds scale thresholds. |
| `$.documents[].graph_hash` | Required in this object | Reference `../common.schema.json#/$defs/Hash64` | — |
| `$.documents[].headline_counts` | Required in this object | Reference `common.schema.json#/$defs/HeadlineCounts` | — |
| `$.documents[].items_total` | Required in this object | integer | Minimum: `0` |
| `$.documents[].language` | Required in this object | string | — |
| `$.documents[].node_counts` | Required in this object | Reference `common.schema.json#/$defs/NodeCounts` | — |
| `$.documents[].title` | Required in this object | string | — |
| `$.documents[].type` | Required in this object | Reference `../document.schema.json#/properties/type` | — |
| `$.documents[].year` | Required in this object | integer | — |
| `$.generator` | Required in this object | Reference `../common.schema.json#/$defs/Generator` | — |
| `$.global_dag_files` | Required in this object | array | — |
| `$.global_dag_files[]` | Each array item | object | Required members: `from`, `to`, `file`; Additional members: forbidden |
| `$.global_dag_files[].file` | Required in this object | string | — |
| `$.global_dag_files[].from` | Required in this object | integer | — |
| `$.global_dag_files[].to` | Required in this object | integer | — |
| `$.global_graph_file` | Required in this object | string | — |
| `$.health` | Required in this object | object | Required members: `summaries_stale`, `llm_relations_unreviewed`, `deps_mismatch`, `needs_repair`, `disputed`, `markdown_findings`; Additional members: forbidden |
| `$.health.deps_mismatch` | Required in this object | integer | Minimum: `0` |
| `$.health.disputed` | Required in this object | integer | Minimum: `0` |
| `$.health.llm_relations_unreviewed` | Required in this object | integer | Minimum: `0` |
| `$.health.markdown_findings` | Required in this object | integer | Minimum: `0` |
| `$.health.needs_repair` | Required in this object | integer | Minimum: `0` |
| `$.health.summaries_stale` | Required in this object | integer | Minimum: `0` |
| `$.index_file` | Required in this object | string | — |
| `$.lean` | Required in this object | Reference `../index.schema.json#/properties/lean` | — |
| `$.pages_base` | Required in this object | string | — |
| `$.prerender` | Required in this object | object | Required members: `shiki`, `search_index`, `layout`; Additional members: forbidden |
| `$.prerender.layout` | Required in this object | boolean | — |
| `$.prerender.layout_failed` | Optional in this object | array | — |
| `$.prerender.layout_failed[]` | Each array item | Reference `../common.schema.json#/$defs/DocKey` | — |
| `$.prerender.search_index` | Required in this object | boolean | — |
| `$.prerender.search_options_hash` | Optional in this object | Reference `../common.schema.json#/$defs/Sha256` | — |
| `$.prerender.shiki` | Required in this object | boolean | — |
| `$.relations_count` | Required in this object | integer | Minimum: `0` |
| `$.repo_url` | Required in this object | string | Validated format: `"uri"` |
| `$.schema_version` | Required in this object | Exactly `1` | — |
| `$.search_hash` | Required in this object | Reference `../common.schema.json#/$defs/Hash64` | — |
| `$.search_index_file` | Optional in this object | string | — |
| `$.tags_count` | Required in this object | integer | Minimum: `0` |
| `$.retired` | Optional in this object | Reference `../retired.schema.json#/properties/retired` | — |

## site/node-record.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/node-record.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `summary`, `authored`, `derived`, `global`, `dependencies`, `dependents`, `relations`, `lean`, `links`; Additional members: forbidden |
| `$.authored` | Required in this object | Reference `../nodes-file.schema.json#/$defs/Authored` | — |
| `$.dependencies` | Required in this object | object | Required members: `statement`, `proof`; Additional members: forbidden |
| `$.dependencies.proof` | Required in this object | array | — |
| `$.dependencies.proof[]` | Each array item | Reference `common.schema.json#/$defs/NodeRef` | — |
| `$.dependencies.statement` | Required in this object | array | — |
| `$.dependencies.statement[]` | Each array item | Reference `common.schema.json#/$defs/NodeRef` | — |
| `$.dependents` | Required in this object | array | — |
| `$.dependents[]` | Each array item | Reference `common.schema.json#/$defs/NodeRef` | — |
| `$.derived` | Required in this object | Reference `../nodes-file.schema.json#/$defs/LocalDerived` | — |
| `$.global` | Required in this object | Reference `../index.schema.json#/$defs/GlobalDerived` | — |
| `$.lean` | Required in this object | object | Required members: `source_text`; Additional members: forbidden |
| `$.lean.signature_html` | Optional in this object | string | — |
| `$.lean.source_html` | Optional in this object | string | — |
| `$.lean.source_text` | Required in this object | string | — |
| `$.links` | Required in this object | object | Required members: `github_blob`, `github_blame`; Additional members: forbidden |
| `$.links.github_blame` | Required in this object | string | Validated format: `"uri"` |
| `$.links.github_blob` | Required in this object | string | Validated format: `"uri"` |
| `$.relations` | Required in this object | array | — |
| `$.relations[]` | Each array item | Reference `../common.schema.json#/$defs/Relation` | — |
| `$.summary` | Required in this object | Reference `common.schema.json#/$defs/NodeSummary` | — |

## site/search.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/search.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | array | — |
| `$[]` | Each array item | Reference `common.schema.json#/$defs/SearchRecord` | — |

## site/taxonomy.schema.json

[Authoritative schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/taxonomy.schema.json)

| Path | Presence | Type or value | Constraints and meaning |
| --- | --- | --- | --- |
| `$` | Root | object | Required members: `tags`, `concepts`, `relations`; Additional members: forbidden |
| `$.concepts` | Required in this object | Reference `../index.schema.json#/properties/concepts` | — |
| `$.relations` | Required in this object | array | — |
| `$.relations[]` | Each array item | Reference `../common.schema.json#/$defs/Relation` | — |
| `$.tags` | Required in this object | Reference `../tags.schema.json#/properties/tags` | — |
