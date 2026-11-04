# Schema Field Inventory

This appendix covers all **31 JSON Schema files** in the pinned release, including nested fields, array items, map values, reusable definitions, and conditional alternatives. It is split into two references so each remains navigable. These tables supplement the explanatory field references; they do not replace their discussion of authority, source fidelity, or review policy.

This reference is generated from the schemas at commit `553c3187b3f572cb1d6ed2cfcbef94a87f42715a`. Read it with [Node Metadata Reference](Node-Metadata-Reference), [Document and Data Contracts](Document-and-Data-Contracts), [Status and Fidelity](Status-and-Fidelity), and [Taxonomy and Evolution](Taxonomy-and-Evolution).

## How to read the tables

- `Required in this object` applies when that containing object/alternative is present. Conditional branches can add requirements. A field can be optional in the reusable base and required by a composed schema.
- `$defs` entries are reusable type definitions, not keys to add to a data file. `{if}`, `{then}`, `{else}`, `{not}`, and `{oneOf …}` are schema annotations in the path column, not literal JSON/YAML member names.
- `[]` means every array item; `<key>` means a keyed map value. References are resolved relative to the schema file containing them. A `null` alternative is distinct from an omitted field.
- A JSON Schema `default` is an annotation. The validator does not insert it into the input. Scaffold defaults and application fallbacks are documented separately.
- Date, date-time, and URI formats are asserted by the local validator. Schema validation is structural; source fidelity, graph acyclicity, declaration existence, claim authority, and review independence also require semantic checks.
- All source links below are pinned. Schemas with no `schema_version` field must not be given an invented version property.

## Complete schema map

| Schema | Structural reference | Authoritative source |
| --- | --- | --- |
| `claim.schema.json` | [Fields](Schema-Core-Reference#claimschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/claim.schema.json) |
| `common.schema.json` | [Fields](Schema-Core-Reference#commonschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/common.schema.json) |
| `concepts.schema.json` | [Fields](Schema-Core-Reference#conceptsschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/concepts.schema.json) |
| `document.schema.json` | [Fields](Schema-Core-Reference#documentschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/document.schema.json) |
| `evolution-output.schema.json` | [Fields](Schema-Core-Reference#evolution-outputschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/evolution-output.schema.json) |
| `evolution.schema.json` | [Fields](Schema-Core-Reference#evolutionschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/evolution.schema.json) |
| `foundations-template.schema.json` | [Fields](Schema-Core-Reference#foundations-templateschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/foundations-template.schema.json) |
| `index.schema.json` | [Fields](Schema-Core-Reference#indexschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/index.schema.json) |
| `inventory.schema.json` | [Fields](Schema-Core-Reference#inventoryschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/inventory.schema.json) |
| `lean-export.schema.json` | [Fields](Schema-Core-Reference#lean-exportschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/lean-export.schema.json) |
| `node-header.schema.json` | [Fields](Schema-Core-Reference#node-headerschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/node-header.schema.json) |
| `node-header.strict.schema.json` | [Fields](Schema-Core-Reference#node-headerstrictschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/node-header.strict.schema.json) |
| `nodes-file.schema.json` | [Fields](Schema-Core-Reference#nodes-fileschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/nodes-file.schema.json) |
| `policy.schema.json` | [Fields](Schema-Core-Reference#policyschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/policy.schema.json) |
| `relation-reviews.schema.json` | [Fields](Schema-Core-Reference#relation-reviewsschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/relation-reviews.schema.json) |
| `relations.schema.json` | [Fields](Schema-Core-Reference#relationsschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/relations.schema.json) |
| `retired.schema.json` | [Fields](Schema-Core-Reference#retiredschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/retired.schema.json) |
| `review-policy.schema.json` | [Fields](Schema-Core-Reference#review-policyschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/review-policy.schema.json) |
| `run-status.schema.json` | [Fields](Schema-Core-Reference#run-statusschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/run-status.schema.json) |
| `tags.schema.json` | [Fields](Schema-Core-Reference#tagsschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/tags.schema.json) |
| `transcription.schema.json` | [Fields](Schema-Core-Reference#transcriptionschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/transcription.schema.json) |
| `site/common.schema.json` | [Fields](Schema-Site-Reference#sitecommonschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/common.schema.json) |
| `site/document-bundle.schema.json` | [Fields](Schema-Site-Reference#sitedocument-bundleschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/document-bundle.schema.json) |
| `site/evolution.schema.json` | [Fields](Schema-Site-Reference#siteevolutionschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/evolution.schema.json) |
| `site/global-dag.schema.json` | [Fields](Schema-Site-Reference#siteglobal-dagschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/global-dag.schema.json) |
| `site/global-graph.schema.json` | [Fields](Schema-Site-Reference#siteglobal-graphschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/global-graph.schema.json) |
| `site/health.schema.json` | [Fields](Schema-Site-Reference#sitehealthschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/health.schema.json) |
| `site/manifest.schema.json` | [Fields](Schema-Site-Reference#sitemanifestschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/manifest.schema.json) |
| `site/node-record.schema.json` | [Fields](Schema-Site-Reference#sitenode-recordschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/node-record.schema.json) |
| `site/search.schema.json` | [Fields](Schema-Site-Reference#sitesearchschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/search.schema.json) |
| `site/taxonomy.schema.json` | [Fields](Schema-Site-Reference#sitetaxonomyschemajson) | [JSON Schema](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/site/taxonomy.schema.json) |

## Coverage record

The two references contain **1130 schema locations across 31 files**. Reusable references are retained explicitly rather than silently flattening away stricter composition rules. A property reference can therefore point to a definition in the other reference; the pinned schema link remains authoritative.

The operational `schema/budgets.json` is configuration, not a JSON Schema contract; see [Website User Guide](Website-User-Guide) and [Maintenance and Publishing](Maintenance-and-Publishing) for build and performance budgets.
