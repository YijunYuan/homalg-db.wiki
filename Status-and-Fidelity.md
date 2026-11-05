# Status and Fidelity

HomAlgDB records three different judgments: whether the listed Lean declarations compile without a local gap, whether their dependency closure is complete, and whether the formal statements faithfully represent the source. A green card alone does not erase a cited result, extra axiom, documented deviation, or source-error boundary.

This reference describes the exact shared algorithm at commit `553c3187b3f572cb1d6ed2cfcbef94a87f42715a`. The implementation is [status.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/status.py), used by the index and runtime state. Field syntax is in [Node Metadata Reference](Node-Metadata-Reference); review procedures are in [Human Intervention and Reviews](Human-Intervention-and-Reviews).

## Preparation states are not node fidelity

Worker status, a successful local check, `ready_for_review`, and a current frozen
snapshot describe preparation evidence. They do not set a node's mathematical
status or establish source fidelity. Batch registration retains each node's own
report, provenance and compiled hashes. Changed inputs invalidate the relevant
handoff; an unsatisfactory node cannot inherit another node's verdict. A
successful stage check also remains distinct from the completed outer hook and
resulting task state. See [Parallel Workflow](Parallel-Workflow).

## The three status layers

| Layer | Location | Question answered |
|---|---|---|
| Local compilation | `derived.local_status` | Are all principal declarations present, and do they introduce a direct sorry? |
| Detailed global state | `global.status` | How does compilation combine with dependency gaps, cited boundaries, extra axioms, pruning, and disputes? |
| Reader headline | `global.headline` | Is this source item still in progress, statement-complete, proof-complete, or a confirmed error? |

Fidelity is a fourth, independent dimension: `authored.fidelity.status` is `faithful`, `foundation`, or `deviates`. None of these values alone says that a proof is finished. Review presence and freshness determine whether an ordinary source item can receive a completion headline.

## Local status

The exporter inspects every name in authored `decls`:

1. If the list is empty, or any listed name is absent from the export, the result is **planned**.
2. Otherwise, if any listed declaration has `direct_sorry: true`, the result is **stated**.
3. Otherwise, the result is **proved**.

This is a classification of listed declarations, not a count of `sorry` strings. A comment containing the word `sorry` is not a gap. A hidden same-module helper containing a gap can affect direct-sorry analysis even when the principal theorem's visible body contains no `sorry`. Conversely, a theorem using an unresolved theorem in another node may be locally proved while globally incomplete.

`derived.sorry_count_text` counts lexical `sorry` and `admit` tokens after comments and literals are masked. It does not determine completion. `hollow` is a separate honesty diagnostic for data-valued placeholder content; it must not be used to package mathematical assumptions invisibly inside a structure, instance, or definition.

## Dependency evidence before global status

Authored `deps.statement` and `deps.proof` record the source/formalization dependency route. The compiler independently records type and value uses, expanded through relevant same-module helpers. The index takes the union of declared and verified edges, checks targets and cycles, and computes transitive reachability.

`global.closure.blocked_by` contains transitive dependency nodes whose **local** state is `stated`. It includes dependencies discovered through the declared graph as well as the verified graph. It does not list every planned node, and it does not alone determine every global status.

For each principal declaration, `global.decl_axioms[name]` records the actual axiom names and `transitive_sorry` from the Lean environment. The standard accepted axiom set for status classification is exactly:

```text
propext
Classical.choice
Quot.sound
```

This list describes how the software classifies dependencies. It is not a claim that all mathematical communities adopt the same foundational policy.

## Detailed global status: exact precedence

The following checks run in order. The first applicable row determines an intermediate **base** state.

| Order | Condition | Base state |
|---:|---|---|
| 1 | `aux.pruned` is true | `pruned` |
| 2 | Local state is not `proved` | The local state: `planned` or `stated` |
| 3 | `blocked_by` is nonempty and every blocked node's local ID starts with `Cited_` | `proved-modulo-citations` |
| 4 | Any principal declaration has `transitive_sorry: true` | `proved-pending-deps` |
| 5 | Any principal declaration uses an axiom outside the three standard names above | `proved-with-axioms` |
| 6 | None of the above | `proved` |

Then an open dispute changes the detailed state to **disputed**, except that a pruned node remains **pruned**. The underlying base state is still used to calculate the headline.

Consequences of this ordering:

