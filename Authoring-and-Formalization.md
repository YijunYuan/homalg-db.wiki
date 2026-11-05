# Authoring and Formalization

HomAlgDB records what a particular document says and how it argues. A correct Lean theorem about a related concept is not enough: the source definitions, hypotheses, generality, construction and proof route must remain identifiable. This guide follows a source item from private pages to a public, reviewable Lean node.

Use [Node Metadata Reference](Node-Metadata-Reference) for every header field, [Document and Data Contracts](Document-and-Data-Contracts) for document/inventory schemas, and [Status and Fidelity](Status-and-Fidelity) for derived states. The commands here are practical examples; their full options are in [CLI Authoring](CLI-Authoring), [CLI Literature](CLI-Literature) and [CLI Pipeline](CLI-Pipeline).

## Stable deliveries and independent review batches

The [parallel workflow](Parallel-Workflow) adds isolated draft workers and frozen
input handoffs without changing the source-to-Lean contract. Finish and check a
bounded node set, promote only its authorized files at an idle boundary, and run
`workflow prepare` in the canonical checkout. Keep its inputs fixed while actual
independent reviewers inspect every node and required honesty boundary. Freeze
completed reports separately with `workflow review-snapshot`, then register each
same-provenance batch with one fresh export and distinct per-node locks. A
snapshot or compilation does not grant source fidelity or resolve a source error.

## 1. Start from a registered document and an authorized task

A genuinely new document is registered separately from its formalization claim:

```sh
homalg new-doc Example2000 --pdf /absolute/private/path/paper.pdf \
  --title 'Actual source title' --author 'ActualAuthorFamilyName'
```

This command prepares public metadata and opens a registration PR. It is an external publication operation, not a local-only file generator. Use the actual source title, author names and valid document key; repeat `--author` for multiple authors. Follow the registration/owner review and claim process before formalizing the new document. The PDF is not copied into public Git. See [Task Claiming and Collaboration](Task-Claiming-and-Collaboration).

The registration scaffold defaults to article type, English language, zero page offset, empty structure/foundations and a proprietary-license placeholder. These are fields to verify against the actual source, not facts established by reading the PDF. Check bibliography, language, license/source URL, printed-to-PDF mapping and chapter ranges before planning.

For an existing document, read `literature/KEY/document.yaml`, its claim, inventory, foundation boundary and current node/review files. Do not create a second key because the existing title or source language is inconvenient. Merged document/node identities are durable references.

Before editing in a session:

```sh
horizon task show ACTUAL_TASK_ID --json
horizon graph -p HomAlg get label:Example2000.Thm_1
```

A node belongs at `HomAlg/<DocKey>/<LocalId>.lean`, with ID `<DocKey>.<LocalId>` and declarations in `namespace <DocKey>`. The directory is flat within the document; chapters and sections are metadata, not subdirectories. Task scope, document ownership and protected fields remain binding even when a helper CLI can technically write another file.

## 2. Ingest the private source

Configure the actual private repository URL locally before syncing. For example, using your authorized private destination:

```sh
export HOMALG_LITERATURE_REPO='git@github.com:YOUR-ORG/YOUR-PRIVATE-LITERATURE.git'
homalg literature sync
# Only if this registered PDF is not already present in the private checkout:
homalg literature add Example2000 --pdf /absolute/private/path/paper.pdf
homalg ingest-pdf Example2000
```

The URL placeholder is not an existing service to use. An alternative is to put the real URL on the first line of ignored `.homalg/literature-url`; never commit it. Sync clones `literature/.private` when absent, or requires a clean private checkout and pulls it with `--ff-only`. It does not discard local changes. `literature add` verifies the PDF SHA-256 against the registered document, refuses a conflicting existing PDF, and configures local Git LFS tracking for files larger than 50 MiB. It does not publish the PDF to the public repository. Complete private repository setup/authorization before launching a page task; during transcription sessions the hooks own the scoped private commit/push flow.

The private source library is separate from public Git. Ingestion verifies the source PDF and renders page images at 200 dpi. Extracted text, when available, is navigation material for locating pages. It is not transcription evidence. Scanned mathematical transcription uses visual inspection, not OCR.

The working paths are typically:

```text
references/Example2000/pages/page-0003.png
references/Example2000/tex/page-0003.tex
references/Example2000/transcription.yaml
```

Keep these private paths and their actual repository arrangement as configured by the literature tools. Do not replace the `references` link with a public copy of the source tree.

Distinguish two page systems throughout the work:

