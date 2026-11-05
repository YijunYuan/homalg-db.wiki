# Manual Version and Coverage

This English manual describes the implemented system at the revisions below. It was prepared and checked on **November 4, 2026**. Historical source links are pinned so later development does not silently change their evidence. Local follow-ups and moving document-location links are explicitly identified below.

## Workflow optimization overlay

The November 4 workflow update adds implemented source commands and revised role
instructions on top of the historical baseline below. Its development base is
main `0975e717`; the fork text starts from `df21eed9a35ff3e87dde4f1031d66ee83508392b`.
The fully tested local main source-ledger revision is
`07918961bed4584f611d3bc8b2b406d5b78ee9d5` (runtime `e016d48` includes the
registration-cache fix). The fork instruction ledger revision is
`15430cf32fae1e62cb83934689328e2be4c44ec9`. These revisions are local and were not
published remotely as part of this validation; no remote commit link or updated
release availability is implied. Documentation-only follow-up commits record the
results. A future publication must identify its released revision. The engine
version remains `0.1.5+homalg.1`; an unchanged version does not mean an older
installed wheel contains these source changes.

The actual updated Click tree contains **70 leaf commands and eight groups**.
The update adds four `workflow` commands, five `workspaces` commands, two fidelity
snapshot/batch commands and `plan --proofs`. The 14 new/changed safe help captures
cover the eleven added leaf commands, two groups and planning. Older pinned help,
counts and acceptance records below remain evidence for their stated revision.
See [Parallel Workflow](Parallel-Workflow) and [CLI Workflow](CLI-Workflow) for
execution order, input freshness and failure/recovery boundaries.

Local validation distinguishes temporary-Git regression tests from real Lean
execution. A synthetic two-worker rehearsal used real Horizon `0.1.5+homalg.1`
and Lean `4.35.0`, verified overlapping check intervals and independent build/
lock storage, and promoted each owned file serially without changing the user's
Git HEAD/index. This is infrastructure fixture evidence, not acceptance of a
paused literature project or a claim of production speedup. A later complete
fixture chain, after the receipt fix, verified author preparation, actual fixture
reports, snapshots, mismatched-author refusal, batch registration and handoff
reverification. Preparation took 10.73 s and registration 12.77 s, each with a
fresh build/export. The older 10.55 s batch versus 25.78 s sequential comparison
belongs to an earlier warmed implementation round and is not a final-version
speedup measurement.

Final local acceptance at the main revision above passed:

- `make test`: 509 Python tests passed, 17 skipped and one existing Starlette/httpx
  deprecation warning; 38 site tests passed. Security, Ruff, formatting, generated
  types, lint and fixture checks passed.
