# Troubleshooting

Start with the smallest observation that distinguishes the failure: the installed source revision, exact command, exit code, current Git state, and the relevant finding or browser response. Recovery should preserve authored work and evidence. Reinstalling everything, deleting an engine ledger, or overwriting review hashes usually destroys the information needed to diagnose the problem.

The examples below assume the installed environment from [Installation and Quick Start](Installation-and-Quick-Start). Replace illustrative document, task and run IDs with real records. Commands that publish or change state are explicitly identified.

## Collect a useful first report

From the checkout root:

```sh
git status --short --branch
git rev-parse HEAD
homalg --version
horizon --version
homalg doctor --json
homalg validate --fast --json
```

Horizon is required only for engine-dependent operations; an absent Horizon executable does not prevent a frontend-only fixture preview. Read `findings`, `summary.skipped`, and command-specific `data` along with `ok`. Fast validation omits compiled checks. A zero exit status can also mean a documented no-op.

For a browser issue, record the URL, viewport size, selected chapter/filter, About build commit, manifest response and first relevant console/network error. Sanitize diagnostics before sharing them; see [Security and Privacy](Security-and-Privacy).

## Installation and tool versions

| Symptom | Check | Recovery |
| --- | --- | --- |
| `homalg: command not found` | Was `tools` synchronized, and is its environment on PATH? | Run `uv sync --project tools --locked --all-extras`, then use `uv run --project tools homalg ...` or add `tools/.venv/bin` as shown in the installation guide. |
| `No such option: --repo` at the root | Option placement | Use `homalg validate --repo PATH --json`, not `homalg --repo PATH validate`. Common options belong on a command or supported group. |
| Wrong Python or unavailable optional module | `python --version`, installed extras | Use Python 3.12 or newer and the locked environment. PDF ingestion needs `ingest`, the API server needs `serve`, and provider execution needs `evolution`. |
| npm engine rejection or Vite startup error | `node --version` | Use a compatible Node release; Node 22.12 or newer in the supported 22+ line is the documented baseline for this lockfile. Install dependencies with `npm ci --prefix site`. |
| `horizon` exists but `doctor` rejects it | `horizon --version`, `horizon-version.txt` | Install the pinned HomAlg fork release. Upstream Archon-Horizon with a similar version is not the integration contract. |
| Lean version/build mismatch | `lean-toolchain`, `lake-manifest.json`, `lake env lean --version` | Use the repository's pinned toolchain and Mathlib revision. Fetch the matching cache with `lake exe cache get`; do not fix a build by silently upgrading the pins. |
| Lean download fails transiently | The download URL/error and available disk/network | Retry the failed download/cache step once connectivity is restored. Distinguish unavailable artifacts from source compilation failures. |
| Generated frontend types differ | Schema edits and generated file diff | Run `npm run generate-types --prefix site`, inspect the result, then rerun its `-- --check` mode. |

A successful `doctor` is a local integration check. It does not establish private GitHub permission, an active model subscription, successful paid API access, every remote policy rule, or the availability of every PDF.

## Private literature and transcription

### The source cannot be found

Check the `document.yaml` source hash and the configured private repository. The URL comes from `HOMALG_LITERATURE_REPO`, then `.homalg/literature-url`. Both are local configuration; do not commit a credential-bearing URL.

`homalg literature sync` clones or updates the private checkout and source links. It is a local/network mutation, not a pure diagnostic. If authentication fails, repair access to the private repository under the intended account. Do not copy the PDF into public Git as a workaround.

For a Git LFS source checkout, verify LFS is installed and that the PDF is the actual binary rather than a small pointer file. From the existing private checkout, `git lfs pull` retrieves authorized LFS objects. A PDF hash mismatch can indicate a pointer, another scan/edition, or changed bytes; compare the intended source before deciding which registration is correct. Do not edit the registered hash just to suppress the mismatch.

### Ingestion produced images but no transcription

This is expected. `homalg ingest-pdf` renders local page images and navigation metadata; it does not perform OCR or certify the mathematics. A transcription agent must read the page images, land its actual text, and an independent session must review the exact landed bytes. See [Authoring and Formalization](Authoring-and-Formalization).

### A reviewed page became transcribed again

`homalg transcription status KEY` checks current bytes and may persist a reopened state. A stale file hash or stale latest review cannot keep changed text approved. Compare the change, correct it if necessary, then obtain a new independent review. Do not restore an old hash without restoring and checking the corresponding bytes.

### A finding fails schema validation

Use finding kinds `sign`, `index`, `relation`, `quantifier`, `omission`, `footnote`, `page-break`, `illegible`, or `other`; severity is `blocker`, `major`, `minor`, or `note`. The current malformed-input hint mentions `error|warning`, which does not match the transcription schema. The [CLI Literature reference](CLI-Literature) documents the actual accepted values.

