# Maintenance and Publishing

This chapter is for contributors and maintainers who validate changes, refresh data, submit infrastructure work, deploy the site, manage dependencies, or operate CI. Mathematical document submission has additional ownership/source-fidelity requirements: follow [Task Claiming and Collaboration](Task-Claiming-and-Collaboration) and [Authoring and Formalization](Authoring-and-Formalization).

## Three publication paths

| Path | Purpose | Public destination |
| --- | --- | --- |
| Formalization PR | Submit one claimed document's authorized work through `homalg submit` | Main source repository after review/checks/merge |
| Infrastructure PR | Change tooling, schemas, fixtures, frontend, workflows or shared documentation | Main source repository after applicable checks/review |
| Progress publication | Publish limited numeric status through `homalg publish-status` | `status/<DocKey>`; these branches are not merged |

Private backups are a fourth, separate activity. They belong in the private literature/backup destinations, not the public source or status branch. Wiki edits use the repository's separate `.wiki.git` repository; they do not pass through the main code PR workflow automatically.

## Routine infrastructure workflow

Work from an idle, current checkout or an isolated checkout when an agent run is active elsewhere:

```sh
git fetch origin
git switch main
git pull --ff-only
git switch -c fix/describe-the-change
```

Read root and area-specific `AGENTS.md` instructions before editing. Keep mathematical document changes separate from infrastructure unless an explicitly authorized infrastructure task requires both. Do not change a running engine's shared files or delete its ledger to obtain a clean tree.

After editing, run the checks appropriate to the change and the repository's required acceptance commands:

```sh
make test
make validate
make site
# For frontend behavior changes:
npm exec --prefix site -- playwright install chromium
npm run test:e2e --prefix site
```

`make test` checks the Python tools, selected formatting, frontend lint/unit tests, generated type freshness and generated fixture freshness. `make validate` performs compiled validation and separately enables Lean smoke/export tests. `make site` additionally type-checks, builds the frontend and checks artifact budgets. Browser tests are an additional command, not silently included in `make test`.

Read skipped checks and warnings instead of treating a zero exit code as proof of unavailable context. Optional compiled/pilot/large-benchmark tests have explicit opt-in settings. Do not describe an unrun remote, private-source, paid-provider, or two-account acceptance test as passed.

## Generated files and fixture maintenance

| Change | Regeneration/check |
| --- | --- |
| Node import roots | `homalg gen-roots` and root freshness validation |
| Node headers/prose | `homalg extract`; then compiled export where applicable |
| Lean declarations/proofs | `homalg export-lean --doc KEY` or `--all` |
| Public joined data | `homalg index`, then `homalg site-data` |
| Frontend schema types | `npm run generate-types --prefix site`; verify with `-- --check` |
| Synthetic site fixtures | `make fixture-site`, then `make check-fixture-site` |
| Frontend code | `npm run lint --prefix site`, `npm test --prefix site`, build and relevant browser tests |

Never hand-edit a derived proof status, statement hash, compiled dependency, or global closure to make a check pass. A fixture layout change can legitimately update only generated positions/options hashes; inspect that it did not accidentally alter mathematical fixture inputs or omit prerendered fields.

`make data` is the complete public-data regeneration target. It may rewrite tracked generated files. Review the full Git diff and include intentional generated changes with their source change.

## Reviewable PRs

Before staging, inspect:

```sh
git status --short
git diff --check
git diff --stat
```

Stage the intended files, commit in English, and push a contribution branch. Avoid staging ignored private source, PDFs, local engine configuration, transcripts, model credentials or temporary build products. The public pre-commit hook can be installed with:

```sh
git config core.hooksPath .githooks
```

It rejects staged PDF paths and runs fast checks; it does not replace full verification or the remote policy.

Infrastructure PR descriptions use these four sections:

1. **Summary** — concrete problem and resulting behavior.
2. **FR-NFR covered** — relevant requirement/task identifiers when available.
3. **How verified** — actual commands, outcomes and material skipped coverage.
4. **Not done & spec issues** — remaining limitations or specification differences.

Use the template in `.github/PULL_REQUEST_TEMPLATE/infra.md`. Formalization and claim PRs have separate templates. A local review report does not by itself grant GitHub CODEOWNERS approval.

## CI classification and gates

The `Validate` workflow classifies changed paths, applies collaboration policy, runs applicable checks, and produces the required `gate` result.

| Job | Responsibility |
| --- | --- |
| `classify` | Determine PR kind/document, current labels, and whether Lean is needed |
| `checks` | Fast metadata validation, live claim/ownership/race/scope policy, main-health gate; infrastructure also runs `make test` and `make site` |
| `lean` | Build selected document or full library when classification requires it, regenerate exports and reject generated-data drift |
| `gate` | Require successful classification/checks and successful or intentionally skipped Lean |
| `owner-approval` (separate workflow) | Check sensitive changes against the trusted base policy and current owner review |

