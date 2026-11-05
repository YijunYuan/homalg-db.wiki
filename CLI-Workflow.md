# CLI: Workflow and Draft Workspaces

These commands describe the [workflow optimization source overlay](Manual-Version-and-Coverage#workflow-optimization-overlay), not the older published baseline. See [Parallel Workflow](Parallel-Workflow) for the required author/reviewer/integrator sequence and unchanged final gates. All commands use the [common reporting and exit conventions](CLI-Reference#reporting-and-exit-codes).

## Commands

- [homalg workflow next](#homalg-workflow-next)
- [homalg workflow settle](#homalg-workflow-settle)
- [homalg workflow handoffs](#homalg-workflow-handoffs)
- [homalg workflow prepare](#homalg-workflow-prepare)
- [homalg workflow review-snapshot](#homalg-workflow-review-snapshot)
- [homalg workflow verify](#homalg-workflow-verify)
- [homalg workspaces check](#homalg-workspaces-check)
- [homalg workspaces create](#homalg-workspaces-create)
- [homalg workspaces promote](#homalg-workspaces-promote)
- [homalg workspaces retire](#homalg-workspaces-retire)
- [homalg workspaces status](#homalg-workspaces-status)

## homalg workflow group

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | `omitted` | no | Explicit checkout root; otherwise search upward. |
| `--json` | flag | no | `false` | no | Emit the common machine-readable report. |
| `--strict` | flag | no | `false` | no | Fail on warning findings; does not invent missing checks. |
| `--help` | flag | no | `false` | no | Show this message and exit. |

```text
Usage: homalg workflow [OPTIONS] COMMAND [ARGS]...

  Prepare stable reviews and recommend eligible work.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.

Commands:
  handoffs         List a task's recorded author deliveries and whether...
  next             Read-only ranking; no task creation, priority mutation...
  prepare          Freshly compile and validate a scoped author delivery...
  review-snapshot  After real reports exist, freeze the final batch...
  settle           Close tasks already satisfied by evidence and settle...
  verify           Verify current author inputs; this is neither an...
```

## homalg workspaces group

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | `omitted` | no | Explicit checkout root; otherwise search upward. |
| `--json` | flag | no | `false` | no | Emit the common machine-readable report. |
| `--strict` | flag | no | `false` | no | Fail on warning findings; does not invent missing checks. |
| `--help` | flag | no | `false` | no | Show this message and exit. |

```text
Usage: homalg workspaces [OPTIONS] COMMAND [ARGS]...

  Create isolated draft workers and integrate checked, owned node files.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.

Commands:
  check    Compile owned modules with the pinned Horizon in the worker's...
  create   Reserve explicit Lean node paths from the current clean source...
  promote  At an idle locked boundary, integrate checked files into the...
  retire   Release a stale draft's ownership, retaining its checkout and...
  status   Show ownership, changed files and whether compile evidence is...
```

## homalg workflow next

**Effects:** Read-only ordering advice; no build or authored/task-state mutation. Coordination lock files may be created.

Uses ordinary planner prerequisites and existing evidence. Returns eligible registered queued tasks separately from unregistered proposals, active tasks and held work. Prioritizes definitions, cited interfaces and statements, then prerequisite DAG/inventory/source batches, then proofs. Source batches nearest to completing a chapter prerequisite rank first. The plan overlay supplies the default proof mode; an explicit override affects only this call. It does not create tasks, change priorities/status or dispatch a session.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | `omitted` | no | Explicit checkout root; otherwise search upward. |
| `--json` | flag | no | `false` | no | Emit the common machine-readable report. |
| `--strict` | flag | no | `false` | no | Fail on warning findings; does not invent missing checks. |
| `KEY` | text | yes | `—` | no | Registered document key. |
| `--proofs` | choice: deferred, included | no | `omitted` | no | deferred or included. workflow next overrides only this recommendation; plan persists the mode. |
| `--help` | flag | no | `false` | no | Show this message and exit. |

### Example

```sh
homalg workflow next --help
```

This example captures syntax only; follow the actual [execution sequence](Parallel-Workflow#delivering-a-task-for-independent-review) with real task/node/session values.

**Result data:** doc_key, proofs, read_only:true, evidence, ready, requires_plan, running and held.

**Common errors:** Invalid/missing document, malformed plan/task state or unavailable prerequisites.

<details>
<summary>Complete help captured from the workflow implementation</summary>

```text
Usage: homalg workflow next [OPTIONS] KEY

  Read-only ranking; no task creation, priority mutation or automatic dispatch.

Options:
  --repo DIRECTORY              Checkout root; by default search upward from the
                                working directory.
  --json                        Write a machine-readable JSON report.
  --strict                      Fail on warnings as well as errors.
  --proofs [deferred|included]
  --help                        Show this message and exit.
```

</details>

## homalg workflow settle

**Effects:** dry run by default; with `--apply`, rewrites task scopes and statuses (idle engine only).

Close queued or blocked tasks whose exact stage evaluation already passes, and settle partial statement units: narrow a unit to the primaries that pass, re-run the identical evaluation on the narrowed unit, accept it, and release the other primaries to the frontier. All decisions are computed in one read phase before anything is written. Without `--task`, only tasks whose objective is still the generated one are considered; a task whose objective was extended is reported with the reason and acts only when named. Chapter aggregates held for unit acceptance and PROOF tasks are skipped.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `KEY` | text | yes | — | no | Document key. |
| `--task` | text | no | omitted | yes | Act on exactly these tasks, including ones whose objective was extended. |
| `--apply` | flag | no | `false` | no | Write the changes; refuses while a Horizon run is live. |
| `--refresh-export` | flag | no | `false` | no | Refresh the compiled export through the shared build lock first. |
| `--replan` | flag | no | `false` | no | Also cancel queued or blocked statement units planned before the [author/review split](Parallel-Workflow#author-and-review-units) and hand their unsettled nodes back to planning, which creates author units. |
| `--repo`, `--json`, `--strict` | | no | | no | Common options. |

### Example

```sh
homalg workflow settle Example2000 --json                       # what would change
homalg workflow settle Example2000 --task Example2000.STMT.UnitBatch_0123456789ab --apply --json
homalg workflow settle Example2000 --replan --apply --json      # upgrade pre-split units
```

Each action is `close`, `settle`, `replan` or `none` with its reason. A settlement records the retained and released primaries, the failures that caused the release and the released files on the task; `created_tasks` lists units created for released primaries whose interfaces are already accepted. Other released primaries get units when planning finds them ready. A replanned unit is cancelled with a settlement entry marked `replanned` that releases all of its primaries; accepted nodes stay accepted, and the new author units inherit the source task's appended guidance. A unit created again for the same nodes gets an `_r2`, `_r3`, ... suffix.

## homalg workflow handoffs

**Effects:** read-only, except copies written below `build/` with `--copy`.

List the author deliveries relevant to a task and whether each is still current. For a review unit these are the deliveries it was created for; for an author unit, its own recorded deliveries. `--copy DIR` copies each delivery below `build/` so that `review-snapshot` and `review-fidelity-batch` can name it from the checkout in which they run.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `TASK_ID` | text | yes | — | no | Registered author or review unit. |
| `--copy` | path | no | omitted | no | Directory below `build/` for copies of the deliveries. |
| `--repo`, `--json`, `--strict` | | no | | no | Common options. |

### Example

```sh
homalg workflow handoffs Example2000.STMT.Review_0123456789ab --copy build/review-inputs --json
```

**Result data:** `handoffs`, each with `task`, `path`, `author_session`, `node_ids`, `fresh`, the `reason` when it is not, and `copy` when copied. A delivery that is not fresh returns its nodes to authoring; do not register reviews against it.

## homalg workflow prepare

**Effects:** Fresh compilation and local author-handoff output.

Accepts a registered STMT, CITED or PROOF task with real formal node declarations. Repeated --node selects one actual author’s subset; omission selects all formal task nodes, including allowed non-pruned direct auxiliaries. Output node_ids are sorted by task path. Runs a fresh export and structural/dependency/compiled validation without merging into committed nodes.json. Inspect ready_for_review, findings and deferred/skipped checks. Derived-cache nodes-json-fresh and nodes-json-stale checks are deferred here; final stage/session validation still requires them. Only scoped, well-formed agent fidelity locks needing renewal are pending review; human locks and other errors remain errors. This is neither review approval nor task completion.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | `omitted` | no | Explicit checkout root; otherwise search upward. |
| `--json` | flag | no | `false` | no | Emit the common machine-readable report. |
| `--strict` | flag | no | `false` | no | Fail on warning findings; does not invent missing checks. |
| `TASK_ID` | text | yes | `—` | no | Existing registered task ID. For worker create, derives ownership when --file is omitted. |
| `--author-session` | text | yes | `—` | no | Actual author session; must differ from the actual independent reviewer session. |
| `--out` | path | yes | `—` | no | New evidence file below this checkout’s build/; existing files and symlink escapes are refused. |
| `--node` | text | no | `empty list` | yes | Formal node in the registered task; repeat to select this actual author’s subset. Output order follows task paths. |
| `--help` | flag | no | `false` | no | Show this message and exit. |

### Example

```sh
homalg workflow prepare --help
```

This example captures syntax only; follow the actual [execution sequence](Parallel-Workflow#delivering-a-task-for-independent-review) with real task/node/session values.

**Result data:** author-handoff with task contract, author identity, ordered node_ids, frozen author_inputs, compiled declarations, validation and pending_review_renewal.

**Common errors:** Failed validation, missing declarations, changed inputs/task scope, unsupported stage, existing/out-of-build output.

<details>
<summary>Complete help captured from the workflow implementation</summary>

```text
Usage: homalg workflow prepare [OPTIONS] TASK_ID

  Freshly compile and validate a scoped author delivery before independent
  review.

Options:
  --repo DIRECTORY       Checkout root; by default search upward from the
                         working directory.
  --json                 Write a machine-readable JSON report.
  --strict               Fail on warnings as well as errors.
  --author-session TEXT  [required]
  --out PATH             [required]
  --node TEXT            Select nodes from one actual author.
  --help                 Show this message and exit.
```

</details>

## homalg workflow review-snapshot

**Effects:** Local final input-snapshot creation; no review approval.

Run only after actual independent reports exist. Verifies the author handoff, freezes completed review inputs, and verifies the handoff again. Optional repeated --node selects only nodes from that handoff; omission selects all. Preserve the same ordered node list for review-fidelity-batch. Split batches by actual provenance.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | `omitted` | no | Explicit checkout root; otherwise search upward. |
| `--json` | flag | no | `false` | no | Emit the common machine-readable report. |
| `--strict` | flag | no | `false` | no | Fail on warning findings; does not invent missing checks. |
| `HANDOFF` | path | yes | `—` | no | Existing successful author-handoff JSON. Paths are used with the selected repo; Click also checks existence at invocation. |
| `--out` | path | yes | `—` | no | New evidence file below this checkout’s build/; existing files and symlink escapes are refused. |
| `--node` | text | no | `empty list` | yes | Node from the author handoff; repeat --node to select a reviewer batch, in registration order. |
| `--help` | flag | no | `false` | no | Show this message and exit. |

### Example

```sh
homalg workflow review-snapshot --help
```

This example captures syntax only; follow the actual [execution sequence](Parallel-Workflow#delivering-a-task-for-independent-review) with real task/node/session values.

**Result data:** Versioned fidelity-input-snapshot for the selected nodes.

**Common errors:** Stale delivery, missing reports, node outside handoff, duplicate/empty selection, invalid output path or existing evidence.

<details>
<summary>Complete help captured from the workflow implementation</summary>

```text
Usage: homalg workflow review-snapshot [OPTIONS] HANDOFF

  After real reports exist, freeze the final batch registration inputs.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --out PATH        [required]
  --node TEXT       Select a subset for one reviewer batch.
  --help            Show this message and exit.
```

</details>

## homalg workflow verify

**Effects:** Read-only author-input comparison; no compilation.

Requires a successful author handoff for this workspace. Checks current task contract, formal node selection and normalized author inputs. A matching hash is not an independent verdict.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | `omitted` | no | Explicit checkout root; otherwise search upward. |
| `--json` | flag | no | `false` | no | Emit the common machine-readable report. |
| `--strict` | flag | no | `false` | no | Fail on warning findings; does not invent missing checks. |
| `HANDOFF` | path | yes | `—` | no | Existing successful author-handoff JSON. Paths are used with the selected repo; Click also checks existence at invocation. |
| `--help` | flag | no | `false` | no | Show this message and exit. |

### Example

```sh
homalg workflow verify --help
```

This example captures syntax only; follow the actual [execution sequence](Parallel-Workflow#delivering-a-task-for-independent-review) with real task/node/session values.

**Result data:** task, current, approval:false, author_session and node_ids.

**Common errors:** Wrong workspace/schema, unsuccessful delivery, changed task contract, source/dependency/toolchain inputs or node selection.

<details>
<summary>Complete help captured from the workflow implementation</summary>

```text
Usage: homalg workflow verify [OPTIONS] HANDOFF

  Verify current author inputs; this is neither an approval nor a new compile.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.
```

</details>

## homalg workspaces check

**Effects:** Real compilation in the isolated worker and local check evidence.

Invokes the pinned Horizon check on the owned modules with the required actual checker identity. It validates source, package and compiler inputs and records command, version, stdout, stderr and result. A subprocess return code alone does not establish a valid current check. Failure returns exit 3. This check does not provide source-fidelity or human approval.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | `omitted` | no | Explicit checkout root; otherwise search upward. |
| `--json` | flag | no | `false` | no | Emit the common machine-readable report. |
| `--strict` | flag | no | `false` | no | Fail on warning findings; does not invent missing checks. |
| `WORKER_ID` | text | yes | `—` | no | Local worker identifier; omit only for status to list workers. |
| `--by` | text | yes | `—` | no | Actual checker, integrator or reviewer identity for this operation. |
| `--timeout` | integer range | no | `1800` | no | Positive integer timeout in seconds for the real worker check (minimum 1). |
| `--help` | flag | no | `false` | no | Show this message and exit. |

### Example

```sh
homalg workspaces check --help
```

This example captures syntax only; follow the actual [execution sequence](Parallel-Workflow#delivering-a-task-for-independent-review) with real task/node/session values.

**Result data:** id, ok and check; evidence under checks/<timestamp>/.

**Common errors:** Scope violation, source changes during check, compiler/package mismatch, failed compilation, timeout or invalid Horizon result.

<details>
<summary>Complete help captured from the workflow implementation</summary>

```text
Usage: homalg workspaces check [OPTIONS] WORKER_ID

  Compile owned modules with the pinned Horizon in the worker's own workspace.

Options:
  --repo DIRECTORY         Checkout root; by default search upward from the
                           working directory.
  --json                   Write a machine-readable JSON report.
  --strict                 Fail on warnings as well as errors.
  --by TEXT                [required]
  --timeout INTEGER RANGE  [x>=1]
  --help                   Show this message and exit.
```

</details>

## homalg workspaces create

**Effects:** Local isolated checkout, ledger and ownership record.

Requires a clean public source tree matching the canonical workspace.git HEAD. Reserves explicit Lean node paths and freezes the source/dependency baseline. --task derives files or restricts explicit files to the task’s existing scope; unbound workers remain drafts. Each worker has its own checkout, ledger, .lake and check lock. Its .git pointer refers only to that worker ledger; it has no inherited live task queue, private references, hooks or publication authority.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | `omitted` | no | Explicit checkout root; otherwise search upward. |
| `--json` | flag | no | `false` | no | Emit the common machine-readable report. |
| `--strict` | flag | no | `false` | no | Fail on warning findings; does not invent missing checks. |
| `WORKER_ID` | text | yes | `—` | no | Local worker identifier; omit only for status to list workers. |
| `--author` | text | yes | `—` | no | Actual author/session identity; recorded, not attested. |
| `--file` | text | no | `empty list` | yes | Owned Lean node path. Repeat for several paths; with --task each must be inside its explicit scope. |
| `--task` | text | no | `omitted` | no | Existing registered task ID. For worker create, derives ownership when --file is omitted. |
| `--dependency` | text | no | `empty list` | yes | Additional explicit dependency path to freeze. |
| `--copy-cache` | flag | no | `false` | no | Copy independent cache files into the worker; no shared hardlinks. |
| `--help` | flag | no | `false` | no | Show this message and exit. |

### Example

```sh
homalg workspaces create --help
```

This example captures syntax only; follow the actual [execution sequence](Parallel-Workflow#delivering-a-task-for-independent-review) with real task/node/session values.

**Result data:** Worker record with actual author, baseline, files, dependencies and checkout.

**Common errors:** Duplicate worker/overlapping ownership, dirty or mismatching source ledger, invalid path/task scope, unavailable dependency/cache input.

<details>
<summary>Complete help captured from the workflow implementation</summary>

```text
Usage: homalg workspaces create [OPTIONS] WORKER_ID

  Reserve explicit Lean node paths from the current clean source ledger.

Options:
  --repo DIRECTORY   Checkout root; by default search upward from the working
                     directory.
  --json             Write a machine-readable JSON report.
  --strict           Fail on warnings as well as errors.
  --author TEXT      Actual author/session identity (recorded, not attested).
                     [required]
  --file TEXT
  --task TEXT        Bind ownership to a real registered task's file scope.
  --dependency TEXT
  --copy-cache       Copy independent Lake cache files; no hardlinks.
  --help             Show this message and exit.
```

</details>

## homalg workspaces promote

**Effects:** Scoped canonical source mutation and source-ledger commit.

At an idle canonical boundary, holds native run-policy, boundary, check and registry locks. Requires current successful worker check, unchanged dependencies/task contract and no conflicting owned edits. Integrates only owned files into the source ledger, preserving user Git and unrelated staged files. Multi-file promotion is recoverable, not instantaneous filesystem atomicity. It does not register review or complete the formal task.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | `omitted` | no | Explicit checkout root; otherwise search upward. |
| `--json` | flag | no | `false` | no | Emit the common machine-readable report. |
| `--strict` | flag | no | `false` | no | Fail on warning findings; does not invent missing checks. |
| `WORKER_ID` | text | yes | `—` | no | Local worker identifier; omit only for status to list workers. |
| `--by` | text | yes | `—` | no | Actual checker, integrator or reviewer identity for this operation. |
| `--help` | flag | no | `false` | no | Show this message and exit. |

### Example

```sh
homalg workspaces promote --help
```

This example captures syntax only; follow the actual [execution sequence](Parallel-Workflow#delivering-a-task-for-independent-review) with real task/node/session values.

**Result data:** Promotion record and source-ledger commit; promotion.json retains transaction/recovery evidence.

**Common errors:** Active run, stale check/dependency/task metadata, baseline conflict, out-of-scope edit, ledger CAS failure or unresolved recovery state. No automatic rebase/recovery/delete command. A non-recovery draft may be explicitly retired without deleting its evidence.

<details>
<summary>Complete help captured from the workflow implementation</summary>

```text
Usage: homalg workspaces promote [OPTIONS] WORKER_ID

  At an idle locked boundary, integrate checked files into the source ledger
  only.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --by TEXT         [required]
  --help            Show this message and exit.
```

</details>

## homalg workspaces retire

**Effects:** Local draft retirement and ownership release; evidence retained.

At an idle locked canonical boundary, retires an unintegrated draft so a new worker ID can acquire the paths. Requires the actual operator and a nonempty reason. Retains the checkout and all check evidence. Promoted, already-retired and recovery-required workers are refused; retirement does not repair a failed transaction.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | `omitted` | no | Explicit checkout root; otherwise search upward. |
| `--json` | flag | no | `false` | no | Emit the common machine-readable report. |
| `--strict` | flag | no | `false` | no | Fail on warning findings; does not invent missing checks. |
| `WORKER_ID` | text | yes | `—` | no | Local worker identifier; omit only for status to list workers. |
| `--by` | text | yes | `—` | no | Actual checker, integrator or reviewer identity for this operation. |
| `--reason` | text | yes | `—` | no | Nonempty explanation for releasing this draft ownership; retained in the audit record. |
| `--help` | flag | no | `false` | no | Show this message and exit. |

### Example

```sh
homalg workspaces retire --help
```

This example captures syntax only; follow the actual [execution sequence](Parallel-Workflow#delivering-a-task-for-independent-review) with real task/node/session values.

**Result data:** Updated worker record with retired status and actual actor/reason/time.

**Common errors:** Active run, empty identity/reason, unknown worker, promoted/already-retired state or recovery-required journal.

<details>
<summary>Complete help captured from the workflow implementation</summary>

```text
Usage: homalg workspaces retire [OPTIONS] WORKER_ID

  Release a stale draft's ownership, retaining its checkout and all evidence.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --by TEXT         [required]
  --reason TEXT     [required]
  --help            Show this message and exit.
```

</details>

## homalg workspaces status

**Effects:** Read-only worker status.

Lists workers or inspects one worker, ownership, changed files and freshness of actual compile evidence. Status is not an approval or task evaluation.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | `omitted` | no | Explicit checkout root; otherwise search upward. |
| `--json` | flag | no | `false` | no | Emit the common machine-readable report. |
| `--strict` | flag | no | `false` | no | Fail on warning findings; does not invent missing checks. |
| `WORKER_ID` | text | no | `omitted` | no | Local worker identifier; omit only for status to list workers. |
| `--help` | flag | no | `false` | no | Show this message and exit. |

### Example

```sh
homalg workspaces status --help
```

This example captures syntax only; follow the actual [execution sequence](Parallel-Workflow#delivering-a-task-for-independent-review) with real task/node/session values.

**Result data:** workers, including id, author, baseline, status, files, checkout and check_current when applicable.

**Common errors:** Unknown worker, malformed record, missing checkout or unavailable current inputs.

<details>
<summary>Complete help captured from the workflow implementation</summary>

```text
Usage: homalg workspaces status [OPTIONS] [WORKER_ID]

  Show ownership, changed files and whether compile evidence is current.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.
```

</details>