A page marked `disputed` needs the human resolution path. Ordinary correction/review commands cannot erase an unresolved adjudication boundary.

## Claims, authentication, and collaboration

| Symptom | Meaning / next action |
| --- | --- |
| A claim PR exists, but work is refused | A pending PR is not ownership. Inspect its checks and confirm it merged into current main. |
| A document appears unclaimed locally but claim fails | Claim commands read fresh remote main, current status evidence and pending claims. Fetch/read the actual state rather than trusting an old checkout or website snapshot. |
| Another active holder is recorded | Coordinate with that holder. The CLI does not expose the pure transition function's owner override. Do not hand-edit the holder field. |
| A claim expired | If still eligible and still the recorded holder, explicitly renew through `homalg renew`; otherwise take an available expired claim through `homalg claim`. Activity cannot revive an already expired claim. |
| Renewal did not change chapters | Renewal changes expiry and retains the existing scope/note. It is not a scope-edit operation. |
| Taking another claim exceeds the limit | The current policy counts active plus pending claims, with a maximum of two per holder. Finish/release work or resolve pending claim PRs through the normal workflow. |
| `gh` reads work but publication gets 403 | The active credential may lack write permission even when reads succeed. Inspect authentication/account and repository permissions; do not expose tokens in a report. |
| A claim PR loses a race | The live policy is designed to reject competing claims after main changes. Re-read ownership and choose eligible work; do not bypass the check by editing an unrelated PR. |
| Public status looks stale | Status publication is throttled and separate from merged source. Read its recorded timestamp and action result, and distinguish current ownership from progress freshness. |

A safe preview of a proposed claim is:

```sh
homalg claim Example2000 --days 30 --dry-run --json
```

This still reads remote state. Omitting `--dry-run` publishes a claim PR and enables its normal auto-merge process. [Task Claiming and Collaboration](Task-Claiming-and-Collaboration) explains the complete sequence, renewal, release and handover.

## Engine tasks, scope, and checkpoints

### There is no task-claim command

A merged document claim authorizes document work. A local Horizon task records an assignment/dependency, and a scheduler lease coordinates execution. They are different records. There is no `horizon task claim` command in the supported interface. Inspect `horizon task list`, select the actual task, and use the supported run/scheduler flow in [Agent Workflows](Agent-Workflows).

Generic `horizon task add` does not create the HomAlg stage metadata and scope contract automatically. Use `homalg plan` for the document pipeline, then inspect the resulting tasks before running them.

### A stage cannot finish even though its task says done

Task state is not mathematical evidence. Run `homalg stage-check TASK_ID --json` and inspect the returned requirements; this command may refresh derived/export evidence. Typical missing conditions include reviewed page coverage, source inventory completeness, acyclic declared dependencies, cited statements, current foundation confirmations, first-definition reviews, or current statement locks.

PROOF completion is a settled-work condition. It may include an honestly retained gap with the required distinct documented attempts, or a confirmed source error. It is not a declaration that all source theorems have been proved. Never set a task status or add invented attempt comments to make a gate green.

### The early review gate asks for evidence

At this revision independent agent cross-review is enabled for routine foundations, first definitions, fidelity and explained deviations. A real independent reviewer, matching report provenance, current hashes and all prerequisites are still required. A narrow STMT task may not authorize editing `document.yaml` or a foundation report: arrange the document-level metadata review at its correct scope.

Human intervention remains appropriate for an unresolved mathematical/source dispute, protected human decision, or a sensitive repository approval required by governance. Older prose saying every foundation needs a human is superseded by the enabled tracked policy. See the action matrix in [Human Intervention and Reviews](Human-Intervention-and-Reviews).

### The hook exits 4 with violations

Exit 4 is the scope protocol. Preserve the report and inspect the named paths against the task's original ledger scope and private snapshot. The lifecycle logic may restore or quarantine unauthorized changes. Determine which legitimate work belongs in a separately authorized task; do not repeatedly reapply it to the same forbidden scope or delete the ledger.

Ordinary `after-session` stdout is intentionally silent, even with `--json`. Inspect `hooks.log` and the validation overlays described in [CLI Lifecycle](CLI-Lifecycle). A successful validation result does not guarantee that a deferred network backup/status publication happened.

### Builds wait or report an active run

Inspect `horizon ps --json` and the actual process. Let legitimate builds finish. Stop a known run deliberately only when appropriate; `horizon ps --kill RUN_ID` changes live execution state. Do not delete lock files while a process owns them or manually set `HOMALG_BUILD_LOCK_HELD` to bypass serialization. A lock filename by itself is not proof that a process still owns the operating-system lock.

Human commands require an actual idle interactive terminal and fail closed if inactivity cannot be verified. Resolve the engine state first. A forged TTY, piped `yes`, removed session marker, or hand-edited human record is not a recovery procedure.

