# Task Claiming and Collaboration

This page explains who may work on a document, how local agents receive work, and how completed work becomes a public pull request. Continue with [Agent Workflows](Agent-Workflows) for a complete working session and [Human Intervention and Reviews](Human-Intervention-and-Reviews) for the remaining human decision boundaries.

The examples use the illustrative registered document `Example2000`. Replace it with your actual registered document key and replace chapter numbers, GitHub identities, task IDs and paths with values from that document. Do not run the examples against an existing contributor's document merely to test the commands.

This manual was checked against HomAlgDB [`553c3187b3f572cb1d6ed2cfcbef94a87f42715a`](https://github.com/YijunYuan/homalg-db/tree/553c3187b3f572cb1d6ed2cfcbef94a87f42715a) and the separate Horizon fork [`df21eed9a35ff3e87dde4f1031d66ee83508392b`](https://github.com/YijunYuan/homalg-horizon/tree/df21eed9a35ff3e87dde4f1031d66ee83508392b), tagged `v0.1.5-homalg.1`. The installed engine reports `v0.1.5+homalg.1`.

## Draft ownership is additional local coordination

The [workflow source overlay](Parallel-Workflow) provides `homalg workspaces`
for disjoint, isolated node drafts. A worker reserves explicit local files; it
creates neither a public claim nor a native task lease. Binding `--task` derives
or restricts ownership to that task's existing file scope. Promotion checks the
actual task contract, dependency baseline and compile evidence at an idle locked
boundary and commits only to the source ledger. It cannot widen the claim or
replace final independent reviews and session gates.

## 1. Four different kinds of ownership

| Object | Owner or authority | How it is obtained | What it does not grant |
| --- | --- | --- | --- |
| A public document claim | An authenticated GitHub contributor | A `homalg claim` PR merged into the public repository's main branch | Permission to change unrelated documents or infrastructure |
| A local formalization task | A task record and its explicit write scope | `homalg plan` creates eligible tasks; `horizon run TASK_ID` dispatches one | A public claim, a larger file scope, or a mathematical approval |
| A running session's source lease | Horizon's local scheduler | Acquired when an eligible run starts | Authority to bypass claim, review or source-fidelity checks |
| A review verdict | The actual independent reviewer or human decision maker | A substantive report followed by the appropriate guarded command | Authorship of the original result, or blanket approval of later changes |

There is **no `horizon task claim` command in the pinned fork**. Its task group provides `list`, `show`, `set`, `add`, `comment` and `remove`. The scheduler's local dispatch and leases are implementation mechanisms. The public collaboration operation is `homalg claim`.

A document has one current claim record. A claim may list chapters, but two contributors do not obtain independent concurrent claims on different chapters of the same document through this mechanism. The holder can coordinate several independent agents within the holder's authorized scope. [Sources: task CLI](https://github.com/YijunYuan/homalg-horizon/blob/df21eed9a35ff3e87dde4f1031d66ee83508392b/src/archon_horizon/commands/task.py), [claim transitions](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/claims.py).

## 2. Before claiming

Complete the installation and private-literature setup described on [Installation and Quick Start](Installation-and-Quick-Start). In particular:

- Use your own authenticated `gh` account with collaborator access to the public repository. Fork PRs are not the supported contribution route.
- Work from a named contribution branch, conventionally `work`, based on current main. Do not perform formalization sessions on `main`.
- Install the exact pinned Horizon fork and make both `horizon` and `homalg` available to subprocesses. A similarly named upstream installation is not interchangeable.
- Keep the private literature URL and credentials in local environment or ignored configuration. PDFs, page images and private page transcriptions must remain outside public Git.
- Register a genuinely new document before claiming it. `homalg new-doc` prepares a registration PR; registration and a claim are separate operations. See [Authoring and Formalization](Authoring-and-Formalization).

Useful inspection commands are:

```sh
git status --short --branch
gh auth status
horizon --version
homalg doctor
```

For a fresh, clean clone with no existing `work` branch, create the contribution branch explicitly:

```sh
git fetch origin main
git switch -c work origin/main
```

If a `work` branch or uncommitted work already exists, inspect it and resume the intended branch instead of replacing it. These commands are setup, outside an active formalization session; session commits later use `hgit`.

`doctor` verifies local engine/version/ignore/build-directory conditions. It does not certify GitHub collaborator permissions, model credentials, repository rules or a document's mathematical correctness.

## 3. Preview, publish and wait for a claim

First preview the transition:

```sh
homalg claim Example2000 --chapters 1,2 --days 90 \
  --note 'Inventory, statements and source-faithful proofs for chapters 1 and 2' \
  --dry-run
```

A claim dry run reads current remote ownership and activity, including remote Git operations. It does not create a PR. It can still update fetched local remote-tracking references; it is not an offline operation.

If the preview matches the intended work:

```sh
homalg claim Example2000 --chapters 1,2 --days 90 \
  --note 'Inventory, statements and source-faithful proofs for chapters 1 and 2'
```

The command reads the authenticated identity, refreshes main and the document's status branch, checks effective ownership and the contributor's active/pending claim count, and constructs a claim-only branch in a temporary worktree. It publishes a PR, enables squash auto-merge and normally waits. The user's current branch and unrelated staged work are preserved.

`--no-wait` returns after requesting auto-merge. It does **not** mean the claim is accepted. Inspect the returned PR and wait for its actual merged state. Start formalization only after the claim is merged and your checkout contains the merged record:

```sh
gh pr view CLAIM_PR_NUMBER --json state,mergedAt,url
```

On an idle, clean, already configured contribution checkout, `homalg sync-main` is the supported synchronization command. It performs a merge with document-aware rules; it does not perform a rebase. If this is initial setup, follow the installation page's branch-creation procedure instead of discarding existing work. [Implementation: claim PR creation and scoped worktrees](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/collaboration.py).

## 4. Duration, activity and renewal

At this revision, the tracked policy specifies:

| Rule | Value |
| --- | --- |
| Default and maximum requested claim term | 90 days |
| Minimum requested term | 1 day |
| Activity grace | 14 days |
| Per-holder active plus pending claims | At most 2 |
| Claim timestamp acceptance window used by PR policy | 24 hours |
| Maximum claim PR age used by PR policy | 7 days |

The last two rules protect the acceptance of claim PRs; they do not replace the 90-day claim term. Read current [`taxonomy/policy.yaml`](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/taxonomy/policy.yaml) when working at another revision.

Effective expiry is computed from the stored `expires_at` and accepted status publications, in chronological order. A valid publication made before or at the currently effective expiry can extend expiry to at least that publication time plus 14 days. It does not add 14 days for every publication. A publication after the uninterrupted claim has expired cannot resurrect it.

In the [planning/status-history follow-up](Manual-Version-and-Coverage#planning-and-status-history-follow-up),
a validation context reads each document's locally available status history once,
at a pinned commit object ID; an absent ref stays absent within that context.
Each node's applicable scope check still evaluates claim, policy, time and expiry.
A new context reads the current local ref. This reuse performs no network fetch
and does not change claim acquisition, renewal or submission's live ownership
checks. See [the architecture boundary](System-Architecture#repeated-reads-within-one-operation).

For example, a claim expiring on December 1 with a valid November 28 publication can remain active until December 12. A December 20 publication cannot bridge the resulting gap. Publications from the wrong holder, for another document, before the claim's start, with invalid schema, or more than ten minutes in the future are ignored. Accepted slight future timestamps are clamped to the evaluation time.

Request an explicit renewal before expiry:

```sh
homalg renew Example2000 --days 30 --dry-run
homalg renew Example2000 --days 30
```

A renewal changes the stored expiry to the evaluation time plus the requested term. It is not “add 30 days to the previous expiry.” The renewal CLI accepts the common claim flags, but the implementation updates expiry rather than replacing the existing chapter scope or note. Do not use `renew --chapters ...` as a scope-editing mechanism.

The former holder can request an explicit renewal through a claim PR while still recorded as holder, subject to fresh main and race checks; another contributor can claim an expired record. Automated status publication and formalization submission must never be relied on to revive an expired claim. If ownership changed, stop and resolve it before continuing. [Expiry and transition implementation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/claims.py).

## 5. Plan local work after the merged claim is present

```sh
homalg horizon-init --engine codex
homalg doctor
homalg plan Example2000 --chapters 1,2
horizon task list
horizon task show Example2000.T.1 --json
```

Use `--engine claude-code` when that is the intended harness. Model, effort and transcriber-model choices are explicit configuration choices; do not invent a model identity for audit records.

The planner uses the cached GitHub identity and the locally available claim/activity evidence. It restricts requested chapters to the claim's chapter scope. This is why “the PR exists somewhere” is insufficient: the accepted claim must be available locally. `--no-claim` is accepted only for synthetic documents and is not a shortcut for a real paper.

A task name has the form `DocKey.STAGE.N`. The number is generated from source structure; discover actual IDs with `task list` rather than deriving them from page numbers. Read `task show` before starting. Its objective and explicit files are binding.

```sh
horizon run Example2000.T.1 --rounds 1
# Or let the scheduler select all eligible queued tasks:
homalg workflow next Example2000 --json
horizon run ACTUAL_READY_TASK --rounds 1
```

Quote `'*'` so the shell does not expand it into filenames. Prefer generated HomAlg tasks for formalization: an ad hoc `horizon run .` does not acquire a document claim or create the missing HomAlg stage metadata.

`homalg plan Example2000 --advance` creates newly eligible tasks. It preserves existing task statuses and scopes and does not silently requeue blocked work. Changing a chapter plan while its existing tasks remain unfinished is rejected. Do not hand-edit a task to enlarge its write set.

## 6. Collaborate inside a claim

The default is one run per workspace. A run can delegate independent review or bounded support work, but each agent must receive an explicit role, source material, author identity and file boundary. “Review your own result under another name” is not independent review.

Use local communication during a run:

```sh
horizon inbox add --kind conversation --to horizon --node Example2000.Thm_1 \
  --body 'Independent review requested

Please assign a reviewer who did not author the current statement. Compare the reviewed source page and the current Lean declaration; retain author-session provenance.'

horizon inbox list --mine
horizon inbox show I-0001 --json
horizon inbox comment I-0001 --body 'The statement report is ready; the unresolved finiteness hypothesis is described in the report.'
```

Use the actual returned inbox ID. A node or task scope determines what an item concerns; `--to` determines its audience. Valid recipients include `horizon`, `human`, `project:HomAlg`, `task:TASK_ID` and `run:RUN_ID`. There is no generic `--to agent` recipient. Do not put private whole-page text or credentials in a discussion that may later be archived for submission.

Local graph comments record mathematical attempts; task comments record task progress. Neither one creates a fidelity lock. See [Agent Workflows](Agent-Workflows) for the exact graph-comment command and attempt rules.

The fork also supports optional concurrent session ledgers with isolated source checkouts and conflicting-scope refusal. This is an advanced configuration, not permission to run several writers in the default shared checkout. Private transcription and explicitly shared authored scopes use serial mode. Conflicting landings preserve a recovery checkout instead of overwriting the canonical source. [Pinned concurrency contract](https://github.com/YijunYuan/homalg-horizon/blob/df21eed9a35ff3e87dde4f1031d66ee83508392b/docs/HOMALG.md).

## 7. Handover and release

There is no dedicated `homalg handover` command. A practical handover is a documented sequence:

1. Finish or stop active sessions and retain their local ledger and private backups.
2. Record exact completed scope, current declarations, remaining named `sorry` obligations, open disputes, source-review state, latest successful checks and recovery locations.
3. Submit reviewable public work while the current claim is still active. Arrange private-source access through the private repository; public PRs must not contain the source PDF or whole transcriptions.
4. Have the current holder release the claim, or wait for effective expiry. Let the next holder's claim PR be checked against fresh main; do not merely edit the `holder` field in a formalization branch.
5. The incoming contributor waits for the accepted claim and synchronizes before planning.

To relinquish ownership without a combined formalization submission:

```sh
homalg release Example2000 --dry-run
homalg release Example2000
```

To include release with a final scoped formalization PR:

```sh
homalg submit Example2000 --release-claim
```

Release is effective when the corresponding PR is merged. With `--release-claim`, unresolved eligible local issues may require the explicit human escalation flow after PR creation. Inspect returned PR state if the final escalation phase stops; do not create duplicate submissions blindly.

A public handover note should identify stable node IDs and proof obligations. It should not include raw model transcripts or imply that a settled stage proves every theorem.

## 8. Submit a document update

A typical operator sequence after sessions have ended is:

```sh
horizon ps --json
homalg status --doc Example2000
homalg validate --doc Example2000
homalg review-summary --doc Example2000 --base origin/main
homalg submit Example2000
```

A configured real-document submission requires an idle engine and a successful latest after-session validation report. The implementation does not require every local task to be `done`; staged submission can preserve explicitly unfinished mathematics. The resulting Lean validation, review locks, scope and claim checks still apply.

`submit` snapshots selected document work, forces the private backup, creates `formalize/Example2000-N` from current main in a temporary worktree, copies permitted document paths, merges vocabulary additions by stable ID, regenerates roots and extracted metadata, exports Lean, and validates. It archives related local inbox records and graph comments into the document's `run-log`, publishes numeric status, then rechecks live claim ownership after the potentially long build. A normal submission renews the active claim in the proposed PR; `--release-claim` proposes its removal. An expired or transferred claim aborts this path.

The PR is a proposal, not a merged result. Required GitHub checks and protected-path ownership remain separate from the independent mathematical review policy. Inspect the actual newest PR head and CI state. A new push can invalidate earlier owner approval. Changes to existing vocabulary require the maintenance route; append-only additions do not authorize rewriting existing records. [Submission implementation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/collaboration.py), [PR checks](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/pr_checks.py).

## 9. Diagnose common collaboration failures

| Symptom | What to check | Appropriate next step |
| --- | --- | --- |
| “Actively claimed by …” | Current main holder and effective activity expiry | Coordinate a handover or choose another document; do not bypass the claim |
| Claim PR exists but planning rejects ownership | Merge state, local claim record, cached login | Wait for merge and synchronize accepted state |
| Active/pending limit exceeded | Both merged claims and outstanding claim PRs | Finish/release work or resolve the pending PR; repeated retries do not change the limit |
| Requested chapters exceed claim | The merged claim's `scope.chapters` | Correct the plan; do not enlarge the task scope manually |
| Status publication says `claim-inactive` | Current main ownership and expiry | Stop assuming the local claim is authoritative; inspect current ownership |
| Submit says the latest session validation has errors | `.archon-horizon/overlay/validate-KEY.json` and session `hooks.log` | Fix the reported errors and complete the normal hook path |
| Submit fails after a long build | Fresh claim or backup result, not only Lean output | Preserve work; resolve the actual failure before retrying |
| Sync refuses a conflict | The conflicting path and its owner | Review the conflict explicitly; no blanket reset or force push |

For command syntax, consult [CLI Reference](CLI-Reference). For the protected human actions, continue to [Human Intervention and Reviews](Human-Intervention-and-Reviews).
