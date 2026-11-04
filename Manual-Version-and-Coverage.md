# Manual Version and Coverage

This English manual describes the implemented system at the revisions below. It was prepared and checked on **November 4, 2026**. Source links are pinned so later development does not silently change the evidence behind an instruction.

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