## Compilation, fidelity, and metadata

| Symptom | Diagnosis / repair |
| --- | --- |
| Lean compiles, but the node is planned | Check every principal name in `decls` and its export. Missing/empty principal declarations remain planned. Compilation of an unrelated helper is insufficient. |
| Local proved, global pending | Inspect transitive axioms, `blocked_by`, cited nodes and verified dependencies. Repair the actual dependency or preserve the honest boundary. |
| A proof-complete badge still has a citation/axiom | Completion headline and detailed proof category are separate. Read `proved-modulo-citations`, `proved-with-axioms`, and the declaration axiom list. |
| Fidelity review is reopened | Compare current source interface, compiled type and meaning hashes. A dependency meaning change can matter even when type text is unchanged. Obtain a current review; do not paste the old lock. |
| Review rejected after a long export | Another writer may have changed the node/report during export. Coordinate a stable review window, then retry against the current content. |
| Honesty review is required | Structures/classes/instances need explicit scrutiny for hidden assumptions, hollow constructions and circular “proof by field projection.” A successful build is not this review. |
| Dependency mismatch | Compare declared source route with compiled type/value uses. Correct the declaration or add a justified explanation; do not delete source-only dependencies simply to shorten the graph. |
| Unknown tag/concept | Search the current registries and aliases. Use an existing suitable ID or make a justified taxonomy addition in authorized scope. |
| A retired node ID cannot be reused | Retirement/tombstone history preserves public identity. Choose a new valid ID or the recorded surviving target. |
| JSON schema passes but indexing fails on missing metadata | At this revision some optional base-schema fields, notably `decls` and relation `confidence`, are practically required by consumers. Supply explicit schema-valid values; see the metadata contracts. |
| A string section passes schema but scaffold fails | Use the documented section-object form with explicit ID/title. The current scaffold assumes objects although the base schema also permits strings. |

After a toolchain update, a justified `review-fidelity --relock-all` can refresh compiler-sensitive fingerprints for unchanged source interfaces. It requires an idle engine and a reason; changed statements are reported separately. This does not approve changed mathematical content or overwrite protected human evidence.

Do not describe `migrate` as a universal repair. The pinned code supports schema version 1 and has no registered forward migration chain. Inspect compatibility before attempting to load future data; changing a version number by hand is not a migration.

## Synchronization, backup, and submission

### `sync-main` refuses or aborts

It requires an idle engine and a clean named contribution branch, not main/master or detached HEAD. Preserve current work in the intended tracked history first. The command **merges** current remote main using ownership-aware rules and commits its generated changes. It does not rebase.