- Citation-only blocked closure takes precedence over general transitive sorry and extra-axiom classification. Inspect the declaration axiom evidence if you need a complete assumption audit.
- A declared dependency mismatch is a validation finding, not a new status enum.
- An ordinary stated dependency in a source-only route does not automatically force `proved-pending-deps` through the blocked list alone; the general pending state requires compiled transitive-sorry evidence.
- `proved-with-axioms` is explicit about nonstandard assumptions. It is not the same as an unconditional proof in the repository's standard foundation.
- `disputed` means an open question has been recorded. It does not by itself mean the owner confirmed an error.

### Meaning of each detailed state

| State | Reader interpretation |
|---|---|
| `planned` | There is no complete compiled set of principal declarations yet. |
| `stated` | Principal declarations exist, but at least one introduces a direct gap. |
| `proved-pending-deps` | Local proofs are present, but their compiled closure still contains a gap outside the citation-only classification. |
| `proved-modulo-citations` | Local proof completion relies on the explicit cited-result boundary identified above. Follow the cited nodes for source and formulation. |
| `proved` | No local/transitive gap or extra axiom was found under this algorithm. Fidelity is still a separate check. |
| `proved-with-axioms` | Proofs use an axiom outside the standard set. Inspect `decl_axioms`. |
| `disputed` | An open statement/proof dispute overlays the ordinary state. |
| `pruned` | An auxiliary has been explicitly removed from the active proof view. |

## Headline: exact precedence

After the base state is calculated:

1. A pruned node, or any node with authored `informal` metadata, has `headline: null`.
2. An open dispute with `confirmed_by` has headline **error**.
3. Otherwise, an ordinary node is considered locked only when `fidelity.reviewed` exists and `reopened` is false.
4. For an auxiliary, the headline lock condition instead requires nonempty `decls` and local state other than `planned`.
5. Without the relevant lock, the headline is **in-progress**.
6. With a lock, base `proved`, `proved-with-axioms`, or `proved-modulo-citations` gives **proof-complete**.
7. All other locked base states give **statement-complete**.

| Headline | What it promises | What it does not promise |
|---|---|---|
| `in-progress` | Work or current fidelity review remains. | It does not imply the local proof body is absent. |
| `statement-complete` | A current statement lock exists under the applicable rule. | It does not imply all proof dependencies are complete. |
| `proof-complete` | The relevant lock and accepted detailed completion category are present. | It does not erase cited results, extra axioms, or explained deviations. |
| `error` | An open dispute has been confirmed through the source-error decision process. | It does not mean Lean accepted a false proposition without assumptions. |
| `null` | This informal/pruned item is excluded from the completion headline categories. | It is not a successful proof. |

An unconfirmed open dispute can have detailed `disputed` and retain a proof-complete headline from its underlying state. This is deliberate separation of an allegation from a confirmed error; the dispute styling and detail record must still be read. An informal or pruned node is excluded before the confirmed-error headline branch.

## Fidelity and source representation

| Fidelity value | Intended use |
|---|---|
| `faithful` | The formal statement follows the source's actual notion and assumptions, including conventions that differ from modern defaults. |
| `foundation` | A documented background notion is represented by confirmed foundation constants, under the restricted foundation-node rules. |
| `deviates` | A deliberate difference is explicitly recorded in `deviations`; it is not hidden behind a faithful label. |

Deviation kinds are `set-theoretic`, `universe`, `choice-of-representative`, `erratum`, `notation`, `generality`, `proof-route`, `algorithmic`, `other`. Every deviation needs `kind`, `what`, and `why`; `deviates` requires a nonempty deviation array. The semantic checks require meaningful explanations, not blank strings.

For example, replacing a source's nonunital algebra by a unital `Algebra` without proving that the source assumptions imply a unit changes the statement. Familiarity with a mathlib definition is not evidence of equivalence. A genuine bridge proves the relationship between the faithfully represented source object and the modern counterpart. A bridge is separately registered, compiled, and displayed as an auxiliary; a `mathlib.bridge` link is not itself a proof.

`mathlib.relation` can be `same`, `specialization`, `generalization`, `variant`, or `none`. It describes a comparison, not permission to bypass source definitions. A source proof may follow a different dependency route from a short modern proof. The declared proof dependencies and `proof-route` deviations make that difference inspectable.

## What a fidelity lock binds

