# Configuration Reference

HomAlgDB deliberately separates tracked project policy, ignored local workspace configuration, personal provider settings, build inputs, and runtime environment variables. This page lists the implemented interfaces at the documented source revision. For command-specific options and precedence, consult [CLI Reference](CLI-Reference).

## Configuration locations and ownership

| Location | Role | Tracked/public? | How to change it |
| --- | --- | --- | --- |
| `lean-toolchain` | Exact Lean compiler | Yes | Reviewed infrastructure update with compatible rebuilds |
| `lakefile.toml`, `lake-manifest.json` | Lean dependencies, roots and resolved revisions | Yes | Reviewed infrastructure update; do not casually regenerate pins |
| `tools/pyproject.toml`, `tools/uv.lock` | Python package, extras and locked dependencies | Yes | Reviewed infrastructure update |
| `site/package.json`, `site/package-lock.json` | Frontend dependencies and commands | Yes | Reviewed infrastructure update |
| `horizon-version.txt` | Required HomAlg Horizon fork version | Yes | Coordinated engine integration update |
| `horizon/config.template.yaml` | Source template for the local workspace | Yes | Infrastructure change, not an individual proof-task edit |
| `config.yaml` | Rendered local Horizon configuration | No | `homalg horizon-init` and deliberate local operator configuration |
| `.archon-horizon/overlay/homalg.yaml` | Cached GitHub identity and local integration preferences | No | Initialized/maintained by integration commands |
| `.homalg/literature-url` | First-line private literature Git URL fallback | No | Local operator configuration |
| `horizon/review-policy.yaml` | Whether independent-agent reviews are enabled | Yes | Authorized policy maintenance; a mathematical session cannot enable its own exemption |
| `taxonomy/policy.yaml` | Claim duration, activity grace and per-holder limits | Yes | Authorized collaboration-policy maintenance |
| `schema/budgets.json`, `site/budgets.json` | Public-data and bundle limits | Yes | Reviewed infrastructure update |
| `$XDG_CONFIG_HOME/homalg/evolution.toml` | Personal evolution provider/model preferences | No | Local user configuration; fallback is `~/.config/homalg/evolution.toml` |
| `.github/workflows/`, `.github/rulesets/`, `.github/CODEOWNERS` | CI and checked-in governance intent | Yes | Infrastructure/owner-reviewed changes plus explicit remote reconciliation |
| GitHub repository variables/settings | Actual runner, owner, rulesets, Pages and permissions | Remote configuration | Maintainer administration; local files alone do not install them |

Document-specific deviations belong in each node's `fidelity.deviations`; there is no per-document `policy.yaml` interface at this revision.

Do not put API tokens, authentication cookies, private PDF content, or model secrets in tracked YAML, source comments, browser build variables, or Wiki examples.

## Generated Horizon workspace

The tracked template begins with these principal settings:

| Key | Default/meaning |
| --- | --- |
| `workspace.name` | `homalg-db` |
| `workspace.state_dir` | `.archon-horizon` |
| `workspace.rounds` | 1 |
| `workspace.manage_gitignore` | `false`; preserve the public repository's ignore contract |
| `workspace.horizon_agent.harness` | `primary` |
| `workspace.scheduler.max_parallel_sessions` | 1; serial scheduling by default |
| `workspace.hooks.before_round` | Generate the active Blueprint and take a private-source baseline |
| `workspace.hooks.after_session` | Invoke `homalg after-session` with task, session and ledger revisions |
| `workspace.delegation.allow_launch_tasks` | `false` |
| `workspace.delegation.allow_launch_runs` | `false` |
| `external_libraries` | Mathlib; initializer binds the current resolved revision |
| `harnesses.primary` | Rendered from the selected `codex` or `claude-code` harness and supplied model/effort preferences |
| `github.enabled` | `false` for the engine's own GitHub integration |
| `projects.HomAlg.path` | `.` |
| `projects.HomAlg.type` | `lean` |
| `projects.HomAlg.blueprint.path` | `blueprint/src` |
| `projects.HomAlg.build.command` | `homalg build-active` |

`homalg horizon-init` renders this integration configuration, obtains the authenticated GitHub login, writes the local overlay, installs/updates fork resources, and checks that Horizon did not change `.gitignore`. It preserves existing primary model/effort choices when those options are not explicitly replaced. It is not an unrestricted merge of every arbitrary hand-edited setting. Review its reported changed keys and the local configuration diff when rerunning it.

Engine state, its separate Git ledger, transcripts, worktrees, run records and the shared build lock are operational state. Do not commit them into public main or share `.lake/build` between unrelated checkouts. See [Agent Workflows](Agent-Workflows) for lock and parallel-session rules.

## Literature and private backups

The source checkout is `literature/.private`, linked locally by `references`. The literature Git URL precedence is:

1. Nonempty `HOMALG_LITERATURE_REPO`.
2. The first line of ignored `.homalg/literature-url`.
3. Otherwise, an explicit configuration error.

An example local setup is:

```sh
export HOMALG_LITERATURE_REPO='git@github.com:YOUR_ACCOUNT/YOUR_PRIVATE_LITERATURE_REPO.git'
homalg literature sync
```

Use a real authorized private repository URL, not a credential embedded in a URL. The command clones or fast-forwards the private checkout and refuses to pull over local changes. A Git-LFS source must contain the actual PDF object, not only a pointer file.