- `make validate`: exit 0, four documents and 61 nodes, zero errors, eight existing
  explained Hochschild warnings and 17 explicit coverage skips. The 19 real Lean
  smoke/export tests passed. Two skips cover a newly registered document with no
  node sources and no cache; [the exception does not apply to malformed sources
  or leftover caches](Troubleshooting#a-newly-registered-document-has-no-nodesjson).
- `make site`: exit 0 with budgets passing, 145.0 KiB entry JavaScript gzip and a
  4.4 MiB generated site; this is a local build, not a deployment claim.

`docs/IMPLEMENTATION.md` and the local `build/workflow-validation/` logs retain
the precise evidence and earlier failures. Missing-context skips are not counted
as exercised checks. This acceptance does not resume paused literature work,
create real mathematical approval, or publish the tested source.

## Backup-routing follow-up

A later November 4 follow-up corrects `homalg backup` source selection in
`tools/homalg/lifecycle.py`. The final locally tested source-ledger revision is
`aa869dc88c7b933cbe4b9c8bc1a21702823de2ae`, authored by `/root/task_inventory` and
independently reviewed by `/root/ce_registration_review`. The backup-specific
prose describes this frozen source contract; it does not claim that the older
pinned source links, an installed wheel or remote main already contain it.
The CLI syntax and command count do not change. The companion contract location
is [ENGINE.md, Publication boundary](https://github.com/YijunYuan/homalg-db/blob/main/docs/ENGINE.md#publication-boundary);
that moving link is not a release attestation.

With an existing valid engine source ledger, archive commits and the work-backup
push use that ledger and preserve user Git HEAD/index. Private source Git pushes
separately from its own checkout. Without a ledger, ordinary user-Git backup
remains. Invalid/redirected ledgers fail rather than fall back. A work-backup remote
must resolve to one target distinct from configured public-origin fetch/push URLs.
Pushes are never forced, and non-fast-forward failures retain evidence and local
history. The change does not reroute claims, submission or numeric status.

This fixes a discovered limitation: the legacy run0012 after-session hook created
a local discussion-archive commit in user Git before a subsequent backup failure.
That user history was retained. The earlier dual-worker test's unchanged HEAD/index
result remains true for that fixture only; it must not be generalized to run0012.
The old user-HEAD mutation was reproduced by a real temporary dual-Git regression.
Independent review also reproduced an initial guard defect with different public
origin fetch/push URLs. The final guard rejects that probe and ambiguous multiple
backup targets. The reviewer ran 15 backup tests and four additional actual local
Git scenarios, checking private-checkout routing, user HEAD/index/config, failure
operations and retained earlier effects. These are correctness checks, not
performance benchmarks, live authentication or literature acceptance.

Final checks passed: 523 Python tests, 17 skipped and one existing warning, plus
38 site tests; security, Ruff, formatting, generated types, lint and fixture checks.
Validation returned zero errors for four documents/61 nodes, eight existing
Hochschild warnings and 17 explicit coverage skips, with 19 actual Lean smoke/export
tests passed. Site budgets passed at 145.0 KiB entry gzip and 4.4 MiB total. The local
`build/backup-ledger-fix/final-report.json` has SHA-256
`237bec7171efaa789f148642a73cff3e2b99ec1523753d53cc7b2798fab19370`; the independent
`build/backup-ledger-fix/independent-ce-review/review.json` has SHA-256
`612002fb9aa4a1e069e5a45f071227bf5821e1679b4adfe02825b5295a1c0291`.
These are ignored local evidence paths, not public links. The companion
`docs/IMPLEMENTATION.md` records precise log hashes and review scope. Live
installation, production backup and interrupted-task recovery require their own
receipts and are not claimed by this verification.

## Planning and status-history follow-up

A subsequent November 4 change reduces repeated input reads in HomAlg planning
and validation. It starts from local main source-ledger revision
`333403f9c8fadd5454e044d0733fa6470cfa28e0`. It adds no CLI options, changes no
command count and leaves the Horizon version at `0.1.5+homalg.1`. Historical
pinned links and installed wheels do not establish that this follow-up is present.

One validation `Context` pins each document's already-fetched status ref to a
commit object ID and reuses its validated history, including a missing-ref result.
Every node's applicable scope test still evaluates claim, policy, time and
effective expiry. Each planning call separately reads authored node headers and
inventory occurrence ranks once, preserving selection, source order, all task
`node_ids` and rendered objectives. New contexts/calls reread their inputs.
There is no persistent or process-wide cache. Task completion, fast/full
validation, transcription reconciliation, proof deferral, review gates and all
three export input snapshots are unchanged. See [System Architecture](System-Architecture#repeated-reads-within-one-operation)
and [Parallel Workflow](Parallel-Workflow#choosing-the-next-task-and-proof-scope).

The author ran three alternating old/new microbenchmark pairs against isolated,
fictional inputs: 156 nodes, 18 chapters, 77 transcription chunks and five local
status commits. The old modules came directly from the baseline revision above.

| Measured operation | Old median | New median | Observed work per invocation |
| --- | --- | --- | --- |
| Proposal construction | 61.822 s | 0.425 s | Header reads/parses 25,584 to 156; inventory reads 164 to 1; all 108 proposals identical |
| Scope rule | 2.182 s | 0.262 s | Git subprocesses 1,092 to 8; all 156 findings identical |

Fixture source bytes were unchanged. Proposal construction used fixed fictional
transcription states and missing task records to isolate that operation; it did
not time production prerequisite validation. The paired runs shared a process,
and operating-system caches/CPU contention were not controlled. These results do
not measure an entire CE hook, formalization task, Lean build or production
speedup. The earlier hook's 277-second interval also included other hook steps
and cannot be assigned to planning alone.

The ignored local `build/planning-read-optimization/benchmark-result.json` has
SHA-256 `9d342cfde1e4aec0069742bb98cce38f9c93feeceaa77bdb12ec0f8527c339f8`.
The reproducible script, raw samples and historical failed test run are retained
beside it. Independent reviewer `/root/locate_wiki` checked the frozen runtime:
40 targeted tests and 11 independent composite/supplemental cases passed, with
no blocking findings. These included exact task/objective parity, prerequisite
evaluation, actual Git ref races and matching fast/full-no-build findings.

The implementation checkout's final required checks all returned exit 0:

- `make test`: 542 Python tests passed, 17 skipped and one existing Starlette/httpx
  warning; 38 site tests passed. This run's `npm ci` reported 12 moderate dependency
  advisories. Dependency lockfiles were unchanged; no audit fix or upgrade is
  included in this change.
- `make validate`: zero errors, eight existing warnings and 17 explicit coverage
  skips; all 19 actual Lean smoke/export tests passed. Skipped context is not
  counted as successfully exercised coverage.
- `make site`: budgets passed at 145.0 KiB entry gzip and 4.4 MiB total. The first
  complete log was preserved and the target was repeated once to capture its
  actual exit receipt after the original tool response was truncated.

Local evidence in `build/planning-read-optimization/` includes
`required-checks.json`, SHA-256
`053b1a8b970caa80887b2694e2003e3fe667d20ad531ab48e914eb3bcc2bc205`,
and `independent-locate_wiki/review.json`, SHA-256
`4cbedd6bb05997f0aeaffe7fb13ed87f504a92ee8b1c0ce8f06139348a1fc337`.
The companion source checkout's `docs/IMPLEMENTATION.md` retains the precise
source/log hashes and review scope. This acceptance establishes the narrow
tooling change in that checkout. It does not establish deployment, a production
hook speedup, or acceptance of CE source or mathematics. Live work retains its
ordinary independent reviews and session gates.

## Lanes and settlement update (2026-11-05)

This update adds concurrent lanes (`horizon run --lanes N`, defaulting to `workspace.scheduler.max_parallel_sessions` in isolated mode), configurable `workspace.session_generated` paths, node-level settlement in the after-session hook, `homalg workflow settle`, dispute isolation in statement batching, exclusive scheduling for disputed units and private transcription, isolated-session support for native draft workers, and planning reuse of parsed task files and the review policy. The template now enables three isolated lanes. See [Parallel Workflow](Parallel-Workflow#concurrent-lanes), [Configuration Reference](Configuration-Reference#generated-horizon-workspace), [CLI: Workflow](CLI-Workflow#homalg-workflow-settle) and [Troubleshooting](Troubleshooting#a-lane-sessions-landing-was-refused).

## Author/review split update (2026-11-05)

This update separates statement authoring from review. Author units (default 12 primaries, author groups of four) run only scoped checks and deliver compiled handoffs; review units (up to 16 primaries, priority `urgent`) review and register them, with one reviewer writing both the fidelity and honesty blocks. Deliveries are portable across isolated checkouts and are invalidated only by inputs they depend on. Other additions: `homalg workflow handoffs`, `homalg workflow settle --replan`, scoped export in preparation and registration, `workspace.health` thresholds, a narrower closing honesty rule in the engine prompt, and `horizon sessions list|land` for landing the checkout of an interrupted isolated session. Owner-decision profiles may pin the adopted correction, so a decision made in conversation can be applied by one native session without a terminal command ([Human Intervention](Human-Intervention-and-Reviews#applying-an-owner-decision-without-a-terminal-command)). The final gates are unchanged. See [Parallel Workflow](Parallel-Workflow#author-and-review-units), [CLI: Workflow](CLI-Workflow#homalg-workflow-handoffs), [Configuration Reference](Configuration-Reference#generated-horizon-workspace) and [Troubleshooting](Troubleshooting#a-run-died-and-its-sessions-work-is-not-in-the-workspace).

## Compatibility baseline

| Component | Documented baseline |
| --- | --- |
| Main repository | [`YijunYuan/homalg-db`](https://github.com/YijunYuan/homalg-db) |
| Main source commit | [`553c3187b3f572cb1d6ed2cfcbef94a87f42715a`](https://github.com/YijunYuan/homalg-db/tree/553c3187b3f572cb1d6ed2cfcbef94a87f42715a) |
| Python package version | `homalg` 0.1.0; the commit is the more precise behavior boundary |
| Horizon package | `archon-horizon` 0.1.5+homalg.1 |
| Horizon release | [`v0.1.5-homalg.1`](https://github.com/YijunYuan/homalg-horizon/releases/tag/v0.1.5-homalg.1) |
| Horizon source commit | [`df21eed9a35ff3e87dde4f1031d66ee83508392b`](https://github.com/YijunYuan/homalg-horizon/tree/df21eed9a35ff3e87dde4f1031d66ee83508392b) |
| Lean / Mathlib | v4.35.0 / the exact resolved revision in `lake-manifest.json` |
| Core/site schema | Version 1 where the contract carries a schema version |
| SQLite snapshot | Database `user_version` 1 |
| Independent-agent review policy | Enabled in the tracked policy at the source commit above |

Use the site's About view or `/api/manifest` to identify the data snapshot you are reading. A later weekly data release can use the same source revision but contain newer numeric progress evidence. The Wiki revision, source commit, data generation and running engine session are different identifiers.

## Coverage map

| Area | Coverage in this manual |
| --- | --- |
| User interface | Routes, document tabs, Blueprint controls and legend, detail panels, search, vocabulary, global views, claims, build identity and downloads |
| Local installation | Minimal frontend preview, full tooling, pinned Lean/Mathlib and engine, optional Python extras and private-source setup |
| Agent operation | Document claims, local task/lease distinction, stage planning and exact gates, author/reviewer delegation, scopes, hooks, recovery, backup and submission |
| Human involvement | Routine independent-agent review, true adjudication boundaries, protected human records, interactive command procedure and separate GitHub governance |
| CLI | All **59 leaf commands**, all **six groups** and the root; syntax, complete help, **366 option rows**, argument/default tables, side effects, result behavior, examples and failure cases |
| HTTP | All **12 implemented route patterns**, including `/openapi.json` and generic public resources; search semantics, limits, errors, cache and server boundaries |
| Metadata | Node/document authored fields, extracted/compiled/global facts, fidelity/review/dispute records, foundations, claims, private page evidence, taxonomy and site resources |
| Schema appendix | All **31 JSON Schema files**: 21 core and 10 site, across **1,130 schema locations**, including nested/conditional alternatives and reusable definitions |
| Operations | Static and API deployment, coherent snapshots, CI, generated files, governance, release schedules, dependency maintenance, budgets, security and diagnostics |

The [CLI Reference](CLI-Reference) is the command directory. [Schema Field Inventory](Schema-Field-Inventory) maps every schema to both its explanatory reference and exhaustive field table. Read semantic restrictions alongside schema syntax: structural validation alone cannot establish mathematical fidelity or authorization.

## How the manual was checked

The documentation work used read-only source inspection and isolated local fixtures. It did not create real document claims, invent review records, run paid evolution calls, or mutate live formalization tasks to test examples.

- The command tree and complete help were extracted from the actual Click application. The CLI audit covered 59 leaf sections, 366 option rows and 71 safe help invocations. Mutating examples deliberately use `--help` when they are syntax previews.
- Workflow examples were independently checked against the registered command/option inventory. The author/reviewer, claim, submission and task-stage descriptions were cross-read against their implementations.
- Metadata examples were validated against the pinned schemas; status precedence examples were checked against the actual algorithm. The schema inventory enumerates all 31 source files rather than a selected subset of familiar fields.
- A fixture-only SQLite database was built with `homalg build-db`. Local FastAPI requests exercised successful routes, search/filter behavior, chapters, ETag/304 handling and representative error cases. A second independent review checked 20 fixture requests.
- Independent agents reviewed the operational, metadata and UI chapters. Findings were corrected, including configuration paths, type-check placement, the Fidelity tab's actual contents and several historical documentation/code discrepancies.
- The final Markdown audit checks internal pages/headings and pinned source paths. Only English Markdown pages and Wiki navigation are published; temporary databases, machine observations, audit scripts and private evidence remain outside the Wiki.

These checks validate the handbook's instructions and references. They do **not** claim that every remote multi-account governance scenario, every provider/model combination, every large-data workload or every production recovery procedure was rerun during documentation work. Existing system acceptance records remain separate evidence at their stated revision and scope.

## Known behavior boundaries worth reading first

1. **Claim, task and lease are separate.** There is no `horizon task claim` operation. A pending claim PR is not document ownership.
2. **The enabled agent policy is real, but scoped.** Routine foundation/first-definition/fidelity reviews can use independent agents. Unresolved source adjudication and protected human decisions remain distinct. Policy permission does not enlarge task write scope or replace GitHub ownership review.
3. **Task completion is not universal proof completion.** The PROOF gate accepts documented settled outcomes with actual evidence, including retained gaps and confirmed errors. Read node detail and source-fidelity records.
4. **`sync-main` merges.** Older prose calling it a rebase does not describe the implementation at this revision.
5. **Not all diagnostic-looking commands are pure.** `transcription status` can reopen stale page state; stage checks can refresh exports. Hooks and scope errors have special output/exit protocols.
6. **Some schemas are more permissive than consumers.** Explicit `decls` and relation `confidence` are needed by downstream code; section-object examples avoid a scaffold mismatch with the schema's string alternative. Defaults in JSON Schema are not automatically inserted.
7. **The current migration registry does not promise future upgrades.** Schema version 1 is the supported baseline; no generic forward migration chain is registered.
8. **Static hosting has no API process.** GitHub Pages serves generated files. The optional local HTTP service needs a SQLite snapshot to expose API routes and has no write endpoints, authentication or TLS termination.
9. **Generated OpenAPI is incomplete as a search reference.** Dynamic search parsing is documented in the [HTTP API Reference](HTTP-API-Reference); the local server intentionally has no Swagger/ReDoc UI.
10. **Runtime informal counting has a known mismatch.** `counts.informal` in the numeric runtime snapshot remains zero under the current status-based implementation; the index's authored-metadata count is the relevant value.
11. **Only the bundled OpenAI evolution provider is implemented out of the box.** Another provider requires an installed adapter. Paid calls require explicit budget/configuration and are prohibited in CI.
12. **Optional features keep their actual acceptance limits.** Full generated Lean API documentation is disabled in the default site pipeline; the prototype's final size/runtime acceptance is not complete. Recorded governance/security/performance observations are bounded evidence, not perpetual guarantees.

These limitations are documented at their point of use, with source references. This manual does not quietly patch source behavior or redefine a successful proof to make a feature appear complete.

## Which source wins when descriptions differ?

For actual command syntax and outputs, use the implementation and `--help` at the installed revision, read with its schemas and tests. For authorization, use the applicable tracked policy from the trusted starting/base revision and the actual user's authorization. For mathematical truth and source fidelity, inspect the original source and the substantive review evidence; a command's successful exit does not decide a disputed theorem.

A real mismatch should be diagnosed and fixed through the appropriate infrastructure or mathematical review workflow. Do not “resolve” it by editing generated statuses, source hashes or approval records. [Troubleshooting](Troubleshooting) identifies common cases.

## Updating this Wiki

The Wiki is a separate Git repository. Its publication history is independent of the main application's PR/Pages workflow.

```sh
git clone git@github.com:YijunYuan/homalg-db.wiki.git homalg-db-wiki
cd homalg-db-wiki
git pull --ff-only
# Edit the affected English pages and navigation, then inspect the diff.
git diff --check
git diff --stat
```

After authorized review of the documentation changes, commit and push the current Wiki branch normally. Preserve existing history. Do not force-push merely to replace an outdated manual.

For an implementation update:

1. Record the new main/fork source pins and compare the command tree, configuration, policy and schemas.
2. Update the affected procedure and reference together. Changing only a help block leaves tutorial examples inconsistent.
3. Recheck semantic gates, output/exit behavior, external effects, defaults and limits, especially where old prose previously differed from code.
4. Validate examples against local temporary fixtures; do not manufacture real claims, approvals or paid calls just for a documentation check.
5. Audit Wiki links/anchors, source paths, English text, private-data boundaries and `_Sidebar.md`/`_Footer.md`.
6. Publish the Wiki, then read back Home and the changed pages. A normal Wiki push does not redeploy the application website.

The source repository includes [software licensing](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/LICENSE), [data licensing](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/LICENSE-DATA), and the [source-text notice](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/NOTICE). Public availability of a formalization does not transfer rights to every original publication or private source file.