`fidelity.reviewed` records `by`, `kind`, `on`, `status: satisfactory`, and `decl_hashes`. Agent provenance may additionally contain `session` and `author_session`; `note` is optional. For every principal declaration, a lock stores:

| Hash | What it binds |
|---|---|
| `statement_sha256` | The parsed source declaration interface, excluding its proof implementation. |
| `type_hash` | Lean's exported type hash. |
| `meaning_hash` | The exported semantic dependency closure relevant to the statement, including referenced definitions. |

The source comparison report is a separate Markdown artifact, normally `literature/<DocKey>/reviews/<LocalId>.md`. The latest `source-fidelity` review must be satisfactory, include a verdict, and contain a comparison table. Required honesty reviews are checked as well; structures, classes, and instances receive that additional scrutiny. An earlier satisfactory block cannot hide a later failed verdict.

The lock command rebuilds/exports current declarations, checks that all principal names exist, and detects changes during review before writing the header. It does not accept a guessed type hash. See [review.py](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/review.py).

### Reopening and staleness

A changed principal-declaration set, changed source interface hash, or changed exported type hash creates a statement/type error. A changed meaning hash creates a semantic-change warning: the text can be unchanged while a definition it depends on changes its meaning. The derived `reopened` flag prevents an old lock from continuing to grant ordinary source completion.

`summary.reviewed` on the website means review metadata is present; pair it with `summary.reopened` to establish that it is current. The aggregate `fidelity_counts.reviewed` already excludes reopened reviews. Editing a badge or copying a prior lock does not close a reopened review.

A proof-body improvement ordinarily need not invalidate a statement lock, because the lock binds the interface and its meaning. A toolchain relock is a distinct guarded maintenance operation that preserves source-interface checks; it is not a mechanism to approve changed mathematical content.

### Independent-agent and human evidence

The pinned [review policy](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/horizon/review-policy.yaml) explicitly enables independent agent review of source fidelity, foundations, explained deviations, and early checkpoints. The author and reviewer must be actual distinct sessions, recorded as `author_session` and `session`; relevant reports must contain matching provenance. Session strings are an audit trail, not cryptographic proof of independence.

An agent cannot replace a genuine human review record. An unresolved mathematical/source dispute still needs adjudication. Enabling the policy does not authorize arbitrary external messages or protected-path GitHub approval. The complete operational boundary is in [Human Intervention and Reviews](Human-Intervention-and-Reviews).

## Disputes, corrected statements, and repair markers

`dispute.status` is `open` or `resolved`; `kind` is `statement` or `proof`; `reason` is required and nonempty. Optional evidence includes `counterexample`, `inbox`, `issue`, dates, and opening identity. Confirmation uses `confirmed_by` with required `confirmed_on`. A resolved dispute requires a resolution (`via`, `by`, `on`, optional `note`); an open dispute cannot carry one.

Resolution `via` is `erratum`, `proof-route`, or `withdrawn`. Statement disputes permit `erratum` or `withdrawn`; a confirmed statement dispute cannot be withdrawn and therefore resolves through an erratum. This is a record of a genuine decision, not a field an agent may invent to obtain a green headline. Resolved records can be retained in `dispute_history`.

An erratum preserves the original source statement and records the corrected statement separately. If the source theorem is false, retain the source-error evidence and the actual corrected result instead of silently changing the original into a true theorem. `repair` is a separate marker with required `since` and `reason`; it indicates follow-up work, but does not itself alter the status algorithm.

The production Hochschild1945 pilot illustrates why the dimensions matter. The source contains 29 source items with headline totals 27 proof-complete, one statement-complete, and one error at the pinned revision. The confirmed source error remains visible. The quotient corollary has a local proof while its recorded source/dependency boundary prevents an unconditional whole-source completion claim. Explicit cited classical results remain assumptions at their cited nodes. These outcomes are documented in the repository's [acceptance record](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/docs/COLD_START_ACCEPTANCE.md), not rounded into “everything proved.”

## Public progress and counting

The shared index count function produces:

| Count | Definition |
|---|---|
| `items_total` | Nodes that are neither auxiliary nor cited. Includes informal source items. |
| `aux_total` | Every node carrying auxiliary metadata. |
| `headline_counts` | Non-null headlines for ordinary source items. |
| `aux_headline_counts` | Non-null auxiliary headlines, kept separate from source progress. |
| `cited_headline_counts` | Non-null cited-result headlines, kept separate from source progress. |
| `node_counts` | Detailed statuses, except informal metadata increments `informal` instead; `cited` is an additional overlapping count. |
| `fidelity_counts` | Counts of `faithful`, `foundation`, `deviates`, plus current reviewed locks. |