The backup destination lookup is separate: `HOMALG_BACKUP_REMOTE`, then `.homalg/literature-url`, then the private checkout's origin where available. It must differ from the public origin. A private backup can contain discussions and mathematical work; configure its visibility intentionally. A successful throttled backup call may report `backed_up: false`, so inspect its result data.

## Environment variables

### Operator and integration settings

| Variable | Effect/default | Notes |
| --- | --- | --- |
| `HOMALG_LITERATURE_REPO` | Private literature Git URL | Overrides the ignored URL file |
| `HOMALG_BACKUP_REMOTE` | Private backup remote name or URL | Must not resolve to the public origin |
| `HOMALG_STATUS_MIN` | Status-publication throttle in minutes; default 60 | An integer setting; `--force` has command-specific throttle behavior, not authority to bypass ownership |
| `HOMALG_OWNER` | Human maintainer login for owner-sensitive PR policy | Configured by governance/CI or an intentional local PR check |
| `HOMALG_REPOSITORY` | Default `OWNER/REPO` for the governance script | Does not create a repository |
| `GOVERNANCE_OWNER_KIND` | Governance owner mode; default `user` | `org` also requires explicit verified maintainer/team inputs |
| `XDG_CONFIG_HOME` | Base directory for personal evolution TOML | Defaults to the user's `.config` directory |
| `OPENAI_API_KEY` | Credential used by the bundled optional evolution provider | Local secret; not tracked or supplied to CI |
| `VITE_DATA_SOURCE` | Frontend build default for `static`/`api` selection | Runtime URL `source` takes precedence |
| `VITE_API_URL` | Frontend build default API base | Runtime URL `api` takes precedence; this is public client configuration |
| `LEAN_NUM_THREADS` | Lean process resource tuning when inherited by Lean | Not a substitute for shared workspace locking or a performance guarantee |

### CI context and guards

| Variable/context | Use |
| --- | --- |
| `GITHUB_SHA` | Default generated index source commit when supplied by CI |
| `GITHUB_REPOSITORY` | Default repository URL for generated links in CI |
| `GITHUB_BASE_SHA` | Default comparison revision for `review-summary` before its `origin/main` fallback |
| `CI`, `GITHUB_ACTIONS` | Disable local paid evolution execution when nonempty |
| `GH_TOKEN` / the authenticated `gh` environment | GitHub CLI operations; workflows scope tokens to the steps that need them |
| `ARCHON_HORIZON_SESSION` | Identifies an agent session; human-only operations refuse that context |
| `HOMALG_BUILD_LOCK_HELD` | Internal shared-lock coordination for a build already inside the engine lock |

Guard/internal variables are not user switches for bypassing review or concurrency. Do not remove a session marker to impersonate a human or set the lock-held marker when you do not actually hold the lock. Use the documented human terminal and `horizon check`/integrated build paths.

GitHub repository variable `LEAN_RUNNER` selects the Lean workflow runner; this is read by workflow expressions, not a local `homalg serve` option. Its absence selects `ubuntu-latest`.

### Diagnostic/test controls

| Variable | Default/effect |
| --- | --- |
| `HOMALG_LAYOUT_TIMEOUT_MS` | 180,000 ms prerender layout attempt timeout; tests can reduce it to exercise fallback |
| `HOMALG_SEARCH_SHARD_NODES` | 50,000-record search partition threshold |
| `HOMALG_SEARCH_SHARD_BYTES` | 30,000,000-byte serialized search partition threshold |
| `HOMALG_LEAN_TESTS=1` | Opt in to compiled Lean test suites |
| `HOMALG_BENCHMARK=1` | Opt in to the synthetic large local-database benchmark |

The first three are implementation/testing controls, not claims that arbitrary production values are supported tuning recommendations. Changes affect generated data/cache compatibility or workload. Other test-specific environment variables may appear in individual tests; consult those test entry points rather than treating every test hook as a public operational API.

## Evolution provider configuration

A personal TOML file can set:

```toml
provider = "openai"
model = "MODEL_SELECTED_BY_THE_OPERATOR"
```

Replace the model placeholder with an actually available model supported by the configured provider. CLI `--provider`/`--model` override the personal configuration; provider defaults are used last. The bundled implementation is OpenAI; another provider name needs a compatible installed plugin.

`--max-cost` is mandatory for paid `evolution run`. Unknown prices need **both** `--price-in` and `--price-out`, in USD per million tokens, and all configured prices must cover the provider's applicable tiers. Recorded/default prices in source are implementation inputs from their stated verification date, not a live pricing service. Verify actual provider availability/pricing before authorizing a paid run. See [Taxonomy and Evolution](Taxonomy-and-Evolution) and [CLI Evolution](CLI-Evolution).

## Browser state

The site stores theme choice locally and document chapter/auxiliary expansion in session storage. Search and layout caches use IndexedDB and content/options hashes. These are presentation caches, not claim ownership, mathematical review, or proof records.

Data-source query parameters are read before the hash route. Application filters and tab selection occur after it. Changing a browser cache or adding `?view=blueprint` cannot change the underlying public metadata or make an expired claim valid.

## Sources

[Engine initializer/template](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/engine.py), [template YAML](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/horizon/config.template.yaml), [literature configuration](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/literature.py), [lifecycle backups](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/lifecycle.py), [evolution runner](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/evolution/runner.py), [prerender controls](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/site/scripts/prerender.mjs).
