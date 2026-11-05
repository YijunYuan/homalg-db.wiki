# CLI: Lifecycle

Verified against [source revision 553c318](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli.py). Back to [CLI Reference](CLI-Reference).

Session completion, numeric status, private backup, synchronization and explicit issue escalation. See [Agent Workflows](Agent-Workflows), [Human Intervention and Reviews](Human-Intervention-and-Reviews), and [Security and Privacy](Security-and-Privacy).

**Reading the tables:** required means required by Click. Additional semantic requirements are described in each command. “Omitted” means no CLI value; runtime defaults are documented in prose. Every command also supports the three common options shown in its table. See [reporting and exit codes](CLI-Reference#reporting-and-exit-codes).

**Examples:** examples ending in `--help` deliberately print usage without carrying out the illustrated mutation. Remove it only when the stated preconditions hold and the effects are intended. Uppercase identities/session/commit placeholders must be replaced with real values; Example2026 is an illustrative document, not promised fixture data.

## Parallel preparation still uses the session lifecycle

Worker promotion, frozen author handoffs and batch fidelity registration do not
replace the session lifecycle. After its prescribed stage check and task-status
action, the native lead preserves its evidence and returns control to Horizon.
It must not manually invoke `after-session` or add an extra `plan --advance` as
finalization. The engine runs the configured outer hook, including eligible
advance planning. The outer coordinator verifies its actual private/scope,
validation, evaluation and resulting task-state records before reporting acceptance;
an exit-zero hook can still defer publication or backup. Explicitly authorized
external recovery retains its separate protocol with actual session identities,
directories and ledger boundaries instead of fabricated native-run metadata. See the
[execution sequence](Parallel-Workflow#delivering-a-task-for-independent-review).

## Commands

- [homalg after-session](#homalg-after-session)
- [homalg backup](#homalg-backup)
- [homalg escalate](#homalg-escalate)
- [homalg publish-status](#homalg-publish-status)
- [homalg sync-main](#homalg-sync-main)

## homalg after-session

**Effects:** Engine hook: local updates, build, status publication and private backup.

```text
Usage: homalg after-session [OPTIONS]
```

Run the configured session completion hook using task ID, session directory and exact ledger bounds. It first checks public scope. Violations produce bare JSON and exit 4 before routine processing. The hook reconciles/rolls back private writes against the snapshot, regenerates/extracts/exports, validates, writes local overlays, creates local inbox diagnostics, evaluates task completion, updates attempts and plans newly eligible tasks. When a node-granular statement unit with a generated objective fails only on some primaries, the hook settles it: it narrows the unit to the passing primaries, re-runs the identical evaluation, accepts the narrowed unit and releases the rest to planning (see [Parallel Workflow](Parallel-Workflow#node-level-settlement)). Settlement never runs when document validation failed.

Progress is evidence-based. A session without evidence progress lowers the task's priority, unless other unaccepted nodes' statements depend on a node the task owns: a critical-path task keeps its priority so its dependents are not held behind all other work. Three consecutive sessions without evidence progress block a task and notify the local inbox. It then attempts numeric publication and private backup, logging deferred network failures rather than converting them into false publication success.

Routine stdout is silent even with --json; this handler also does not apply --strict to warning-only validation results. Details go to hooks.log and .archon-horizon/overlay/validate-KEY.json / HomAlg.json. Exit 0 means the hook's validation result is ok; exit 1 means it is not. It does not guarantee that a throttled/deferred backup/status publication occurred. There is no normal common success envelope.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--task` | text | yes | — | no | Registered HomAlg task ID. |
| `--session` | path | yes | — | no | Session directory where routine hook logs are retained; relative paths resolve under repo. |
| `--since` | text | yes | — | no | Full hexadecimal starting commit ID from the private session ledger. |
| `--until` | text | yes | — | no | Full hexadecimal ending commit ID from the private session ledger. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg after-session --task Example2026.PROOF.1 --session .archon-horizon/runs/ACTUAL_SESSION --since FULL_LEDGER_START_SHA --until FULL_LEDGER_END_SHA --help
```

**Result data:** Silent routine completion; local logs/overlays contain detailed result. Bare violations JSON only for scope failure.

**Common errors:** Scope violation (4), hook validation/processing failure (1), or pre-hook configuration/tool errors through shared handler.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_lifecycle.py#L14), [lifecycle.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/lifecycle.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg after-session [OPTIONS]

  Run the silent session hook; scope violations alone use stdout and exit four.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --task TEXT       [required]
  --session PATH    [required]
  --since TEXT      [required]
  --until TEXT      [required]
  --help            Show this message and exit.
```

</details>


## homalg backup

**Effects:** Local discussion archive commits and private remote pushes.

```text
Usage: homalg backup [OPTIONS]
```

The [local backup-routing follow-up](Manual-Version-and-Coverage#backup-routing-follow-up) changes the source-history selection; it is not present in the older pinned implementation below. When `.archon-horizon/vcs/workspace.git` exists, archive owned-document discussions and commit only changed archive paths in that source ledger, then push its exact source commit to `backup/LOGIN/work` on the private work-backup destination. This route preserves the user's Git HEAD and index. Without a ledger, the ordinary user-Git backup route remains. An invalid or symlinked ledger, or inherited Git repository/index redirection, is refused rather than silently selecting user Git.

Remote selection remains `HOMALG_BACKUP_REMOTE`, then `.homalg/literature-url`, then private literature origin. A remote name is resolved read-only from the user's checkout to one push destination; multiple configured push destinations are refused. The selected work-backup destination must differ from every configured public-origin fetch and push URL. These checks do not authenticate repository visibility, account permissions or every possible equivalent URL spelling.

The private literature checkout is a separate operation: from its own working directory and Git history, push its current named branch to its own origin. Then push the source ledger (or the legacy user-Git source when no ledger exists) to the work-backup destination. Local commits and a completed private-source push can remain if the later work-backup push fails.

Requires cached login. The normal interval is 360 minutes; `--force` bypasses throttling, never fast-forward or destination checks. Pushes are never forced. A non-fast-forward rejection returns `backed_up: false`, `reason: non-fast-forward` and the failed `operation`. Preserve both histories and investigate the divergence before an explicitly authorized recovery; do not reset or force-push an old backup branch. Exit 0 alone does not establish a successful push.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--force` | flag | no | `false` | no | Bypass the normal publication/backup interval, not ownership or destination checks. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg backup --help
```

**Result data:** `backed_up`; successful or attempted push results identify `source` (`ledger` or `user-git`) and `source_commit`. Success also includes documents and archived paths. Failed pushes include `reason` and `operation` (`private-source-push` or `work-backup-push`); throttled no-ops may contain only `backed_up: false` and `reason: throttled`.

**Common errors:** Missing login/private destination, public-origin or multiple push destinations, invalid/symlinked ledger, redirected Git environment, invalid archive state, or non-fast-forward rejection. Network/Git push failures are reported as deferred result data; local effects are retained.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_lifecycle.py#L60), [lifecycle.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/lifecycle.py). The local follow-up is confined to `tools/homalg/lifecycle.py` and its regression tests; see the [companion publication-boundary document](https://github.com/YijunYuan/homalg-db/blob/main/docs/ENGINE.md#publication-boundary). That moving document link is a location reference, not evidence that the local fix has been published.

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg backup [OPTIONS]

  Archive complete discussions and push work only to the private backup remote.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --force
  --help            Show this message and exit.
```

</details>


## homalg escalate

**Effects:** Human-only external issue publication when candidates exist; empty no-op.

```text
Usage: homalg escalate [OPTIONS] KEY
```

Read unresolved document-related local inbox entries. Eligible candidates are open dispute/document-error/issue items, or items explicitly requested by a human comment "escalate: github"; already-linked issues are skipped.

If no candidates exist, return candidates zero/published empty without a human guard or GitHub contact. Otherwise require an idle interactive human outside an agent session, then ask for each candidate separately. There is deliberately no --yes/noninteractive bypass.

Approved items become GitHub issues with the appropriate label and archived context. A local escalated-KEY.json journal prevents duplicate creation after interruptions; successful links are added to the inbox and matching dispute headers, with ledger recording where necessary. A partly completed run can already have created issues; inspect its journal before retrying.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg escalate Example2026 --help
```

**Result data:** candidates count and published inbox/issue/url records.

**Common errors:** Nonhuman/active context with candidates, missing gh access/labels, invalid issue URL or failed local recording after remote creation.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_lifecycle.py#L75), [lifecycle.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/lifecycle.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg escalate [OPTIONS] KEY

  Ask an idle human to approve each unresolved item before creating its issue.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.
```

</details>


## homalg publish-status

**Effects:** Public numeric status branch publication; may no-op.

```text
Usage: homalg publish-status [OPTIONS] KEY
```

Publish numeric progress to status/KEY without changing the user worktree/index. Requires cached contributor identity from horizon-init and current main claim ownership. It fetches main/status history, validates a numeric payload, creates a commit whose tree contains status.json and pushes it onto the status branch. No raw source or discussion is included.

The interval defaults to 60 minutes through HOMALG_STATUS_MIN; --force bypasses throttling, not ownership or validation. --now fixes the evaluation timestamp. Nonnegative interval is required. Inactive claims, throttling and network/Git failure can return published false with a reason while the command envelope is still successful. Inspect data.published, not only exit code or ok.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `--force` | flag | no | `false` | no | Bypass the normal publication/backup interval, not ownership or destination checks. |
| `--now` | text | no | omitted | no | Evaluation timestamp with an explicit timezone (for example 2026-11-04T00:00:00Z); otherwise current time. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg publish-status Example2026 --help
```

**Result data:** published; on success commit and status; otherwise reason such as throttled, claim-inactive or network-or-git-error.

**Common errors:** Missing cached login, invalid document/status/interval. Network failures can be logged as deferred data rather than raised.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_lifecycle.py#L38), [publishing.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/publishing.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg publish-status [OPTIONS] KEY

  Append current numeric evidence to the claimant's public status branch.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --force           Bypass the normal publication interval.
  --now TEXT        RFC 3339 evaluation time for reproducible tests.
  --help            Show this message and exit.
```

</details>


## homalg sync-main

**Effects:** Local merge/commit, generated-data refresh and possible cache download.

```text
Usage: homalg sync-main [OPTIONS]
```

Merge origin/main into a clean named contribution branch while the engine is idle. Requires cached login and current remote claim inspection. This command implements a merge, not a rebase. It handles owned-document conflicts, regenerates derived roots/nodes, merges allowed append-only taxonomy records and normalizes aliases. A changed Mathlib manifest triggers cache retrieval. Generated changes/merge are committed.

Unknown conflicts outside permitted ownership/generated paths abort the merge and create a local inbox request for human review. No public push is performed. Start from a clean working tree; a dirty checkout, main/master or detached HEAD is rejected.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg sync-main --help
```

**Result data:** merged commit, owned document IDs, resolved conflict paths.

**Common errors:** Active engine, dirty tree, wrong branch, missing identity, unsupported conflict, incompatible taxonomy additions or failed build/cache fetch.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_lifecycle.py#L68), [lifecycle.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/lifecycle.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg sync-main [OPTIONS]

  Merge current main into an idle contribution branch using ownership rules.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.
```

</details>
