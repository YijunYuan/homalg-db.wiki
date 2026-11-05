# Agent Workflows

This is the practical runbook for a local formalization agent and the operator coordinating it. It follows the actual HomAlgDB planner, stage evaluator, hooks and pinned Horizon fork. Read [Task Claiming and Collaboration](Task-Claiming-and-Collaboration) first; a local task is not a substitute for a merged public document claim.

Examples use a hypothetical registered paper `Example2000`, its source chapter `1`, and generated task names discovered from the local task list. Replace these values with your own source metadata. The walkthrough assumes the installation, authenticated contributor account, private source repository and accepted claim are already available.

## Parallel preparation and explicit dispatch

The [workflow optimization overlay](Parallel-Workflow) keeps the normal claim,
stage and outer-session gates. A coordinator may assign disjoint node drafts to
`homalg workspaces` workers with independent checkouts, ledgers and build state.
This is separate from Horizon's optional native session isolation; it does not
raise scheduler limits or enable nested task/run launches.

Use `workflow prepare` for a stable authored task, verify its current inputs,
obtain actual independent per-node reports, then `workflow review-snapshot` and
`review-fidelity-batch` with the real provenance. Use repeated `prepare --node` to freeze one actual author's
subset per delivery; never
invent one author session for work written by several agents. A reviewer hash
checker is not an independent mathematical reviewer.

