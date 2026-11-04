# Installation and Quick Start

This chapter gets a reader, frontend developer, or local formalization operator to a working installation. Choose the smallest installation that fits your role. The commands and versions below describe HomAlgDB at [commit 553c318](https://github.com/YijunYuan/homalg-db/tree/553c3187b3f572cb1d6ed2cfcbef94a87f42715a), verified on 2026-11-04.

## Choose an installation

| Goal | Required components | Start here |
| --- | --- | --- |
| Read published mathematics | A browser | [Production website](https://yijunyuan.github.io/homalg-db/) and [Website User Guide](Website-User-Guide) |
| Develop or inspect the interface with synthetic examples | Git, Node.js, npm | Frontend-only preview below |
| Run the complete public data pipeline | Git, Python, uv, Node.js, npm, elan/Lean | Full source installation below |
| Browse a large local snapshot through SQL-backed search | Full frontend build, Python service extras, SQLite with FTS5 | [Local Deployment](Local-Deployment) |
| Let an agent work on a document | Full installation, pinned Horizon fork, a configured model harness, GitHub credentials, access to that source | [Agent Workflows](Agent-Workflows) |
| Administer CI, Pages, or a dedicated runner | GitHub repository administration and a verified source checkout | [Maintenance and Publishing](Maintenance-and-Publishing) |

The public site and public data do not require access to the private PDF repository. Formalizing a particular source requires the exact registered source and its review evidence.

## Prerequisites and version pins

| Component | Requirement or pin | Purpose |
| --- | --- | --- |
| Git | A working Git installation | Main checkout, document branches, private literature, Wiki |
| Python | 3.12 or newer | `homalg` tooling; uv manages its environment |
| uv | Installed and on `PATH` | Locked Python dependency installation and command execution |
| Node.js | **22.12 or newer** in the supported 22+ range | Vite, TypeScript, search/layout prerender, frontend |
| npm | Supplied with the selected Node installation | Install `site/package-lock.json` with `npm ci` |
| elan | Installed and on `PATH` | Select the repository's Lean toolchain |
| Lean | `leanprover/lean4:v4.35.0` | Read from `lean-toolchain`; do not choose a different compiler casually |
| Mathlib | `v4.35.0`, resolved by `lake-manifest.json` | Formalization dependency and matching binary cache |
| GNU Make | For the documented `make` targets | Convenience orchestration; underlying commands are ordinary shell/Python/npm commands |
| GitHub CLI (`gh`) | Authenticated when performing collaboration operations | Registration, claims, PRs, status publication, maintainer operations |
| Git LFS | Required when the selected private source repository uses LFS | Download actual PDFs instead of pointer files |
| Horizon | `v0.1.5-homalg.1` | Optional local agent engine; ordinary public browsing does not need it |

The top-level site package declares Node >=22, but its locked Vite version requires >=22.12 in that range. Use a compatible release rather than assuming every 22.x version works. Dependency installation must follow `tools/uv.lock`, `site/package-lock.json`, `lean-toolchain`, and `lake-manifest.json`.

Linux and the recorded WSL2 environment have been exercised. The shell examples use a POSIX shell. On Windows, use a suitable WSL environment for this workflow; these instructions are not a claim of a separately tested native Windows installation.

Before installation, check the tools you need:

```sh
git --version
python3 --version
uv --version
node --version
npm --version
elan --version
# Needed for collaboration, not for a frontend-only preview:
gh --version
git lfs version
```

If a tool is missing, install it using that tool's official installation instructions. A `homalg` command does not install GitHub credentials, a model subscription, or private repository access for you.

## Clone the public repository

```sh
git clone https://github.com/YijunYuan/homalg-db.git
cd homalg-db
```

All following repository-relative commands assume this checkout is the current directory. Read `AGENTS.md` before allowing an agent to edit it. For contributions, also read [Task Claiming and Collaboration](Task-Claiming-and-Collaboration) before choosing a document or branch.

## Fast path: frontend-only preview

A fresh clone contains committed synthetic fixture data. It can demonstrate the site without compiling Lean, installing Python extras, or retrieving private PDFs:

```sh
npm ci --prefix site
npm run dev --prefix site
```

Open the URL printed by Vite, normally `http://127.0.0.1:5173/`. Browse `Fixture2000` and `Fixture2001` as **synthetic demonstrations**, not published historical mathematics.

The Vite development and preview servers fall back to `site/fixtures/data` only when `site/public/data/manifest.json` does not exist. If you previously generated public data, you will see that dataset instead. This fallback is a Vite server feature: it does not automatically copy sample data into a distributable static build.

To check a production build of the interface:

```sh
npm run build --prefix site
npm run preview --prefix site -- --port 4173
```

Vite preview can still serve the fixture fallback. A generic static server needs a real `site/dist/data` directory; see [Local Deployment](Local-Deployment).

## Full source installation

Do this in a fresh or idle checkout. An active Horizon run owns its build coordination; see [Agent Workflows](Agent-Workflows) before running Lake manually in an agent workspace.

```sh
make setup
lake exe cache get
make test
make validate
make data
make site
```

What these commands do:

| Command | Result | Important distinction |
| --- | --- | --- |
| `make setup` | Installs locked Python dependencies including extras, and locked frontend dependencies | Does not configure GitHub, deploy a site, claim a paper, or start an agent |
| `lake exe cache get` | Retrieves the Mathlib cache matching this checkout | Initial toolchain and dependency downloads can be substantial |
| `make test` | Security invariant checks, Ruff, Python tests, generated types, frontend formatting/lint/unit tests, fixture freshness | Some compiled, private, or large benchmark tests are opt-in |
| `make validate` | Full repository validation plus the explicitly enabled Lean smoke/export suites | Performs real builds/compiled checks; inspect warnings and skipped context |
| `make data` | Regenerates roots and authored JSON, exports Lean facts, indexes, and generates public site data | Can update tracked generated roots and `literature/*/nodes.json`; inspect the diff |
| `make site` | Installs locked frontend dependencies and builds/checks `site/dist` | Builds the application; it does not generate missing public data by itself |

A typical generated pipeline is:

```text
Lean headers + document metadata
  -> gen-roots -> extract -> export-lean -> index -> site-data
  -> frontend build -> static site or SQLite-backed local service
```

`extract` retains existing derived records. It does not prove that those records are current. `export-lean` refreshes compiled evidence. `index` computes global dependency closure, headline status, and conceptual projections. See [System Architecture](System-Architecture).

After generating data and building:

```sh
uv run --project tools --locked --extra serve homalg serve --static site/dist
```

Open `http://127.0.0.1:8787/`. Stop the foreground server with Ctrl+C.

## Invoke the CLI reliably

Use the project environment explicitly:

```sh
uv run --project tools --locked homalg --version
uv run --project tools --locked homalg --help
uv run --project tools --locked homalg validate --fast --json
```

For an interactive development shell or engine hooks, install the required extras and add the checkout's executable directory:

```sh
uv sync --project tools --locked --all-extras
export PATH="$PWD/tools/.venv/bin:$PATH"
homalg --help
```

The `PATH` change affects the current shell; ensure an independently launched engine gets the same environment. If you move the checkout, update that path.

The root command accepts `--help` and `--version`. Common options such as `--repo`, `--json`, and `--strict` belong at the command/group positions shown by the actual help, rather than automatically before the top-level command. For example:

```sh
homalg validate --repo /path/to/homalg-db --fast --json
```

`--repo` selects the repository read or changed by the command. It does not select the Python installation used by `uv`; `--project tools` does that. Consult the complete [CLI Reference](CLI-Reference) for parameter placement, defaults, exit codes, and side effects.

## Optional Python extras

| Extra | Select it for | Example |
| --- | --- | --- |
| `ingest` | PDF rendering with PyMuPDF | `uv sync --project tools --locked --extra ingest` |
| `serve` | FastAPI/Uvicorn static and API serving | `uv sync --project tools --locked --extra serve` |
| `evolution` | Optional paid provider integration for concept summaries | `uv sync --project tools --locked --extra evolution` |
| All extras | A complete local operator environment | `uv sync --project tools --locked --all-extras` |

Keep the corresponding extra in `uv run` when invoking an optional capability. A typical complete operator uses `uv run --project tools --locked --all-extras homalg ...`. The `dev` dependency group supplies tests and linting tools. Evolution bundle/import/review workflows can be used without making a paid model call; paid execution has its own explicit cost limits.

## Add the agent engine when needed

The required fork version is recorded in `horizon-version.txt`. Install the release in its own tool environment:

```sh
uv tool install 'https://github.com/YijunYuan/homalg-horizon/releases/download/v0.1.5-homalg.1/archon_horizon-0.1.5%2Bhomalg.1-py3-none-any.whl'
uv sync --project tools --locked --all-extras
export PATH="$PWD/tools/.venv/bin:$PATH"
horizon --help
homalg doctor
```

Before `horizon-init`, configure GitHub access, the required model CLI harness, and private literature access. Use the correct authenticated account; do not place tokens or model keys in tracked configuration. The generated `config.yaml` is local and ignored.

```sh
# After the account, model harness and private-source prerequisites are ready:
homalg horizon-init --engine codex
# Alternative supported harness:
# homalg horizon-init --engine claude-code
```

The engine choice does not itself claim a document. `homalg doctor` checks local integration prerequisites, not every remote permission or a paid provider's availability. Continue with [Task Claiming and Collaboration](Task-Claiming-and-Collaboration), then [Agent Workflows](Agent-Workflows).

## First verification and expected outcomes

A useful first read-only diagnostic is:

```sh
homalg validate --fast --json
```

Read all of `ok`, `findings`, and `summary.skipped`. A successful fast check is not a complete Lean build, a private-source provenance audit, or a live GitHub PR check. Missing context must remain visible rather than being described as passed.

The public checkout's fixture documents and the released Hochschild1945 pilot are already registered data. Do not claim, rewrite, or re-confirm the real pilot simply to test your installation. Use the website, fixture-only tests, or an explicitly isolated scratch checkout for exercises.

## Sources

[README](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/README.md), [Makefile](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/Makefile), [Python package configuration](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/pyproject.toml), [site configuration](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/site/vite.config.ts), [engine integration](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/docs/ENGINE.md).
