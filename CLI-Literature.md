# CLI: Literature

Verified against [source revision 553c318](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli.py). Back to [CLI Reference](CLI-Reference).

Private source acquisition, PDF rendering and byte-bound visual transcription. See [Security and Privacy](Security-and-Privacy) and [Authoring and Formalization](Authoring-and-Formalization). Printed source pages and PDF page indices are different coordinate systems.

**Reading the tables:** required means required by Click. Additional semantic requirements are described in each command. “Omitted” means no CLI value; runtime defaults are documented in prose. Every command also supports the three common options shown in its table. See [reporting and exit codes](CLI-Reference#reporting-and-exit-codes).

**Examples:** examples ending in `--help` deliberately print usage without carrying out the illustrated mutation. Remove it only when the stated preconditions hold and the effects are intended. Uppercase identities/session/commit placeholders must be replaced with real values; Example2026 is an illustrative document, not promised fixture data.

## Commands

- [homalg ingest-pdf](#homalg-ingest-pdf)
- [homalg literature add](#homalg-literature-add)
- [homalg literature sync](#homalg-literature-sync)
- [homalg transcription land](#homalg-transcription-land)
- [homalg transcription resolve](#homalg-transcription-resolve)
- [homalg transcription review](#homalg-transcription-review)
- [homalg transcription status](#homalg-transcription-status)

## homalg ingest-pdf

**Effects:** Local rendering and navigation artifacts; no OCR.

```text
Usage: homalg ingest-pdf [OPTIONS] KEY
```

Require the ingest extra, registered PDF and exact SHA-256/page count. Render selected PDF pages at 200 dpi to literature/.private/KEY/pages/page-NNNN.png, extract any existing text layer for navigation to ignored literature/KEY/text/page-NNNN.txt, and update ignored ingest.yaml with character counts/text-layer classification. Update private manifest.yaml page anchors and references link.

--pages uses one-based PDF indices/ranges such as 1-5 or 2,4-6; omission means every page. These are not printed page numbers. Extraction is navigation-only; source transcription remains visual. The command does not OCR or write reviewed transcription text. Rendered pages remain ignored even in the private checkout.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `--pages` | text | no | omitted | no | Source pages or PDF-index ranges according to this command; see the page-number grammar above. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg ingest-pdf Example2026 --pages 1-5 --help
```

**Result data:** doc_key, rendered_pages, sha256, pages, page_offset, text_layer, page_characters.

**Common errors:** Missing ingest support, hash/page-count mismatch, out-of-range/reversed pages, unsafe rendered directory.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_literature.py#L48), [literature.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/literature.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg ingest-pdf [OPTIONS] KEY

  Render verified PDF pages at 200 dpi; extracted text is navigation-only.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --pages TEXT      PDF indices such as 1-5 or 2,4-6.
  --help            Show this message and exit.
```

</details>


## homalg literature add

**Effects:** Private PDF copy after hash verification.

```text
Usage: homalg literature add [OPTIONS] KEY
```

Copy --pdf into the registered private document location. Registration must already contain the expected PDF basename and SHA-256. Reject any source hash mismatch before copying and refuse to overwrite a different existing PDF. Synthetic documents have no registered PDF. This only copies locally; it does not register a document, commit, push or ingest pages. --pdf is an existing input path resolved from the invocation directory.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `--pdf` | file (must exist) | yes | — | no | Existing input PDF file. Relative input paths resolve from the invocation directory. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg literature add Example2026 --pdf /private/Example2026.pdf --help
```

**Result data:** path: verified private PDF destination.

**Common errors:** Missing private checkout, absent PDF registration, hash mismatch, conflicting destination or escaped source path.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_literature.py#L30), [literature.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/literature.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg literature add [OPTIONS] KEY

  Copy a registered PDF after verifying its SHA-256.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --pdf FILE        [required]
  --help            Show this message and exit.
```

</details>


## homalg literature sync

**Effects:** Private checkout clone/pull and local link/ignore mutation.

```text
Usage: homalg literature sync [OPTIONS]
```

Use HOMALG_LITERATURE_REPO, otherwise the first line of ignored .homalg/literature-url, to locate the private Git repository. Clone into literature/.private if absent; otherwise require a clean checkout and pull --ff-only. Existing checkout pulls its configured origin. This does not create a private remote for you.

Ensure private .gitignore excludes rendered pages/temp files and connect references as a symlink to literature/.private. A conflicting references directory/link is rejected. The private checkout's ignore update may itself become a local private change to review/commit before the next sync.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg literature sync --help
```

**Result data:** path: private checkout.

**Common errors:** No configured URL, unsafe URL, dirty private checkout, non-fast-forward pull, wrong references link or Git access failure.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_literature.py#L24), [literature.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/literature.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg literature sync [OPTIONS]

  Clone or fast-forward the configured private literature repository.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.
```

</details>


## homalg transcription land

**Effects:** Private transcription metadata mutation.

```text
Usage: homalg transcription land [OPTIONS] KEY
```

Register delivered tex/page-NNNN.tex files, at most five pages per call. It does not generate the transcription. Files must already contain nonempty visual transcription and four provenance comments: % source:, % pdf_page:, % retrieved:, % transcribed_by:. pdf_page must match the filename/index.

--session is a nonempty actual author session; optional engine/model fields record provenance, not approval. Current page hashes and transcribed status are written to transcription.yaml, preserving review history. Disputed pages cannot be relanded until human adjudication. --pages is the PDF-index range grammar, not the printed-page comma-only grammar of new-node.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `--pages` | text | yes | — | no | Source pages or PDF-index ranges according to this command; see the page-number grammar above. |
| `--session` | text | yes | — | no | Actual review/transcription session identifier, except after-session where it is a session-directory path. |
| `--engine` | text | no | omitted | no | Optional actual transcription engine name stored as provenance; not a constrained engine-choice selector. |
| `--model` | text | no | omitted | no | Optional actual transcription model recorded as provenance. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg transcription land Example2026 --pages 2-6 --session ACTUAL_TRANSCRIPTION_SESSION --engine codex --help
```

**Result data:** doc_key, landed PDF page indices.

**Common errors:** More than five pages, missing provenance/file, empty transcript, wrong index, disputed state or blank session.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_literature.py#L70), [transcription.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/transcription.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg transcription land [OPTIONS] KEY

  Register at most five delivered page files with provenance and byte hashes.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --pages TEXT      [required]
  --session TEXT    [required]
  --engine TEXT
  --model TEXT
  --help            Show this message and exit.
```

</details>


## homalg transcription resolve

**Effects:** Human-only single-page adjudication.

```text
Usage: homalg transcription resolve [OPTIONS] KEY
```

Resolve exactly one disputed PDF page with required --page, --status, --by and explanatory --note. The shared interactive-human/idle guard applies. Current content is rechecked under the page lock after confirmation. The review binds current bytes and changes state according to the verdict; ordinary agent review is not a substitute for this resolution. There is no --finding option on this subcommand; the note is recorded as an additional review finding.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `--page` | integer >= 1 <= 9999 | yes | — | no | One-based PDF page index for a single human adjudication. |
| `--status` | choice: mismatch, needs-adjudication, partial, satisfactory, unverified | yes | — | no | Review verdict; exact accepted spellings are listed in the Type column. |
| `--by` | text | yes | — | no | Actual reviewer/author/operator identity, with command-specific guard/provenance requirements. |
| `--note` | text | yes | — | no | Explanatory audit note; required/nonempty only where specified. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg transcription resolve Example2026 --page 3 --status satisfactory --by ACTUAL_HUMAN --note "Visual evidence resolves the disagreement" --help
```

**Result data:** doc_key, reviewed_pages, review_status.

**Common errors:** Page not disputed, blank note, invalid index, guard refusal or metadata changed while confirmation was pending.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_literature.py#L103), [transcription.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/transcription.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg transcription resolve [OPTIONS] KEY

  Require an interactive human to adjudicate a disputed page.

Options:
  --repo DIRECTORY                Checkout root; by default search upward from
                                  the working directory.
  --json                          Write a machine-readable JSON report.
  --strict                        Fail on warnings as well as errors.
  --page INTEGER RANGE            [1<=x<=9999; required]
  --status [mismatch|needs-adjudication|partial|satisfactory|unverified]
                                  [required]
  --by TEXT                       [required]
  --note TEXT                     [required]
  --help                          Show this message and exit.
```

</details>


## homalg transcription review

**Effects:** Independent private review; optional local human inbox request.

```text
Usage: homalg transcription review [OPTIONS] KEY
```

Review at most five already landed page files against their visual source. --by must identify a reviewer other than the recorded transcriber session. Current bytes must still match the landed hash; changed pages need relanding before agent review.

--status satisfactory produces reviewed; needs-adjudication produces disputed and a local human inbox entry; other supported statuses leave transcribed. Each repeated --finding parses kind: where: severity: note (split on the first three colons, so notes may contain colons). Finding kinds are sign, index, relation, quantifier, omission, footnote, page-break, illegible or other; schema-accepted severity is blocker, major, minor or note. The parser's malformed-finding hint still says error|warning, but those values fail the referenced schema; use the schema values listed here. Every review binds the exact bytes. It does not publish an issue and cannot resolve an already disputed page.

### Arguments and options

| Argument or option | Type | Required by parser | Default when omitted | Repeat | Meaning |
| --- | --- | --- | --- | --- | --- |
| `--repo` | directory | no | omitted | no | Explicit checkout root, or search upward from the invocation directory. A checkout must contain lakefile.toml and schema/. |
| `--json` | flag | no | `false` | no | Emit the common machine report except for the documented hook/scope/server exceptions. |
| `--strict` | flag | no | `false` | no | Treat warning findings as failure. Does not convert diagnostic result fields or skipped checks into errors. |
| `KEY` | text | yes | — | no | Registered document key (or a new valid key for new-doc), such as Example2026. |
| `--pages` | text | yes | — | no | Source pages or PDF-index ranges according to this command; see the page-number grammar above. |
| `--status` | choice: mismatch, needs-adjudication, partial, satisfactory, unverified | yes | — | no | Review verdict; exact accepted spellings are listed in the Type column. |
| `--by` | text | yes | — | no | Actual independent reviewer session identity; must differ from the recorded transcriber session. |
| `--finding` | text | no | `empty list` | yes | Repeatable kind: where: severity: note record; use shell quoting around the full value. |
| `--help` | flag | no | false | no | Show help and exit without executing the operation. |

### Example

```sh
homalg transcription review Example2026 --pages 2-6 --status satisfactory --by ACTUAL_INDEPENDENT_REVIEW_SESSION --help
```

**Result data:** doc_key, reviewed_pages, review_status.

**Common errors:** Unlanded/changed bytes, self-review session, already disputed page, unknown verdict, malformed finding or too many pages.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_literature.py#L83), [transcription.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/transcription.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg transcription review [OPTIONS] KEY

  Record an independent review of the current landed page bytes.

Options:
  --repo DIRECTORY                Checkout root; by default search upward from
                                  the working directory.
  --json                          Write a machine-readable JSON report.
  --strict                        Fail on warnings as well as errors.
  --pages TEXT                    [required]
  --status [mismatch|needs-adjudication|partial|satisfactory|unverified]
                                  [required]
  --by TEXT                       [required]
  --finding TEXT
  --help                          Show this message and exit.
```

</details>


## homalg transcription status

**Effects:** Report with possible private reconciliation writes.

```text
Usage: homalg transcription status [OPTIONS] KEY
```

Inspect every registered PDF page and its byte-bound evidence. A reviewed page whose current file/hash or latest satisfactory review no longer matches is reopened to transcribed and this change is persisted. Thus this command is not strictly read-only; it also uses an ignored per-document lock. There is no CLI --no-persist option. It never marks changed bytes reviewed merely because older evidence was satisfactory.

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
homalg transcription status Hochschild1945 --json
```

**Result data:** doc_key, counts, changed_after_review, pending_review, pages.

**Common errors:** Missing private checkout/registered page count, document/PDF identity mismatch, invalid metadata or page indices.

**Implementation:** [CLI definition](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/cli_literature.py#L63), [transcription.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/transcription.py).

<details>
<summary>Complete help output from this revision</summary>

```text
Usage: homalg transcription status [OPTIONS] KEY

  Report page states and reopen pages changed after satisfactory review.

Options:
  --repo DIRECTORY  Checkout root; by default search upward from the working
                    directory.
  --json            Write a machine-readable JSON report.
  --strict          Fail on warnings as well as errors.
  --help            Show this message and exit.
```

</details>