Unsupported conflicts are aborted and recorded for attention. Inspect the recorded paths, current ownership and proposed resolution. Do not resolve a foreign document conflict by overwriting it with your local copy. [CLI Lifecycle](CLI-Lifecycle#homalg-sync-main) documents the exact contract.

### Backup returned success but nothing was uploaded

Read `data.backed_up` and the reason. Throttling and documented deferred/no-op cases can return success without a push. `--force` bypasses the ordinary interval, not permission or destination checks. A backup may first archive discussions and create local commits; inspect Git history even if the later network step fails.

The private backup remote must differ from the public origin. Configure the intended authorized private destination. Do not point the fallback at the public source repository to make the command succeed.

### Submission fails after performing work

`homalg submit KEY` can snapshot changes, commit locally, back up privately, build an isolated submission branch, and create a PR before a later step fails. Inspect its returned PR/branch, local history, validation overlays and remote state before retrying. A late failure does not imply that all earlier effects were rolled back.

Submission requires an idle engine, valid latest after-session evidence, current claim ownership and expiry, authorized changes, and successful checks. It is not gated solely on every task being marked done. If it reports no changes, compare the selected document against current remote main; a numeric status update is not a formalization diff.

## Website and local deployment

| Symptom | Check / recovery |
| --- | --- |
| Vite preview works but hosted `dist` is empty | Vite can serve committed fixture data as a development fallback. A real static build needs generated/copied `site/public/data` **before** the frontend build. |
| Static website API requests return 404 | GitHub Pages hosts files; it does not run the optional API server. Select static mode, or run a local API server with a database and the proper selector. |
| API server serves HTML but `/api/manifest` is 404 | API routes are registered only when `--db` is supplied. Verify the database and server startup arguments. |
| `api` query option has no effect | Data-source query parameters go before `#`; the app route and route filters go after it. See the exact URLs in [Local Deployment](Local-Deployment). |
| Requests target `/api/api/...` | Configure the API base origin/base URL without an extra `/api` suffix. |
| Some hashed data resources are 404 after an update | Ensure frontend and data belong to the intended generation. The client retries a manifest replacement once. Refresh the coherent snapshot and check deployment propagation. |
| SQLite and static metadata disagree | Rebuild the database from the same data/index generation and restart the server after replacing the snapshot. |
| Blueprint labels are too small | Use **Read labels**, then inspect the relevant chapter. **Fit all** is an overview and can shrink a large graph. |
| Blueprint shows only part of the document | Check chapter selection, filters, collapsed chapter groups and auxiliary expansion. Closing details, using the whole canvas and changing zoom alter presentation, not data. |
| Selected node appears isolated | Check upstream/downstream focus, filters, cross-document placeholders and chapter boundaries before concluding dependencies are missing. |
| Large graph is slow | Prefer chapter selection or API mode. Read any recorded layout fallback/truncation notice; no performance limit certifies a complete transitive closure. |
| A conceptual relation disappeared | Rejected relations are not graph edges; unreviewed ones are hidden by default. Inspect review status, aliases and evidence freshness. |

The List tab is an accessible fallback for canvas use and the default mobile view. Report reproducible layout problems with a public node link and viewport dimensions. Do not upload the private source library for a frontend rendering issue.

## HTTP API errors

| Status / symptom | Typical explanation |
| --- | --- |
| 400 search response | Unknown/repeated parameter, unsupported boolean/sort/direction, malformed depth/page, or an overlong accepted field. |
| 422 response | FastAPI path/query validation, such as required/invalid year bounds, invalid neighbor depth, or an overlong chapter query. Search parses its own parameters and often returns 400 instead. |
| 404 document/node/chapter | Invalid document/node ID syntax, no corresponding resource in this snapshot, unknown chapter, or unavailable/pruned historical target. |
| Empty search results | Filters combine across dimensions; unsupported enum text can simply match nothing. Inspect the actual query. |
| Search facets differ from final result totals | Facets are calculated before the dependency graph restriction. This is the implemented contract. |
| Neighbor response seems incomplete | Read depth and `X-Homalg-Truncated`; traversal is bounded. Search carries its truncation flag in JSON. |
| Manifest returns 304 | The exact current ETag matched `If-None-Match`; use the cached manifest body. |
| Browser rejects a remote-origin request | CORS permits documented loopback development origins. It is not an authentication mechanism or general public-host deployment policy. |
| OpenAPI omits search parameters | Search is parsed dynamically; the complete contract is [HTTP API Reference](HTTP-API-Reference), not the generated parameter listing alone. |

There are no HTTP write/claim/review endpoints. Changing a browser request cannot create an authorized document claim or mathematical review.

## CI, publication, and remote approval

A main-repository PR can be blocked by live ownership/race policy, failed-main health, source scope, missing owner-sensitive approval, generated drift, build failures, or artifact budgets. Inspect the failed job and current head SHA. An approval for an older head is insufficient where the owner gate requires the current revision.

Routine independent mathematical review and GitHub protected-path review are separate controls. Dependabot version-update PRs are paused in this development configuration, but that does not disable security maintenance or repository governance.

After a merge, follow the Pages workflow to successful deployment and inspect the live manifest commit. If deployment fails, the previous site can remain online; a working old site does not mean the new release deployed. Data-release archives contain public data and notices, not a complete frontend or private source PDFs.

For budget failures, inspect the named artifact and schema budget, then use supported partitioning/loading/layout mechanisms. Do not silently drop nodes, remove findings, or inflate limits without a reviewed design change. See [Maintenance and Publishing](Maintenance-and-Publishing).

## Optional model execution

Evolution bundle/import operations do not require a paid provider call. `evolution run` does, and needs the optional dependency, provider credentials and mandatory budget. Provider/model selection comes from CLI options, optional personal configuration, or adapter defaults. CI prohibits paid execution. The bundled provider adapter is OpenAI; a different provider needs an installed implementation, not merely a new name in configuration.

A budget stop is a nonzero result even if no ordinary validation error occurred. Earlier successful outputs/imports may exist; inspect the returned results and already imported versions/provenance before starting another invocation. Unknown prices require both price overrides. Verify actual provider availability and pricing before a real run, because recorded source defaults are not a live price feed. Do not repeatedly retry paid calls without checking whether the provider already accepted them.

## When a manual operation is genuinely required

Ask for a concrete decision only after preparing evidence and the proposed outcome. Valid examples include an unresolved source theorem error, a disputed transcription reading, a protected owner review, or credentials/access that the operator must supply. Ordinary source-fidelity/foundation review already has an independent-agent path and should use it.

An infrastructure implementation limitation is not permission to invent evidence. Record the exact failure and preserve work; repair the software through its authorized infrastructure workflow or request the specific missing decision. See [Manual Version and Coverage](Manual-Version-and-Coverage) for the tested boundary of this handbook.
