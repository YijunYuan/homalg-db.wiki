# CLI: Engine

Verified against [source revision 553c318](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli.py). Back to [CLI Reference](CLI-Reference).

HomAlg integration with the pinned Horizon fork. These are homalg commands, not the separate horizon CLI. See [Agent Workflows](Agent-Workflows) and [System Architecture](System-Architecture).

**Reading the tables:** required means required by Click. Additional semantic requirements are described in each command. “Omitted” means no CLI value; runtime defaults are documented in prose. Every command also supports the three common options shown in its table. See [reporting and exit codes](CLI-Reference#reporting-and-exit-codes).

**Examples:** examples ending in `--help` deliberately print usage without carrying out the illustrated mutation. Remove it only when the stated preconditions hold and the effects are intended. Uppercase identities/session/commit placeholders must be replaced with real values; Example2026 is an illustrative document, not promised fixture data.

## Commands

- [homalg blueprint-tex](#homalg-blueprint-tex)
- [homalg build-active](#homalg-build-active)
- [homalg doctor](#homalg-doctor)
- [homalg horizon-init](#homalg-horizon-init)
- [homalg plan](#homalg-plan)
- [homalg private-snapshot](#homalg-private-snapshot)
- [homalg scope-check](#homalg-scope-check)
- [homalg stage-check](#homalg-stage-check)

## homalg blueprint-tex

**Effects:** Local generated blueprint/config mutation.

```text
Usage: homalg blueprint-tex [OPTIONS]
```

Generate leanblueprint source and graph configuration from authored node headers. Repeated --doc selects documents; --active selects active documents using engine state. Generated outputs are blueprint/src/content.tex and hgraph/config.yaml; they support the local Horizon workspace and do not publish the public website. --active cannot be combined with --doc. Without either selector, all registered documents are included. External dependency stubs are included without editing graph comments/reviews.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--active` | flag | no | `false` | no | Use engine active-document selection instead of ordinary document enumeration. |
| `--doc` | text | no | `empty list` | yes | Select a registered document. Repeat only where the Repeat column says yes. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg blueprint-tex --doc Hochschild1945 --help
```

**Result data:** files: generated outputs.

**Common errors:** Invalid document/source metadata, unavailable active state or output failure.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_engine.py#L75), [blueprint.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/blueprint.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg blueprint-tex [OPTIONS]

  Generate leanblueprint and graph configuration from authored headers.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --active
  --doc TEXT
  --help            Show this message and exit.
```

</details>


## homalg build-active

**Effects:** Shared-lock Lean build.

```text
Usage: homalg build-active [OPTIONS]
```

Select active documents from configured task/claim state, include active root modules and orphan leaves, then invoke Lake under the shared workspace lock. If there are no modules, return an empty selection without invoking a build. HOMALG_BUILD_LOCK_HELD=1 is an internal child-process protocol for the engine that already holds the lock; do not set it manually to bypass serialization.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg build-active --help
```

**Result data:** documents, modules.

**Common errors:** Invalid active state, unavailable toolchain or failed module build.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_engine.py#L56), [engine.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/engine.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg build-active [OPTIONS]

  Build active roots and orphan leaves using Horizon's shared build lock.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.
```

</details>


## homalg doctor

**Effects:** Read-only environment inspection.

```text
Usage: homalg doctor [OPTIONS]
```

Check the exact fork version from horizon-version.txt against the horizon executable on PATH, required ignore entries, accidentally tracked ignored files and conflicting workspaces sharing .lake/build. This does not install anything or initialize the engine. A similarly named upstream horizon may not satisfy the exact fork pin.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg doctor --json
```

**Result data:** expected_version, engine_version, errors; each issue also produces an engine-setup finding.

**Common errors:** Unavailable/wrong fork, incomplete ignores, shared-build conflict; findings exit 1, failed version subprocess can exit 3.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_engine.py#L20), [engine.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/engine.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg doctor [OPTIONS]

  Check the pinned fork, ignored paths and shared Lake workspace boundary.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.
```

</details>


## homalg horizon-init

**Effects:** Local engine configuration/resource mutation; authenticated identity lookup.

```text
Usage: homalg horizon-init [OPTIONS]
```

Require an idle engine, successful doctor diagnostics and an initialized Git checkout. Create/validate the references link, render config.yaml from horizon/config.template.yaml, bind the external Mathlib revision from lake-manifest.json, cache authenticated GitHub login in .archon-horizon/overlay/homalg.yaml and invoke horizon init --update --no-interactive.

Engine defaults to codex; claude-code is the other accepted choice. Omitted --model/--effort preserve existing primary-harness choices when available; otherwise the engine uses its own defaults. --transcriber-model updates the cached transcription override only when supplied. Initialization verifies that Horizon did not unexpectedly change .gitignore. It does not start a paid formalization run.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--engine` | choice: claude-code, codex | no | `codex` | no | Engine choice or provenance field, depending on command. |
| `--model` | text | no | omitted | no | Primary harness model; preserve existing model if omitted, otherwise use harness default. |
| `--effort` | text | no | omitted | no | Primary harness effort override, preserving prior setting if omitted. |
| `--transcriber-model` | text | no | omitted | no | Cached model override for transcription tasks. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg horizon-init --engine codex --help
```

**Result data:** updated_config_keys, engine, login, output.

**Common errors:** Doctor failure, active run, absent Git checkout, references path collision, gh failure, wrong fork behavior. Configuration can already be written before a later init failure.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_engine.py#L31), [engine.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/engine.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg horizon-init [OPTIONS]

  Generate the local configuration and install the pinned fork's resources.

Options:
  --repo DIRECTORY              Checkout root; by default search upward from the
                                working directory.
  --json                        Write a machine-readable JSON report.
  --strict                      Fail on warnings as well as errors.
  --engine [claude-code|codex]
  --model TEXT
  --effort TEXT
  --transcriber-model TEXT
  --help                        Show this message and exit.
```

</details>


## homalg plan

**Effects:** Local task/roadmap/state mutation; optional gated early-review record.

```text
Usage: homalg plan [OPTIONS] KEY
```

Create newly eligible T, INV, DAG, CITED, STMT and PROOF tasks while preserving existing task status and scope. This is an operational planner, not a read-only preview. It uses document structure/page ranges/item_kinds, cached contributor identity and active claim. --chapters narrows the comma-separated source scope and cannot exceed the claim. Existing unfinished plan scopes cannot be silently changed.

--advance with no chapters reuses previous planned chapters and synthetic no-claim setting. --no-claim only applies to synthetic documents. Normal outputs include .archon-horizon/tasks/items, roadmap records and overlay/plan-KEY.json; planning may add local review-request inbox items.

--early-review-ok writes early-review evidence only after completed first definitions and confirmed foundations. --by is required in this mode. With --session, enabled independent policy requires --author-session and independent satisfactory first-definition locks. Without --session it invokes the guarded human confirmation path; --author-session alone is invalid. It cannot silently replace human early-review evidence.

The [workflow optimization overlay](Manual-Version-and-Coverage#workflow-optimization-overlay) adds `--proofs deferred|included`. The mode persists in the plan overlay and is inherited by `--advance`; no prior mode defaults to `included`. Deferred mode prevents new PROOF tasks but leaves existing tasks and their statuses/scopes untouched. Use [workflow next](CLI-Workflow#homalg-workflow-next) and explicit task selection to avoid dispatching old deferred proof tasks.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `--chapters` | text | no | `empty string` | no | Comma-separated source chapter IDs; omitted can inherit the active claim/prior plan as described above. |
| `--advance` | flag | no | `false` | no | Reconcile eligibility using the prior plan scope when chapters are omitted. |
| `--early-review-ok` | flag | no | `false` | no | Record the early-definition gate after its actual prerequisites and review guard pass. |
| `--by` | text | no | omitted | no | Actual reviewer/author/operator identity, with command-specific guard/provenance requirements. |
| `--session` | text | no | omitted | no | Actual review/transcription session identifier, except after-session where it is a session-directory path. |
| `--author-session` | text | no | omitted | no | Actual author session distinct from the independent reviewer session. |
| `--no-claim` | flag | no | `false` | no | Bypass claims only for documents explicitly typed synthetic. |
| `--proofs` | choice: deferred, included | no | inherited; otherwise included | no | Persist future proof-task planning; do not cancel existing tasks. |
| `--statement-frontier` / `--no-statement-frontier` | flag | no | inherited | no | Persist node-granular statement units ([author and review units](Parallel-Workflow#author-and-review-units)) alongside the unchanged chapter gates. |
| `--statement-node` | text | no | inherited | yes | Restrict the statement frontier to these primary node IDs. |
| `--statement-batch-size` | integer 1–32 | no | inherited; otherwise 12 | no | Persist the maximum independent primaries per author unit. Review units take up to 16. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg plan Example2026 --chapters 1,2 --help
homalg plan Example2026 --early-review-ok --by REVIEWER --session REVIEW_SESSION --author-session AUTHOR_SESSION --help
```

**Result data:** doc_key, chapters, no_claim, early_review, requested and created_tasks; existing task records remain authoritative.

**Common errors:** Missing source ranges/item_kinds, no active claim/login, out-of-claim chapters, changed unfinished scope, incomplete early definitions/foundations or invalid review provenance.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_engine.py#L96), [planning.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/planning.py).

<details>
<summary>Complete help captured from the workflow implementation</summary>

```text
Usage: homalg plan [OPTIONS] KEY

  Create newly eligible tasks; existing statuses and scopes remain intact.

Options:
  --repo DIRECTORY              Checkout root; by default search upward from the
                                working directory.
  --json                        Write a machine-readable JSON report.
  --strict                      Fail on warnings as well as errors.
  --chapters TEXT
  --advance
  --early-review-ok
  --by TEXT
  --session TEXT
  --author-session TEXT
  --no-claim
  --proofs [deferred|included]  Persist whether future planning creates proof
                                tasks; existing tasks are unchanged.
  --help                        Show this message and exit.
```

</details>


## homalg private-snapshot

**Effects:** Private Git object and local baseline mutation.

```text
Usage: homalg private-snapshot [OPTIONS]
```

Capture pre-session private source bytes, modes, symlinks, index state and existing unstaged/untracked files to .archon-horizon/overlay/private-start.json. When literature/.private is a Git checkout, recoverable blobs are stored in its object database. Missing private checkout yields available false. This creates a rollback baseline, not a remote backup, and should run before the session whose private edits will be checked.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg private-snapshot --help
```

**Result data:** available and files count; the detailed baseline stays local.

**Common errors:** Unsafe private paths, unsupported filesystem entries or Git/filesystem failure.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_engine.py#L62), [lifecycle.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/lifecycle.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg private-snapshot [OPTIONS]

  Record a private-source baseline before a run round.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.
```

</details>


## homalg scope-check

**Effects:** Read-only session-ledger comparison; special exit-four protocol.

```text
Usage: homalg scope-check [OPTIONS]
```

Compare the task's allowed repository-relative scope with writes between two full hexadecimal session-ledger commit IDs. --since/--until refer to .archon-horizon/vcs/workspace.git, not arbitrary public Git short hashes. Protected review/human fields and allowed new-node semantics are checked as part of scope.

When violations exist, stdout is exactly a small JSON object with violations and exit code 4, regardless of --json. This deliberately bypasses the common envelope so Horizon can roll back forbidden writes. A clean check uses the ordinary report with an empty violations array. This command reports; the engine performs rollback.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--task` | text | yes | — | no | Registered HomAlg task ID. |
| `--since` | text | yes | — | no | Full hexadecimal starting commit ID from the private session ledger. |
| `--until` | text | yes | — | no | Full hexadecimal ending commit ID from the private session ledger. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg scope-check --task Example2026.PROOF.1 --since FULL_LEDGER_START_SHA --until FULL_LEDGER_END_SHA --help
```

**Result data:** Clean: data.violations = []. Violation: bare {"violations": [...]} and exit 4.

**Common errors:** Invalid/short ledger IDs, unknown task, implicit/unsafe scopes or ledger lookup failure; these are configuration/tool errors, not a fabricated clean scope.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_engine.py#L132), [scope.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/scope.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg scope-check [OPTIONS]

  Return forbidden paths as the engine's exit-four rollback protocol.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --task TEXT       [required]
  --since TEXT      [required]
  --until TEXT      [required]
  --help            Show this message and exit.
```

</details>


## homalg stage-check

**Effects:** Validation; can refresh/export and write derived evidence.

```text
Usage: homalg stage-check [OPTIONS] TASK_ID
```

Evaluate one registered HomAlg task against its actual stage contract and current source/evidence. This can refresh roots/exports and run validation; it is not merely a check of the task status label. It returns complete/failures and does not itself set the task status to done. Confirmed-error handling still checks freshness, validation and source provenance rather than pretending the false theorem was proved.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `TASK_ID` | text | yes | — | no | Existing HomAlg task ID, such as Example2026.PROOF.1. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg stage-check Example2026.PROOF.1 --help
```

**Result data:** task, doc_key, stage, complete, failures; each failure also produces a stage-check error finding.

**Common errors:** Unknown/non-HomAlg task, incomplete stage requirements, failed export or validation. Incomplete findings exit 1.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_engine.py#L121), [stages.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/stages.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg stage-check [OPTIONS] TASK_ID

  Evaluate task completion from current source and compiled evidence.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.
```

</details>
