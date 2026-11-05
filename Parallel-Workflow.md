# Parallel Workflow

This guide coordinates preparation, independent review and serial acceptance.
It preserves [source fidelity](Authoring-and-Formalization) and the
[independent review policy](Human-Intervention-and-Reviews). Parallel work does not enlarge a
claim, task scope or foundation boundary.

## Implementation status

See [CLI Workflow](CLI-Workflow) and the [batch fidelity command reference](CLI-Authoring#workflow-optimization-additions) for exact syntax. The [version overlay](Manual-Version-and-Coverage#workflow-optimization-overlay) separates this source update from the older published baseline.

The commands below are implemented in the workflow optimization source tree.
Their integration checks and measured acceptance are recorded separately in
[IMPLEMENTATION.md](Manual-Version-and-Coverage#workflow-optimization-overlay); command availability does not imply that
a published package contains this revision. Earlier acceptance records remain
historical evidence.

## Roles and boundaries

| Role | Owns | Required handoff | Does not establish |
| --- | --- | --- | --- |
| Coordinator | Explicit ownership, dependency order, batch boundaries and final integration | Task scope, actual identities, frozen inputs and check results | Independent mathematical approval |
| Draft author | Assigned node files in an isolated checkout | Exact candidate bytes, dependencies, source anchors and unresolved issues | Permission to modify the canonical checkout or another worker's files |
| Independent reviewer | A substantive report on the exact supplied inputs | Actual author/reviewer identities, per-node verdicts, coverage and input hashes | Acceptance of later edits or a human decision |
| Integrator | Scoped promotion and guarded evidence registration | Actual transaction, build/export, scope and validation results | Broader ownership, proof completion or publication approval |

A reviewer must actually be a separate execution from the author. An operator
may orchestrate an authorized registration without becoming the reviewer; the
stored provenance must identify the person or agent that did the work.
A checker that verifies hashes is not a source-fidelity reviewer.

## Scheduling

1. Read the registered task and identify the dependency frontier. Prioritize
   definitions and constructions needed by later nodes.
2. Assign disjoint, explicit node ownership. Parallelize only work whose required
   dependency inputs are fixed. A shared live source directory is not an isolated
   worker, even when the assigned filenames differ.
3. Prepare bounded batches. Stop growing a batch when its dependency boundary
   changes, an input is unresolved or a reviewer cannot cover it completely.
4. Complete local checks, then freeze the authored inputs delivered for review.
   This author handoff precedes the independent report; it cannot freeze a report
   that has not yet been written. A snapshot identifies bytes; it does not grant
   review, approval or reusable compilation.
5. Obtain complete independent review, including recursive definitions and
   required honesty checks. Preserve source uncertainty and genuine
   mathematical disagreement instead of manufacturing a satisfactory verdict.
6. Freeze the completed reports together with their reviewed inputs for guarded
   registration. Integrate through the canonical boundary and recheck the
   dependency baseline. Any changed input invalidates the relevant handoff until
   the change has been assessed and the required review repeated.
7. Run the real stage and session completion checks. Record their actual outputs
   and resulting task state. A successful subprocess, compilation, promotion or
   review registration alone does not mean the task is done.

Preparation and review can overlap with other isolated work. Acceptance of a
shared canonical state must be coordinated and serialized. A newly approved
definition can unlock several writers; writing additional downstream drafts
against an unsettled definition usually increases rework.

## Concurrent lanes

`horizon run '*' --lanes N` runs N native sessions at once over one shared task queue. It requires `workspace.session_ledger: true`; without `--lanes`, an isolated workspace runs `workspace.scheduler.max_parallel_sessions` lanes (three in the tracked template). Each lane is an ordinary sequential run with its own run log. A coordinator inside the run process hands every lane the highest-priority queued task whose write set does not overlap a task still active in another lane, and marks it `running` before the agent starts. A lane with nothing to start waits while another lane is active, because that session's outer hook may create new ready units; when no lane is active and nothing is runnable, every lane stops.

Most sessions run in an isolated session checkout under `.archon-horizon/session-worktrees/<id>/`. That checkout is the lead's canonical source tree: native draft workers, collection, `horizon check`, exports, review registration and stage checks operate on it, and the engine lands its exact changed files after the lead returns. The build cache, check lock, task and inbox stores and private literature are shared mounts. `hgraph/` and `blueprint/` are session-local copies, so regenerating them inside a session never overwrites the canonical projection. Tracked files that every session regenerates (Lean root import files and each document's `nodes.json`) are listed in `workspace.session_generated`; an isolated session never lands them, and the after-session hook regenerates them from the combined canonical sources. A landed session's `build/` evidence is archived to `build/session-evidence/<id>/`, where `<id>` is the session ledger id in the session's `meta.json`.

Some work must run alone in the canonical workspace: private transcription and other tasks whose scope the isolated landing refuses, and statement units with an open dispute, which planning marks `exclusive` because dispute adjudication, typed errata and owner-decision replay are canonical-workspace operations. An exclusive task starts only when every other lane is idle, and no lane starts anything while it runs. When the highest-priority runnable task is exclusive, lanes finish their current sessions instead of starting lower-priority work; raise a transcription task's priority to schedule it sooner.

Landing, outer hooks, task-state writes and claims are serialized under the workspace boundary lock; builds and exports stay serialized by the shared check lock. A fatal engine stop such as a usage limit stops every lane after its current session. `--resume` continues one run only; restart lanes with `horizon run '*' --lanes N`, which re-queues orphaned `running` tasks when no run process is alive. An interrupted isolated session's unlanded checkout stays under `session-worktrees/` for recovery.

### Recovering an interrupted session

A run process that dies (killed, reaped, host restart) leaves its isolated checkout preserved and its task `running`. Land the checkout before restarting lanes, while no run is live:

```bash
horizon sessions list                      # checkouts, owning session, landed or not
horizon sessions land ID --dry-run         # files that would land
horizon sessions land ID                   # conflict-checked landing + after_session hooks
```

Recovery lands the checkout with the same conflict checks as a normal session end, then runs the `after_session` hooks, which judge and settle the task. A checkout that already landed only gets the hooks it missed. A task left `running` returns to `queued` first; recovery never records a terminal status. The owner is the session that recorded the checkout id when it started. For older sessions it is the unfinished session with the same start commit whose task scope covers every changed file. An unknown or ambiguous owner must be named with `--session RUN/SESSION`; changes outside the task scope refuse the landing.

## Author and review units

With the statement frontier enabled (`homalg plan KEY --statement-frontier`), statement work runs as two kinds of unit. Writing and reviewing in separate sessions lets a lane start the next authoring unit while an earlier delivery waits for review, and gives each reviewer a fixed, compiled input.

| Unit | Created by planning for | Size | Complete when |
| --- | --- | --- | --- |
| Author (`phase: author`, priority `high`) | Ready nodes needing authoring | Up to `--statement-batch-size` primaries (default 12), split into author groups of at most four | Every owned node has a current compiled delivery |
| Review (`phase: review`, priority `urgent`) | Current deliveries awaiting review | Up to 16 primaries; one author delivery is never split | The ordinary statement gate passes: current satisfactory locks and full compiled evidence |

**Author units.** The lead dispatches one node-writer per author group, collects the isolated deliveries and runs only scoped checks: `homalg validate --file`, `horizon check` on the unit's modules, then `homalg workflow prepare` or `prepare-batch`. Preparation builds and exports only the unit's modules and validates the unit with its dependency closure; the engine's outer hook still validates the whole document. Docstrings keep the full source statement and the source's natural-language proof. A ready handoff is recorded under `.archon-horizon/overlay/handoffs/<task>/`.

**Review units.** The lead copies the deliveries with [`homalg workflow handoffs TASK --copy DIR`](CLI-Workflow#homalg-workflow-handoffs) and dispatches source-fidelity reviewers. One reviewer writes both the fidelity block and, where the policy requires it, the honesty block for a node, so no separate honesty reviewer runs. A mismatch is repaired by a new author session with a fresh `prepare` and reviewed again by a different reviewer. Each reviewer's nodes are registered together.

**Freshness.** A delivery binds the nodes' import and dependency closure, the toolchain and review-policy files, `document.yaml`, the schema files and the selected pages of the inventory and transcription manifest, all named relative to the workspace. Other nodes, other chapters, taxonomy additions or the checkout in which it was made do not invalidate it. Any input it depends on does, and its nodes return to authoring.

**Node states.** Each primary node is in one derived state: settled, active (an open task covers it), awaiting review, parked or needing authoring. A node whose review failed goes back to authoring with the review comments; a second failure parks it for a decision. An open dispute on a delivered node also parks it; planning never sends it to review.

**Upgrading a running document.** On an idle engine run `homalg plan KEY --statement-batch-size 12`, then [`homalg workflow settle KEY --replan --apply`](CLI-Workflow#homalg-workflow-settle). Replanning cancels queued or blocked statement units planned before this split and hands their unsettled nodes back to planning; accepted nodes stay accepted. Tasks whose objective was extended by hand are reported and left alone.

## Node-level settlement

A statement unit batches independent primaries so their shared checks run once. When the exact stage evaluation fails only on some primaries, the outer hook narrows the unit to the primaries that already pass and re-runs the identical evaluation on the narrowed unit. If it passes, the narrowed unit is accepted and the remaining primaries are released to the frontier, which creates a unit for each as soon as its statement interfaces are accepted. Settlement refuses when a failure cannot be attributed to one scoped primary (document validation, export freshness, foundations, cycles), when the narrowed unit fails on its own, or when nothing would remain. Planning never batches a node with an open dispute together with other nodes.

Automatic settlement applies only to units whose objective is still the generated one. A lead or coordinator who extends an objective may attach obligations a stage gate cannot see, such as construction certificates, so such a task settles or closes only when the operator names it with [`homalg workflow settle KEY --task TASK --apply`](CLI-Workflow#homalg-workflow-settle). Released nodes carry the source task's appended guidance and inbox references into their new units, together with a pointer to the source objective. Each settlement is recorded on the task; a re-audit of the settling session's interval keeps the scope that session actually held.

## Evidence and failure handling

Keep actual author and reviewer identities, source locations, complete coverage,
input hashes, unresolved regions and the result of every executed command.
Retain stdout, stderr and return code separately: some tools print version
information to stderr even on success. Do not reconstruct missing timings or
invent native-session metadata for an external operator.

A frozen input set must be checked again at registration. It cannot excuse a
stale report, changed source, altered dependency or replaced toolchain. Batch
registration keeps each node's report and compiled hashes distinct. It does not
convert a mixed or partial set of verdicts into a satisfactory batch.

Author preparation and final review registration are separate operations. A fresh
compile/export performed during preparation does not waive the fresh export at
review registration. Measure both phases and any worker checks rather than
describing the entire workflow as having only one compilation.

On a failed check, stop dependent work and preserve the recovery evidence.
Do not silently continue after a partial mutation, overwrite conflicting files,
restore the whole source tree to evade scope checks, or relabel old evidence as
a review of new bytes. Retain earlier judgments and explain corrections,
including withdrawn false positives.

Human-only confirmations and dispute resolutions retain their existing guards.
Parallel preparation, a snapshot or an agent verdict cannot create protected
human records. Publication and claim ownership remain separate gates.

## Isolated draft workers

Worker creation and promotion require an idle canonical workspace. The external
coordinator performs these steps before starting the formal task run. During an
active native run, parallel read-only review and checks of existing workers can
continue, but creating or promoting workers must wait for the normal idle boundary.
Do not nest canonical runs or bypass the idle guard to integrate a draft.

Create workers from a clean public working tree matching the canonical
`.archon-horizon/vcs/workspace.git` HEAD. This is the source ledger, not the
user's `.git`. Ownership is limited to explicit Lean node files:

```sh
homalg workspaces create draft-a --author ACTUAL_AUTHOR_SESSION \
  --task Example2000.STMT.1 --file HomAlg/Example2000/Def_A.lean --copy-cache
homalg workspaces status draft-a --json
# Author only the assigned files in the returned checkout.
homalg workspaces check draft-a --by ACTUAL_CHECKER --timeout 1800
# At the authorized idle canonical boundary:
homalg workspaces promote draft-a --by ACTUAL_INTEGRATOR
```

Use a real registered task ID. With `--task` and no `--file`, ownership comes
from its explicit Lean leaf paths; supplied files must be a subset. The task's
objective and scope are bound and later changes prevent promotion. Without
`--task`, this is an unbound draft and changes no task state.
`--dependency PATH` can be repeated for additional explicit inputs.
`--copy-cache` copies independent Lake cache files; it does not create shared
hardlinks or symlinks. Imported package sources must be available in the worker.

State lives under `.archon-horizon/draft-workspaces/ID/`. Each worker has its own
checkout, ledger, `.lake` and check lock. Its `.git` pointer resolves only to
its own ledger, preventing nested Git or Lake commands from finding the parent
repository. It does not inherit the live task queue,
private references, hooks or publication configuration. `record.json` retains
the author, source-ledger baseline, ownership and input hashes. Author identities
are recorded provenance, not cryptographic attestations.

`check` invokes the pinned Horizon's real `check` on the owned modules and
requires current source, dependency and toolchain inputs. It retains
`checks/<timestamp>/stdout.txt`, `stderr.txt` and `result.json`. Read the
returned `ok` and `check_current` fields; a subprocess return code alone is not
accepted evidence. A failed compilation returns exit 3. This check is not source
fidelity, an independent reviewer report or a formal task evaluation.

`promote` requires an idle canonical workspace and holds the native run-policy,
boundary, check and registry locks. It refuses changed owned files, stale
dependencies/check inputs, changed task metadata and writes outside ownership.
It copies only authorized node changes and commits through the source ledger,
preserving the user's Git and unrelated staged work.

The `promotion.json` journal preserves recovery information. Individual file
replacement is atomic, but multi-file promotion is a recoverable transaction,
not a filesystem-wide atomic event. On failure, only still-matching worker
writes are restored; external conflicts remain visible as `recovery-required`.
There is no automatic rebase, recovery or deletion command. Retain the worker
and journal for coordinated recovery rather than overwriting a conflict.
For a stale unintegrated draft with no recovery required, explicitly release
ownership at an idle boundary with `homalg workspaces retire ID --by OPERATOR
--reason TEXT`. Retirement preserves the checkout and all evidence; a new ID can
then acquire the paths. Promoted, already-retired and recovery-required workers
cannot be retired. Do not edit registry state to release a lease.
Promotion does not register fidelity, complete a task or run final session hooks.


## Delivering a task for independent review

After scoped authoring and any worker promotion, use the canonical checkout and
an existing registered `STMT`, `CITED` or `PROOF` task. Each formal node must have
real main declarations. Informal and pruned nodes are omitted from this delivery.
Use a new evidence path under this checkout's `build/`; evidence commands refuse
existing files and paths escaping that directory, including symlink escapes.

```sh
homalg workflow prepare Example2000.STMT.1 \
  --author-session ACTUAL_AUTHOR_SESSION \
  --node Example2000.Def_A --node Example2000.Def_B \
  --out build/delivery-001.json
homalg workflow verify build/delivery-001.json
# The actual independent reviewer now reads the frozen source and writes
# complete per-node reports with the real provenance and required honesty review.
homalg workflow review-snapshot build/delivery-001.json \
  --out build/review-inputs-001.json
homalg review-fidelity-batch Example2000.Def_A Example2000.Def_B \
  --by ACTUAL_REVIEWER --session ACTUAL_REVIEW_SESSION \
  --author-session ACTUAL_AUTHOR_SESSION --snapshot build/review-inputs-001.json
homalg stage-check Example2000.STMT.1
```

`prepare --node` can be repeated to select that actual author's formal nodes
from the registered task; omission selects all formal task nodes. The handoff
orders its selection by task path. Never invent a common author identity for
several authors. Read its exact `node_ids` before registration.

After review, repeated `review-snapshot --node` selects a subset within that
author's handoff, in the order to be passed to the batch command. Split these
snapshots and registration batches by actual reviewer provenance. Omission
selects the whole handoff. The direct snapshot command below is also available
when no author-handoff linkage is needed; it still requires current real reports.

`prepare` performs a fresh compilation/export and structural, dependency and
compiled checks without merging its export into committed `nodes.json`. This is
an author preflight, not full repository acceptance: derived-cache consistency
rules `nodes-json-fresh` and `nodes-json-stale` are explicitly deferred/reported
as skipped here, and remain required in the final stage/session checks. Regenerate
roots when authored module selection changes; do not run an extra export solely
to refresh committed caches before preparation. Inspect `ready_for_review`,
findings, deferred/skipped checks and `pending_review_renewal`.
Only well-formed existing agent locks within the task scope requiring renewal
are reported as pending independent review, including other same-task sub-batches.
Validation still covers the document. Human locks and other validation errors remain
errors. A failed delivery cannot be used by `verify` or `review-snapshot`.

`verify` checks the task objective/scope, formal node selection and normalized author
inputs. It performs no compilation and grants no approval. Write the actual
independent reports after that author handoff is stable. `review-snapshot`
verifies the handoff, binds completed reports and strict compilation inputs, then
verifies the author handoff again. It does not supply a missing review or repair
an unsatisfactory report. Changed author inputs require a fresh delivery and an
assessment of which reviews must be repeated.

After a successful stage check, the native lead performs the prescribed task-set
action, preserves its evidence and returns control to Horizon. It must not manually
invoke `homalg after-session` or add an extra `homalg plan --advance` as a session
finalization step. The engine runs the configured outer hook, including eligible
advance planning. The outer coordinator waits for that hook and verifies its actual
private/scope checks, validation, evaluation and resulting task state before
reporting final acceptance.

An explicitly authorized external recovery operator follows a separate protocol:
retain its actual session directory, identities, start/end ledger SHAs and required
private snapshot and run the same applicable completion checks. This exception
does not move engine finalization into a native lead session. Do not invent native
session metadata or infer completion from a hook exit code alone.

## Choosing the next task and proof scope

```sh
homalg plan Example2000 --proofs deferred
homalg workflow next Example2000 --json
# Select an actual ready task explicitly through the ordinary native runner.
```

`plan --proofs deferred|included` stores the selected mode in the plan overlay;
subsequent `plan --advance` inherits it unless explicitly overridden. Omission
with no previous mode keeps the existing `included` behavior. `deferred`
prevents creation of new `PROOF` tasks. It does not cancel, remove or rewrite
already registered proof tasks or relax any task's completion conditions.

`workflow next` is a read-only recommendation based on current planner
prerequisites and existing compiled evidence. It does not compile, create tasks,
change priorities/status, or dispatch a session. Read-only here permits normal
coordination lock files; it does not mutate authored manifests or task state. It lists `ready`,
`requires_plan`, `running` and `held` separately. Only already queued, currently
eligible tasks appear in `ready`; an eligible proposal in `requires_plan` still
needs ordinary planning. Existing blocked or otherwise held status is preserved.

The order favors ready definitions, cited interfaces and statements, followed by
DAG/inventory/source prerequisites, then proofs. Source batches nearest to
completing a chapter prerequisite come first. The command inherits the plan's
proof mode; `workflow next --proofs ...` overrides only this recommendation.
Use explicit task selection, especially when an old queue still contains proof
tasks that are now deferred.

The [planning follow-up](Manual-Version-and-Coverage#planning-and-status-history-follow-up)
reads node headers and inventory occurrence ranks once per proposal-generation
call. It preserves per-proposal selection/order, `node_ids` for every stage
(including T and INV), rendered objectives and prerequisite evaluation. The next
call rereads those inputs. This is separate from frozen author/review evidence;
it does not reuse an earlier validation verdict, skip a completion gate or cache
an export. [Status-history reuse](System-Architecture#repeated-reads-within-one-operation)
is similarly limited to one validation context, with per-node claim/scope/time
evaluation preserved.

## Registering reviewed nodes together

After actual independent reviews are complete, select unique node IDs from one
document with the same real author/reviewer provenance. Every selected node needs
its own current satisfactory report, including any required honesty review.
Split batches when provenance differs. The snapshot command freezes inputs and
does not compile, approve or modify a node lock. Its output must be a new file
below the local `build/` directory:

```sh
homalg review-fidelity-snapshot Example2000.Def_A Example2000.Def_B \
  --out build/review-inputs.json
homalg review-fidelity-batch Example2000.Def_A Example2000.Def_B \
  --by ACTUAL_REVIEWER --session ACTUAL_REVIEW_SESSION \
  --author-session ACTUAL_AUTHOR_SESSION --snapshot build/review-inputs.json
```

The batch command performs one fresh build/export for the document, validates all
selected reviews, then writes their separate locks under the shared workspace
lock. It returns the per-node locks in `data.locks`. It has no `--human` option;
the existing single-node command and human guards remain available separately.
`--snapshot` is optional at the CLI, but coordinated handoffs should supply it to
bind registration to the exact completed review inputs.

The version-1 `fidelity-input-snapshot` binds the repository, ordered node IDs,
reports and compilation inputs: local Lean sources, package/path dependency Lean
and configuration files, tool selection and available toolchain binaries,
schemas, HomAlg tooling, document/foundation metadata and policy. File fingerprints
include hashes and filesystem identity/times. Touching, replacing or changing a
file and restoring its old bytes can therefore invalidate the snapshot. Do not
manually rewrite the snapshot to make a stale handoff pass.

The context also binds taxonomy/schema metadata, inventory, synthetic source
fixtures and the relevant private TeX pages for selected nodes and their declared
dependencies/local import closure, using printed pages plus the PDF offset.
Author handoffs bind only the relevant page projection and top-level PDF identity
from the transcription manifest; unrelated future-page updates need not stale
that handoff. Final review snapshots bind the full relevant transcription
manifest's hash and filesystem identity, so any manifest change requires a new
final snapshot. Neither command rehashes the full PDF/PNG binaries: their
registered identity is the boundary, not a fresh binary-source verification.

A snapshot made through `workflow review-snapshot` also binds the handoff's actual
`expected_author_session`; batch registration must use that same author session.
The direct snapshot command has no author-handoff binding. Both are input records,
not approval records; the final batch command still checks all report/provenance
requirements. Compilation inputs remain conservative and repository-wide: do not
modify other canonical inputs concurrently with review/registration.

Author-delivery fingerprints are different: they normalize YAML serialization
and omit only a well-formed agent `fidelity.reviewed` envelope. Genuine human,
legacy and malformed review records remain bound. This permits later authorized
agent lock registration without pretending that arbitrary header edits preserve
the author's delivery. Final fidelity snapshots remain strict.

Transactions are recorded in
`.archon-horizon/cache/fidelity-transactions/*.json`. A transaction moves from
`prepared` to `committed`, `rolled-back` or `recovery-required`. On failure,
rollback restores only this batch's writes that still match the expected bytes;
it preserves conflicting external edits. An unfinished journal blocks subsequent
registration until recovery is assessed. These are recoverable multi-file
transactions, not a claim that several files change atomically to every observer.

The workspace lock coordinates cooperating build and registration commands. It
does not make the entire filesystem read-only. Input checks before and after
export and during registration reject detected concurrent edits. Do not run
uncoordinated writers against a frozen review set.

## Transcription boundary

Vision-only transcription may be prepared in explicitly assigned ignored
staging directories, at most five consecutive pages per dispatch. Keep all four
provenance headers and the actual author identity. The independent reviewer must
read every source image and the complete candidate text, including formulas,
footnotes and cross-page fragments. Clearly mark unreadable source symbols.

Staged candidates and their reviews are neither canonical page registrations nor
completed T tasks. Before authorized import, verify exact PDF, PNG and TeX hashes,
scope and genuine author/reviewer separation. Any review reused after import is
valid only for identical reviewed bytes and source inputs. The normal private
snapshot, landing, review, scope and session checks remain required.
Do not copy private page content into public reports or worker metadata.

## Measuring performance without reducing quality

Record measurements for a fixed, identified workload and toolchain:

- Actual elapsed time for preparation, compilation/export, review, registration
  and final validation; distinguish wall time from summed worker time.
- Number of build/export invocations, modules/nodes/pages covered, worker count,
  cache state and exact source/input revisions.
- Full successful and failed command records, test results, skipped coverage and
  recovery outcomes.
- Independent review coverage, stale-input refusals and unchanged scope,
  provenance, protected-field and finalization checks.

Report observed values only. One build/export per registration batch reduces
repeated invocation overhead; it does not promise a numerical speedup or fewer
source comparisons. Compare equivalent inputs and gates before attributing a
timing difference to batching. Synthetic tests, local warm-cache measurements,
real compilation and live workflow acceptance are different kinds of evidence.

## Documentation sources and refresh

| Concern | Authored rules |
| --- | --- |
| Repository entry points | `AGENTS.md`, `CLAUDE.md`, `HomAlg/AGENTS.md`, `README.md` |
| Mathematical and review policy | `docs/CONVENTIONS.md`, `docs/REVIEW_POLICY.md` |
| Runtime and acceptance | `docs/ENGINE.md`, `docs/ARCHITECTURE.md`, `docs/IMPLEMENTATION.md` |
| Focused author actions | `docs/playbooks/` |
| Generated task objectives | `horizon/tasks/*.md` |
| Installed agent and skill instructions | Horizon fork's `src/archon_horizon/subagents/descriptors/` and `src/archon_horizon/skills/` |
| Public manual | Separate HomAlgDB Wiki repository |

Change the authored rule sources, test them, then refresh installed resources
through the supported installation/update path. Do not patch a running
formalization checkout's installed `.claude/` or `.codex/` copies as a substitute
for updating the source templates. Keep pinned release claims accurate: source
changes are not evidence that an older published wheel contains them.