| Location | Page numbering |
| --- | --- |
| `source.pages` in a node | Printed pages in the source |
| `document.structure` page ranges | Printed source coordinates |
| `inventory.yaml` page keys such as `0003` | PDF page indices |
| `page-NNNN.png`, `page-NNNN.tex`, transcription CLI `--pages` | PDF page indices |

The relation is `PDF index = printed page + document.pdf.page_offset`. Check it against actual images before transcribing. Include every printed page used by the statement and proof, not only the page on which the theorem number appears.

## 3. Transcribe and independently review exact bytes

A page transcription is a faithful LaTeX fragment with provenance comments, for example:

```tex
% source: [actual source identifier]
% pdf_page: 3
% retrieved: [actual retrieval date]
% transcribed_by: [actual transcriber session]

% Necessary local macro declarations, if any.
% Faithful page body follows; this placeholder is not a transcription.
```

Preserve formulas, signs, indices, exponents, quantifiers, Fraktur letters, delimiters and printed errors. Remove running headers, printed page-number furniture and download footers. Put footnotes at the page end as `[Footnote n]` paragraphs. Keep fragments of a cross-page sentence on their own pages; the node excerpt may later join the reviewed continuation correctly. Use standard LaTeX or carefully expand document-specific macros. Mark unreadable material `% [illegible]` instead of guessing.

Dispatch at most five pages per transcription operation. If tiny symbols cannot be read, inspect a higher-resolution render of the same PDF and record the actual evidence.

After writing the assigned files:

```sh
homalg transcription land Example2000 --pages 2-6 \
  --session ACTUAL_TRANSCRIBER_SESSION --engine codex
```

Supply `--model` only when its exact identity is known. Landing binds the delivered files to SHA-256 hashes and records the transcriber. A genuinely different reviewer then compares every page image with those bytes:

```sh
homalg transcription review Example2000 --pages 2-6 --status mismatch \
  --by ACTUAL_REVIEWER_SESSION \
  --finding 'sign: page-0003 equation (1): major: The transcription has a plus sign where the image has a minus sign.'
```

Finding syntax is `kind: where: severity: note`, with schema severities `blocker`, `major`, `minor` or `note`. The pinned parser's malformed-input hint says `error|warning`, but those values do not satisfy the actual transcription schema; use the schema values shown here. Supported kinds are `sign`, `index`, `relation`, `quantifier`, `omission`, `footnote`, `page-break`, `illegible` and `other`. Correct a mismatch, land again, and obtain a new independent review. Only use `satisfactory` after a complete comparison. `partial`, `mismatch` and `unverified` retain a transcribed but unreviewed state; `needs-adjudication` marks the page disputed and requests a human decision.

```sh
homalg transcription status Example2000 --json
```

An edit after review makes the previous byte-bound review stale. Do not copy that edited page into public excerpts until it has been landed and reviewed again. A disputed page cannot be cleared by another ordinary agent review; see [Human Intervention and Reviews](Human-Intervention-and-Reviews). [Transcription implementation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/transcription.py).

## 4. Inventory every source item

The inventory is a source reading record, not a list of whichever theorems are easy to formalize. Include:

- Numbered theorems, lemmas, propositions and corollaries.
- Unnumbered definitions, notation and constructions.
- Footnote definitions and assertions used later.
- External results invoked without proof.
- Proofs appearing before their statement or continuing over page boundaries.
- Informal items and deliberate omissions with an explicit disposition and reason.

A source label must identify an occurrence uniquely. `Lemma 4.1` and `Theorem 4.1` are distinct items. For unnumbered occurrences use stable descriptive labels and IDs, such as `Definition (unnumbered, p. 59, 2)` with a descriptive `Def_...` local ID. Do not infer that a page with no numbered theorem has no mathematical items.

An illustrative inventory entry has this structure:

```yaml
schema_version: 1
doc_key: Example2000
pages:
  '0003':
    items:
      - label: Theorem 1
        disposition: node
        node: Example2000.Thm_1
    complete: false
```

Keep `complete: false` until all actual items on that page have been accounted for and referenced nodes exist. This snippet intentionally is not a complete inventory of a real page. See the [Hochschild pilot inventory](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/literature/Hochschild1945/inventory.yaml) for a real source inventory with unnumbered and footnote items.

During inventory, assess the foundation boundary rather than accepting the template wholesale. A historical nonunital algebra must not silently inherit a modern unital-algebra assumption. A finite-dimensional ambient algebra does not automatically make every coefficient module finite-dimensional. Proposals must name their precise scope, source evidence and rationale, then receive independent review.