Examples of deliberate Lean skips are a claim-only PR, document registration with no nodes, or a frontend-only infrastructure PR. A skipped Lean job is neither a failed build nor evidence that compilation was rerun.

Infrastructure changes to Lean sources/exporter/check infrastructure or pinned toolchain inputs can require whole-library compiled validation. Formalization changes must remain within their claimed document's authorized scope. `status/` branches are prohibited from merging.

When the latest main deployment is failed, ordinary PRs are blocked until repair; the explicit `repair` label identifies repair work. Do not apply a repair label merely to evade a failed-main policy.

## Owner-sensitive changes and human review

The separate owner gate covers such cases as sensitive document metadata/foundation boundaries, multi-document changes, taxonomy-maintenance changes, and certain dispute resolutions. It uses the trusted PR base's checker and requires the owner's latest decisive approval for the **current head SHA** where the policy requires one. An earlier approval of another head is not sufficient. Owner-authored PRs have their explicit policy treatment.

Routine mathematical foundations/first definitions/explained deviations can use the enabled independent-agent review policy, with actual distinct author/reviewer sessions and bound evidence. This does not remove protected-path PR governance, grant an agent a human identity, or authorize it to adjudicate unresolved source disputes. The exact action matrix is in [Human Intervention and Reviews](Human-Intervention-and-Reviews).

## Merge and verify deployment

For an authorized, review-complete PR:

```sh
gh pr checks PR_NUMBER --repo OWNER/homalg-db --watch
gh pr view PR_NUMBER --repo OWNER/homalg-db \
  --json headRefOid,mergeStateStatus,reviewDecision,statusCheckRollup
# Use the current full head SHA you just inspected:
gh pr merge PR_NUMBER --repo OWNER/homalg-db --squash \
  --match-head-commit FULL_HEAD_SHA
```

Do not force-push main, disable rules, or fabricate an approval to make a merge succeed. If a precheck reports `BLOCKED`, inspect the specific required checks, reviews, head revision and repository policy. Historical owner-authored merges had a CLI-precheck discrepancy even though GitHub accepted the ordinary exact-head REST merge; that observation is not a general permission to bypass governance or proof of non-owner acceptance behavior.

A merged PR triggers the Pages workflow. Track it:

```sh
gh run list --repo OWNER/homalg-db --workflow deploy.yml --branch main --limit 5
gh run view RUN_ID --repo OWNER/homalg-db
# If a job fails:
gh run view RUN_ID --repo OWNER/homalg-db --log-failed
```

A successful merge is not yet a successful deployment. Wait for both build and deploy jobs, then verify the deployed manifest's `commit`, a representative document/deep link, search, and browser console/network errors. About displays the build identity. If a CDN briefly serves an older generation, distinguish propagation from a failed workflow.

## Pages workflow

`deploy.yml` runs on pushes to main, daily at **03:17 UTC**, and by manual dispatch. It:

1. Checks out main and installs locked tooling.
2. Prepares the pinned Lean/Mathlib environment with bounded transient-download retries.
3. Builds Lean, extracts and exports facts, generates/validates the global index, and checks tracked generated-data freshness.
4. Installs frontend dependencies, generates public site data with budgets, and builds the frontend.
5. Checks the final distribution budget and uploads the Pages artifact.
6. Deploys through the `github-pages` environment.

Deployments are serialized without cancelling an earlier deployment. A failed build leaves the previous deployed website online. Manual dispatch is an external operation:

```sh
gh workflow run deploy.yml --repo OWNER/homalg-db --ref main
```

Use it when an authorized redeployment is appropriate, not as a substitute for correcting invalid source or claiming a failed check passed.

## Data releases

`release-data.yml` runs weekly on Sunday at **04:47 UTC** and can be manually dispatched. It validates the source, generates the public snapshot, and creates/uploads a `data-YYYY-MM-DD.tar.gz` asset in a dated release. It includes `LICENSE`, `LICENSE-DATA`, `NOTICE`, and the public `data/` tree.

```sh
gh release list --repo OWNER/homalg-db
gh release view data-YYYY-MM-DD --repo OWNER/homalg-db
```

The release archive is a data snapshot, not the private literature repository and not a complete compiled frontend. The workflow replaces a same-tag asset on a repeated run. Preserve the manifest commit and archive checksum when reproducibility matters.

## Artifact budgets and large-data behavior

Current checked-in limits are:

| Artifact | Limit |
| --- | ---: |
| All public data | 314,572,800 bytes (300 MiB) |
| One document bundle | 6,291,456 bytes (6 MiB) |
| One global DAG shard | 8,388,608 bytes (8 MiB) |
| Health resource | 1,048,576 bytes (1 MiB) |
| Manifest | 524,288 bytes (512 KiB) |
| One search shard | 4,194,304 bytes (4 MiB) |
| Complete site | 943,718,400 bytes (900 MiB) |
| Initial JavaScript gzip | 204,800 bytes (200 KiB) |
| One lazy route gzip | 409,600 bytes (400 KiB) |

