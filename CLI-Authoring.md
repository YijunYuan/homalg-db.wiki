# CLI: Authoring

Verified against [source revision 553c318](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli.py). Back to [CLI Reference](CLI-Reference).

Source scaffolds, foundations, fidelity locks, disputes, maintenance and taxonomy commands. See [Authoring and Formalization](Authoring-and-Formalization), [Node Metadata Reference](Node-Metadata-Reference), and [Human Intervention and Reviews](Human-Intervention-and-Reviews).

**Reading the tables:** required means required by Click. Additional semantic requirements are described in each command. “Omitted” means no CLI value; runtime defaults are documented in prose. Every command also supports the three common options shown in its table. See [reporting and exit codes](CLI-Reference#reporting-and-exit-codes).

**Examples:** examples ending in `--help` deliberately print usage without carrying out the illustrated mutation. Remove it only when the stated preconditions hold and the effects are intended. Uppercase identities/session/commit placeholders must be replaced with real values; Example2026 is an illustrative document, not promised fixture data.

## Commands

- [homalg dispute confirm](#homalg-dispute-confirm)
- [homalg dispute open](#homalg-dispute-open)
- [homalg dispute resolve](#homalg-dispute-resolve)
- [homalg fix-deps](#homalg-fix-deps)
- [homalg foundations confirm](#homalg-foundations-confirm)
- [homalg foundations draft](#homalg-foundations-draft)
- [homalg foundations list](#homalg-foundations-list)
- [homalg foundations review](#homalg-foundations-review)
- [homalg migrate](#homalg-migrate)
- [homalg new-doc](#homalg-new-doc)
- [homalg new-node](#homalg-new-node)
- [homalg prune-check](#homalg-prune-check)
- [homalg review-fidelity](#homalg-review-fidelity)
- [homalg review-fidelity-snapshot](#homalg-review-fidelity-snapshot)
- [homalg review-fidelity-batch](#homalg-review-fidelity-batch)
- [homalg review-summary](#homalg-review-summary)
- [homalg status](#homalg-status)
- [homalg taxonomy apply-merges](#homalg-taxonomy-apply-merges)
- [homalg taxonomy find](#homalg-taxonomy-find)
- [homalg taxonomy merge](#homalg-taxonomy-merge)
- [homalg taxonomy rename](#homalg-taxonomy-rename)
- [homalg unused-imports](#homalg-unused-imports)

## homalg dispute confirm

**Effects:** Human-only authored confirmation.

```text
Usage: homalg dispute confirm [OPTIONS] NODE_ID
```

Confirm an unconfirmed open dispute as a source error. Independent-agent permission for routine reviews does not remove this human-only boundary. The guard, post-prompt source comparison and optional ledger recording apply. This records an error, not an accepted replacement theorem.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `NODE_ID` | text | yes | — | no | Fully qualified document node ID, KEY.LOCAL. |
| `--by` | text | yes | — | no | Actual reviewer/author/operator identity, with command-specific guard/provenance requirements. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg dispute confirm Example2026.Thm_1 --by ACTUAL_HUMAN --help
```

**Result data:** confirmed dispute record.

**Common errors:** No eligible open dispute, human guard refusal, declined confirmation or concurrent edit.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L233), [disputes.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/disputes.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg dispute confirm [OPTIONS] NODE_ID

  Human-only: confirm a raised dispute as a source error.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --by TEXT         [required]
  --help            Show this message and exit.
```

</details>


## homalg dispute open

**Effects:** Local authored metadata/docstring and Horizon inbox mutation.

```text
Usage: homalg dispute open [OPTIONS] NODE_ID
```

Open a statement or proof dispute with a nonempty single-line reason; Lean comment delimiters are forbidden. Record metadata, add the primary declaration's docstring marker and create a local human inbox item. This does not create a GitHub issue. An already open dispute is rejected; previous history is preserved. --by records the actual reporter when supplied.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `NODE_ID` | text | yes | — | no | Fully qualified document node ID, KEY.LOCAL. |
| `--kind` | choice: statement, proof | yes | — | no | Kind of the new node/dispute, subject to the command-specific schema/choice. |
| `--reason` | text | yes | — | no | Reason for the action; additional nonempty/single-line rules apply as described above. |
| `--by` | text | no | omitted | no | Actual reviewer/author/operator identity, with command-specific guard/provenance requirements. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg dispute open Example2026.Thm_1 --kind proof --reason "The source step needs adjudication" --by REPORTER --help
```

**Result data:** dispute record.

**Common errors:** Existing open dispute, invalid reason, missing primary source docstring, Horizon inbox failure or concurrent source change.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L206), [disputes.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/disputes.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg dispute open [OPTIONS] NODE_ID

  Record a dispute, its docstring marker and a local human inbox item.

Options:
  --repo DIRECTORY          Checkout root; by default search upward from the
                            working directory.
  --json                    Write a machine-readable JSON report.
  --strict                  Fail on warnings as well as errors.
  --kind [statement|proof]  [required]
  --reason TEXT             [required]
  --by TEXT
  --help                    Show this message and exit.
```

</details>


## homalg dispute resolve

**Effects:** Human-only authored resolution.

```text
Usage: homalg dispute resolve [OPTIONS] NODE_ID
```

Resolve an open dispute and retain its history. --via erratum requires the recorded erratum deviation and, for a statement dispute, a Statement (corrected) section. --via proof-route applies only to proof disputes and requires the corresponding deviation. --via withdrawn cannot withdraw a confirmed error. --note must explain the evidence. The guarded approval and concurrency check precede source/header changes.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `NODE_ID` | text | yes | — | no | Fully qualified document node ID, KEY.LOCAL. |
| `--via` | choice: erratum, proof-route, withdrawn | yes | — | no | Explicit dispute resolution route. |
| `--by` | text | yes | — | no | Actual reviewer/author/operator identity, with command-specific guard/provenance requirements. |
| `--note` | text | yes | — | no | Explanatory audit note; required/nonempty only where specified. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg dispute resolve Example2026.Thm_1 --via proof-route --by ACTUAL_HUMAN --note "Evidence and justified proof route" --help
```

**Result data:** resolved dispute record.

**Common errors:** No open dispute, empty note, invalid route/state combination, missing correction/deviation evidence, guard or concurrency refusal.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L251), [disputes.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/disputes.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg dispute resolve [OPTIONS] NODE_ID

  Human-only: resolve a dispute through an explicitly justified route.

Options:
  --repo DIRECTORY                Checkout root; by default search upward from
                                  the working directory.
  --json                          Write a machine-readable JSON report.
  --strict                        Fail on warnings as well as errors.
  --via [erratum|proof-route|withdrawn]
                                  [required]
  --by TEXT                       [required]
  --note TEXT                     [required]
  --help                          Show this message and exit.
```

</details>


## homalg fix-deps

**Effects:** Local header mutation or mirrored preview.

```text
Usage: homalg fix-deps [OPTIONS] KEY
```

Add verified missing dependency metadata from fresh exports, preserving source-route imports/declarations rather than deleting them merely because the compiler did not use them. --out writes mirror files under repo-relative output for review. Without --out, Click asks for confirmation before rewriting original headers. There is no --yes flag.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `--out` | directory | no | omitted | no | Output destination; exact file/directory role and path base are described above. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg fix-deps Hochschild1945 --out build/dependency-preview --json
```

**Result data:** files: written paths.

**Common errors:** Missing/stale dependencies, malformed headers or declined prompt. Click abort is not a normal JSON finding report.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L398), [maintenance.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/maintenance.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg fix-deps [OPTIONS] KEY

  Add verified dependencies; --out writes a mirror for review.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --out DIRECTORY
  --help            Show this message and exit.
```

</details>


## homalg foundations confirm

**Effects:** Human-only local confirmation; optional ledger commit.

```text
Usage: homalg foundations confirm [OPTIONS] KEY INDEX
```

Confirm one proposed entry with nonempty source evidence. The actual entry is displayed, the shared idle/interactive-human guard runs, and the user must type exactly yes. The command compares metadata after the prompt, writes confirmed status and confirmed_by, then records approved files in the Horizon ledger if present. --by identifies the real human; it does not bypass the guard.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `INDEX` | integer | yes | — | no | One-based foundation position in the current document entry order. |
| `--by` | text | yes | — | no | Actual reviewer/author/operator identity, with command-specific guard/provenance requirements. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg foundations confirm Example2026 1 --by ACTUAL_HUMAN --help
```

**Result data:** entry: confirmed foundation.

**Common errors:** Invalid index, entry not proposed/evidenced, active or nonhuman context, declined confirmation, concurrent edit; ledger failure can occur after metadata was written.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L149), [foundations.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/foundations.py), [human.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/human.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg foundations confirm [OPTIONS] KEY INDEX

  Human-only: confirm one proposed, evidenced foundation entry (one-based
  index).

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --by TEXT         [required]
  --help            Show this message and exit.
```

</details>


## homalg foundations draft

**Effects:** Local document metadata mutation.

```text
Usage: homalg foundations draft [OPTIONS] KEY
```

Copy taxonomy/foundations-template.yaml suggestions into an empty foundation boundary and mark entries draft. Existing nonempty foundations are returned unchanged, including approvals and evidence. This does not approve anything. Verify notions, Mathlib names and source evidence, then propose entries for review.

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
homalg foundations draft Example2026 --help
```

**Result data:** foundations array.

**Common errors:** Unknown document, invalid template/document schema.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L121), [foundations.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/foundations.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg foundations draft [OPTIONS] KEY

  Populate an empty foundation boundary with unapproved suggestions.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.
```

</details>


## homalg foundations list

**Effects:** Read-only.

```text
Usage: homalg foundations list [OPTIONS] KEY
```

Return all document foundations with evidence and confirmation state. Confirm/review indices are one-based in the current entry order. Inspect the intended entry before confirming; indices are not immutable identifiers.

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
homalg foundations list Hochschild1945 --json
```

**Result data:** foundations array, possibly empty.

**Common errors:** Unknown document or invalid metadata.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L132), [foundations.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/foundations.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg foundations list [OPTIONS] KEY

  Show source evidence and confirmation state for every entry.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.
```

</details>


## homalg foundations review

**Effects:** Independent-agent review mutation under enabled policy.

```text
Usage: homalg foundations review [OPTIONS] KEY INDEX
```

Review one evidenced proposed or already agent-confirmed foundation under the explicit repository policy. Reviewer and author sessions must be real, present and distinct. Different identity strings alone do not make self-review independent.

Default report: literature/KEY/reviews/foundations.md. --report resolves under repo if relative. Provenance must match both session arguments; the latest source-fidelity block needs satisfactory status, verdict and a comparison table naming the exact notion. Any unresolved disagreement prevents confirmation. The confirmation binds a content SHA-256 and cannot replace existing human evidence. Both document and report are checked again before writing.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `INDEX` | integer | yes | — | no | One-based foundation position in the current document entry order. |
| `--by` | text | yes | — | no | Actual reviewer/author/operator identity, with command-specific guard/provenance requirements. |
| `--session` | text | yes | — | no | Actual review/transcription session identifier, except after-session where it is a session-directory path. |
| `--author-session` | text | yes | — | no | Actual author session distinct from the independent reviewer session. |
| `--report` | path | no | omitted | no | Default literature/KEY/reviews/foundations.md; explicit relative paths are rooted at repo. |
| `--note` | text | no | `empty string` | no | Explanatory audit note; required/nonempty only where specified. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg foundations review Example2026 1 --by REVIEWER --session REVIEW_SESSION --author-session AUTHOR_SESSION --report literature/Example2026/reviews/foundations.md --help
```

**Result data:** entry with independent confirmation evidence and content hash.

**Common errors:** Disabled policy, same/missing sessions, incorrect report provenance, incomplete comparison/verdict, disagreement, existing human confirmation or concurrent edit.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L164), [foundations.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/foundations.py), [review_policy.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/review_policy.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg foundations review [OPTIONS] KEY INDEX

  Independently review one foundation under the explicit repository policy.

Options:
  --repo DIRECTORY       Checkout root; by default search upward from the
                         working directory.
  --json                 Write a machine-readable JSON report.
  --strict               Fail on warnings as well as errors.
  --by TEXT              [required]
  --session TEXT         [required]
  --author-session TEXT  [required]
  --report PATH
  --note TEXT
  --help                 Show this message and exit.
```

</details>


## homalg migrate

**Effects:** Local metadata migration; --dry-run suppresses publication.

```text
Usage: homalg migrate [OPTIONS]
```

Validate public versioned metadata and run only registered forward transformations. At this revision the supported target is 1 and the migration registry is empty. --to 1 therefore checks existing schema-one metadata; it does not invent version-zero conversion. Unsupported targets or absent steps fail. Both modes require an idle engine. Candidate content is validated before writes; original bytes are restored if publishing transformations fails.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--to` | integer >= 1 | yes | — | no | Target schema version. This implementation supports only 1. |
| `--dry-run` | flag | no | `false` | no | Suppress publication/migration writes as described above; claim preview still fetches remote data. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg migrate --to 1 --dry-run --json
```

**Result data:** target_version, checked, changed, dry_run.

**Common errors:** Unsupported source/target version, unregistered transformation, invalid schema or active engine.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L25), [migrations.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/migrations.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg migrate [OPTIONS]

  Run registered forward migrations; unsupported schema versions are rejected.

Options:
  --repo DIRECTORY    Checkout root; by default search upward from the working
                      directory.
  --json              Write a machine-readable JSON report.
  --strict            Fail on warnings as well as errors.
  --to INTEGER RANGE  [x>=1; required]
  --dry-run
  --help              Show this message and exit.
```

</details>


## homalg new-doc

**Effects:** Remote publication: registration branch and PR; no dry-run.

```text
Usage: homalg new-doc [OPTIONS] KEY
```

Read a local PDF using the ingest extra, derive SHA-256/page count and prepare exactly literature/KEY/document.yaml plus an empty claim.yaml. The key includes a year and follows the repository grammar. Repeated --author supplies family names only.

The scaffold defaults to article/en/proprietary/page_offset zero and placeholder bibliography when unavailable. Verify these against the actual source before approval. The PDF is not placed in the public PR. This command immediately fetches main, creates register/KEY in a disposable worktree, commits, pushes and opens a register-labeled PR. It does not auto-merge. Prerequisites include authenticated gh, repository/label access, Git identity and no conflicting registration branch. See [Task Claiming and Collaboration](Task-Claiming-and-Collaboration).

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `--pdf` | file (must exist) | yes | — | no | Existing input PDF file. Relative input paths resolve from the invocation directory. |
| `--title` | text | no | omitted | no | Human-readable title. new-doc falls back to PDF metadata/verification placeholder. |
| `--author` | text | no | `empty list` | yes | Repeatable family name. If absent, scaffold contains an explicit verify-author placeholder. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg new-doc Example2026 --pdf /private/Example2026.pdf --title "Verified title" --author Example --help
```

**Result data:** doc, pr, branch.

**Common errors:** Missing ingest support/PDF, bad key, duplicate registration, invalid scaffold or Git/gh failure. A late failure may leave a branch or PR already published.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L91), [scaffold.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/scaffold.py), [collaboration.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/collaboration.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg new-doc [OPTIONS] KEY

  Prepare public PDF metadata and open a document registration PR.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --pdf FILE        [required]
  --title TEXT
  --author TEXT     Author family name, repeatable.
  --help            Show this message and exit.
```

</details>


## homalg new-node

**Effects:** Exclusive local authored-file creation.

```text
Usage: homalg new-node [OPTIONS] NODE_ID
```

Create HomAlg/KEY/LOCAL.lean with schema-valid metadata, source-section TODOs and decls: []; this is a planned scaffold, not a fabricated declaration. The ID must belong to a registered document, must not collide case-insensitively and must not reuse a retired ID. --kind accepts text at Click level but the node schema restricts it. Allowed kinds are definition, theorem, lemma, proposition, corollary, example, exercise, remark, construction, notation, axiom and conjecture. Tags must already exist.

Ordinary nodes need --label and --pages. Here pages are comma-separated printed page integers, NOT PDF page ranges. When document structure exists, --chapter must identify it; sections require a matching --section, whereas chapters without sections reject that option.

Aux_/Bridge_ IDs require an existing same-document --parent plus --aux-kind and --reason. Exactly Bridge_ uses aux-kind bridge. Cited_ IDs require --cited-kind and --used-at; omitted pages default to used-at and omitted labels are generated. Citation reference/locator fields must satisfy the citation schema. Non-cited nodes reject citation-only fields. Roots and exports are not refreshed automatically.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `NODE_ID` | text | yes | — | no | Fully qualified document node ID, KEY.LOCAL. |
| `--kind` | text | yes | — | no | Kind of the new node/dispute, subject to the command-specific schema/choice. |
| `--label` | text | no | omitted | no | Exact source label. Required in ordinary node creation even though Click marks it optional. |
| `--pages` | text | no | omitted | no | Comma-separated printed source page integers, e.g. 3,4. Range syntax 3-4 is not accepted here. |
| `--tags` | text | yes | — | no | Comma-separated existing tag IDs; at least one is required. |
| `--chapter` | text | no | omitted | no | Chapter ID from document.structure; required by implementation when structure is populated. |
| `--section` | text | no | omitted | no | Section ID inside the selected chapter; required if that chapter has sections. |
| `--title` | text | no | omitted | no | Human-readable title. new-doc falls back to PDF metadata/verification placeholder. |
| `--parent` | text | no | omitted | no | Existing same-document auxiliary parent node ID. |
| `--aux-kind` | choice: lemma, technical, bridge | no | omitted | no | Auxiliary category; bridge must agree with the Bridge_ ID prefix. |
| `--reason` | text | no | omitted | no | Reason for the action; additional nonempty/single-line rules apply as described above. |
| `--cited-kind` | choice: document, work, folklore | no | omitted | no | Citation source category. |
| `--cited-ref` | text | no | omitted | no | Bibliographic work/folklore reference, as appropriate to citation schema. |
| `--cited-doc` | text | no | omitted | no | Registered document key for a document citation. |
| `--cited-locator` | text | no | omitted | no | Locator inside the cited source. |
| `--used-at` | text | no | omitted | no | Comma-separated printed source page integers, e.g. 3,4; required for Cited_ IDs. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg new-node Example2026.Thm_1 --kind theorem --label "Theorem 1" --pages 3,4 --tags algebra --chapter 1 --title "Example source theorem" --help
```

**Result data:** file: created source path.

**Common errors:** Unknown tags, invalid source chapter/section, missing label/pages, duplicate/retired ID, auxiliary/citation mismatch. Scaffold errors are reported as new-node findings with exit 1.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L37), [scaffold.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/scaffold.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg new-node [OPTIONS] NODE_ID

  Create a planned, schema-valid node without overwriting an existing id.

Options:
  --repo DIRECTORY                Checkout root; by default search upward from
                                  the working directory.
  --json                          Write a machine-readable JSON report.
  --strict                        Fail on warnings as well as errors.
  --kind TEXT                     [required]
  --label TEXT
  --pages TEXT
  --tags TEXT                     [required]
  --chapter TEXT
  --section TEXT
  --title TEXT
  --parent TEXT
  --aux-kind [lemma|technical|bridge]
  --reason TEXT
  --cited-kind [document|work|folklore]
  --cited-ref TEXT
  --cited-doc TEXT
  --cited-locator TEXT
  --used-at TEXT
  --help                          Show this message and exit.
```

</details>


## homalg prune-check

**Effects:** Read-only by default; --apply deletes source and appends tombstone.

```text
Usage: homalg prune-check [OPTIONS] NODE_ID
```

Check references across dependencies, imports, parent/bridge links and relation files. Only Aux_ and Cited_ nodes qualify; bridges and ordinary source items are retained. Default behavior reports can_prune/references without deletion, and can_prune false is not itself a failing exit.

--apply requires no remaining references, appends a permanent literature/KEY/retired.yaml record and removes the node file. --moved-to must name a different existing node. --by defaults to the authenticated GitHub login only when applying. --reason defaults to No remaining users. There is no human-terminal guard or implicit undo; regenerate roots/data and review before publication.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `NODE_ID` | text | yes | — | no | Fully qualified document node ID, KEY.LOCAL. |
| `--apply` | flag | no | `false` | no | Apply deletion/tombstone after successful prune preflight; absent means inspect only. |
| `--moved-to` | text | no | omitted | no | Existing different node ID retained as the retirement redirect. |
| `--by` | text | no | omitted | no | Actual reviewer/author/operator identity, with command-specific guard/provenance requirements. |
| `--reason` | text | no | `No remaining users` | no | Reason for the action; additional nonempty/single-line rules apply as described above. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg prune-check Example2026.Aux_Thm_1_step --json
```

**Result data:** node, can_prune, references, deleted.

**Common errors:** Disallowed ID kind, remaining users with --apply, invalid move target, identity/schema failure or changed source.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L431), [maintenance.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/maintenance.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg prune-check [OPTIONS] NODE_ID

  Check unused auxiliary/cited nodes; deletion retains a tombstone.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --apply
  --moved-to TEXT
  --by TEXT
  --reason TEXT
  --help            Show this message and exit.
```

</details>


## homalg review-fidelity

**Effects:** Local review-lock mutation; lock/relock compiles Lean.

```text
Usage: homalg review-fidelity [OPTIONS] [NODE_ID]
```

Choose exactly one mode: NODE_ID, --unlock NODE_ID, or --relock-all. For a new lock supply --by and exactly one of --session or --human. Enabled independent review additionally needs the true --author-session and matching report provenance. The fixed report path is literature/KEY/reviews/LOCAL.md.

Latest source-fidelity review must be satisfactory with comparison table and verdict. Honesty review is required when present or when structures/classes/instances occur. Agent reviews cannot replace human records or lock unresolved disputes. Every deviation must explain what/why. A fresh document export supplies hashes for all principal declarations, then the source/report are checked for concurrent changes.

--human invokes interactive approval and optional ledger recording. --unlock requires --by/--reason, removes the lock and appends a review audit note; this mode has no human-terminal guard. --relock-all requires nonblank reason and idle engine, exports all documents and refreshes compiler-sensitive hashes only where source statement hashes still match. Changed statements are reported separately, not newly approved.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `NODE_ID` | text | no | omitted | no | Fully qualified document node ID, KEY.LOCAL. |
| `--by` | text | no | omitted | no | Required by implementation for lock/unlock, but not --relock-all. |
| `--session` | text | no | omitted | no | Actual review/transcription session identifier, except after-session where it is a session-directory path. |
| `--author-session` | text | no | omitted | no | Actual author session distinct from the independent reviewer session. |
| `--human` | flag | no | `false` | no | Use the guarded human fidelity-review path rather than agent session review. |
| `--note` | text | no | `empty string` | no | Explanatory audit note; required/nonempty only where specified. |
| `--unlock` | text | no | omitted | no | Unlock this node instead of creating a new lock. |
| `--reason` | text | no | `empty string` | no | Nonblank reason required for --unlock and --relock-all. |
| `--relock-all` | flag | no | `false` | no | Refresh existing compatible compiler hashes after a justified change; not new approval. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg review-fidelity Example2026.Def_1 --by REVIEWER --session REVIEW_SESSION --author-session AUTHOR_SESSION --help
homalg review-fidelity --relock-all --reason "Reviewed toolchain migration" --help
```

**Result data:** lock mode: lock; unlock mode: unlocked; relock mode: updated and changed_statements arrays.

**Common errors:** Ambiguous mode, missing identity/reason, planned node, unsatisfactory reports, protected human record, missing declaration, concurrent source edits or build failure.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L280), [review.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/review.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg review-fidelity [OPTIONS] [NODE_ID]

  Lock satisfactorily reviewed statements, or explicitly unlock/refresh existing
  locks.

Options:
  --repo DIRECTORY       Checkout root; by default search upward from the
                         working directory.
  --json                 Write a machine-readable JSON report.
  --strict               Fail on warnings as well as errors.
  --by TEXT
  --session TEXT
  --author-session TEXT
  --human
  --note TEXT
  --unlock TEXT
  --reason TEXT
  --relock-all
  --help                 Show this message and exit.
```

</details>


## homalg review-summary

**Effects:** Read-only; optional local Markdown output.

```text
Usage: homalg review-summary [OPTIONS]
```

Generate a document review summary against --base, otherwise GITHUB_BASE_SHA or origin/main. --doc is mandatory. No message/PR is posted. Without --out, normal mode prints Markdown and JSON mode returns data.markdown. With --out, write a repo-relative or absolute path and return data.file. The summary describes changes and proof/review/dependency evidence; it is not a substitute for review.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--doc` | text | yes | — | no | Select a registered document. Repeat only where the Repeat column says yes. |
| `--base` | text | no | omitted | no | Review-summary Git base; fallback GITHUB_BASE_SHA, then origin/main. |
| `--out` | file | no | omitted | no | Output destination; exact file/directory role and path base are described above. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg review-summary --doc Hochschild1945 --base origin/main --json
```

**Result data:** file with --out; markdown with --json and no --out; otherwise rendered Markdown text.

**Common errors:** Unknown base, malformed evidence or output failure.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L460), [maintenance.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/maintenance.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg review-summary [OPTIONS]

  Generate a Markdown review summary without posting it anywhere.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --doc TEXT        [required]
  --base TEXT       Git comparison revision; defaults to GITHUB_BASE_SHA or
                    origin/main.
  --out FILE
  --help            Show this message and exit.
```

</details>


## homalg status

**Effects:** Read-only report.

```text
Usage: homalg status [OPTIONS]
```

Report detailed status and headlines from current repository evidence. Without --fast it uses runtime/derived records and reports whether values are approximate; it does not launch a proof build. --fast uses source-only heuristics, sets approx true, and cannot establish reviewed completion merely because no literal sorry appears. Repeated --doc narrows the report.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--doc` | text | no | `empty list` | yes | Select a registered document. Repeat only where the Repeat column says yes. |
| `--fast` | flag | no | `false` | no | Use the command-specific reduced/source-only mode described above; validate with --export can still use supplied compiled facts. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg status --doc Hochschild1945 --json
homalg status --doc Hochschild1945 --fast --json
```

**Result data:** approx, counts, nodes with per-node state.

**Common errors:** Invalid metadata/source or inconsistent evidence. Approximate success does not substitute for full validation.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L381), [maintenance.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/maintenance.py), [runtime_state.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/runtime_state.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg status [OPTIONS]

  Report headline/detail counts; mark approximate values explicitly.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --doc TEXT
  --fast
  --help            Show this message and exit.
```

</details>


## homalg taxonomy apply-merges

**Effects:** Local authored-header mutation.

```text
Usage: homalg taxonomy apply-merges [OPTIONS]
```

Normalize retired vocabulary references to surviving registry IDs, optionally restricted by repeated --doc. Use after synchronizing taxonomy changes. It rewrites metadata references, not mathematical declaration bodies. Regenerate affected node records afterward. No PR is opened.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--doc` | text | no | `empty list` | yes | Select a registered document. Repeat only where the Repeat column says yes. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg taxonomy apply-merges --doc Example2026 --help
```

**Result data:** files: rewritten node paths.

**Common errors:** Invalid aliases/registry, unknown document or invalid rewritten header.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L370), [taxonomy.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/taxonomy.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg taxonomy apply-merges [OPTIONS]

  Normalize retired vocabulary references after syncing registry updates.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --doc TEXT
  --help            Show this message and exit.
```

</details>


## homalg taxonomy find

**Effects:** Read-only.

```text
Usage: homalg taxonomy find [OPTIONS] QUERY
```

Search tags/concepts by IDs, labels, descriptions and aliases, including approximate matches. Find existing vocabulary before adding another term. This does not add or approve entries; the query must be nonempty.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `QUERY` | text | yes | — | no | Nonempty vocabulary search text. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg taxonomy find cohomology --json
```

**Result data:** matches array.

**Common errors:** Empty query or malformed registry.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L337), [taxonomy.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/taxonomy.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg taxonomy find [OPTIONS] QUERY

  Search tag/concept ids, labels, descriptions and aliases.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.
```

</details>


## homalg taxonomy merge

**Effects:** Local registry and node-header mutation; no automatic PR.

```text
Usage: homalg taxonomy merge [OPTIONS] SOURCE TARGET
```

Maintain alias/merged-into chains and rewrite authored node vocabulary references. merge requires an existing surviving target; rename can create a replacement target. SOURCE and TARGET are IDs, not display labels. Candidate registry validation rejects cycles before publication.

Although command help says “in a maintenance PR,” the implementation only edits local files. It does not push or create/merge a PR. Inspect the returned files and use the normal taxonomy-maintenance review/publication route.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `SOURCE` | text | yes | — | no | Existing vocabulary source ID. |
| `TARGET` | text | yes | — | no | Surviving/replacement vocabulary target ID. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg taxonomy merge old-term canonical-term --help
```

**Result data:** files: changed registry/node paths.

**Common errors:** Self-merge, unknown/retired source or target, nonexistent merge target, invalid registry or parent cycle.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L349), [taxonomy.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/taxonomy.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg taxonomy merge [OPTIONS] SOURCE TARGET

  Maintain vocabulary aliases and rewrite node references in a maintenance PR.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.
```

</details>


## homalg taxonomy rename

**Effects:** Local registry and node-header mutation; no automatic PR.

```text
Usage: homalg taxonomy rename [OPTIONS] SOURCE TARGET
```

Maintain alias/merged-into chains and rewrite authored node vocabulary references. merge requires an existing surviving target; rename can create a replacement target. SOURCE and TARGET are IDs, not display labels. Candidate registry validation rejects cycles before publication.

Although command help says “in a maintenance PR,” the implementation only edits local files. It does not push or create/merge a PR. Inspect the returned files and use the normal taxonomy-maintenance review/publication route.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `SOURCE` | text | yes | — | no | Existing vocabulary source ID. |
| `TARGET` | text | yes | — | no | Surviving/replacement vocabulary target ID. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg taxonomy rename old-term canonical-term --help
```

**Result data:** files: changed registry/node paths.

**Common errors:** Self-merge, unknown/retired source or target, nonexistent merge target, invalid registry or parent cycle.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L349), [taxonomy.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/taxonomy.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg taxonomy rename [OPTIONS] SOURCE TARGET

  Maintain vocabulary aliases and rewrite node references in a maintenance PR.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.
```

</details>


## homalg unused-imports

**Effects:** Diagnostic; can compile temporary candidates.

```text
Usage: homalg unused-imports [OPTIONS]
```

Report unused node/Mathlib imports while retaining declared source-proof-route imports. Fresh dependency exports are required. Mathlib redundancy probing may run Lean on candidate removals; authored imports are not deleted. Nonempty results are diagnostic data, not warning findings, so --strict does not fail merely because candidates exist.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--doc` | text | no | `empty list` | yes | Select a registered document. Repeat only where the Repeat column says yes. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg unused-imports --doc Hochschild1945 --json
```

**Result data:** unused entries.

**Common errors:** Missing/stale export or failed compiler probing; external tool failure can exit 3.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_authoring.py#L420), [maintenance.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/maintenance.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg unused-imports [OPTIONS]

  Report unused node/Mathlib imports while retaining declared proof-route
  imports.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --doc TEXT
  --help            Show this message and exit.
```

</details>

## Workflow optimization additions

The following commands are part of the [source overlay](Manual-Version-and-Coverage#workflow-optimization-overlay); the older pinned links above describe the historical baseline.

## homalg review-fidelity-snapshot

**Effects:** Local final input-snapshot creation; no compilation or lock change.

Freezes current reports and compilation inputs for a unique ordered node set from one document. The snapshot is evidence of inputs only. Use workflow review-snapshot when a successful author handoff must also be checked.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | `omitted` | no | Explicit checkout root; otherwise search upward. |
| `--json` | flag | no | `false` | no | Emit the common machine-readable report. |
| `--strict` | flag | no | `false` | no | Fail on warning findings; does not invent missing checks. |
| `NODE_IDS` | text | yes | `—` | yes | Unique nonempty node IDs from one document. Order must match a supplied snapshot. |
| `--out` | file | yes | `—` | no | New evidence file below this checkout’s build/; existing files and symlink escapes are refused. |
| `--help` | flag | no | `false` | no | Show this message and exit. |

### Example

```sh
homalg review-fidelity-snapshot --help
```

This example captures syntax only; follow the actual [execution sequence](Parallel-Workflow#delivering-a-task-for-independent-review) with real task/node/session values.

**Result data:** Version-1 fidelity-input-snapshot with repo, ordered node_ids, compilation and reports.

**Common errors:** Missing/duplicate/mixed-document nodes, missing report, output outside build/ or existing evidence.

<details>
<summary>Complete help captured from the workflow implementation</summary>

```text
Usage: homalg review-fidelity-snapshot [OPTIONS] NODE_IDS...

  Freeze current review/build inputs without approving or compiling anything.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --out FILE        [required]
  --help            Show this message and exit.
```

</details>

## homalg review-fidelity-batch

**Effects:** Fresh document build/export and per-node agent review-lock registration.

Requires enabled independent-agent policy and a current satisfactory report for each node, including required honesty evidence. All nodes use the same actual author/reviewer provenance; split batches when it differs. Performs one fresh build/export per batch, prechecks every node, then writes distinct locks under the shared workspace lock. --snapshot is optional at the parser but should bind coordinated registration. There is no --human mode; protected human records retain their separate guards.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | `omitted` | no | Explicit checkout root; otherwise search upward. |
| `--json` | flag | no | `false` | no | Emit the common machine-readable report. |
| `--strict` | flag | no | `false` | no | Fail on warning findings; does not invent missing checks. |
| `NODE_IDS` | text | yes | `—` | yes | Unique nonempty node IDs from one document. Order must match a supplied snapshot. |
| `--by` | text | yes | `—` | no | Actual checker, integrator or reviewer identity for this operation. |
| `--session` | text | yes | `—` | no | Actual independent reviewer session. |
| `--author-session` | text | yes | `—` | no | Actual author session; must differ from the actual independent reviewer session. |
| `--note` | text | no | `` | no | Optional explanatory audit note. |
| `--snapshot` | file | no | `omitted` | no | Previously frozen final input snapshot; must match the selected nodes and all current inputs. |
| `--help` | flag | no | `false` | no | Show this message and exit. |

### Example

```sh
homalg review-fidelity-batch --help
```

This example captures syntax only; follow the actual [execution sequence](Parallel-Workflow#delivering-a-task-for-independent-review) with real task/node/session values.

**Result data:** locks: one current compiled fidelity lock per node.

**Common errors:** Self-review, stale snapshot/report/input, unsatisfactory/missing review, protected human record, changed source during export/write, compile failure or unfinished transaction journal.

<details>
<summary>Complete help captured from the workflow implementation</summary>

```text
Usage: homalg review-fidelity-batch [OPTIONS] NODE_IDS...

  Register genuine independent reviews in one document with one fresh export.

Options:
  --repo DIRECTORY       Checkout root; by default search upward from the
                         working directory.
  --json                 Write a machine-readable JSON report.
  --strict               Fail on warnings as well as errors.
  --by TEXT              [required]
  --session TEXT         [required]
  --author-session TEXT  [required]
  --note TEXT
  --snapshot FILE
  --help                 Show this message and exit.
```

</details>