With the statement frontier enabled, statement work is split into
[author and review units](Parallel-Workflow#author-and-review-units). An author
unit writes, compiles and delivers; it runs only scoped checks and leaves review
to a separate review unit. The generated objectives come from
`horizon/tasks/statement-author.md` and `horizon/tasks/statement-review.md`.

`homalg plan KEY --proofs deferred` persists statement-only scheduling for new
proof tasks. Existing PROOF tasks remain unchanged. `homalg workflow next KEY`
returns read-only recommendations; select a real ready native task explicitly.
After the prescribed stage check and task-status action, the native lead preserves
its evidence and returns control to Horizon. It must not manually invoke
`after-session` or add an extra `plan --advance` as finalization. The engine runs
the configured outer hook, including eligible advance planning. The outer
coordinator verifies its actual scope/private, validation, evaluation and resulting
task-state records before reporting acceptance. See the
[complete execution sequence](Parallel-Workflow#delivering-a-task-for-independent-review).

## 1. The working surfaces

| Surface | Read or write during normal work | Purpose |
| --- | --- | --- |
| `HomAlg/KEY/LocalId.lean` | Authored, within task scope | Source excerpts, metadata and Lean declarations |
| `literature/KEY/document.yaml`, `inventory.yaml`, `reviews/` | Authored, according to the task and review role | Document structure, source inventory and attributable reviews |
| `references/KEY/` | Private, restricted page scope | Page images and reviewed visual transcriptions |
| `.archon-horizon/tasks/items/` | Through supported task commands | Local task objectives, states and scopes |
| `.archon-horizon/runs/` | Inspect logs; let the engine maintain them | Run/session audit trail, checks and hook results |
| `.archon-horizon/overlay/` | Inspect derived runtime evidence | Validation reports, current local graph status and planner state |
| `hgraph/`, `blueprint/`, generated roots and `nodes.json` | Generated through tools/hooks | Projections of authored source and compiled facts |
| `hgit` ledger | Commit authorized session work | Preserve session history independently of public Git |
| User `.git` and public GitHub | Operator/submission workflow | Contribution snapshots, claims and reviewed PRs |

Do not write a desired headline into metadata or mark a task `done` to make a stage appear complete. Compiled evidence and source review determine status. The planner and evaluator read the source again. [Engine integration](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/docs/ENGINE.md), [runtime and stage implementation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/stages.py).

## 2. An end-to-end start-to-submit walkthrough

### Step A: establish the real prerequisites

From the intended contribution checkout:

```sh
homalg doctor
homalg literature sync
homalg ingest-pdf Example2000
homalg horizon-init --engine codex
homalg plan Example2000 --chapters 1
horizon task list
```

If the workspace is already initialized with the intended harness, do not reinitialize just to begin another round. `--engine claude-code` selects the other supported harness. Optional `--model`, `--effort` and `--transcriber-model` must reflect actual operator choices. The default template allows one parallel session and does not authorize nested task/run launches.

Review `document.yaml` before assuming its page ranges are usable. `source.pages` is printed pagination. Private file names and transcription task pages use PDF indices, obtained by adding `pdf.page_offset`. A PDF beginning at printed page 58 may therefore have `page_offset: -57`; printed page 59 is PDF page 2.

The initial planner creates only eligible tasks. Seeing transcription tasks without theorem tasks is expected.

### Step B: dispatch one bounded transcription task

```sh
horizon task show Example2000.T.1 --json
horizon run Example2000.T.1 --rounds 1
```

Read the task's exact page list. Transcription chunks contain at most five PDF pages; do not extrapolate a task's pages from its numeric suffix. The transcriber reads rendered page images visually, writes faithful private LaTeX page files with provenance comments, then lands the exact bytes:

```sh
homalg transcription land Example2000 --pages 2-6 \
  --session "$ARCHON_HORIZON_SESSION" --engine codex
```

The command above is for an actual session assigned PDF pages 2–6; use the task's page list in real work. If that environment variable is absent, use the recorded actual author session identity, not an invented replacement.

Assign a genuinely different reviewer to compare those bytes with every image. After a complete satisfactory comparison:

```sh
homalg transcription review Example2000 --pages 2-6 \
  --status satisfactory --by ACTUAL_INDEPENDENT_REVIEW_SESSION
homalg transcription status Example2000 --json
```

The code rejects the transcriber's session as reviewer. A mismatch requires correction, relanding and a new review; a disputed page requires human adjudication. The first stage is complete only when all its assigned pages have current reviewed bytes. See [Authoring and Formalization](Authoring-and-Formalization) for page format and provenance rules.

### Step C: inventory and source dependency tasks

After the transcription task and hook have completed:

```sh
homalg plan Example2000 --advance
horizon task list
horizon task show ACTUAL_INVENTORY_TASK --json
horizon run ACTUAL_INVENTORY_TASK --rounds 1
```

The inventory agent accounts for numbered and unnumbered source items, definitions, constructions, remarks, footnotes and cited results. Each disposition names a stable node or explains an omission. A page must not be marked complete while its referenced nodes are missing. Foundation suggestions must be assessed against the source and become evidenced proposals or be removed if irrelevant; template `draft` entries block inventory completion.

When inventory evidence is complete, advance again and run the generated DAG task. It fills source statement/proof text and declared dependencies. Proof annotations of the form ``[uses `Example2000.Lem_1`]`` must match `deps.proof`. A successful import graph alone does not establish that the document's proof route was captured.

```sh
homalg plan Example2000 --advance
horizon task show ACTUAL_DAG_TASK --json
horizon run ACTUAL_DAG_TASK --rounds 1
```

### Step D: first definitions, cited boundaries and independent review

Once the source DAG is ready, the planner can expose definition-statement tasks and, after the selected DAGs are ready, a cited-statement task. Each main declaration must be real, named, source-faithful and compiled. A definition may not be a hollow wrapper around a missing theorem.

The author supplies a clear source-to-Lean dictionary and calls targeted checks. A separate reviewer reads the source, current definitions and compiled statement, appends a substantive report, and records the review using their actual identities:

```sh
homalg review-fidelity Example2000.Def_object --by ACTUAL_REVIEWER \
  --session ACTUAL_REVIEW_SESSION --author-session ACTUAL_AUTHOR_SESSION
```

Foundation and early-checkpoint operations write `document.yaml`, and foundation reports use `reviews/foundations.md`. Perform them at an authorized coordination boundary with those files in scope; a generated STMT task normally grants only node files and per-node reports. Policy permission does not enlarge that task. The operator can coordinate the separate review action without performing the mathematical review personally. Do not add arbitrary write globs to an existing task.

For each proposed foundation, the independent reviewer writes a notion-specific comparison in `literature/Example2000/reviews/foundations.md` and records it by one-based index:

```sh
homalg foundations list Example2000
homalg foundations review Example2000 1 --by ACTUAL_REVIEWER \
  --session ACTUAL_REVIEW_SESSION --author-session ACTUAL_FOUNDATION_AUTHOR_SESSION
```

After the first chapter's definition group has complete current reviews and every foundation is currently confirmed:

```sh
homalg plan Example2000 --early-review-ok --by ACTUAL_REVIEWER \
  --session ACTUAL_REVIEW_SESSION --author-session ACTUAL_AUTHOR_SESSION
```

These are routine independent-agent gates under the enabled policy. No human approval is required merely because a node is a first-chapter definition, a foundation, or a fully explained deviation. They are not self-review commands: the reviewer must actually be distinct. Unresolved disagreements follow [Human Intervention and Reviews](Human-Intervention-and-Reviews).

### Step E: theorem statements and proof work

```sh
homalg plan Example2000 --advance
horizon task list
horizon run ACTUAL_THEOREM_STATEMENT_TASK --rounds 1
```

The statement author writes the literal claim, all hypotheses and a meaningful principal declaration. A theorem may still contain a named, documented `sorry` during this stage. The reviewer locks the current statement only after checking it recursively against the source and approved foundation boundary. A build establishes elaboration, not fidelity.

After both definition and theorem statement groups satisfy their gates, planning with `proofs: included` creates newly eligible proof tasks. With `--proofs deferred`, continue statement/source prerequisites and retain existing proof-task state; do not dispatch a deferred proof task merely because it is still queued. The proof agent follows the document's construction and proof route. Elementary Mathlib lemmas and approved foundations can support the argument; an unrelated equivalent theorem cannot silently replace it.

```sh
horizon run ACTUAL_PROOF_TASK --rounds 1
homalg stage-check ACTUAL_PROOF_TASK
homalg status --doc Example2000
```

For an unfinished route, record a precise mathematical attempt on the actual node:

```sh
horizon graph -p HomAlg add comment label:Example2000.Thm_1 \
  --content 'attempt: Reduced the source argument to extension of the coefficient derivation. The remaining step is proving compatibility with the quotient relation; no additional hypothesis has been added.'
```

This command is `graph add comment`, not `graph comment`. The wrapper records session provenance in a real run. Repeating three comments in one session does not create three distinct attempts.

### Step F: inspect the final session and submit as operator

Let the session and its hook finish. Then inspect:

```sh
horizon ps --json
homalg status --doc Example2000
homalg validate --doc Example2000
homalg review-summary --doc Example2000 --base origin/main
```

Read the last session's `hooks.log` and `.archon-horizon/overlay/validate-Example2000.json` when a command reports a problem. A configured real-document submit requires the latest after-session validation to be successful; manually running a command or changing task status is not a replacement for missing hook evidence.

When the contribution is ready for its authorized publication:

```sh
homalg submit Example2000
```

Use `--release-claim` only when ending the claim. Submission publishes a scoped PR and requires a working private backup. It can contain honestly reported unfinished proof obligations; it cannot silently convert them into proof-complete nodes. Inspect the PR, required checks, remaining `sorry` list and protected-path review requirements. See [Task Claiming and Collaboration](Task-Claiming-and-Collaboration) for merge and handover details.

## 3. Exact stage gates

| Stage | Work produced | What current implementation checks |
| --- | --- | --- |
| `T` | Visual transcription and independent page review | Every assigned PDF page is currently `reviewed` |
| `INV` | Complete page inventory and foundation proposals | Assigned pages marked complete, no foundation remains `draft`, document fast validation has no errors |
| `DAG` | Source text and statement/proof dependencies | Relevant Statement or Proof is nonempty and not a TODO; proof `[uses ...]` references equal declared proof dependencies |
| `CITED` | Formal statements of external results with provenance | Fresh principal declarations, completed source citation, current satisfactory review locks/reports, full validation |
| `STMT` | Source definitions and theorem types | Fresh principal declarations, current satisfactory locks/reports, full validation; a confirmed source error is handled as an explicit error outcome rather than a satisfactory lock |
| `PROOF` | Proved results or honestly settled remaining work | Compiled closure evidence and full validation; see the precise distinction below |

The planner additionally controls eligibility: reviewed pages precede inventory; completed inventory precedes a chapter's DAG; the selected DAGs precede the cited task; accepted early review and completed cited/DAG prerequisites precede theorem statement tasks; completed statement groups precede proof tasks. A newly proposed or stale foundation blocks further advancement again.

**PROOF task completion is not synonymous with “all proofs finished.”** The evaluator accepts a fresh `proof-complete` node, a confirmed error, or a fresh `statement-complete` node with at least three distinct session-tagged `attempt:` comments. It also closes locally proved nodes whose outstanding in-task dependencies are already settled. These rules bound work and retain honest unresolved mathematics. The public node still exposes its real compiled state and remaining obligations.

Separately, the after-session progress counter blocks a task after three consecutive sessions without stage-relevant evidence progress; each such session also lowers its priority unless other unaccepted statements depend on its nodes. These are different counters: distinct recorded mathematical attempts can settle a statement-level proof task; repeated sessions with no evidence progress can block a task. Neither count manufactures a proof. [Planner](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/planning.py), [stage evaluator](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/stages.py), [progress handling](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/lifecycle.py).

## 4. The inner loop for an agent

1. Read `AGENTS.md`, `HomAlg/AGENTS.md`, the applicable playbook, task objective, explicit files, source pages and existing node/review history.
2. Inspect the local inbox and graph context. Resolve routine implementation questions from the source and code; raise genuine ambiguities with concrete evidence.
3. Make one reviewable change inside scope. Preserve permanent IDs, source claim, generality and actual author provenance.
4. Check the smallest meaningful Lean target through Horizon:

   ```sh
   horizon check HomAlg.Example2000.Thm_1
   ```

5. Use fast checks for authored changes, and full compiled validation when the change needs it:

   ```sh
   homalg extract --doc Example2000
   homalg validate --fast --doc Example2000
   homalg validate --doc Example2000
   ```

6. Record exact progress and remaining work. An independent reviewer, not the author, creates satisfactory review evidence.
7. Commit only authorized session files through the engine ledger, using its injected `hgit` wrapper:

   ```sh
   hgit status --short
   hgit add -- HomAlg/Example2000/Thm_1.lean
   hgit commit -m 'formalize(Example2000): prove the source reduction'
   ```

`hgit` is generated under the workspace's `.archon-horizon/bin`; it is not a separately installed wheel executable. The engine supplies it to sessions. Do not replace it with plain `git commit` during formalization merely because it is absent from an unrelated terminal's PATH.

Do not run direct `lake build` during an active run. `horizon check`, HomAlg export and full validation coordinate on `.archon-horizon/cache/checks/workspace.lock`. A waiting check is not necessarily stuck; another check may hold the resource slot. Do not delete the lock file or wrap a nested export in another acquisition of the same lock. `horizon check` without targets runs the configured active-document build, including orphan auxiliary/cited leaves.

## 5. What the hooks actually do

Before a round, configured hooks generate scoped blueprint/graph input and capture the private-source baseline. After a session, HomAlg performs the following sequence:

1. Check the ledger interval against the task's immutable source scope.
2. For transcription tasks, compare private files and metadata with the snapshot; restore forbidden changes byte-for-byte, preserve preexisting staged/unstaged/untracked state, and commit only allowed page changes.
3. Regenerate the document root and authored `nodes.json`.
4. Export fresh Lean evidence through the shared build lock. If compilation fails, record that failure and run available fast checks without pretending compiled coverage succeeded.
5. Validate and write `.archon-horizon/overlay/validate-KEY.json`; create deduplicated local diagnostics for errors.
6. Refresh the document's runtime graph/status overlay.
7. Evaluate the task and update progress/attempt counters; preserve blocked state unless its evidence is now complete.
8. Plan newly eligible work without silently broadening existing scopes.
9. Attempt throttled numeric status publication and private backup, retaining failures for retry.

Ordinary hook stdout is empty; diagnostics go to `hooks.log`. A source-scope violation returns exit code 4 with `{"violations":["relative/path"]}`. The fork restores exactly those paths from the session's start tree, preserves allowed work, records a scope-revert ledger commit, requeues the task and reruns the hook once. It does not reset the entire repository.

Do not invoke `after-session` manually inside the native lead session. An explicitly authorized external recovery operator must use the real recorded task, session directory and start/end ledger SHAs. A guessed interval can audit the wrong changes. [Hook implementation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/lifecycle.py), [fork rollback contract](https://github.com/YijunYuan/homalg-horizon/blob/df21eed9a35ff3e87dde4f1031d66ee83508392b/docs/HOMALG.md).

## 6. Recovery without destroying evidence

| Situation | Inspect | Recovery |
| --- | --- | --- |
| Interrupted run or lost terminal | `horizon ps --json`, latest session metadata/logs | `horizon run --resume latest`, or the exact run ID |
| A genuinely stuck local run | Process owner and run ID | Operator uses `horizon ps --kill RUN_ID`; logs/state remain available for resume |
| Check waiting for resource slot | Other live checks and their recorded output | Wait for the current build; stop only an identified owned process when necessary |
| Scope rollback | Reported relative paths and start/end ledger interval | Reapply only authorized changes in a new session; do not reintroduce forbidden bytes |
| Three-session stall | Task history, attempt comments and evidence | Decide a new route or resolve the missing input; then explicitly requeue the task if appropriate |
| Stale statement/foundation lock | Current source, review report and compiled hashes | Have an independent reviewer examine the new content and record a new review |
| Private push or numeric status push failed | `hooks.log`; local commits remain | Retry the configured backup/publication after resolving connectivity/ownership |
| Concurrent landing conflict | Session metadata and preserved recovery checkout | Review both versions and land a deliberate resolution; do not overwrite the canonical worktree |
| Run died before an isolated session landed | `horizon sessions list` | `horizon sessions land ID` on an idle engine; see [Parallel Workflow](Parallel-Workflow#recovering-an-interrupted-session) |

An operator can requeue a task after addressing its actual blocker:

```sh
horizon task comment TASK_ID --body 'The missing source page was reviewed; the next session should use the corrected sign in equation (3).'
horizon task set TASK_ID --status queued
```

Do not requeue an unresolved mathematical dispute as if it had been decided. `plan --advance` intentionally leaves blocked tasks alone.

## 7. Status, backups and communication boundaries

`homalg publish-status KEY` sends schema-validated numeric progress to `status/KEY`, after checking current main ownership. Its normal throttle is 60 minutes (`HOMALG_STATUS_MIN`); `--force` bypasses the interval, not ownership checks. It neither uploads source pages nor proves a claim is still active without the remote check.

For the [local backup-routing follow-up](Manual-Version-and-Coverage#backup-routing-follow-up), `homalg backup` commits changed owned-document archive paths in `.archon-horizon/vcs/workspace.git` when that ledger exists, then pushes the exact source commit to `backup/<login>/work`. This route preserves user Git HEAD/index; a checkout without a ledger retains ordinary user-Git backup behavior. Invalid/symlinked ledgers or inherited repository/index redirection are refused. Resolve a named remote read-only through the user's checkout; the selected work-backup target must be single and distinct from all configured public-origin fetch/push URLs.

The private literature checkout first pushes its own current named branch to its own origin from its own working directory. A later work-backup failure does not undo that push or local commits. The normal throttle is 360 minutes; `--force` requests an immediate attempt and never enables force-push. Inspect `backed_up`, `reason`, `operation`, `source` and `source_commit`. A divergent old backup branch is a non-fast-forward failure to resolve deliberately, not permission to rewrite remote history. Numeric status publication is a separate command with its own `published` result. The [CLI contract](CLI-Lifecycle#homalg-backup) and installed source revision determine which routing is active.

Full related inbox records and graph comments are archived under `literature/KEY/run-log/` during submission. These discussions can become public with the PR. Raw harness transcripts, page images and full-page private transcription files are not that archive. Keep private material out of publishable discussion records. [Publication implementation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/publishing.py).

During mathematical sessions use the local inbox. Do not create GitHub issues, invoke graph review publication, or send external messages opportunistically. The submission/status/backup lifecycle and explicit human escalation are the documented publication paths.

## 8. Reusable agent prompt templates

The following are assignment templates, not approval records. Replace every bracketed value with real scope and identities before dispatch.

### Source statement author

```text
Task: [exact generated task ID]. Author session: [actual session identity].
Allowed files: [explicit task scope]. Source: [private PDF page images and current reviewed page files].
Read AGENTS.md, HomAlg/AGENTS.md, the task record and existing reviews.
Implement the source statement with its exact definitions, hypotheses, generality and construction.
Preserve the printed Statement/Proof excerpts and document source-to-Lean choices.
Use Cited nodes for source-invoked external results and separate Bridge nodes for comparisons.
Do not add assumptions encoding the desired conclusion or hollow definitions.
Check via horizon check and report remaining named sorry declarations honestly.
Do not review your own work, write human fields, enlarge scope or publish externally.
Return changed paths, compiled declaration names, source locations and precise unresolved questions.
```

### Independent fidelity and honesty reviewer

```text
Review [node IDs] authored by [actual author session(s)]. Your independent session is [actual reviewer identity].
You did not author the current statements. Read the page images, reviewed transcription, Lean definitions,
foundation boundary and latest compiled declarations. Follow definitions recursively to that boundary.
Compare every hypothesis, quantifier, construction and conclusion; inspect proof-route differences.
For structures/classes/instances, also check hidden theorem assumptions, vacuity and sorry/axiom dependence.
Append substantive source-fidelity and required honesty blocks with actual session provenance;
the same reviewer writes both blocks for its nodes.
Use partial/mismatch/unverified/needs-adjudication when appropriate; do not invent satisfactory evidence.
Only after satisfactory independent review, run the policy-enabled review command with matching identities.
Escalate unresolved mathematical/source disagreements locally; do not impersonate a human.
```

### Proof agent

```text
Prove [node] in task [ID], within [files]. The current statement and reviewed source construction are fixed.
Follow the printed proof route and declared source dependencies. Use approved foundations and elementary
Mathlib steps without substituting a different theorem for the document's argument.
If a source step fails, isolate the exact obligation or counterexample and preserve the original claim.
Record real unsuccessful routes as session-tagged graph comments beginning 'attempt:'.
Use horizon check; preserve author/reviewer history and existing human decisions.
Report compiled results, inherited cited obligations, remaining internal sorry and any scope blocker.
```

### Recovery or handover agent

```text
Inspect task [ID], run [ID], session [path], hooks.log, validation overlay and ledger interval [start,end].
Identify the actual failed gate before changing anything. Preserve staged/untracked work and private snapshots.
Recover only authorized files; do not delete locks, reset the repository or fabricate successful checks.
If the problem is mathematical/source disagreement, prepare the evidence packet for adjudication.
Return a concrete recovery result and any remaining decision, including exact paths and commands checked.
```

## 9. Pinned Horizon command map

This is the subset used by the HomAlg workflow; consult the installed `--help` before using a different version.

| Command | Practical role |
| --- | --- |
| `horizon --version` | Verify the required HomAlg fork |
| `horizon task list`, `task show ID --json` | Read task IDs, objectives, scope and comments |
| `horizon task comment ID --body '...'` | Add a concise progress note |
| `horizon task set ID --status queued` | Explicitly requeue after a resolved blocker |
| `horizon run ID --rounds 1` | Run a selected generated task |
| `horizon run '*' --rounds 1` | Run eligible queued tasks; explicit selection is preferred when proof work is deferred |
| `horizon run '*' --rounds 50` | Long unattended run; in isolated mode it runs `max_parallel_sessions` concurrent lanes |
| `horizon run '*' --lanes N --rounds 50` | Explicit lane count; see [Parallel Workflow](Parallel-Workflow#concurrent-lanes) |
| `horizon run ID --dry-run` | Inspect dispatch without launching a session |
| `horizon run --resume latest` | Resume an interrupted run or append rounds according to run state |
| `horizon ps --json`, `ps --kill RUN` | Inspect or deliberately stop an identified run |
| `horizon check MODULE` | Serialized targeted Lean check |
| `horizon check` | Build configured active document roots and orphan leaves under the same lock |
| `horizon dashboard` | Inspect the private local dashboard, default loopback port 8765 |
| `horizon ledger status` | Inspect the private ledger; it is not the user repository status |
| `horizon roadmap list`, `roadmap show ID` | Inspect planner milestones and linked work |
| `horizon freeze list` | Inspect enforced dispatch freezes |
| `horizon graph -p HomAlg get label:KEY.Node` | Read local mathematical context |
| `horizon graph -p HomAlg add comment label:KEY.Node --content '...'` | Record a local attempt or explanation |
| `horizon inbox list --mine`, `show ID --json`, `comment ID --body '...'` | Read and participate in local coordination |
| `horizon inbox add --kind conversation --to horizon --body '...'` | Request routine independent coordination |
| `horizon inbox add --kind issue --to human --body '...'` | Request attention for a concrete unresolved operational issue |

`task add/remove/set` exist, but ordinary HomAlg stage work should preserve planner-generated scope and metadata. The existence of a generic Horizon command does not authorize bypassing HomAlg's policy. [Pinned CLI source](https://github.com/YijunYuan/homalg-horizon/tree/df21eed9a35ff3e87dde4f1031d66ee83508392b/src/archon_horizon/commands).

### Inbox ownership, read state and protections

`horizon inbox dm task:TASK_ID human --body 'Concrete coordination question'` creates a local conversation for the specified participants. For a longer message, provide its title, a blank line and the concrete question in the body. `horizon inbox read ID` and `unread ID` manage read state for the current reader; showing an item can acknowledge it. `horizon inbox own ID --mine` assigns ownership to the current task, while `--shared` makes it shared. Ownership and audience are distinct; use them deliberately rather than hiding a workspace-wide blocker in a private task item.

A local `protection` inbox item is standing guidance. An enforced freeze is configured separately, for example by an operator:

```sh
horizon freeze add file 'HomAlg/Example2000/Def_object.lean'
horizon freeze list
horizon freeze remove file 'HomAlg/Example2000/Def_object.lean'
```

Freeze commands change local configuration and apply at dispatch boundaries. They are useful when a reviewed API must remain stable, but an agent must not remove an operator's freeze to make its own task runnable. A textual inbox protection does not provide the same mechanical dispatch enforcement.

`homalg blueprint-tex --active` followed by `horizon graph -p HomAlg sync` regenerates/imports the graph projection at an authorized boundary. During isolated concurrent sessions the hooks own the canonical projection; an isolated checkout holds its own copies of `hgraph/` and `blueprint/`, so regenerating there updates only that session's view. Local graph `add review` attachments can communicate a Maths/Lean judgment, but only the HomAlg fidelity command writes the required source lock. Graph review publication and generic GitHub synchronization are outside the autonomous mathematical-session workflow.

The dashboard contains private session data. Keep it on loopback unless an operator deliberately configures a protected remote access path. A static dashboard export is private diagnostic output, not the public HomAlgDB site; consult [Security and Privacy](Security-and-Privacy) before exporting or sharing it.