## 5. Scaffold the node

Search vocabulary before adding tags or concepts:

```sh
homalg taxonomy find cohomology
```

Choose existing IDs that actually fit the source. The following command assumes the registered document has chapter `1`, section `1.1`, printed pages 10–11, and that the named tags exist and are appropriate:

```sh
homalg new-node Example2000.Thm_1 --kind theorem --label 'Theorem 1' \
  --title 'A descriptive mathematical title' --chapter 1 --section 1.1 \
  --pages 10,11 --tags cohomology
```

If the selected chapter declares no child sections, omit `--section`. If it does declare sections, the scaffold requires a valid section ID. Do not invent `1.1` merely to satisfy an old example.

The scaffold creates a planned schema-checked file and refuses an existing ID, including case-insensitive collisions and retired IDs. It does not produce the source transcription or a proof. Replace its TODO text with actual reviewed excerpts. Keep `decls: []` until principal declarations really exist.

A minimal authored header looks like this:

```yaml
id: Example2000.Thm_1
doc: Example2000
kind: theorem
title: A descriptive mathematical title
source:
  label: Theorem 1
  chapter: '1'
  section: '1.1'
  pages: [10, 11]
tags: [cohomology]
concepts: {defines: [], uses: []}
deps: {statement: [], proof: []}
decls: []
fidelity: {status: faithful}
```

This is illustrative metadata, not a substitute for actual source coordinates and taxonomy validation. Let the scaffold supply required fields. See [Node Metadata Reference](Node-Metadata-Reference) for optional Mathlib, cited, auxiliary, fidelity, informal and dependency-explanation fields. [Scaffold implementation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/scaffold.py).

## 6. Structure the Lean file and source excerpts

Specific imports precede the first module documentation comment. That comment begins with a fenced `yaml node` header and then the source/editorial sections. Avoid nested Lean comment delimiters inside its content.

The section order is:

1. `Statement` — exact reviewed source statement.
2. `Statement (original)` — additionally required for a non-English source.
3. `Statement (corrected)` — only when an explicit correction/erratum is being represented.
4. `Proof` — the source's proof, including preceding or continued proof text.
5. `Description` — concise editorial prose for readers and search.
6. `Formalization notes` — source-to-Lean dictionary, construction choices and justified deviations.
7. `History` — relevant retained history.

`Statement` and `Description` are required; theorem-like nodes also require `Proof`. A source excerpt is not a paraphrase of what the author “probably meant.” Typesetting normalization and editorial brackets may clarify presentation without changing mathematics. Preserve printed errors in the original section; a correction belongs in its own section and explicit deviation metadata.

Add source dependencies next to the proof sentences that use them:

```markdown
Apply the preceding reduction to the given object. [uses `Example2000.Lem_1`]
```

This sentence is a formatting example, not a quotation from a real source. In a real node preserve the reviewed sentence and insert the dependency annotation at the actual use. The DAG gate compares these annotations with `deps.proof`.

The provenance checker compares source excerpt paragraphs with reviewed page spans. Do not paste an entire private page into a node or expand a short excerpt into a new mathematical paraphrase. Contributor-authored auxiliary/bridge statements are identified as such; their provenance and parent anchors must still be accurate. Editorially formulated cited statements must be marked as editorial rather than falsely presented as verbatim historical text.

The first principal declaration has a source-identifying docstring beginning:

```lean
/-- **Theorem 1** (ActualAuthor). [Natural-language explanation of the source argument.] -/
```

Later principal declarations name the relevant part. Auxiliary and bridge docstrings identify their parent. Every remaining `sorry` must belong to a named theorem with source context and a natural-language proof. Do not put an anonymous missing construction inside a `def` and count the definition as complete.

## 7. Preserve the source object before proving anything

A source construction may differ from the most convenient library abstraction. Explicitly compare:

| Source question | Common formalization mistake |
| --- | --- |
| Is the algebra unital? | Importing a unital structure because its API is convenient |
| Which vector spaces are finite-dimensional? | Adding global finite-dimensional assumptions to coefficient modules |
| Are cochains maps from tensor powers? | Defining only a curried function space and omitting the comparison |
| Which left/right actions are used? | Replacing a twisted action with a standard action of the same carrier |
| What quotient relation is intended? | Using an equivalent quotient without proving the interpretation |
| Is the theorem conditional? | Encoding its desired conclusion as a field of an assumed structure |
| Does a named map have the claimed properties? | Treating a chosen function with extra assumptions as a constructed map |

