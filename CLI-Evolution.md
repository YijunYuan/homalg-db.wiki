# CLI: Evolution

Verified against [source revision 553c318](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli.py). Back to [CLI Reference](CLI-Reference).

Evidence packaging, bounded provider execution, import and protected editorial review. See [Taxonomy and Evolution](Taxonomy-and-Evolution). A model-generated relation is unreviewed until the explicit review/publication process establishes otherwise.

**Reading the tables:** required means required by Click. Additional semantic requirements are described in each command. “Omitted” means no CLI value; runtime defaults are documented in prose. Every command also supports the three common options shown in its table. See [reporting and exit codes](CLI-Reference#reporting-and-exit-codes).

**Examples:** examples ending in `--help` deliberately print usage without carrying out the illustrated mutation. Remove it only when the stated preconditions hold and the effects are intended. Uppercase identities/session/commit placeholders must be replaced with real values; Example2026 is an illustrative document, not promised fixture data.

## Commands

- [homalg evolution bundle](#homalg-evolution-bundle)
- [homalg evolution import](#homalg-evolution-import)
- [homalg evolution review](#homalg-evolution-review)
- [homalg evolution run](#homalg-evolution-run)
- [homalg evolution status](#homalg-evolution-status)

## homalg evolution bundle

**Effects:** Local evidence-bundle output; no model call.

```text
Usage: homalg evolution bundle [OPTIONS] [CONCEPT]
```

Choose exactly one optional CONCEPT, --all, or --stale. --all covers active non-merged concepts; --stale selects only summaries currently classified stale, not concepts with no summary. An explicit --index reads an existing public index; omission calls index_repository, which can perform normal GitHub PR reads.

Write one JSON evidence bundle to --out for a single concept, or one CONCEPT.bundle.json per selection inside --out for --all/--stale. The bundle contains revision/hash-bound evidence and a versioned prompt. --prompt-version defaults to 1 and must have a supported prompt template. This does not contact a model or approve relations.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `CONCEPT` | text | no | omitted | no | Concept ID; omission requires the alternative selector documented above. |
| `--all` | flag | no | `false` | no | Select all eligible records; see mutually exclusive selector rules. |
| `--stale` | flag | no | `false` | no | Select only concepts whose existing latest summary is stale. |
| `--index` | file | no | omitted | no | Existing public index JSON. Omitted means build the index in memory with its normal lookups. |
| `--out` | path | yes | — | no | Required file for one concept, or directory for --all/--stale; relative to repo. |
| `--prompt-version` | integer >= 1 | no | `1` | no | Evidence prompt-template version; import override must match the saved bundle. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg evolution bundle cohomology --index build/index.json --out build/cohomology.bundle.json --json
```

**Result data:** files, count.

**Common errors:** Conflicting/missing selectors, unknown concept/prompt version, invalid/missing index or output failure. Evolution operational errors exit 1.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_evolution.py#L64), [evolution/bundle.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/evolution/bundle.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg evolution bundle [OPTIONS] [CONCEPT]

  Write a JSON evidence bundle, or one file per selected concept in a directory.

Options:
  --repo DIRECTORY                Checkout root; by default search upward from
                                  the working directory.
  --json                          Write a machine-readable JSON report.
  --strict                        Fail on warnings as well as errors.
  --all
  --stale
  --index FILE
  --out PATH                      [required]
  --prompt-version INTEGER RANGE  [x>=1]
  --help                          Show this message and exit.
```

</details>


## homalg evolution import

**Effects:** Local summary/relation mutation; no provider call or Git commit.

```text
Usage: homalg evolution import [OPTIONS] OUTPUT
```

Import a model's already-produced JSON against the required saved --bundle. --model records the real generating model; --by optionally records the operator handle. Optional --prompt-version must equal the bundle version.

Validate schemas, semantic bundle hash, concept match, node/document membership and relation endpoints. Append a new version to taxonomy/evolution/CONCEPT.yaml. Add only previously unknown normalized relations to taxonomy/relations/llm-YYYY-MM-DD.yaml. Every imported summary/relation starts unreviewed, and existing accepted evidence is not silently reused as approval of the new version. Writes are serialized with a local evolution lock. This command edits files; it does not run git commit or open a PR.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `OUTPUT` | file | yes | — | no | Model-output JSON input file; relative to repository. |
| `--bundle` | file | yes | — | no | Saved JSON evidence bundle paired with model output. |
| `--model` | text | yes | — | no | Required real model identity that produced the supplied JSON; no provider call is made. |
| `--by` | text | no | omitted | no | Actual reviewer/author/operator identity, with command-specific guard/provenance requirements. |
| `--prompt-version` | integer >= 1 | no | omitted | no | Evidence prompt-template version; import override must match the saved bundle. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg evolution import build/cohomology-output.json --bundle build/cohomology.bundle.json --model ACTUAL_GENERATING_MODEL --by ACTUAL_OPERATOR --help
```

**Result data:** concept, version, summary_file, relations_added, relations_skipped.

**Common errors:** Invalid output/schema/hash, wrong concept/prompt, unknown/self endpoints, stage/node mismatch or conflicting existing files.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_evolution.py#L108), [evolution/importer.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/evolution/importer.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg evolution import [OPTIONS] OUTPUT

  Validate a model's JSON and append a wholly unreviewed summary version.

Options:
  --repo DIRECTORY                Checkout root; by default search upward from
                                  the working directory.
  --json                          Write a machine-readable JSON report.
  --strict                        Fail on warnings as well as errors.
  --bundle FILE                   [required]
  --model TEXT                    [required]
  --by TEXT
  --prompt-version INTEGER RANGE  [x>=1]
  --help                          Show this message and exit.
```

</details>


## homalg evolution review

**Effects:** Local protected review-record mutation; no GitHub approval/merge.

```text
Usage: homalg evolution review [OPTIONS] IDENTIFIER [VERSION]
```

Review a relation with IDENTIFIER alone, or a summary with --summary CONCEPT VERSION. VERSION is a positive one-based summary version. Choose exactly one --accept/--reject and supply actual --by identity.

If any of --session/--author-session/--report is supplied, all three are required and the independent-review policy/report-evidence checks apply. The report must be public authored evidence inside the repository, outside build/private/runtime paths. It binds Subject, Subject-sha256, Verdict, Assertions-checked, Source-evidence and any Bundle-sha256, as well as sessions. Read [Taxonomy and Evolution](Taxonomy-and-Evolution) for the exact report format. Without those agent fields the command writes a direct review record; this path does not invoke the interactive human guard, and must not be described as a human-terminal approval gate.

Relation reviews are written to taxonomy/relations/_reviews.yaml; summary reviews update the selected version in taxonomy/evolution/CONCEPT.yaml. This is protected PR content, not authority to approve or merge that PR. Existing target review records can be replaced; review the diff.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `IDENTIFIER` | text | yes | — | no | Relation ID, or concept ID when --summary is selected. |
| `VERSION` | integer >= 1 | no | omitted | no | Positive summary version; required with --summary and forbidden without it. |
| `--summary` | flag | no | `false` | no | Interpret IDENTIFIER VERSION as a concept summary review. |
| `--accept` | flag | no | `false` | no | Record accepted review; mutually exclusive with --reject. |
| `--reject` | flag | no | `false` | no | Record rejected review; mutually exclusive with --accept. |
| `--by` | text | yes | — | no | Actual reviewer/author/operator identity, with command-specific guard/provenance requirements. |
| `--note` | text | no | omitted | no | Explanatory audit note; required/nonempty only where specified. |
| `--session` | text | no | omitted | no | Actual review/transcription session identifier, except after-session where it is a session-directory path. |
| `--author-session` | text | no | omitted | no | Actual author session distinct from the independent reviewer session. |
| `--report` | file | no | omitted | no | Independent evidence report path; relative paths resolve under repo. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg evolution review --summary cohomology 1 --accept --by REVIEWER --session REVIEW_SESSION --author-session AUTHOR_SESSION --report literature/Example2026/reviews/evolution.md --help
```

**Result data:** file, review.

**Common errors:** Missing/excess selector combination, accept and reject both/neither, unknown relation/version, incomplete independent identity/report or invalid review evidence.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_evolution.py#L151), [evolution/importer.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/evolution/importer.py), [evolution/reviews.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/evolution/reviews.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg evolution review [OPTIONS] IDENTIFIER [VERSION]

  Write a review for a protected PR; this command does not approve or merge it.

Options:
  --repo DIRECTORY       Checkout root; by default search upward from the
                         working directory.
  --json                 Write a machine-readable JSON report.
  --strict               Fail on warnings as well as errors.
  --summary
  --accept
  --reject
  --by TEXT              [required]
  --note TEXT
  --session TEXT
  --author-session TEXT
  --report FILE
  --help                 Show this message and exit.
```

</details>


## homalg evolution run

**Effects:** Explicit paid provider call and local unreviewed imports.

```text
Usage: homalg evolution run [OPTIONS] [CONCEPT]
```

Choose CONCEPT or --stale (no --all flag). Require a finite positive --max-cost USD ceiling for this invocation. --max-tokens defaults to 8192 and must be at least 16 and within provider limits. The runner reserves a conservative cost upper bound before each request; cumulative reservation can stop before a call. There are no automatic retries because an ambiguous request may already have incurred cost.

Provider/model resolution: CLI override, then personal $XDG_CONFIG_HOME/homalg/evolution.toml (otherwise ~/.config/homalg/evolution.toml), then adapter defaults. At this revision the bundled openai adapter defaults to model gpt-6.1-sol; this is a code default, not a current pricing/model recommendation. The bundled provider is openai; installed homalg.evolution.providers entry points can add others. Unknown model prices require both --price-in and --price-out, in USD per million tokens; supplied rates may be zero but must be finite/nonnegative. These are budgeting inputs, not a guarantee of the provider's current bill.

For the bundled provider, install the evolution extra (uv sync --project tools --extra evolution) and supply OPENAI_API_KEY through your private environment. Install any other provider through its supported entry point and credentials. The runner refuses CI or GITHUB_ACTIONS contexts. It validates returned usage and imports only successful schema-valid results as unreviewed versions. Partial prior results remain if a later concept stops/fails. budget_stopped makes the report unsuccessful with exit 1 even if no error finding was emitted.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `CONCEPT` | text | no | omitted | no | Concept ID; omission requires the alternative selector documented above. |
| `--stale` | flag | no | `false` | no | Select only concepts whose existing latest summary is stale. |
| `--index` | file | no | omitted | no | Existing public index JSON. Omitted means build the index in memory with its normal lookups. |
| `--provider` | text | no | omitted | no | Installed provider name; falls back to personal config then openai. |
| `--model` | text | no | omitted | no | Model to call; personal config then provider default if omitted. |
| `--max-cost` | text | yes | — | no | Mandatory finite positive cumulative USD ceiling for this invocation. |
| `--max-tokens` | integer >= 16 | no | `8192` | no | Maximum output-token reservation per request, additionally bounded by provider capabilities. |
| `--price-in` | text | no | omitted | no | Explicit USD per million input tokens; provide together with --price-out. |
| `--price-out` | text | no | omitted | no | Explicit USD per million output tokens; provide together with --price-in. |
| `--by` | text | no | omitted | no | Actual reviewer/author/operator identity, with command-specific guard/provenance requirements. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg evolution run cohomology --index build/index.json --max-cost 1.00 --max-tokens 1024 --help
```

**Result data:** provider, model, max_cost_usd, reserved_usd, cost_upper_bound_usd, results, budget_stopped, price_in, price_out.

**Common errors:** CI execution, missing/unknown provider credentials/prices, one price override without the other, invalid budget, token/context excess, provider failure/refusal, invalid usage/output.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_evolution.py#L128), [evolution/runner.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/evolution/runner.py), [evolution/providers/__init__.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/evolution/providers/__init__.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg evolution run [OPTIONS] [CONCEPT]

  Explicitly call an installed provider under a mandatory cumulative cost limit.

Options:
  --repo DIRECTORY            Checkout root; by default search upward from the
                              working directory.
  --json                      Write a machine-readable JSON report.
  --strict                    Fail on warnings as well as errors.
  --stale
  --index FILE
  --provider TEXT
  --model TEXT
  --max-cost TEXT             Cumulative USD ceiling for this local invocation.
                              [required]
  --max-tokens INTEGER RANGE  [x>=16]
  --price-in TEXT             Explicit USD per million input tokens.
  --price-out TEXT            Explicit USD per million output tokens.
  --by TEXT
  --help                      Show this message and exit.
```

</details>


## homalg evolution status

**Effects:** Read-only; live index lookup unless --index supplied.

```text
Usage: homalg evolution status [OPTIONS]
```

Report whether each concept has no summary, a current summary, or a stale summary relative to the current evidence bundle. Provide --index for a fixed local snapshot; without it the normal index builder may read GitHub. This command does not regenerate summaries or change review status.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--index` | file | no | omitted | no | Existing public index JSON. Omitted means build the index in memory with its normal lookups. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg evolution status --index build/index.json --json
```

**Result data:** concepts array with latest summary status.

**Common errors:** Invalid/stale index inputs or unknown evidence/prompt references.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_evolution.py#L95), [evolution/bundle.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/evolution/bundle.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg evolution status [OPTIONS]

  Report none, current or stale for each concept's latest summary version.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --index FILE
  --help            Show this message and exit.
```

</details>