Do not sum `node_counts.cited` with every detailed status and call it a total: the cited count overlaps them. Do not calculate source completion using auxiliary nodes, which may greatly outnumber source theorems. Null-headline items explain why the sum of source headline counts can be less than `items_total`.

Published runtime status uses the whitelist in [Document and Data Contracts](Document-and-Data-Contracts#run-status-contract). Main detailed counters exclude auxiliary and cited nodes; `aux_proved` counts locally proved non-pruned auxiliaries; `locked` counts current source locks. Stage totals count actual engine tasks, not source theorems. Page totals count the private manifest without publishing its text. `open_for_human` counts open human-directed inbox entries, so resolving an inbox request after a genuine owner decision can change it while preserving the underlying source-error record.

**Implementation caveat:** runtime `counts.informal` is currently derived from global detailed statuses and stays zero because `informal` is not a detailed status enum. The index's `node_counts.informal` uses authored metadata and is the relevant count. Runtime headline keys use underscores (`proof_complete`); site/index headline keys use hyphens (`proof-complete`).

## How the blueprint displays these distinctions

The current graph defaults to readable labels, not a fit-all zoom that makes text disappear. Node cards display short titles with wrapping; source numbers and full labels remain available in details. Opening a node does not automatically expand its auxiliaries. `Fit all` is an explicit overview, and `Read labels` restores a readable zoom. These viewport choices do not change completion state.

The visible Legend explains the shared visual vocabulary:

| Visual channel | Meaning |
|---|---|
| Light/unfilled, light green, dark green, red, gray fills | In progress, statement-complete, proof-complete, confirmed error, informal/pruned respectively. |
| Normal rounded source card | Source item. |
| Smaller auxiliary card | Implementation auxiliary. |
| Diamond | Bridge auxiliary. |
| Dashed hexagon | Cited result. |
| Pale dashed external card | A dependency from another document. |
| Foundation/deviation outline colors | Fidelity distinctions, independent of headline fill. |
| Dashed dispute outline | Open dispute, including an unconfirmed one. |
| Extra-axiom outline | Detailed `proved-with-axioms` evidence. |
| Filled/hollow arrowheads | Statement/proof dependency. |
| Dashed dependency edge | Declared but not compiler-verified. |
| Orange dependency edge | Compiler-verified but undeclared. |

Edges run visually from prerequisite to user. Multiple conditions can apply to a node; later style rules may share the same border channel. Read the detail panel and legend text for the full combination rather than treating color as a complete proof certificate. The implementation also gives citation/pending-dependency nodes distinct dashed outlines. Large-graph rendering and interaction guidance are covered in [Website User Guide](Website-User-Guide).

## Diagnostic examples

| Observed combination | Explanation and next action |
|---|---|
| Local proved, headline in-progress | Proof exists, but source fidelity is not currently locked. Obtain a real review; do not add a badge manually. |
| Local stated, current lock, statement-complete | Interface is reviewed; a local proof gap remains. |
| Local proved, proved-modulo-citations, proof-complete | Local proof is finished relative to explicit cited statements. Inspect and preserve those boundaries. |
| Local proved, proved-pending-deps, statement-complete | A transitive compiled gap remains. Follow `blocked_by` and axiom evidence. |
| Local proved, reopened | A statement or referenced definition changed after review. Reassess the changed meaning. |
| Detailed disputed, proof-complete | A dispute has been raised but not confirmed; the underlying completion evidence still exists. Read the dispute. |
| Confirmed open source error, error | Preserve the error evidence and corrected statement/decision route. Do not claim a proof of the false original. |
| Informal metadata, headline null | The item is inventoried and explained but not represented as a completed Lean theorem. |

## Pinned implementation references

[Status algorithm and counts](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/status.py), [index dependency closure](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/index.py), [runtime computation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/runtime_state.py), [review locks](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/review.py), [compiled export](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/leanexport.py), [Lean exporter](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/HomAlgExport/Main.lean), [blueprint styles](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/site/src/features/blueprint/Blueprint.tsx), [legend](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/site/src/features/blueprint/BlueprintLegend.tsx), [review policy](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/docs/REVIEW_POLICY.md).
