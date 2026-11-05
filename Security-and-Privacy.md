# Security and Privacy

HomAlgDB combines public formalized mathematics with private source material and local agent state. Its operational boundaries are part of using it correctly. This chapter describes implemented controls and their limits, not a claim of a comprehensive penetration test.

## Public and private material

| Material | Intended location | Publication rule |
| --- | --- | --- |
| Lean node files and public source-fidelity explanations | `HomAlg/<DocKey>/` | Public through reviewed source changes |
| Bibliography, claims, public inventory/review reports and generated node JSON | `literature/<DocKey>/` | Public metadata; retain honest provenance |
| Tags, concepts, relations and review registry | `taxonomy/` | Public, subject to append-only/protected review rules |
| PDF originals and reviewed full-page transcriptions | `literature/.private/` | Private source repository; do not add to public Git |
| Locally rendered pages and ingestion artifacts | Ignored document/private paths | Local/private; rendered page images are excluded from ordinary private commits by the configured ignore policy |
| Agent prompts, transcripts, full discussions and local ledger | `.archon-horizon/` and appropriate private backups | Not a public status payload |
| Local generated configuration and cached login/preferences | `config.yaml`, `.homalg/`, local overlay | Ignored; review before sharing diagnostics |
| Numeric progress snapshot | `status/<DocKey>` | Public schema-limited counts, not source text or transcripts |
| Model/API/SSH credentials | User environment or appropriate credential storage | Never embed in public source, Wiki, frontend configuration or logs |

A public `document.yaml` records the PDF's identity/hash/metadata, not the PDF bytes. A reference link does not authorize republishing the full source. Code is licensed under Apache-2.0; original project prose/data use CC BY 4.0, with third-party quotations excluded as explained by `NOTICE`. Keep the relevant license notices with redistributed snapshots.

## Before allowing an agent to run

Use an authenticated account and an explicitly authorized document claim. Ensure the private literature remote is actually private and accessible. Verify the pinned engine, required ignores, workspace separation and build-lock integration with `homalg doctor`.

A task's declared file scope is narrower than the fact that a tool exists. An agent allowed to edit one theorem cannot opportunistically edit shared policy, another document, the claim registry, or workflow permissions. The engine's Git ledger tracks a session separately from public Git; a task's status alone does not attest that its work passed validation.

HomAlg's task contracts prohibit sending remote issues/messages during an autonomous formalization session. Use the local inbox for unresolved questions. The guarded escalation path previews actual candidate text and requires the appropriate idle human operation before posting. Empty escalation is a successful no-op, not an approval to publish future unresolved items.

## Private-source recovery and backups

The before-round snapshot captures recoverable private-source bytes. Scope enforcement and the after-session hook can restore forbidden changes without discarding unrelated preexisting staged, unstaged or untracked private work. Do not replace this with `git reset --hard` or deletion of the private checkout.