A useful source-to-Lean dictionary records each source symbol, Lean type or declaration, assumptions, operations and any comparison theorem. If a choice of representative is necessary, state it and prove the equivalence that supports the chosen encoding. If the source's proof route changes, explain exactly which steps changed and why. An independent reviewer can approve a fully explained deviation under the current policy; unresolved disagreement still requires adjudication.

The real pilot illustrates the distinction: its tensor-cochain construction is represented in the source nodes, while separate bridge theorems compare it with multilinear/library encodings. Inspect the [pilot node directory](https://github.com/YijunYuan/homalg-db/tree/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/HomAlg/Hochschild1945) together with its review reports, rather than copying a convenient declaration without its hypotheses.

## 8. Principal declarations and meaningful planned states

List every principal declaration in `decls`. A single source item can have multiple parts in one node. Internal Lean helpers need not become principal declarations merely because their names appear in the file; substantial mathematical supporting results may deserve separate auxiliary nodes.

The synthetic [`Fixture2000.Thm_1`](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/HomAlg/Fixture2000/Thm_1.lean) is a small concrete example: one source theorem has two principal declarations, `degree_add_zero` and `eq_degree_zero`. Its proof calls the source helper `Lem_2`, and the second part uses the first. These are synthetic fixture mathematics and do not confer real-document review approval.

During the statement stage, a named theorem with an honest `sorry` can accurately represent an unfinished proof. A planned item with no declaration should remain `decls: []`. Neither state should be disguised by introducing a tautology, arbitrary proposition, invented assumption or hollow data object. A `structure` can validly describe an interface, but claiming a construction requires actually constructing its fields and proving their laws.

Keep declarations inside the document namespace and use specific Mathlib imports. Prefer local instances with the narrowest required scope; see [the current instance-scope check](System-Architecture#implementation-caveats-at-this-release) for the exact executable condition and the wording drift in the source conventions. `import Mathlib` is forbidden; it obscures the dependency boundary and unnecessarily enlarges builds.

## 9. Auxiliary, bridge and cited nodes

These categories answer different questions:

| Category | Purpose | Essential metadata |
| --- | --- | --- |
| `Aux_*` | A contributor's supporting lemma or technical construction | Existing same-document parent, kind and reason |
| `Bridge_*` | A proved comparison with another encoding/library object | Same parent/reason information and `aux-kind bridge` |
| `Cited_*` | A result the source uses but does not prove | Source kind, locator/provenance and printed use pages |

Examples, after replacing the placeholders with actual source data and existing tags:

```sh
homalg new-node Example2000.Aux_Thm_1_step --kind lemma \
  --label 'Auxiliary to Theorem 1' --title 'The intermediate source reduction' \
  --chapter 1 --section 1.1 --pages 10 --tags cohomology \
  --parent Example2000.Thm_1 --aux-kind lemma \
  --reason 'Isolate the nontrivial reduction used in the source proof.'

homalg new-node Example2000.Bridge_Def_object_mathlib --kind theorem \
  --label 'Bridge for the source object' --chapter 1 --section 1.1 \
  --pages 10 --tags cohomology --parent Example2000.Def_object \
  --aux-kind bridge --reason 'Prove agreement between the source construction and the named library encoding.'

homalg new-node Example2000.Cited_external_result --kind theorem \
  --chapter 1 --section 1.1 --pages 11 --tags cohomology \
  --cited-kind work --cited-ref 'Actual bibliographic reference' \
  --cited-locator 'Actual theorem or page locator' --used-at 11
```

The parent must already exist in the same document. During scoped sessions, new auxiliaries/bridges must also follow the parent-derived name (`Aux_<ParentLocalId>_...` or `Bridge_<ParentLocalId>_...`) and the parent must be explicitly in the task scope. Inventory may create planned nodes in its own chapter/section; DAG may create planned cited leaves. These are specific checked exceptions for new files, not permission to edit arbitrary existing files. `Bridge_` requires bridge kind; an ordinary `Aux_` cannot be mislabeled as a bridge. A cited node may refer to a registered document, an external work or explicit folklore provenance. `used_at` identifies where the current source invokes it; it is not the external work's page number. Check the exact source variant in [Node Metadata Reference](Node-Metadata-Reference).

Cited results may remain named, unproved boundaries; dependent statuses distinguish them from unfinished internal proofs. Never relabel an internal source lemma as cited merely to improve the headline. An auxiliary's parent relationship is provenance and does not itself prove a logical dependency. Bridges must compare real constructions, not restate identity tautologies.

## 10. Declared and verified dependencies

There are two independent accounts:

- **Declared** dependencies record the source's mathematical statement and proof route.
- **Verified** dependencies come from the compiled Lean declaration graph.

`deps.statement` lists source nodes needed to state the item. `deps.proof` lists nodes used in the document's argument. Definition/construction bodies contribute to statement dependencies; theorem proof bodies contribute to proof dependencies. Import each declared source node directly.

A verified dependency absent from the source metadata may indicate a missing declaration or an implementation-specific auxiliary. A declared source dependency absent from the compiled proof may indicate a bypassed source step. Neither difference should be silently erased.

```sh
homalg fix-deps Example2000 --out /tmp/homalg-deps-review
homalg unused-imports --doc Example2000
```

Inspect the dependency mirror first. Applying `homalg fix-deps Example2000` asks for write confirmation and adds verified dependencies; it does not justify deleting source dependencies. `unused-imports` is diagnostic, not permission to remove a source-route import. Repair the proof route or explain the remaining difference through the supported metadata.

Cross-document imports require the document-level allowed relationship and the relevant source-node dependency; importing another document does not authorize changing it. If another document needs a repair, coordinate that document's owner and scope. [Authoring conventions](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/docs/CONVENTIONS.md).

## 11. Review, build and validate in the right order

A useful local cycle is:

```sh
horizon check HomAlg.Example2000.Thm_1
homalg gen-roots --doc Example2000
homalg extract --doc Example2000
homalg validate --fast --doc Example2000
```

Verify the current root-generation CLI options in [CLI Pipeline](CLI-Pipeline) when changing tool versions. Generated roots and extracted JSON must be produced by their commands, never hand-edited to make a check pass.

When compiled evidence is needed:

```sh
homalg export-lean --doc Example2000
homalg validate --doc Example2000
homalg status --doc Example2000
```

During an active engine run, all builds must use `horizon check` or HomAlg's shared-lock commands. Do not issue a direct `lake build`, run competing exports outside the lock, or set a lock-held environment variable manually.

Then obtain genuine independent fidelity/honesty review and the normal lock command described in [Human Intervention and Reviews](Human-Intervention-and-Reviews). A successful Lean build and a current review answer different questions. A full validator may still report skipped PR or private-source rules when their context is unavailable; read the skipped coverage rather than equating an exit code with merge approval.

For broad infrastructure work, the repository requires `make test`, `make validate` and `make site`. For document sessions, follow the generated task and after-session checks; report exactly which checks ran and which were skipped.

## 12. Repair a node without rewriting history

When an existing node needs a fix:

1. Read its source pages, current statement, dependency graph, review history and actual task scope.
2. Decide whether the problem is a transcription mistake, Lean implementation mistake, explained representation choice, or suspected source error.
3. Fix the earliest wrong evidence layer. A transcription correction must be relanded and independently reviewed before updating public excerpts.
4. Preserve permanent ID, file path, namespace and previous review history.
5. Rebuild the affected declarations and inspect verified dependencies.
6. Obtain renewed independent review when statement/meaning changes require it.
7. If the source itself appears wrong, open a dispute and preserve the literal claim rather than weakening it silently.

An obsolete auxiliary or cited node can be inspected with:

```sh
homalg prune-check Example2000.Aux_Thm_1_step
```

Use the explicit apply operation only after reviewing its result and the permanent tombstone requirements. Do not delete or rename a merged source node merely because it no longer has the desired role.

The original Statement, a proposed corrected Statement, a source-error confirmation and a proof of a replacement result are distinct records. Keep them distinct in both prose and Lean. The source may remain a confirmed error while independent corrected mathematics continues elsewhere.

## 13. Final author checklist

Before handing a node to an independent reviewer, provide:

- Actual source pages and current reviewed transcription hashes/state.
- Inventory label and stable node ID.
- Complete source statement/proof excerpts and marked editorial additions.
- Every principal Lean declaration, actual definitions and source-to-Lean dictionary.
- Explicit hypotheses, generality and construction choices.
- Declared statement/proof dependencies and explanation of meaningful verified differences.
- Any cited boundary, representative choice, proof-route deviation or remaining named `sorry`.
- Meaningful build/validation results and known skipped coverage.
- The actual author session identity and a stable source window for review.

Before submission, inspect the document review summary and publishable run-log discussion, retain private backups, and follow [Task Claiming and Collaboration](Task-Claiming-and-Collaboration). Do not claim proof completion from a clean textual search for `sorry`, an old lock, a task status or a plausible-looking theorem type.
