# Local Deployment

HomAlgDB supports a static website and a read-only local SQLite API. The frontend uses the same public record contracts in both modes. This chapter covers installation layouts, data generation, serving, data-source selection, snapshot updates, and operational limits. Start with [Installation and Quick Start](Installation-and-Quick-Start) if the toolchain is not installed.

## Deployment modes

| Mode | Data source | Suitable use | Process |
| --- | --- | --- | --- |
| Vite development | Generated public JSON, otherwise committed fixtures | Frontend development | `npm run dev --prefix site` |
| Vite preview | Built frontend plus the same fixture fallback when applicable | Inspect a build locally | `npm run preview --prefix site` |
| Static HTTP | `site/dist/data` JSON | Small/medium complete snapshots; portable hosting | Any HTTP static server |
| HomAlg static service | `site/dist/data` JSON | Static hosting through the project CLI | `homalg serve --static site/dist` |
| HomAlg API service | SQLite snapshot plus built frontend/static resources | Larger datasets, indexed search, chapter-scoped browsing | Add `--db PATH` and open `?source=api` |

A static site is still served over HTTP. `file://.../index.html` cannot correctly load module scripts, workers, and data requests.

## Generate a full local dataset from source

In an idle development checkout with the pinned Lean toolchain and caches available:

```sh
make setup
lake exe cache get
make data
make site
```

Outputs include:

| Path | Meaning | Version control |
| --- | --- | --- |
| `HomAlg.lean`, `HomAlg/<DocKey>.lean` | Generated import roots | Tracked; inspect intentional changes |
| `literature/<DocKey>/nodes.json` | Authored and compiled document-local records | Tracked; do not hand-edit generated facts |
| `build/index.json` | Joined global index | Ignored generated output |
| `site/public/data/` | Public static data before frontend build | Ignored generated output |
| `site/dist/` | Deployable application and copied data | Ignored generated output |
| `build/homalg.sqlite` | Optional SQLite projection | Ignored generated output |

The pipeline may surface missing private-source or PR context separately from public compiled checks. Read the reported skipped coverage. Do not invent private review records to make a local public-only build appear more thoroughly verified.

## Static serving

The project server requires the `serve` extra:

```sh
uv run --project tools --locked --extra serve homalg serve \
  --static site/dist --host 127.0.0.1 --port 8787
```

Open:

```text
http://127.0.0.1:8787/
http://127.0.0.1:8787/#/doc/Hochschild1945
```

Alternatively, a simple static server is sufficient:

```sh
python3 -m http.server 8080 --bind 127.0.0.1 --directory site/dist
```

Open `http://127.0.0.1:8080/`. The Python standard-library server does not add `/api` endpoints. Likewise, `homalg serve` without `--db` does not silently emulate the API.

The frontend uses Vite `base: './'` and hash routes. A complete build can therefore be hosted at a site root or a project subdirectory such as `/homalg-db/`, provided the asset/data directory structure remains intact. No server-side rewrite for every node route is needed because the application route follows `#`.

## Use an existing public data release

The repository publishes dated **data** releases. These contain public data and license files, not a complete already-built frontend. Choose the release deliberately:

```sh
gh release list --repo YijunYuan/homalg-db
# Replace the date with the release you selected:
gh release download data-YYYY-MM-DD --repo YijunYuan/homalg-db \
  --pattern 'data-*.tar.gz' --dir build/downloads
```

Inspect the archive contents before extraction, then extract into a new staging directory. In a fresh clone, copy the release's `data/` directory contents into `site/public/data/`, install the locked frontend packages, and build the interface. Retain `LICENSE`, `LICENSE-DATA`, and `NOTICE` with redistributed data. Inspect the release's manifest commit/schema version; a snapshot is not necessarily the latest source checkout.

Do not overwrite an unrelated dataset blindly or combine manifest files from one release with shards from another. For exact retention of its prerendered layout and highlighted Lean, build SQLite from that data directory, rather than regenerating it from another index.

## Add SQLite-backed API mode

Install optional service dependencies, then choose one database input:

```sh
# Uses build/index.json by default:
uv run --project tools --locked homalg build-db

# Recommended when preserving an already generated static snapshot:
uv run --project tools --locked homalg build-db \
  --data site/dist/data --out build/homalg.sqlite

# Explicit alternate index and database locations:
uv run --project tools --locked homalg build-db \
  --from build/index.json --out build/alternate.sqlite
```

`--data` takes precedence over the index input and preserves prerendered layout and highlighted Lean fields from that snapshot. Serialized `search-index.*` resources are not stored as database resources; when needed, the service can serve them from the matched static data directory. The index-input path validates the complete index schema. The static-data input path checks the supported manifest schema version; it does not replace a full validation of every supplied artifact. Database creation writes a temporary sibling database and replaces the destination atomically only after successful construction. It uses SQLite FTS5, indexed facets, stored static-equivalent resources, and bounded graph traversal.

Start the combined frontend/API service:

```sh
uv run --project tools --locked --extra serve homalg serve \
  --static site/dist --db build/homalg.sqlite \
  --host 127.0.0.1 --port 8787
```

**Select API mode explicitly in the browser:**

```text
http://127.0.0.1:8787/?source=api
http://127.0.0.1:8787/?source=api#/doc/Hochschild1945
```

