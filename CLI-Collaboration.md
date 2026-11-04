# CLI: Collaboration

Verified against [source revision 553c318](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli.py). Back to [CLI Reference](CLI-Reference).

Remote claims, PR classification/validation and isolated document submission. See [Task Claiming and Collaboration](Task-Claiming-and-Collaboration). Publishing commands are explicitly identified; none should be mistaken for a read-only planning tool.

**Reading the tables:** required means required by Click. Additional semantic requirements are described in each command. “Omitted” means no CLI value; runtime defaults are documented in prose. Every command also supports the three common options shown in its table. See [reporting and exit codes](CLI-Reference#reporting-and-exit-codes).

**Examples:** examples ending in `--help` deliberately print usage without carrying out the illustrated mutation. Remove it only when the stated preconditions hold and the effects are intended. Uppercase identities/session/commit placeholders must be replaced with real values; Example2026 is an illustrative document, not promised fixture data.

## Commands

- [homalg claim](#homalg-claim)
- [homalg classify](#homalg-classify)
- [homalg pr-check](#homalg-pr-check)
- [homalg release](#homalg-release)
- [homalg renew](#homalg-renew)
- [homalg submit](#homalg-submit)

## homalg claim

**Effects:** Remote PR publication; --dry-run reads remote state without publishing.

```text
Usage: homalg claim [OPTIONS] KEY
```

Apply the take transition to the current remote claim. Requires a real registered document (synthetic documents do not use claims), authenticated gh, Git access and valid taxonomy/policy.yaml. The tool fetches origin/main and the status branch, inspects ownership/activity and, for claim/renew, counts active plus pending claims for the authenticated holder. Release skips that count. It never assumes a local stale claim is authoritative.

--days is an integer of at least one; the policy supplies its default and maximum. --chapters is a comma-separated scope and --note records transition context. --now is an explicitly zoned timestamp. All three commands expose the same options, even when a value is irrelevant to clearing a claim.

--dry-run still performs network reads/fetches but does not commit/push/open a PR. Normal operation creates a unique claim/KEY/LOGIN-DATE branch in a disposable worktree, commits claim.yaml, pushes and creates a claim-labeled PR with squash auto-merge. By default it watches checks and verifies that the claim merged. --no-wait returns after enabling auto-merge; publication is not a promise of eventual merge. A failure after creation can leave the PR open; inspect remote state before repeating.

Taking an expired claim follows the same claim command; there is no takeover subcommand. Renewal requires the holder. The current CLI does not pass the pure transition API's owner override: an active claim held by someone else is refused even for an owner login. Expired/unclaimed records can be cleared. Explicit renew may renew an expired claim while the same holder is still recorded; it changes only expires_at, not scope/note. Activity extends an unexpired lease but cannot revive one after expiry. At this pinned revision policy defaults are 90 days maximum/default, 14 days activity grace and at most two active plus pending claims per holder; read the current policy when using another revision. --chapters/--note only populate a new take operation; renew retains them and release clears the claim. Even release validates a supplied --days range although the value is otherwise unused.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `--days` | integer >= 1 | no | omitted | no | Claim duration in days; positive and bounded by policy. Runtime default is claim_ttl_days (90 at this revision), even though the CLI value is omitted. |
| `--chapters` | text | no | `empty string` | no | Comma-separated source chapter IDs; empty scope means all applicable/claimed chapters. |
| `--note` | text | no | `empty string` | no | Explanatory audit note; required/nonempty only where specified. |
| `--now` | text | no | omitted | no | Evaluation timestamp with an explicit timezone (for example 2026-11-04T00:00:00Z); otherwise current time. |
| `--dry-run` | flag | no | `false` | no | Suppress publication/migration writes as described above; claim preview still fetches remote data. |
| `--no-wait` | flag | no | `false` | no | Enable claim PR auto-merge and return without waiting for checks/merge. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg claim Hochschild1945 --dry-run --json
```

**Result data:** action, claim, published; pr is included after actual publication.

**Common errors:** Active claim held by someone else, unauthorized renewal/release, invalid duration or per-holder limit, not registered on main, synthetic document, remote failure or checks finished without merge. Collaboration validation exits 1; wrapped external failures 3.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_collaboration.py#L41), [claims.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/claims.py), [collaboration.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/collaboration.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg claim [OPTIONS] KEY

  Publish a claim transition based on current remote ownership and activity.

Options:
  --repo DIRECTORY      Checkout root; by default search upward from the working
                        directory.
  --json                Write a machine-readable JSON report.
  --strict              Fail on warnings as well as errors.
  --days INTEGER RANGE  [x>=1]
  --chapters TEXT       Comma-separated chapter ids.
  --note TEXT
  --now TEXT            Evaluation timestamp; defaults to current UTC time.
  --dry-run             Read remote state and preview without publishing.
  --no-wait             Enable auto-merge and return without watching checks.
  --help                Show this message and exit.
```

</details>


## homalg classify

**Effects:** Read-only Git classification.

```text
Usage: homalg classify [OPTIONS]
```

Classify paths between the merge base of required --pr-base and --pr-head (default HEAD), using labels and existing document registration. This reads local Git refs; make the required base available before calling.

Ordered kinds are mathlib-bump, multi-doc, infra, claim, register and formalization. Baseline fixtures count as infrastructure. Infrastructure does not always need Lean: needs_lean reflects which paths changed. --pr-author is required but is returned as context, not proof of approval. This command classifies; it does not run PR authorization checks or merge anything.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--pr-base` | text | yes | — | no | Git base revision used to determine the PR merge base and changed paths. |
| `--pr-author` | text | yes | — | no | Actual PR author login supplied by the trusted caller. |
| `--pr-labels` | text | no | `empty string` | no | Comma-separated PR label names; default empty. |
| `--pr-head` | text | no | `HEAD` | no | Git head revision; omitted validate uses HEAD plus working-tree/untracked context as described above. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg classify --pr-base origin/main --pr-author ACTUAL_LOGIN --pr-head HEAD --json
```

**Result data:** kind, doc, needs_lean, author and labels. Changed paths are used internally and are not returned as a separate list.

**Common errors:** Invalid Git revision, status branch presented as mergeable work, Git failure.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_collaboration.py#L90), [collaboration.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/collaboration.py), [classify.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/classify.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg classify [OPTIONS]

  Classify changed paths using the ordered collaboration policy.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --pr-base TEXT    [required]
  --pr-author TEXT  [required]
  --pr-labels TEXT
  --pr-head TEXT
  --help            Show this message and exit.
```

</details>


## homalg pr-check

**Effects:** Validation with Git/GitHub reads.

```text
Usage: homalg pr-check [OPTIONS]
```

Check PR scope, claim ownership/races, append-only records and approval policy using required base/author plus available number, creation time and head. Pass exact event context in CI. --pr-labels is comma-separated; --now freezes time-sensitive evaluation.

--owner-only runs the sensitive-change owner-approval path rather than the normal suite. For sensitive changes, HOMALG_OWNER must name the owner. A non-owner author also needs --pr-number to fetch approval evidence. Owner approval is bound to the newest relevant review and current head; the owner-as-author case is explicitly supported. Classification alone is insufficient authorization. This command does not post reviews or messages.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--pr-base` | text | yes | — | no | Git base revision used to determine the PR merge base and changed paths. |
| `--pr-author` | text | yes | — | no | Actual PR author login supplied by the trusted caller. |
| `--pr-labels` | text | no | `empty string` | no | Comma-separated PR label names; default empty. |
| `--pr-created-at` | text | no | omitted | no | PR creation timestamp for time-sensitive claim/race checks. |
| `--pr-number` | integer | no | omitted | no | GitHub PR number for checks requiring remote PR context. |
| `--pr-head` | text | no | `HEAD` | no | Git head revision; omitted validate uses HEAD plus working-tree/untracked context as described above. |
| `--now` | text | no | omitted | no | Evaluation timestamp with an explicit timezone (for example 2026-11-04T00:00:00Z); otherwise current time. |
| `--owner-only` | flag | no | `false` | no | Restrict to sensitive-change owner approval checks. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg pr-check --pr-base origin/main --pr-author ACTUAL_LOGIN --pr-head HEAD --json
```

**Result data:** Empty data object; policy results are findings in the common envelope.

**Common errors:** Missing/inaccurate PR context, ownership/scope violation, stale approval, invalid metadata or unavailable remote information. Findings fail with 1; external failures 3.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_collaboration.py#L124), [pr_checks.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/pr_checks.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg pr-check [OPTIONS]

  Check PR ownership, claim races, append-only records and write scope.

Options:
  --repo DIRECTORY      Checkout root; by default search upward from the working
                        directory.
  --json                Write a machine-readable JSON report.
  --strict              Fail on warnings as well as errors.
  --pr-base TEXT        [required]
  --pr-author TEXT      [required]
  --pr-labels TEXT
  --pr-created-at TEXT
  --pr-number INTEGER
  --pr-head TEXT
  --now TEXT
  --owner-only
  --help                Show this message and exit.
```

</details>


## homalg release

**Effects:** Remote PR publication; --dry-run reads remote state without publishing.

```text
Usage: homalg release [OPTIONS] KEY
```

Apply the release transition to the current remote claim. Requires a real registered document (synthetic documents do not use claims), authenticated gh, Git access and valid taxonomy/policy.yaml. The tool fetches origin/main and the status branch, inspects ownership/activity and, for claim/renew, counts active plus pending claims for the authenticated holder. Release skips that count. It never assumes a local stale claim is authoritative.

--days is an integer of at least one; the policy supplies its default and maximum. --chapters is a comma-separated scope and --note records transition context. --now is an explicitly zoned timestamp. All three commands expose the same options, even when a value is irrelevant to clearing a claim.

--dry-run still performs network reads/fetches but does not commit/push/open a PR. Normal operation creates a unique claim/KEY/LOGIN-DATE branch in a disposable worktree, commits claim.yaml, pushes and creates a claim-labeled PR with squash auto-merge. By default it watches checks and verifies that the claim merged. --no-wait returns after enabling auto-merge; publication is not a promise of eventual merge. A failure after creation can leave the PR open; inspect remote state before repeating.

Taking an expired claim follows the same claim command; there is no takeover subcommand. Renewal requires the holder. The current CLI does not pass the pure transition API's owner override: an active claim held by someone else is refused even for an owner login. Expired/unclaimed records can be cleared. Explicit renew may renew an expired claim while the same holder is still recorded; it changes only expires_at, not scope/note. Activity extends an unexpired lease but cannot revive one after expiry. At this pinned revision policy defaults are 90 days maximum/default, 14 days activity grace and at most two active plus pending claims per holder; read the current policy when using another revision. --chapters/--note only populate a new take operation; renew retains them and release clears the claim. Even release validates a supplied --days range although the value is otherwise unused.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `--days` | integer >= 1 | no | omitted | no | Claim duration in days; positive and bounded by policy. Runtime default is claim_ttl_days (90 at this revision), even though the CLI value is omitted. |
| `--chapters` | text | no | `empty string` | no | Comma-separated source chapter IDs; empty scope means all applicable/claimed chapters. |
| `--note` | text | no | `empty string` | no | Explanatory audit note; required/nonempty only where specified. |
| `--now` | text | no | omitted | no | Evaluation timestamp with an explicit timezone (for example 2026-11-04T00:00:00Z); otherwise current time. |
| `--dry-run` | flag | no | `false` | no | Suppress publication/migration writes as described above; claim preview still fetches remote data. |
| `--no-wait` | flag | no | `false` | no | Enable claim PR auto-merge and return without waiting for checks/merge. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg release Hochschild1945 --dry-run --json
```

**Result data:** action, claim, published; pr is included after actual publication.

**Common errors:** Active claim held by someone else, unauthorized renewal/release, invalid duration or per-holder limit, not registered on main, synthetic document, remote failure or checks finished without merge. Collaboration validation exits 1; wrapped external failures 3.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_collaboration.py#L41), [claims.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/claims.py), [collaboration.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/collaboration.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg release [OPTIONS] KEY

  Publish a claim transition based on current remote ownership and activity.

Options:
  --repo DIRECTORY      Checkout root; by default search upward from the working
                        directory.
  --json                Write a machine-readable JSON report.
  --strict              Fail on warnings as well as errors.
  --days INTEGER RANGE  [x>=1]
  --chapters TEXT       Comma-separated chapter ids.
  --note TEXT
  --now TEXT            Evaluation timestamp; defaults to current UTC time.
  --dry-run             Read remote state and preview without publishing.
  --no-wait             Enable auto-merge and return without watching checks.
  --help                Show this message and exit.
```

</details>


## homalg renew

**Effects:** Remote PR publication; --dry-run reads remote state without publishing.

```text
Usage: homalg renew [OPTIONS] KEY
```

Apply the renew transition to the current remote claim. Requires a real registered document (synthetic documents do not use claims), authenticated gh, Git access and valid taxonomy/policy.yaml. The tool fetches origin/main and the status branch, inspects ownership/activity and, for claim/renew, counts active plus pending claims for the authenticated holder. Release skips that count. It never assumes a local stale claim is authoritative.

--days is an integer of at least one; the policy supplies its default and maximum. --chapters is a comma-separated scope and --note records transition context. --now is an explicitly zoned timestamp. All three commands expose the same options, even when a value is irrelevant to clearing a claim.

--dry-run still performs network reads/fetches but does not commit/push/open a PR. Normal operation creates a unique claim/KEY/LOGIN-DATE branch in a disposable worktree, commits claim.yaml, pushes and creates a claim-labeled PR with squash auto-merge. By default it watches checks and verifies that the claim merged. --no-wait returns after enabling auto-merge; publication is not a promise of eventual merge. A failure after creation can leave the PR open; inspect remote state before repeating.

Taking an expired claim follows the same claim command; there is no takeover subcommand. Renewal requires the holder. The current CLI does not pass the pure transition API's owner override: an active claim held by someone else is refused even for an owner login. Expired/unclaimed records can be cleared. Explicit renew may renew an expired claim while the same holder is still recorded; it changes only expires_at, not scope/note. Activity extends an unexpired lease but cannot revive one after expiry. At this pinned revision policy defaults are 90 days maximum/default, 14 days activity grace and at most two active plus pending claims per holder; read the current policy when using another revision. --chapters/--note only populate a new take operation; renew retains them and release clears the claim. Even release validates a supplied --days range although the value is otherwise unused.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `--days` | integer >= 1 | no | omitted | no | Claim duration in days; positive and bounded by policy. Runtime default is claim_ttl_days (90 at this revision), even though the CLI value is omitted. |
| `--chapters` | text | no | `empty string` | no | Comma-separated source chapter IDs; empty scope means all applicable/claimed chapters. |
| `--note` | text | no | `empty string` | no | Explanatory audit note; required/nonempty only where specified. |
| `--now` | text | no | omitted | no | Evaluation timestamp with an explicit timezone (for example 2026-11-04T00:00:00Z); otherwise current time. |
| `--dry-run` | flag | no | `false` | no | Suppress publication/migration writes as described above; claim preview still fetches remote data. |
| `--no-wait` | flag | no | `false` | no | Enable claim PR auto-merge and return without waiting for checks/merge. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg renew Hochschild1945 --dry-run --json
```

**Result data:** action, claim, published; pr is included after actual publication.

**Common errors:** Active claim held by someone else, unauthorized renewal/release, invalid duration or per-holder limit, not registered on main, synthetic document, remote failure or checks finished without merge. Collaboration validation exits 1; wrapped external failures 3.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_collaboration.py#L41), [claims.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/claims.py), [collaboration.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/collaboration.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg renew [OPTIONS] KEY

  Publish a claim transition based on current remote ownership and activity.

Options:
  --repo DIRECTORY      Checkout root; by default search upward from the working
                        directory.
  --json                Write a machine-readable JSON report.
  --strict              Fail on warnings as well as errors.
  --days INTEGER RANGE  [x>=1]
  --chapters TEXT       Comma-separated chapter ids.
  --note TEXT
  --now TEXT            Evaluation timestamp; defaults to current UTC time.
  --dry-run             Read remote state and preview without publishing.
  --no-wait             Enable auto-merge and return without watching checks.
  --help                Show this message and exit.
```

</details>


## homalg submit

**Effects:** Local commit, build, private backup and public formalization PR.

```text
Usage: homalg submit [OPTIONS] KEY
```

Submit from a named contribution branch, not main/master or detached HEAD. Real documents require configured Horizon hooks, no active run, a successful last after-session validation and an active claim owned by the authenticated login. --no-claim is only for synthetic documents. This is not a dry-run and has no dry-run flag.

The command snapshots dirty document-scoped inputs into a local commit and forces private backup. It creates formalize/KEY-N from current origin/main in an isolated worktree, restores the selected document, preserves main's claim, merges allowed taxonomy additions, applies alias merges, regenerates roots/extraction, builds/exports and validates. It exports allowed discussion logs, publishes numeric status, and rechecks claim ownership/expiry after the build.

Normally the resulting PR renews the claim; --release-claim clears it in the PR. Public write scope is checked before pushing. The command creates the formalization PR but does not auto-merge it. Its caller checkout is not switched to the generated branch.

With --release-claim, escalation is attempted after PR creation. With no unresolved candidates this is a normal no-op. If candidates remain, the human guard still applies and the command can fail after the PR exists. Preserve the PR URL/remote state when diagnosing a late failure; rerunning blindly may create a second submission.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `--no-claim` | flag | no | `false` | no | Bypass claims only for documents explicitly typed synthetic. |
| `--release-claim` | flag | no | `false` | no | Clear claim in the formalization PR instead of renewing; may trigger post-publication escalation. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg submit Example2026 --help
homalg submit Fixture2002 --no-claim --help
```

**Result data:** doc, pr, branch.

**Common errors:** Expired/foreign claim, no valid hook report, backup failure, wrong branch, conflicting append-only records, build/validation failure, no changes, generated out-of-scope changes. Partial local/remote effects may precede failure.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_collaboration.py#L167), [collaboration.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/collaboration.py), [lifecycle.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/lifecycle.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg submit [OPTIONS] KEY

  Validate and publish a document-scoped PR from an isolated worktree.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --no-claim        Allow a synthetic document without a claim.
  --release-claim
  --help            Show this message and exit.
```

</details>
