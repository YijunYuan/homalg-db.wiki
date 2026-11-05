# CLI Reference

The historical baseline documents every command registered by HomAlgDB at [revision 553c318](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli.py): **59 leaf commands, six command groups, and the root command**. It is based on the actual Click definitions, complete help output and implementations, rather than a prospective command list. The installed package version at this revision is 0.1.0; the source commit is the more precise compatibility boundary.

Start with [Installation and Quick Start](Installation-and-Quick-Start). For conceptual workflows see [Authoring and Formalization](Authoring-and-Formalization), [Agent Workflows](Agent-Workflows), and [Task Claiming and Collaboration](Task-Claiming-and-Collaboration).

The [workflow optimization overlay](Manual-Version-and-Coverage#workflow-optimization-overlay) extends the actual source tree to **70 leaf commands and eight groups**. Its new [workflow/worker commands](CLI-Workflow), [batch review commands](CLI-Authoring#workflow-optimization-additions), and [plan proof-mode option](CLI-Engine#homalg-plan) are documented separately from the older pinned evidence.

## Invocation and command placement

Run the installed executable, or use the checkout environment:

```sh
uv run --project tools homalg --help
uv run --project tools homalg --version
uv run --project tools homalg validate --repo /path/to/homalg-db --fast --json
```

The package requires Python 3.12 or newer. The separate Horizon fork must be installed when a command needs it; homalg does not implement the horizon command tree.

The root accepts only `--help` and `--version`. Common options belong **after the command name**, or on an actual subgroup before its subcommand. These are valid examples:

```sh
homalg validate --repo /path/to/homalg-db --fast --json
homalg foundations --repo /path/to/homalg-db --json list Hochschild1945
homalg foundations list Hochschild1945 --repo /path/to/homalg-db --json
```

`homalg --repo PATH validate` and `homalg --json validate` are not supported root-option forms. Unknown/missing options are errors; there are no implicit aliases for future commands.

Every leaf and subgroup accepts `--help`. Help is eager and does not execute its operation, even when required arguments/options are omitted. All command examples ending with `--help` are intentionally safe syntax previews, not claims that an illustrative document exists or that a mutation has been executed.

## Common options

| Option | Type/default | Behavior |
| --- | --- | --- |
| `--repo DIRECTORY` | Omitted | Resolve this checkout root, or search upward from the current directory. The selected root must have lakefile.toml and a schema directory. |
| `--json` | Flag, false | Emit the machine report to stdout, except for documented hook/scope/server behavior. |
| `--strict` | Flag, false | Fail on warning findings as well as errors. It does not reject skipped checks or diagnostic data automatically. |
| `--help` | Flag, false | Show usage and exit successfully without running the command. |

Group common options propagate to their subcommands. A leaf --repo overrides the inherited root; inherited --json/--strict remain enabled. The parameter tables distinguish parser requirements from additional implementation constraints. For example, new-node --chapter is not Click-required, but a populated document structure makes it semantically necessary.

**Path resolution is command-specific.** Most generated input/output paths are joined to the repository root, with absolute paths remaining absolute. Input --pdf, validate --export and gen-roots --out are notable invocation-directory paths. Temporary validate --file paths are resolved under repo when relative; their --as identity is a logical repository path. Every command section describes its special case.

## Reporting and exit codes

For ordinary one-shot commands, --json emits one JSON document with these stable top-level fields:

```json
{
  "command": "validate",
  "ok": true,
  "findings": [],
  "summary": {
    "errors": 0,
    "warnings": 0,
    "skipped": []
  },
  "data": {
    "documents": 0,
    "nodes": 0
  }
}
```

This example illustrates the shape only; it is not an executed validation or a claim of actual repository counts.

| Field | Meaning |
| --- | --- |
| command | Operation label chosen by the handler; subcommands normally use labels such as foundations review. Errors caught at the top-level dispatcher can use the top-level command/group name instead. |
| ok | Whether the command's computed exit status is zero. It does not certify every action represented in data happened. |
| findings | Objects with rule, severity (error/warning), file and message; optional line, node and fix are omitted when absent. file can be empty for configuration failures. |
| summary.errors / warnings | Counts of finding severities, not counts of every informational result. |
| summary.skipped | Rules unavailable or explicitly omitted in this context. Empty for commands that do not report check coverage. |
| data | Command-specific result, documented on each category page. |

Without --json, findings and a summary go to stderr; nonempty result data is normally still printed as JSON on stdout. review-summary also has its Markdown text mode. Tool subprocess output can be forwarded/logged separately; do not parse human stderr as the JSON contract.

| Exit | Meaning and limits |
| --- | --- |
| 0 | Normal completion or explicit successful no-op. Warnings may exist unless --strict. |
| 1 | Failed findings (or warnings with --strict); command-specific collaboration/evolution/scaffold rejections; failed after-session result; evolution budget stop. Click aborts can also use 1 without a common envelope. |
| 2 | Usage/configuration errors caught by the shared dispatcher, including many ValueError/OSError failures. Not every semantic rejection uses 2: see command-specific wrappers. |
| 3 | External-tool/runtime failures handled by the dispatcher or collaboration wrapper. |
| 4 | Reserved scope-violation protocol for scope-check/after-session, with bare violations JSON. |

The shared handler catches expected configuration, OS and runtime failures; it intentionally does not promise to turn every programming exception into a clean envelope. Keyboard interruption, Click abort and long-running service shutdown follow their own terminal behavior.

### Exceptions automation must handle

1. **after-session:** routine stdout is silent, even with --json. Read hooks.log/overlay files; exit 0/1 reports hook validation, not guaranteed network publication. A scope violation emits only `{"violations": [...]}` and exits 4.
2. **scope-check:** violations use that same bare JSON/exit-four protocol; a clean result uses the normal report.
3. **serve:** --json is rejected. The process runs a server until stopped.
4. **publish-status / backup:** a successful envelope can contain published/backed_up false (throttled, inactive or deferred network result). Check the action field and reason.
5. **evolution run:** budget_stopped is a nonzero result even with zero error findings. Earlier successful imports may already exist.
6. **fix-deps and human commands:** interactive prompts do not become noninteractive because --json was requested. Declined confirmation or aborted input is not a normal successful report.
7. **submit:** a late post-publication escalation failure does not roll back the already-created PR or local snapshot commit.

[Report and dispatcher implementation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli.py), [finding fields](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/checks/context.py).

## Effects, authorization and preconditions

The label at the top of each command identifies its effects. Read-only reporting does not necessarily mean no network: index/evolution indexing and PR policy may read GitHub. A dry-run suppresses only the writes explicitly documented by its implementation; claim --dry-run still fetches refs.

Publication commands have concrete external effects: new-doc creates a registration PR; claim/renew/release publish claim PRs and enable auto-merge; submit creates a formalization PR; publish-status pushes numeric status; backup pushes private backups; escalate creates individually approved issues. They are not dry-run by default.

Local writes include generated outputs, scaffolds, metadata, locks, task state and Git commits. Commands such as transcription status and stage-check can reconcile/refresh state despite their diagnostic names. Review each effect label rather than inferring safety from a name.

Guarded human actions reject ARCHON_HORIZON_SESSION, non-TTY stdin, active runs and unverifiable inactivity. They display the change and require the exact response yes. Do not simulate a human terminal or invent a reviewer identity. Enabled independent-agent policy provides separate commands/paths for routine reviews and requires actual independent authorship. It does not authorize an agent to confirm/resolve unresolved disputes. See [Human Intervention and Reviews](Human-Intervention-and-Reviews).

No CLI flag automatically grants GitHub permission, bypasses a claim on a real document, approves a protected PR, or turns an unreviewed model proposal into accepted mathematical evidence.

## Syntax conventions and practical pitfalls

- DocKey follows the registered grammar, for example Hochschild1945. Node IDs are DocKey.LocalId; task IDs are separate Horizon records.
- Repeated --doc and comma-separated --docs are not interchangeable. Tables state which options repeat.
- New-node --pages/--used-at accept comma-separated printed integers. Ingest/transcription --pages accept one-based PDF ranges such as 2,4-6.
- Claim/planning --chapters are comma-separated IDs. A renewed claim retains its scope; renewal does not edit chapters/note.
- Timestamp options require an explicit zone; use a UTC Z suffix for reproducibility.
- Quote values containing spaces, colons or shell characters. Never use a review identity/session from an example as if an actual review occurred.
- Default input/output files must exist or be generated in the appropriate earlier step. The CLI does not silently manufacture fresh compiled proof evidence from missing records.
- Keep source stable during export/review locking. A concurrent edit should cause a freshness refusal; retry against a stable current state rather than disabling the check.
- There is no homalg run, homalg takeover, homalg task claim, --yes shortcut, or generic --publish flag. Use the exact registered commands below and the separate documented Horizon workflow.

## Complete command directory

| Command | Reference | Effects |
| --- | --- | --- |
| `homalg after-session` | [Lifecycle](CLI-Lifecycle#homalg-after-session) | Engine hook: local updates, build, status publication and private backup |
| `homalg backup` | [Lifecycle](CLI-Lifecycle#homalg-backup) | Local discussion archive commits and private remote pushes |
| `homalg blueprint-tex` | [Engine](CLI-Engine#homalg-blueprint-tex) | Local generated blueprint/config mutation |
| `homalg build-active` | [Engine](CLI-Engine#homalg-build-active) | Shared-lock Lean build |
| `homalg build-db` | [Pipeline](CLI-Pipeline#homalg-build-db) | Atomic local SQLite snapshot creation |
| `homalg claim` | [Collaboration](CLI-Collaboration#homalg-claim) | Remote PR publication; --dry-run reads remote state without publishing |
| `homalg classify` | [Collaboration](CLI-Collaboration#homalg-classify) | Read-only Git classification |
| `homalg dispute confirm` | [Authoring](CLI-Authoring#homalg-dispute-confirm) | Human-only authored confirmation |
| `homalg dispute open` | [Authoring](CLI-Authoring#homalg-dispute-open) | Local authored metadata/docstring and Horizon inbox mutation |
| `homalg dispute resolve` | [Authoring](CLI-Authoring#homalg-dispute-resolve) | Human-only authored resolution |
| `homalg doctor` | [Engine](CLI-Engine#homalg-doctor) | Read-only environment inspection |
| `homalg escalate` | [Lifecycle](CLI-Lifecycle#homalg-escalate) | Human-only external issue publication when candidates exist; empty no-op |
| `homalg evolution bundle` | [Evolution](CLI-Evolution#homalg-evolution-bundle) | Local evidence-bundle output; no model call |
| `homalg evolution import` | [Evolution](CLI-Evolution#homalg-evolution-import) | Local summary/relation mutation; no provider call or Git commit |
| `homalg evolution review` | [Evolution](CLI-Evolution#homalg-evolution-review) | Local protected review-record mutation; no GitHub approval/merge |
| `homalg evolution run` | [Evolution](CLI-Evolution#homalg-evolution-run) | Explicit paid provider call and local unreviewed imports |
| `homalg evolution status` | [Evolution](CLI-Evolution#homalg-evolution-status) | Read-only; live index lookup unless --index supplied |
| `homalg export-lean` | [Pipeline](CLI-Pipeline#homalg-export-lean) | Lean build and local generated-file mutation |
| `homalg extract` | [Pipeline](CLI-Pipeline#homalg-extract) | Local generated-file mutation |
| `homalg fix-deps` | [Authoring](CLI-Authoring#homalg-fix-deps) | Local header mutation or mirrored preview |
| `homalg foundations confirm` | [Authoring](CLI-Authoring#homalg-foundations-confirm) | Human-only local confirmation; optional ledger commit |
| `homalg foundations draft` | [Authoring](CLI-Authoring#homalg-foundations-draft) | Local document metadata mutation |
| `homalg foundations list` | [Authoring](CLI-Authoring#homalg-foundations-list) | Read-only |
| `homalg foundations review` | [Authoring](CLI-Authoring#homalg-foundations-review) | Independent-agent review mutation under enabled policy |
| `homalg gen-roots` | [Pipeline](CLI-Pipeline#homalg-gen-roots) | Local generation; removes stale generated roots |
| `homalg horizon-init` | [Engine](CLI-Engine#homalg-horizon-init) | Local engine configuration/resource mutation; authenticated identity lookup |
| `homalg index` | [Pipeline](CLI-Pipeline#homalg-index) | Local output mutation; network reads unless --offline |
| `homalg ingest-pdf` | [Literature](CLI-Literature#homalg-ingest-pdf) | Local rendering and navigation artifacts; no OCR |
| `homalg literature add` | [Literature](CLI-Literature#homalg-literature-add) | Private PDF copy after hash verification |
| `homalg literature sync` | [Literature](CLI-Literature#homalg-literature-sync) | Private checkout clone/pull and local link/ignore mutation |
| `homalg migrate` | [Authoring](CLI-Authoring#homalg-migrate) | Local metadata migration; --dry-run suppresses publication |
| `homalg new-doc` | [Authoring](CLI-Authoring#homalg-new-doc) | Remote publication: registration branch and PR; no dry-run |
| `homalg new-node` | [Authoring](CLI-Authoring#homalg-new-node) | Exclusive local authored-file creation |
| `homalg plan` | [Engine](CLI-Engine#homalg-plan) | Local task/roadmap/state mutation; optional gated early-review record |
| `homalg pr-check` | [Collaboration](CLI-Collaboration#homalg-pr-check) | Validation with Git/GitHub reads |
| `homalg private-snapshot` | [Engine](CLI-Engine#homalg-private-snapshot) | Private Git object and local baseline mutation |
| `homalg prune-check` | [Authoring](CLI-Authoring#homalg-prune-check) | Read-only by default; --apply deletes source and appends tombstone |
| `homalg publish-status` | [Lifecycle](CLI-Lifecycle#homalg-publish-status) | Public numeric status branch publication; may no-op |
| `homalg release` | [Collaboration](CLI-Collaboration#homalg-release) | Remote PR publication; --dry-run reads remote state without publishing |
| `homalg renew` | [Collaboration](CLI-Collaboration#homalg-renew) | Remote PR publication; --dry-run reads remote state without publishing |
| `homalg review-fidelity` | [Authoring](CLI-Authoring#homalg-review-fidelity) | Local review-lock mutation; lock/relock compiles Lean |
| `homalg review-summary` | [Authoring](CLI-Authoring#homalg-review-summary) | Read-only; optional local Markdown output |
| `homalg scope-check` | [Engine](CLI-Engine#homalg-scope-check) | Read-only session-ledger comparison; special exit-four protocol |
| `homalg serve` | [Pipeline](CLI-Pipeline#homalg-serve) | Long-running local HTTP listener |
| `homalg site-data` | [Pipeline](CLI-Pipeline#homalg-site-data) | Local data generation; --dist only checks existing output |
| `homalg stage-check` | [Engine](CLI-Engine#homalg-stage-check) | Validation; can refresh/export and write derived evidence |
| `homalg status` | [Authoring](CLI-Authoring#homalg-status) | Read-only report |
| `homalg submit` | [Collaboration](CLI-Collaboration#homalg-submit) | Local commit, build, private backup and public formalization PR |
| `homalg sync-main` | [Lifecycle](CLI-Lifecycle#homalg-sync-main) | Local merge/commit, generated-data refresh and possible cache download |
| `homalg taxonomy apply-merges` | [Authoring](CLI-Authoring#homalg-taxonomy-apply-merges) | Local authored-header mutation |
| `homalg taxonomy find` | [Authoring](CLI-Authoring#homalg-taxonomy-find) | Read-only |
| `homalg taxonomy merge` | [Authoring](CLI-Authoring#homalg-taxonomy-merge) | Local registry and node-header mutation; no automatic PR |
| `homalg taxonomy rename` | [Authoring](CLI-Authoring#homalg-taxonomy-rename) | Local registry and node-header mutation; no automatic PR |
| `homalg transcription land` | [Literature](CLI-Literature#homalg-transcription-land) | Private transcription metadata mutation |
| `homalg transcription resolve` | [Literature](CLI-Literature#homalg-transcription-resolve) | Human-only single-page adjudication |
| `homalg transcription review` | [Literature](CLI-Literature#homalg-transcription-review) | Independent private review; optional local human inbox request |
| `homalg transcription status` | [Literature](CLI-Literature#homalg-transcription-status) | Report with possible private reconciliation writes |
| `homalg unused-imports` | [Authoring](CLI-Authoring#homalg-unused-imports) | Diagnostic; can compile temporary candidates |
| `homalg validate` | [Pipeline](CLI-Pipeline#homalg-validate) | Validation; can compile and write build artifacts |

| `homalg workflow next` | [Workflow](CLI-Workflow#homalg-workflow-next) | Read-only eligible-task ordering |
| `homalg workflow prepare` | [Workflow](CLI-Workflow#homalg-workflow-prepare) | Fresh compile/validation and frozen author delivery |
| `homalg workflow review-snapshot` | [Workflow](CLI-Workflow#homalg-workflow-review-snapshot) | Final input snapshot after real reports |
| `homalg workflow verify` | [Workflow](CLI-Workflow#homalg-workflow-verify) | Read-only current author-input verification |
| `homalg workspaces check` | [Workflow](CLI-Workflow#homalg-workspaces-check) | Real isolated compilation and check evidence |
| `homalg workspaces create` | [Workflow](CLI-Workflow#homalg-workspaces-create) | Isolated node-worker checkout and ownership |
| `homalg workspaces promote` | [Workflow](CLI-Workflow#homalg-workspaces-promote) | Idle scoped integration into source ledger |
| `homalg workspaces retire` | [Workflow](CLI-Workflow#homalg-workspaces-retire) | Idle draft ownership release; checkout/evidence retained |
| `homalg workspaces status` | [Workflow](CLI-Workflow#homalg-workspaces-status) | Read-only draft-worker status |
| `homalg review-fidelity-snapshot` | [Authoring](CLI-Authoring#homalg-review-fidelity-snapshot) | Local frozen inputs; no approval or compilation |
| `homalg review-fidelity-batch` | [Authoring](CLI-Authoring#homalg-review-fidelity-batch) | Fresh single batch export and per-node agent locks |

## Command groups

Groups organize subcommands and inherit the common options. Invoking a group alone does not execute a mutation; consult its help for available children. Each complete help listing below was collected without running a leaf operation.

The added `workflow` and `workspaces` group help appears in [CLI Workflow](CLI-Workflow). The historical root/group captures below retain the earlier baseline; use the current executable for the complete updated root menu.

### homalg root

The root version flag prints the installed HomAlg package version. It is independent of the separately pinned Horizon fork version.

```text
Usage: homalg [OPTIONS] COMMAND [ARGS]...

  HomAlgDB: source-faithful Lean literature metadata.

  Parse source metadata, validate Lean evidence and generate the database and
  site.

Options:
  --version  Show the version and exit.
  --help     Show this message and exit.

Commands:
  after-session     Run the silent session hook; scope violations alone use...
  backup            Archive complete discussions and push work only to the...
  blueprint-tex     Generate leanblueprint and graph configuration from...
  build-active      Build active roots and orphan leaves using Horizon's...
  build-db          Atomically create a SQLite/FTS5 snapshot from generated...
  claim             Publish a claim transition based on current remote...
  classify          Classify changed paths using the ordered collaboration...
  dispute           Raise source problems and preserve their explicit human...
  doctor            Check the pinned fork, ignored paths and shared Lake...
  escalate          Ask an idle human to approve each unresolved item...
  evolution         Package, summarize and review the documented...
  export-lean       Build all selected modules, export JSON, and merge...
  extract           Regenerate authored nodes.json records, retaining...
  fix-deps          Add verified dependencies; --out writes a mirror for...
  foundations       Draft suggestions, inspect evidence and confirm entries...
  gen-roots         Generate the library root and document roots from the...
  horizon-init      Generate the local configuration and install the pinned...
  index             Join fresh exports and metadata into the global...
  ingest-pdf        Render verified PDF pages at 200 dpi; extracted text is...
  literature        Manage the private source checkout without exposing its...
  migrate           Run registered forward migrations; unsupported schema...
  new-doc           Prepare public PDF metadata and open a document...
  new-node          Create a planned, schema-valid node without overwriting...
  plan              Create newly eligible tasks; existing statuses and...
  pr-check          Check PR ownership, claim races, append-only records...
  private-snapshot  Record a private-source baseline before a run round.
  prune-check       Check unused auxiliary/cited nodes; deletion retains a...
  publish-status    Append current numeric evidence to the claimant's...
  release           Publish a claim transition based on current remote...
  renew             Publish a claim transition based on current remote...
  review-fidelity   Lock satisfactorily reviewed statements, or explicitly...
  review-summary    Generate a Markdown review summary without posting it...
  scope-check       Return forbidden paths as the engine's exit-four...
  serve             Host the built frontend, optionally with the local...
  site-data         Generate schema-checked static data and optional...
  stage-check       Evaluate task completion from current source and...
  status            Report headline/detail counts; mark approximate values...
  submit            Validate and publish a document-scoped PR from an...
  sync-main         Merge current main into an idle contribution branch...
  taxonomy          Find existing vocabulary before appending, and maintain...
  transcription     Land visual transcriptions, review exact page bytes and...
  unused-imports    Report unused node/Mathlib imports while retaining...
  validate          Check authored inputs, compiled facts, review evidence...
```

### homalg dispute

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

```text
Usage: homalg dispute [OPTIONS] COMMAND [ARGS]...

  Raise source problems and preserve their explicit human resolution history.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.

Commands:
  confirm  Human-only: confirm a raised dispute as a source error.
  open     Record a dispute, its docstring marker and a local human inbox...
  resolve  Human-only: resolve a dispute through an explicitly justified...
```

### homalg evolution

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

```text
Usage: homalg evolution [OPTIONS] COMMAND [ARGS]...

  Package, summarize and review the documented development of concepts.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.

Commands:
  bundle  Write a JSON evidence bundle, or one file per selected concept in...
  import  Validate a model's JSON and append a wholly unreviewed summary...
  review  Write a review for a protected PR; this command does not approve...
  run     Explicitly call an installed provider under a mandatory...
  status  Report none, current or stale for each concept's latest summary...
```

### homalg foundations

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

```text
Usage: homalg foundations [OPTIONS] COMMAND [ARGS]...

  Draft suggestions, inspect evidence and confirm entries one at a time.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.

Commands:
  confirm  Human-only: confirm one proposed, evidenced foundation entry...
  draft    Populate an empty foundation boundary with unapproved suggestions.
  list     Show source evidence and confirmation state for every entry.
  review   Independently review one foundation under the explicit...
```

### homalg literature

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

```text
Usage: homalg literature [OPTIONS] COMMAND [ARGS]...

  Manage the private source checkout without exposing its content publicly.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.

Commands:
  add   Copy a registered PDF after verifying its SHA-256.
  sync  Clone or fast-forward the configured private literature repository.
```

### homalg taxonomy

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

```text
Usage: homalg taxonomy [OPTIONS] COMMAND [ARGS]...

  Find existing vocabulary before appending, and maintain explicit alias chains.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.

Commands:
  apply-merges  Normalize retired vocabulary references after syncing...
  find          Search tag/concept ids, labels, descriptions and aliases.
  merge         Maintain vocabulary aliases and rewrite node references in...
  rename        Maintain vocabulary aliases and rewrite node references in...
```

### homalg transcription

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

```text
Usage: homalg transcription [OPTIONS] COMMAND [ARGS]...

  Land visual transcriptions, review exact page bytes and resolve disputes.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.

Commands:
  land     Register at most five delivered page files with provenance and...
  resolve  Require an interactive human to adjudicate a disputed page.
  review   Record an independent review of the current landed page bytes.
  status   Report page states and reopen pages changed after satisfactory...
```

## Reference navigation

- [CLI Pipeline](CLI-Pipeline): validate, extract, roots, Lean export, index, static data, SQLite and server.
- [CLI Authoring](CLI-Authoring): nodes/documents, foundations, fidelity/disputes, taxonomy and maintenance.
- [CLI Collaboration](CLI-Collaboration): claim transitions, classify, PR policy and submit.
- [CLI Engine](CLI-Engine): doctor, initialization, build, private baseline, blueprint, planning and scopes.
- [CLI Lifecycle](CLI-Lifecycle): hooks, status publication, backup, synchronization and escalation.
- [CLI Literature](CLI-Literature): private checkout, PDFs and visual transcription.
- [CLI Workflow](CLI-Workflow): frozen deliveries, read-only scheduling advice and isolated draft workers.
- [CLI Evolution](CLI-Evolution): bundles, model execution, imports and editorial review.

For recovery by symptom, see [Troubleshooting](Troubleshooting). For publishing/deployment responsibilities, see [Maintenance and Publishing](Maintenance-and-Publishing).