Supplying `--db` exposes the API, but does not change the frontend's default data source. Without `?source=api` or the corresponding build setting, the frontend continues to use static JSON.

## Develop the frontend against the service

In one terminal, run the API service above. In another:

```sh
npm run dev --prefix site
```

Open the Vite URL with data-source options **before** the hash:

```text
http://127.0.0.1:5173/?source=api&api=http://127.0.0.1:8787#/doc/Hochschild1945
```

The runtime/build selection order is:

| Setting | Precedence |
| --- | --- |
| Data source | URL `source`, then `VITE_DATA_SOURCE`; only the literal `api` selects API mode |
| API origin/base | URL `api`, then `VITE_API_URL`, then the browser's current origin |
| Static data base | Relative to the served application directory |

The API base should be the service origin/base, **without a trailing `/api`**, because the adapter appends `/api/...` itself. The source-selector query and the application's route/search query are different. For example, `?source=api` goes before `#`; graph tab selection can be `#/doc/Hochschild1945?view=blueprint` after it.

For a build that defaults to API mode, set `VITE_DATA_SOURCE=api` and, when necessary, `VITE_API_URL` in the build environment before running the Vite build. These variables become public frontend configuration. They must not contain secrets. Runtime URL values override them.

## Verify the running service

```sh
curl -fsS http://127.0.0.1:8787/api/manifest
curl -fsS 'http://127.0.0.1:8787/api/documents/Hochschild1945?chapter='
curl -fsS 'http://127.0.0.1:8787/api/search?q=cohomology'
curl -fsS http://127.0.0.1:8787/api/health
```

Check the manifest commit and document list, a known node's details, search results, the browser's displayed data source, and developer-console/network errors. A 200 response from `/` alone proves neither a populated dataset nor correct API-mode selection. `/api/health` is the snapshot's data-health report, not a resource or process-health monitor.

The complete endpoint and parameter contract is in [HTTP API Reference](HTTP-API-Reference). FastAPI serves `/openapi.json`, but interactive Swagger/ReDoc pages are disabled. Several response contracts are supplied by the repository JSON schemas rather than rich OpenAPI response models.

## Updating a local snapshot

1. Stop or finish active formalization work according to its ownership/build-lock rules.
2. Fetch/synchronize source through the appropriate development or contribution workflow.
3. Regenerate the public data and frontend, or stage a chosen release snapshot.
4. Rebuild the SQLite database from that same dataset if using API mode.
5. Restart the local service so the intended snapshot transition is explicit.
6. Reload the browser and verify manifest commit, node counts, and a representative search/detail route.

The API opens short-lived read-only connections to the database. Atomic replacement prevents readers from seeing a half-written database, but a restart still gives a clear operational boundary for open browser sessions. The frontend keys data by manifest commit/content hashes and can recover once from a replaced content-addressed resource. Do not depend on a running browser to reconcile arbitrarily mixed generations of static and database files.

Back up the old database and built directory when rollback matters. To roll back a local service, restore a matched pair of frontend/data or a known compatible frontend plus its complete snapshot, restart, and verify the manifest. Do not roll back the authoritative source repository by deleting generated status or review evidence.

## Network exposure and authentication

The service binds to `127.0.0.1` by default. `--host 0.0.0.0` exposes the listener on available interfaces; it does not enable authentication, TLS, per-user permissions, or a write API. This implementation is a read-only data service, not a multi-user administration backend.

CORS permits loopback HTTP/HTTPS origins (`localhost`, `127.0.0.1`, `[::1]`, with optional ports). It exposes `ETag` and `X-Homalg-Truncated`. CORS is a browser access policy, not authentication or a firewall. A remote-browser frontend on another origin is not automatically supported merely by changing `--host`.

If deploying beyond a trusted local environment, configure network access, TLS, and any authentication in appropriate external infrastructure. Do not serve the repository root or private reference directories. `--static` should identify the public built site. The implemented data route enforces containment when serving fallback files.

## Large datasets and performance

API mode avoids loading all records into browser search memory. For documents above 5,000 nodes, the frontend requests chapter metadata first and fetches the selected chapter. Chapter responses include dependency references outside that chapter so graph connections remain interpretable.

Search pages contain 30 records. Dependency queries have depth 1–3 and at most 500 visited nodes including the origin. A truncated response is explicit. Above 20,000 explicitly visible graph nodes, the frontend uses the compact WebGL overview where available; the accessible list remains an alternative.

Recorded 100,000-node local measurements showed sub-200 ms search and sub-second chapter requests. These were warm measurements on a specific machine, not universal performance guarantees. Reproduce with:

```sh
uv run --project tools --locked --all-extras pytest tools/tests/test_localdb.py
HOMALG_BENCHMARK=1 uv run --project tools --locked --all-extras \
  pytest tools/tests/test_localdb_benchmark.py -q -s
```

The benchmark creates synthetic data. Review disk and memory capacity before using large benchmark fixtures. SQLite database schema version is currently 1; an incompatible version is rejected and should be rebuilt from a compatible public snapshot.

## Sources

[Local service](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/localserve.py), [database implementation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/localdb.py), [CLI registration](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_serve.py), [frontend data selection](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/site/src/data/loaders.ts), [Vite fixture behavior](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/site/vite.config.ts).