See `schema/budgets.json` and `site/budgets.json`. `site-data --check-budgets` checks generated artifacts; `--dist site/dist` includes a final built site. The frontend build additionally checks worker/KaTeX packaging invariants.

Search prerender partitions indexes above 50,000 records or 30,000,000 bytes. ELK layout has a bounded timeout with fallback and recorded failure metadata rather than blocking a release forever. API mode and chapter-scoped loading are the supported path when static browser work becomes expensive. Do not remove records or silently sample a graph just to satisfy an artifact budget.

## Governance setup for another repository

The checked-in settings are not automatically applied merely by cloning. The maintainer script previews offline by default:

```sh
python3 tools/scripts/governance.py --repository OWNER/homalg-db
```

Render ownership for the intended repository, review/commit those files with the workflows, then explicitly apply the plan:

```sh
python3 tools/scripts/governance.py --repository OWNER/homalg-db --write-codeowners
python3 tools/scripts/governance.py --repository OWNER/homalg-db --apply
```

Organization ownership additionally needs `--owner-kind org`, the human `--owner-login`, and a verified `--team-id` for `homalg-maintainers`. `HOMALG_REPOSITORY` and `GOVERNANCE_OWNER_KIND` provide the documented environment defaults.

The script reconciles rulesets, twelve project labels, squash/branch behavior, workflow default permissions, Pages configuration and `HOMALG_OWNER`; it does not create a GitHub repository. Review read-back results. Network failure can leave a partially applied administrative plan, so inspect before retrying. Personal-repository owner handling is not evidence that every independent contributor denial/race scenario has been exercised remotely.

## Dependencies and security maintenance

Install from locks (`uv ... --locked`, `npm ci`). Update dependencies through reviewed infrastructure changes, run relevant tests, and retain full SHA pins for Actions. At this manual's source revision, Dependabot version-update PR creation is paused with `open-pull-requests-limit: 0` for Actions, Python and npm. This is a development-phase configuration, not a promise that advisories never require action.

Useful audits include:

```sh
npm audit --prefix site
uv run --project tools --locked python tools/scripts/audit_security.py
```

See [Security and Privacy](Security-and-Privacy) for complete lockfile auditing and private-data boundaries. An audit that reported no known vulnerabilities on an earlier date is not a permanent guarantee.

## Dedicated Lean runners

`LEAN_RUNNER` selects the Lean job runner; absent that variable, workflows use `ubuntu-latest`. Use a dedicated label such as `lean-large`, and follow `docs/SELF_HOSTED.md` rather than attaching an ordinary personal workspace to PR execution.

```sh
# Read-only prerequisite/resource check:
tools/scripts/bootstrap_runner.sh --check
# On a deliberately prepared, isolated runner, warm locked tools/cache/builds:
tools/scripts/bootstrap_runner.sh --warm
```

These scripts do not register a runner with GitHub. Registration, checksum verification, service-account isolation, and repository settings are maintainer operations. PR builds execute repository-controlled code. Prefer ephemeral workers; persistent workers must exclude personal SSH/model credentials and private literature. GitHub `.lake/build` cache steps are disabled when the custom runner variable is set; manage trusted local cache reuse by toolchain/manifest identity.

## Optional doc-gen4 boundary

Optional declaration documentation generation remains disabled. The bounded local cold experiment did not finish within 30 minutes, and complete website size/remote runtime were not verified. There is no enabled documentation workflow or guarantee of per-declaration generated pages. The main website's Lean source/signature display and GitHub links work independently of doc-gen4.

## Wiki maintenance

This manual lives in `homalg-db.wiki.git`, separately from the main source tree. To update an existing initialized Wiki:

```sh
git clone git@github.com:OWNER/homalg-db.wiki.git
cd homalg-db.wiki
# Edit the relevant Markdown pages, Home, and _Sidebar.md.
git diff --check
git add PAGE.md Home.md _Sidebar.md
git commit -m 'docs: update the operator manual for the current implementation'
git push
```

Use the Wiki's existing default branch; do not force-replace its history. Update command inventories, schema coverage, examples and source pins when the implementation changes. Wiki writes do not run the application repository's protected-branch tests automatically. A complete documentation review must still check links, examples, command names/options and privacy.

## Sources

[CI policy](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/docs/CI.md), [workflows](https://github.com/YijunYuan/homalg-db/tree/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/.github/workflows), [governance tool](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/scripts/governance.py), [runner instructions](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/docs/SELF_HOSTED.md), [budgets](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/schema/budgets.json), [doc-gen4 measurement](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/docs/DOCGEN_MEASUREMENT.md).