Backups and status publication have different destinations and contents. The [local backup-routing follow-up](Manual-Version-and-Coverage#backup-routing-follow-up) uses the existing source ledger for archive commits and work-backup pushes, preserving user Git HEAD/index on that route. A missing ledger retains the ordinary user-Git behavior; invalid or redirected ledger routing is refused. Private source Git remains separate and pushes from its own checkout to its own origin.

The selected work-backup target must be a single destination and must not match any configured public-origin fetch/push URL. These checks do not establish remote visibility, permissions or universal URL equivalence. Logs/discussions can contain source text or sensitive context. All pushes remain non-forced; divergent backup history requires explicit investigation, not a force-push workaround. Inspect `backed_up`, `reason`, `source_commit` and failed `operation`: local commits and an earlier successful private push can remain after a later failure. A throttled call can mean no new backup was written.

This preservation contract applies to the corrected route, not every earlier run. The legacy run0012 hook did create a local archive commit in user Git before its later backup attempt failed. Its history was retained; the fix does not erase that incident. Historical worker-test preservation results remain limited to those tests.

Keep the private remote URL as an SSH URL or other non-secret identifier. Do not put a token in `.homalg/literature-url` or shell examples that may be captured in transcripts.

## Review provenance and human identity

The enabled independent-agent review policy permits routine reviews only with real distinct author/reviewer sessions and current bound evidence. It does not turn an agent review into a human review or let a command fabricate a review merely by being supplied two different strings.

Human-only commands check interactive/idle session conditions. Do not forge a TTY, clear session markers, use fake human names, or reconstruct approvals that never happened. Statement/report/foundation hashes make relevant changes invalidate prior evidence. Do not manually refresh hashes to conceal changed statements or evidence. The supported `--relock-all` path may refresh compiler-sensitive hashes only for statements whose original source locks still match, with an explicit reason.

The full decision table and valid procedures are in [Human Intervention and Reviews](Human-Intervention-and-Reviews).

## Browser and local API boundaries

The public frontend sanitizes authored Markdown before math rendering, disables remote Markdown images, uses bundled assets/fonts, and opens external links only through user interaction. A displayed statement is data, not an instruction for the reader's local agent to execute.

The optional local server binds to loopback by default, uses parameterized SQLite queries, limits graph depth/results, and rejects resource path traversal. Its database connections are read-only. It does not implement authentication, TLS, authorization roles, or a write API. CORS permits loopback browser origins but is not a firewall or identity check. See [Local Deployment](Local-Deployment) before exposing a listener beyond localhost.

The local Horizon reference viewer is a separate private surface. Its configured top-level reference link is permitted, while child path escapes are rejected and private responses use no-store behavior. Do not publish that dashboard or serve its state directories as if they were the public website.

## CI and runner trust

Workflows deny permissions by default and grant only job-specific capabilities. External Actions are pinned to complete commit SHAs. Checkout credential persistence is disabled. There is no `pull_request_target` workflow. Model API keys do not belong in CI secrets or scheduled jobs for this project.

The owner-approval workflow uses the trusted PR base's policy implementation rather than allowing the proposed change to replace its own reviewer. Actual repository settings/rulesets/CODEOWNERS must still be installed and maintained; a checked-in JSON policy file alone is not a remote enforcement boundary.

A self-hosted runner executes repository-controlled code. Use a dedicated service account or ephemeral VM without personal SSH keys, model keys, private literature or unrelated checkouts. Do not attach an everyday personal workstation to public PR execution. Follow [Maintenance and Publishing](Maintenance-and-Publishing) and the pinned runner guide.

## Dependency auditing

Install locked versions and audit the actual complete lock graph. The repository supplies a workflow invariant check:

```sh
uv run --project tools --locked python tools/scripts/audit_security.py
npm audit --prefix site
```

For the Python lock, including optional groups/extras, the recorded audit procedure is:

```sh
uv export --project tools --locked --all-extras --all-groups --no-editable \
  --no-hashes --no-emit-project --format requirements-txt \
  --output-file build/audit-requirements.txt
uv tool run --from pip-audit==2.10.1 pip-audit --disable-pip --no-deps \
  -r build/audit-requirements.txt --format json --output build/pip-audit.json
```

The exact audit version above is the project's recorded procedure. A new audit uses current advisory data and can have a different result from the historical zero-finding report. Review findings and test dependency updates rather than treating a lockfile or an old successful audit as a perpetual safety guarantee.

The fork has its own lockfiles and frontend dependencies; auditing only the main site does not audit the engine dashboard. Repeat the corresponding audit in the pinned fork checkout when maintaining that component.

## Optional paid evolution calls

Evolution execution is local only and requires an explicit cumulative cost cap. Imported output starts unreviewed, must cite valid evidence, and cannot silently rewrite the vocabulary or approve itself. Refusals, incomplete output, invalid usage, and schema/evidence mismatch prevent import. A failed provider request may still be chargeable; retries are an operator decision.

Keep provider credentials local. Review the evidence bundle before authorizing external model transmission; the normal bundle is built from public/indexed records, and private source/transcript material should not be added casually. [Taxonomy and Evolution](Taxonomy-and-Evolution) explains provenance and review.

## Sharing a diagnostic report

A useful public bug report includes the source/build commit, command and safe arguments, sanitized error/finding codes, affected public IDs, reproduction steps, and browser/network status where relevant. Check screenshots and logs for private source text, tokens, local identity data and unrelated paths before sharing them.

Do not upload a whole `.archon-horizon` tree, `.env`, private PDF directory or credential configuration to prove a routine UI problem. Use the documented public numeric/status outputs when those are sufficient.

## Sources

[Security review](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/docs/SECURITY.md), [ignore contract](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/.gitignore), [human guard](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/human.py), [scope/lifecycle](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/lifecycle.py), [public notice](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/NOTICE).
