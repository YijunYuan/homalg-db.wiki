# CLI: Pipeline

Verified against [source revision 553c318](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli.py). Back to [CLI Reference](CLI-Reference).

Parsing, compiled evidence, indexing, static data and local serving. Follow [Installation and Quick Start](Installation-and-Quick-Start), [Document and Data Contracts](Document-and-Data-Contracts), and [Local Deployment](Local-Deployment) for setup and file schemas.

**Reading the tables:** required means required by Click. Additional semantic requirements are described in each command. “Omitted” means no CLI value; runtime defaults are documented in prose. Every command also supports the three common options shown in its table. See [reporting and exit codes](CLI-Reference#reporting-and-exit-codes).

**Examples:** examples ending in `--help` deliberately print usage without carrying out the illustrated mutation. Remove it only when the stated preconditions hold and the effects are intended. Uppercase identities/session/commit placeholders must be replaced with real values; Example2026 is an illustrative document, not promised fixture data.

## Commands

- [homalg build-db](#homalg-build-db)
- [homalg export-lean](#homalg-export-lean)
- [homalg extract](#homalg-extract)
- [homalg gen-roots](#homalg-gen-roots)
- [homalg index](#homalg-index)
- [homalg serve](#homalg-serve)
- [homalg site-data](#homalg-site-data)
- [homalg validate](#homalg-validate)

## homalg build-db

**Effects:** Atomic local SQLite snapshot creation.

```text
Usage: homalg build-db [OPTIONS]
```

Build an SQLite/FTS5 public database from --from (default build/index.json). --data instead preserves a generated static-data snapshot, including prerendered content; it takes precedence over the index source. --out defaults to build/homalg.sqlite. Paths resolve under repo. This command does not start a service or publish data; see [HTTP API Reference](HTTP-API-Reference) for the resulting service contract.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--out` | file | no | `build/homalg.sqlite` | no | Output destination; exact file/directory role and path base are described above. |
| `--from` | file | no | `build/index.json` | no | Input generated index JSON; relative to repository. |
| `--data` | directory | no | omitted | no | Read an existing generated public-data directory instead of the index source. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg build-db --data site/public/data --out build/manual-preview.sqlite --json
```

**Result data:** file, documents, nodes and bytes.

**Common errors:** Invalid/missing index or static manifest, incomplete snapshot, schema or SQLite/FTS failure.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_serve.py#L12), [localdb.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/localdb.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg build-db [OPTIONS]

  Atomically create a SQLite/FTS5 snapshot from generated public data.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --out FILE
  --from FILE
  --data DIRECTORY  Preserve a prerendered static data snapshot instead of
                    reading index.json.
  --help            Show this message and exit.
```

</details>


## homalg export-lean

**Effects:** Lean build and local generated-file mutation.

```text
Usage: homalg export-lean [OPTIONS]
```

Build modules, run the Lean exporter and merge local derived facts into literature/KEY/nodes.json. Outputs include declaration/type/meaning hashes, actual dependencies and axiom evidence. The exporter checks for source edits concurrent with export. Supported builds share the workspace lock.

Choose --doc KEY or --all; omitting both also selects every document. Combining them is rejected. A single-document export preserves cross-document dependency identities. Raw output defaults to build/lean-export.json or build/lean-export-KEY.json; --out overrides it, relative to repo. This operation writes build artifacts and derived records.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--doc` | text | no | omitted | no | Select a registered document. Repeat only where the Repeat column says yes. |
| `--all` | flag | no | `false` | no | Select all eligible records; see mutually exclusive selector rules. |
| `--out` | file | no | omitted | no | Output destination; exact file/directory role and path base are described above. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg export-lean --doc Hochschild1945 --out build/hochschild-export.json --json
```

**Result data:** modules and declarations counts; the raw payload is in the output file.

**Common errors:** Conflicting selectors, missing toolchain, failed compilation, invalid export or concurrent source edit; external tool failure exits 3.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_pipeline.py#L15), [leanexport.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/leanexport.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg export-lean [OPTIONS]

  Build all selected modules, export JSON, and merge local derived records.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --doc TEXT        Export one document and preserve cross-document dependency
                    identities.
  --all             Export every registered document.
  --out FILE        Raw export destination.
  --help            Show this message and exit.
```

</details>


## homalg extract

**Effects:** Local generated-file mutation.

```text
Usage: homalg extract [OPTIONS]
```

Parse all selected documents before publishing any output. Read flat HomAlg/KEY/*.lean files and write deterministic literature/KEY/nodes.json. Authored fields refresh; existing derived data is preserved without certifying freshness. Run export-lean to recompute compiled evidence. Repeated --doc selects documents; omission selects all. Preflight prevents writes on parser failure, but is not a blanket filesystem transaction.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--doc` | text | no | `empty list` | yes | Select a registered document. Repeat only where the Repeat column says yes. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg extract --doc Hochschild1945 --json
```

**Result data:** files: generated repository-relative JSON paths.

**Common errors:** Malformed headers, unknown document, invalid metadata or unwritable destination.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli.py#L238), [extract.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/extract.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg extract [OPTIONS]

  Regenerate authored nodes.json records, retaining existing derived data.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --doc TEXT        Extract only this document (repeatable).
  --help            Show this message and exit.
```

</details>


## homalg gen-roots

**Effects:** Local generation; removes stale generated roots.

```text
Usage: homalg gen-roots [OPTIONS]
```

Generate HomAlg.lean and document root modules from registered nodes, optionally selecting repeated --doc values. Root files are generated artifacts; stale document roots identified by the implementation are deleted. Do not place handwritten code in them.

--out writes a mirrored directory. Unlike most output arguments, this path is used directly relative to the invocation directory, not automatically prefixed by --repo. The result lists generated files, not every deletion.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--doc` | text | no | `empty list` | yes | Select a registered document. Repeat only where the Repeat column says yes. |
| `--out` | directory | no | omitted | no | Mirrored root directory, relative to invocation directory (not automatically --repo). |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg gen-roots --out /tmp/homalg-roots-preview --json
```

**Result data:** files: sorted generated relative paths.

**Common errors:** Unknown document, invalid source inputs or destination permissions.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli.py#L256), [roots.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/roots.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg gen-roots [OPTIONS]

  Generate the library root and document roots from the registered nodes.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --doc TEXT        Regenerate only this document root.
  --out DIRECTORY   Write to a mirrored directory instead of the checkout.
  --help            Show this message and exit.
```

</details>


## homalg index

**Effects:** Local output mutation; network reads unless --offline.

```text
Usage: homalg index [OPTIONS]
```

Join fresh exported records, documents, taxonomy, relations, claims and retired IDs into the global dependency database. The index computes global/transitive status; prose is not proof evidence. Refresh stale compiled records first.

--docs accepts one comma-separated subset, unlike repeated --doc elsewhere; include dependency documents. --offline omits live GitHub PR lookup while retaining local claim/status history. --commit and --repo-url control revision-bound source links, otherwise discovered from CI/Git. --now fixes claim evaluation time. Relative --out is rooted at the repository.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--docs` | text | no | `empty string` | no | Comma-separated document subset; include required dependency documents. |
| `--commit` | text | no | omitted | no | Revision used for source links, overriding automatic discovery. |
| `--repo-url` | text | no | omitted | no | HTTPS source-repository URL for generated links. |
| `--offline` | flag | no | `false` | no | Omit live GitHub PR lookup. |
| `--now` | text | no | omitted | no | Evaluation timestamp with an explicit timezone (for example 2026-11-04T00:00:00Z); otherwise current time. |
| `--out` | file | no | `build/index.json` | no | Output destination; exact file/directory role and path base are described above. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg index --offline --out build/index.json --json
```

**Result data:** file, nodes, edges.

**Common errors:** Stale/missing exports, unresolved references, invalid relations/schema, missing link identity or live GitHub lookup failures.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_pipeline.py#L44), [index.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/index.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg index [OPTIONS]

  Join fresh exports and metadata into the global dependency database.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --docs TEXT       Comma-separated document subset (include dependency
                    documents).
  --commit TEXT     Revision for links, overriding CI/Git discovery.
  --repo-url TEXT   Repository HTTPS URL.
  --offline         Skip live GitHub PR lookup; PR links are omitted.
  --now TEXT        RFC 3339 evaluation time for deterministic claim status.
  --out FILE
  --help            Show this message and exit.
```

</details>


## homalg serve

**Effects:** Long-running local HTTP listener.

```text
Usage: homalg serve [OPTIONS]
```

Serve a prebuilt frontend from required --static. Add --db to enable the immutable local database API. Install the serve extra. Host defaults to loopback 127.0.0.1 and port 8787; changing --host changes who can connect. Static/database paths resolve under repo.

--json is intentionally rejected: a long-running server has no one-shot success envelope. Uvicorn logs while running until stopped. Build the frontend/database before starting. This service exposes public read endpoints, not an authored-data editing API. See [Local Deployment](Local-Deployment).

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--static` | directory | yes | — | no | Required built frontend directory, relative to repository. |
| `--db` | file | no | omitted | no | Optional SQLite snapshot enabling local API endpoints. |
| `--host` | text | no | `127.0.0.1` | no | HTTP listening interface; loopback by default. |
| `--port` | integer >= 1 <= 65535 | no | `8787` | no | TCP listening port. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg serve --static site/dist --db build/homalg.sqlite --host 127.0.0.1 --port 8787
```

**Result data:** HTTP listener and service logs; no normal success report.

**Common errors:** Missing serve extra/static directory/database, occupied socket, invalid port, or --json usage error.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_serve.py#L39), [localserve.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/localserve.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg serve [OPTIONS]

  Host the built frontend, optionally with the local database API.

Options:
  --repo DIRECTORY      Checkout root; by default search upward from the working
                        directory.
  --json                Write a machine-readable JSON report.
  --strict              Fail on warnings as well as errors.
  --static DIRECTORY    [required]
  --db FILE
  --host TEXT           Listening interface; loopback by default.
  --port INTEGER RANGE  [1<=x<=65535]
  --help                Show this message and exit.
```

</details>


## homalg site-data

**Effects:** Local data generation; --dist only checks existing output.

```text
Usage: homalg site-data [OPTIONS]
```

Read an index and produce public manifest, document/node files and optional preprocessing assets. Normal preprocessing invokes installed Node tools for Markdown/KaTeX, Shiki, MiniSearch and ELK. It does not deploy the site.

--no-prerender omits those preprocessors. --check-budgets enforces actual output byte limits. --pages-base controls generated public-link paths; the frontend's relative asset base is a separate build setting.

--dist switches to checking an existing built distribution: no index read or data generation, and budget checks run regardless of --check-budgets. Relative --from, --out and --dist paths resolve under repo.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--from` | file | no | `build/index.json` | no | Input generated index JSON; relative to repository. |
| `--out` | directory | no | `site/public/data` | no | Output destination; exact file/directory role and path base are described above. |
| `--pages-base` | text | no | `/` | no | Public base URL path for generated links. |
| `--no-prerender` | flag | no | `false` | no | Skip Markdown/highlighting/search/layout preprocessing. |
| `--check-budgets` | flag | no | `false` | no | Fail when actual generated outputs exceed byte limits. |
| `--dist` | directory | no | omitted | no | Check only an existing built distribution directory. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg site-data --from build/index.json --out build/manual-data-preview --no-prerender --json
homalg site-data --dist site/dist --json
```

**Result data:** Generation: directory, documents, prerender, budgets_ok. --dist: directory plus site-budget findings.

**Common errors:** Missing/invalid index, missing Node dependencies, invalid generated schema or exceeded byte budgets.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_pipeline.py#L86), [sitedata.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/sitedata.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg site-data [OPTIONS]

  Generate schema-checked static data and optional pre-rendered assets.

Options:
  --repo DIRECTORY   Checkout root; by default search upward from the working
                     directory.
  --json             Write a machine-readable JSON report.
  --strict           Fail on warnings as well as errors.
  --from FILE
  --out DIRECTORY
  --pages-base TEXT  Static site's base URL path.
  --no-prerender     Skip Shiki, MiniSearch, ELK and Markdown preprocessing.
  --check-budgets    Fail if actual output exceeds byte budgets.
  --dist DIRECTORY   Only check an existing built site.
  --help             Show this message and exit.
```

</details>


## homalg validate

**Effects:** Validation; can compile and write build artifacts.

```text
Usage: homalg validate [OPTIONS]
```

Run registered rules against headers, document metadata, taxonomy, generated records, compiled facts and available PR/private/prerender context. The CLI defaults to full validation: omit --fast to permit compilation. It computes expected records without repairing committed nodes.json, but can write build/validation-export.json and Lean artifacts.

Repeated --doc narrows documents; omission covers all. --changed compares the merge base of --pr-base (otherwise origin/main) with --pr-head (otherwise HEAD); without explicit head it includes working-tree/untracked changes. Pure document changes narrow scope; shared changes can affect the full graph. --pr-base and --pr-author must appear together for PR context.

Each --as belongs to the immediately preceding unaliased --file. File mode checks a restricted source-rule set, does not compile the temporary source, and rejects --doc/--changed/PR selectors. An outside file needs a logical HomAlg/KEY/LOCAL.lean alias. --only accepts repeated or comma-separated exact IDs; owner-approval is explicit-only.

--no-build requires --export and skips lean-build/nodes-json-fresh claims. An export supplies compiled context even with --fast. Missing context is listed under summary.skipped; success does not mean skipped checks passed. --export is a filesystem path relative to the invocation directory, not automatically to --repo.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--doc` | text | no | `empty list` | yes | Select a registered document. Repeat only where the Repeat column says yes. |
| `--fast` | flag | no | `false` | no | Use the command-specific reduced/source-only mode described above; validate with --export can still use supplied compiled facts. |
| `--changed` | flag | no | `false` | no | Validate changed scope relative to the chosen/default Git merge base. |
| `--file` | file | no | `empty list` | yes | Temporary or repository source file. Repeat to check several files; optionally pair each with its own --as. |
| `--as` | text | no | `empty list` | yes | Logical HomAlg/KEY/LOCAL.lean path for the immediately preceding --file. |
| `--pr-base` | text | no | omitted | no | Git base revision used to determine the PR merge base and changed paths. |
| `--pr-author` | text | no | omitted | no | Actual PR author login supplied by the trusted caller. |
| `--pr-labels` | text | no | `empty string` | no | Comma-separated PR label names; default empty. |
| `--pr-created-at` | text | no | omitted | no | PR creation timestamp for time-sensitive claim/race checks. |
| `--pr-number` | integer | no | omitted | no | GitHub PR number for checks requiring remote PR context. |
| `--pr-head` | text | no | omitted | no | Git head revision; omitted validate uses HEAD plus working-tree/untracked context as described above. |
| `--only` | text | no | `empty list` | yes | Requested rule IDs. May repeat and/or contain commas. |
| `--now` | text | no | omitted | no | Evaluation timestamp with an explicit timezone (for example 2026-11-04T00:00:00Z); otherwise current time. |
| `--no-build` | flag | no | `false` | no | Require supplied --export; omit build and generated-record freshness claims. |
| `--export` | file (must exist) | no | omitted | no | Existing raw Lean-export JSON input; relative to invocation directory. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg validate --doc Hochschild1945 --fast --json
homalg validate --file /tmp/Thm_1.lean --as HomAlg/Hochschild1945/Thm_1.lean --json
homalg validate --no-build --export build/validation-export.json --json
```

**Result data:** data.documents and data.nodes; findings/skipped rules are in the common envelope.

**Common errors:** Unknown rule, mismatched PR base/author, absent export, invalid logical path, unresolved Git base, schema or Lean errors. Findings fail with 1; configuration usually 2; external build failures 3.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli.py#L158), [validate.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/validate.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg validate [OPTIONS]

  Check authored inputs, compiled facts, review evidence and available PR
  context.

Options:
  --repo DIRECTORY      Checkout root; by default search upward from the working
                        directory.
  --json                Write a machine-readable JSON report.
  --strict              Fail on warnings as well as errors.
  --doc TEXT            Validate only this document (repeatable).
  --fast                Skip the Lean build.
  --changed
  --file FILE
  --as TEXT             Logical repository path for the preceding file.
  --pr-base TEXT
  --pr-author TEXT
  --pr-labels TEXT
  --pr-created-at TEXT
  --pr-number INTEGER
  --pr-head TEXT
  --only TEXT           Rule ids; repeat or separate with commas.
  --now TEXT
  --no-build
  --export FILE
  --help                Show this message and exit.
```

</details>
