# HTTP API Reference

This is the implemented read-only API provided by `homalg serve --static SITE --db DATABASE`, not a proposed future write API. It was checked against the handlers, SQLite query code, public schemas, and actual fixture requests at [553c318](https://github.com/YijunYuan/homalg-db/tree/553c3187b3f572cb1d6ed2cfcbef94a87f42715a).

Use the [CLI Reference](CLI-Reference) for command-line APIs and [Local Deployment](Local-Deployment) to start the service. The public GitHub Pages site serves static files; it does **not** host these Python `/api` endpoints.

## Base URL, transport, and conventions

The default local base is `http://127.0.0.1:8787`. All application endpoints below use **GET** and return JSON unless explicitly described otherwise. No HTTP endpoint claims documents, edits Lean, starts agents, confirms reviews, or changes the database.

| Convention | Contract |
| --- | --- |
| API prefix | `/api` |
| Node ID | `<DocKey>.<LocalId>`, for example `Fixture2000.Thm_1` |
| Node path | `/api/nodes/<DocKey>/<LocalId>`: two path segments, not the dotted ID |
| Document key pattern | `[A-Z][A-Za-z]*[0-9]{4}[A-Za-z0-9]*` |
| Local ID pattern | `[A-Z][A-Za-z0-9]*(?:_[A-Za-z0-9]+)*` |
| Concept ID pattern | Lowercase alphanumeric words separated by hyphens |
| Character encoding | JSON and URLs should be handled as UTF-8; URL-encode parameter values |
| Authentication | No built-in authentication layer; the default listener is loopback |
| Schema | Public JSON schema version 1; database `PRAGMA user_version` is separately 1 |
| Source of truth | An immutable public-data snapshot projected into SQLite |
| Interactive API docs | `/docs` and `/redoc` are disabled |
| Machine discovery | `/openapi.json` is available, with the limitations explained below |

Use `curl --get --data-urlencode` for user text rather than concatenating an unsafe URL. Examples in this reference use the committed synthetic `Fixture2000` dataset; substitute a real registered document when querying another snapshot.

## Endpoint index

| Endpoint | Parameters | Response |
| --- | --- | --- |
| `/api/manifest` | Optional `If-None-Match` request header | `SiteManifest`, or 304 |
| `/api/documents/{key}` | Optional `chapter` | `SiteDocumentBundle` |
| `/api/nodes/{key}/{local}` | None | `SiteNodeRecord` |
| `/api/nodes/{key}/{local}/neighbors` | `dir`, `depth` | Array of dependency edges plus truncation header |
| `/api/search` | The complete search parameter table below | Search envelope with records, counts, facets and truncation |
| `/api/taxonomy` | None | Tags, concepts and effective relations |
| `/api/global-graph` | None | Document/concept-level aggregated graph |
| `/api/global-dag` | Required `from`, `to` integers | Node-level DAG filtered to an inclusive year range |
| `/api/evolution/{concept}` | None | Evolution record, or 404 |
| `/api/health` | None | Snapshot data-health findings |
| `/data/{resource}` | Manifest-relative resource path | Public JSON resource, or a contained static file fallback |
| `/openapi.json` | None | FastAPI OpenAPI description |

The service mounts the frontend after API routes. With no `--db`, `/api/...` is not registered; the server is only static hosting. A successful HTTP response at `/` is not proof that API mode is configured.

## GET /api/manifest

Returns the manifest for the served snapshot. It includes schema/generator/toolchain information, source commit, document entries, content hashes, resource filenames, taxonomy counts, prerender diagnostics, health totals, and budgets.

```sh
curl -i http://127.0.0.1:8787/api/manifest
```

The response carries:

```http
Content-Type: application/json
Cache-Control: no-cache
ETag: "<sha256-of-canonical-manifest-payload>"
```

For revalidation, send the **exact** returned ETag:

```sh
curl -i -H 'If-None-Match: "THE_RETURNED_HASH"' \
  http://127.0.0.1:8787/api/manifest
```

An exact match produces 304 with no response body. The implementation compares the header string directly; do not assume it parses arbitrary weak-tag or multiple-tag syntax. This explicit ETag behavior is implemented for the manifest, not promised for every API endpoint.

Follow manifest filenames rather than constructing content-addressed document/search filenames yourself. Use the manifest commit to identify the snapshot you are actually reading. See the `site/manifest.schema.json` entry in [Schema Field Inventory](Schema-Field-Inventory).

## GET /api/documents/{key}

The `chapter` parameter has three intentionally different meanings:

| Request | Result |
| --- | --- |
| No `chapter` parameter | The complete document bundle |
| `?chapter=` | Metadata/chapter overview with empty `nodes`, `edges`, and `external_nodes` arrays |
| `?chapter=1` | Only chapter `1`, its node summaries, outgoing dependency records, and external dependency stubs |
| `?chapter=__unsectioned__` | Items with an empty authored chapter, if that chapter exists |

```sh
curl -fsS http://127.0.0.1:8787/api/documents/Fixture2000
curl -fsS 'http://127.0.0.1:8787/api/documents/Fixture2000?chapter='
curl -fsS 'http://127.0.0.1:8787/api/documents/Fixture2000?chapter=1'
```

The bundle's top-level fields are:

| Field | Meaning |
| --- | --- |
| `schema_version` | Bundle schema version |
| `document` | Public bibliographic/document metadata |
| `chapters` | Ordered chapter metadata and membership IDs; a scoped response retains the selected membership |
| `nodes` | Display/query summaries for included nodes |
| `edges` | Dependency edges whose consuming/source node belongs to the included scope |
| `external_nodes` | References for dependencies outside that scope, including other chapters or documents |
| `layout` | Optional prerendered positions and options metadata; may be null |

A chapter response is not a claim that all dependencies are internal to the chapter. External stubs contain `id`, `label`, `headline`, `status`, and `doc`; request the full node endpoint for details. A client should not drop these stubs or invert the meaning of an edge when drawing a chapter.

`chapter` is limited to 200 characters by FastAPI. An invalid document-key syntax or a missing document/chapter yields 404. An overlong query value yields 422. The overview exists to avoid transferring a huge document merely to display its chapter chooser.

## GET /api/nodes/{key}/{local}

```sh
curl -fsS http://127.0.0.1:8787/api/nodes/Fixture2000/Thm_1
```

The response contains:

| Field | Contents |
| --- | --- |
| `summary` | Identity, source label/title, display status, fidelity, tags/concepts, and related summary fields |
| `authored` | Extracted authoritative header/prose metadata |
| `derived` | Document-local compiled Lean evidence |
| `global` | Joined closure, status, document, and axiom projections |
| `lean` | Full source/signatures and available highlighted HTML |
| `links` | Source/blame and other generated links |
| `dependencies` | Direct dependency records |
| `dependents` | Direct reverse dependency records |
| `relations` | Effective conceptual relations involving the node |

[Node Metadata Reference](Node-Metadata-Reference) explains these fields and their authority. A generated global headline must not be written back as an authored YAML field.

Historical moved/merged IDs resolve through the snapshot's retirement map. The returned `summary.id` may therefore identify the current node rather than the requested historical ID. A pruned/unresolvable identity returns 404. Use the manifest retirement records to explain the transition to a reader; do not fabricate an empty replacement.

## GET /api/nodes/{key}/{local}/neighbors

```sh
curl -i 'http://127.0.0.1:8787/api/nodes/Fixture2000/Thm_1/neighbors?dir=up&depth=2'
```

| Parameter | Type/default | Meaning |
| --- | --- | --- |
| `dir` | `up` by default; `up` or `down` | `up` traverses prerequisites; `down` traverses dependents |
| `depth` | Integer, default 1; range 1–3 | Maximum number of dependency steps |

The JSON body is an **array of edges**, not an object containing a node list. Each edge follows the shared edge contract. Stored `from` is the consumer and `to` is its dependency. The website draws arrows from prerequisite to result, the reverse of this storage pair.

The response includes:

```http
X-Homalg-Truncated: false
```

The traversal admits at most 500 visited nodes **including the origin**, and truncation is reported when the cap excludes reachable results/edges. Depth limits also bound the requested query; a depth-1 response is intentionally not the transitive closure. Read the truncation header even when the JSON array itself is valid.

A nonexistent node is 404. An invalid `dir` is 400. A non-integer or out-of-range `depth` is 422 because this route validates it through FastAPI's query declaration. Historical node resolution applies before traversal.

## GET /api/search

### Complete query parameter table

All parameters are optional. Omit a parameter to leave that dimension unfiltered. Empty strings are generally discarded. **Repeated parameter keys are rejected**: use comma-separated values for multi-value facets.

| Parameter | Accepted values/default | Behavior |
| --- | --- | --- |
| `q` | Text; empty by default; at most 2,048 characters | Full-text/prefix/fuzzy search and exact structured identifiers |
| `doc` | One or comma-separated document keys | Match document membership |
| `author` | One or comma-separated indexed author strings | Exact facet values, not an arbitrary name parser |
| `year` | A 1–4 digit year or inclusive `first-last` range | Filter source publication year; first must not exceed last |
| `kind` | One or comma-separated kind values | Match node kinds; see [Node Metadata Reference](Node-Metadata-Reference) |
| `headline` | `in-progress`, `statement-complete`, `proof-complete`, `error`, or comma-separated choices | Match derived headline status |
| `status` | Detailed status or comma-separated choices | Match e.g. `proved`, `stated`, `proved-modulo-citations` |
| `tags` | One or comma-separated tag IDs | Resolve merged aliases and include descendants of selected tags |
| `concepts` | One or comma-separated concept IDs | Resolve merged aliases and match concept membership |
| `fidelity` | Fidelity value or comma-separated choices | Match fidelity classification, separately from proof status |
| `mathlib` | `yes` or `no` | Match presence/absence of recorded Mathlib association |
| `aux` | `yes` or `no` | Match auxiliary-node flag; not a graph-contraction toggle |
| `deps` | A valid dotted node ID | Restrict results to the bounded dependency neighborhood, excluding the origin |
| `dir` | `down` by default; `up` or `down` | Dependency-search direction; default differs from `/neighbors` |
| `depth` | Integer 1–3, default 1 | Dependency-search depth |
| `sort` | `relevance` (default), `id`, `year`, `year-desc` | Stable result ordering |
| `page` | Integer 1–1,000,000, default 1 | One-based page number; fixed page size is 30 |

Text/facet/dependency fields are limited to 2,048 characters. There is no `limit`, `offset`, `page_size`, cursor, or arbitrary SQL/FTS parameter. Unknown parameters are 400. Facet values are matched as data: an unknown tag, kind, or other unrecognized value can simply yield no matches rather than an enum-validation error. Do not expect every impossible value to produce 400.

Within a comma-separated facet, choices are ORed; different dimensions are combined with AND. Avoid inserting unintended whitespace around facet IDs. The server does not interpret `aux=true` as `aux=yes`.

### Text and identifier matching

Ordinary text is normalized for FTS5 matching, combined with prefix and bounded vocabulary expansion. Words are ANDed; each word may match its allowed alternatives. General text processing uses at most the first 32 terms. This is not an interface for raw SQL or arbitrary FTS operator syntax.

Structured node/local/Lean identifiers are matched as complete tokens. For example, `Thm_1` does not intentionally broaden to `Thm_10`. Identifier matching is case-folded. Mathematical prose and tag/concept names are indexed alongside titles, labels, declarations, document titles, and authors.

Results with the same principal sort key use stable year/ID tie breakers. `relevance` uses the text score when applicable; it does not imply a mathematical ranking of importance.

### Examples

```sh
# Text plus document filter:
curl --get -fsS http://127.0.0.1:8787/api/search \
  --data-urlencode 'q=cohomology' \
  --data-urlencode 'doc=Hochschild1945'

# Exact local identifier:
curl --get -fsS http://127.0.0.1:8787/api/search \
  --data-urlencode 'q=Thm_1'

# Multiple statuses and an inclusive year range:
curl --get -fsS http://127.0.0.1:8787/api/search \
  --data-urlencode 'status=proved,proved-modulo-citations' \
  --data-urlencode 'year=1900-1950' \
  --data-urlencode 'aux=no' \
  --data-urlencode 'sort=year'

# Dependents of a definition, up to three steps:
curl --get -fsS http://127.0.0.1:8787/api/search \
  --data-urlencode 'deps=Fixture2000.Def_1' \
  --data-urlencode 'dir=down' \
  --data-urlencode 'depth=3'
```

### Response envelope

| Field | Type | Meaning |
| --- | --- | --- |
| `records` | Array of `SearchRecord` | Current page of public search projections |
| `total` | Integer | Number matching after the bounded graph filter, if supplied |
| `page` | Integer | Requested page |
| `page_size` | Integer | Always 30 in this implementation |
| `facets` | Object mapping facet names to value/count objects | Counts computed after text/facet matching but **before** the capped dependency filter |
| `truncated` | Boolean | Whether dependency traversal excluded reachable results because of its cap |

A valid request beyond the final page returns an empty `records` array, not a 404. Facet counts may exceed the graph-filtered `total`; this is intentional parity with the static search worker. A truncated dependency search does not represent an exhaustive neighborhood. The origin itself is excluded from dependency search results.

Search records include fields such as identity, document/source information, title/label, statement/description text, declaration names, status/fidelity, tag/concept IDs and flags. Their exhaustive contract is `site/search.schema.json`, covered by [Schema Field Inventory](Schema-Field-Inventory).

## GET /api/taxonomy

```sh
curl -fsS http://127.0.0.1:8787/api/taxonomy
```

Returns `tags`, `concepts`, and `relations` from the snapshot. These are the effective public projections, including reviewed/alias information as defined by the taxonomy schema. An API read does not approve an unreviewed relation. See [Taxonomy and Evolution](Taxonomy-and-Evolution) for proposal, review, rejection, alias, and stale-summary semantics.

## GET /api/global-graph

```sh
curl -fsS http://127.0.0.1:8787/api/global-graph
```

Returns document records, aggregated `document_edges`, and concept lanes/records. This is the graph of literature and conceptual relationships, not the same payload as an individual node dependency DAG. Consult `site/global-graph.schema.json` for evidence, relation, and count fields.

## GET /api/global-dag

```sh
curl -fsS 'http://127.0.0.1:8787/api/global-dag?from=1900&to=1950'
```

Both `from` and `to` are required integer query parameters. The range is inclusive. The implementation loads overlapping manifest-listed shards, merges nodes by ID, retains nodes in the requested year range, and retains edges only when both endpoints remain. Returned fields are `range`, `nodes`, and `edges`.

The range need not exactly equal a decade shard boundary. `from > to` gives 400. Missing or non-integer parameters give 422. An empty range result is a valid response, not evidence of a missing endpoint.

## GET /api/evolution/{concept}

```sh
curl -i http://127.0.0.1:8787/api/evolution/chain-complex
```

Returns the public evolution record when a generated record exists. A concept can exist in the vocabulary without a published summary; that is a normal 404 case. Invalid concept-ID syntax is also 404. Read version/provenance/review/staleness information rather than treating the presence of a generated summary as acceptance of its mathematical claims.

## GET /api/health

```sh
curl -fsS http://127.0.0.1:8787/api/health
```

Returns the generated data-health resource, including `markdown_findings` and `per_doc` diagnostics. Aggregate counts also appear in the manifest. This endpoint reports the snapshot's semantic/presentation diagnostics; it does not measure live CPU, storage, authentication, or an agent's process state.

## GET /data/{resource}

Download links and optional prerender resources share the API service's origin. Request paths listed by the manifest, for example:

```sh
curl -fsS http://127.0.0.1:8787/data/manifest.json
curl -fsS http://127.0.0.1:8787/data/nodes/Fixture2000/Thm_1.json
```

The database can reconstruct document/search/node resources or return stored resources. If a resource is absent from SQLite, the service may serve an existing contained file beneath the configured static `data/` directory. Path traversal and symlink escape are rejected. An absent resource is 404.

This fallback makes it important to keep the database and static data directory from the intended same snapshot. The endpoint is not permission to request arbitrary repository or private-source paths.

## Errors and status codes

| Status | Typical cause | Shape |
| --- | --- | --- |
| 200 | Successful read | The endpoint's JSON contract, or a public static file |
| 304 | Exact manifest ETag revalidation | Empty body |
| 400 | Semantic/query validation failure: unknown search key, invalid `aux`, repeated search key, invalid direction, reversed range | `{"detail":"explanation"}` |
| 404 | Missing document/node/chapter/resource/summary, invalid path identifier, pruned unresolved ID | `{"detail":"explanation"}` |
| 422 | FastAPI parameter parsing/bounds failure, e.g. neighbors depth 4 or missing global-DAG `from` | `{"detail":[...]}` with field-level validation errors |
| 405 | Unsupported method on a registered route | Framework error response |

The API does not use the CLI's `{command, ok, findings, summary, data}` envelope. Do not run a CLI-response parser over HTTP results. Framework/network failures outside these validation paths are possible; clients must handle non-JSON error pages and unreachable services as transport errors.

Examples checked against the actual service:

```text
/api/search?q=x&q=y                         -> 400
/api/search?limit=10                        -> 400
/api/search?aux=true                        -> 400
/api/search?depth=4                         -> 400
/api/nodes/Fixture2000/Thm_1/neighbors?depth=4 -> 422
/api/documents/Fixture2000?chapter=missing   -> 404
/api/global-dag?from=2001&to=2000            -> 400
```

## CORS, caching, and clients

CORS allows browser origins on HTTP/HTTPS `localhost`, `127.0.0.1`, and `[::1]` with optional ports. It exposes `ETag` and `X-Homalg-Truncated`; allowed application requests are GET. CORS does not authenticate callers or prevent a non-browser client from contacting an exposed listener.

The frontend's `ApiSource` appends `/api` to its configured base, validates manifest schema version, and maps HTTP 404 to a missing-data error. It attaches truncation metadata to neighbor arrays from the response header. Its search URL keys match the table above. Other clients should implement equivalent schema/version and truncation checks.

`/openapi.json` describes route names and declaratively typed parameters. The dynamically parsed search parameters and some JSON response schemas are not exhaustively modeled there. Use this reference and the checked-in JSON schemas for complete client contracts. Automatic client generation alone is not a substitute for those constraints.

## Verify an integration without a model or private source

The repository includes static/API parity tests and an actual SQLite/FastAPI fixture database path:

```sh
uv run --project tools --locked --all-extras homalg build-db \
  --data site/fixtures/data --out build/fixture-api.sqlite
uv run --project tools --locked --extra serve homalg serve \
  --static site/dist --db build/fixture-api.sqlite --port 8787
```

The static directory must exist; build the frontend first. Query fixture IDs against this database. Do not expect Hochschild1945 to exist in a fixture-only snapshot. Integration tests live in `tools/tests/test_localdb.py` and `site/e2e/api.spec.ts`.

## Sources

[HTTP handlers](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/localserve.py), [database/search implementation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/localdb.py), [frontend API adapter](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/site/src/data/api.ts), [shared frontend interface](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/site/src/data/source.ts), [API tests](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/tests/test_localdb.py).
