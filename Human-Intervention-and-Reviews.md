# Human Intervention and Reviews

HomAlgDB's current policy allows independent agents to perform routine source-fidelity, foundation, first-chapter and explained-deviation reviews. Human intervention is reserved for actual unresolved mathematical/source disagreements, protected human decisions and explicitly approved external escalation. GitHub ownership review for sensitive repository changes remains a separate requirement.

This page describes the enabled policy at [`553c3187b3f572cb1d6ed2cfcbef94a87f42715a`](https://github.com/YijunYuan/homalg-db/tree/553c3187b3f572cb1d6ed2cfcbef94a87f42715a). It supersedes older instructions that make all first-chapter or foundation reviews human-only. Read [Status and Fidelity](Status-and-Fidelity) for displayed states and [Agent Workflows](Agent-Workflows) for stage sequencing.

## Batch registration retains individual decisions

The [workflow update](Parallel-Workflow) separates author delivery, actual
independent reports and final report/input snapshots. `review-fidelity-batch`
requires a current satisfactory report for every selected node and the same
actual author/reviewer provenance; split batches when identities differ. Its
fresh shared export does not waive required honesty review or manufacture a
satisfactory verdict. There is no batch `--human` mode, and a snapshot has no
approval authority. Unresolved mathematical/source questions and protected
human records keep the existing human guards.

## 1. Decide who should act

| Situation | Who may perform the next action | Required evidence or limit |
| --- | --- | --- |
| Ordinary code/proof repair within task scope | Authoring agent | Source fidelity, scoped changes and appropriate checks |
| Routine page transcription review | A different agent/session | Compare every image with the exact landed bytes |
| Faithful statement review | Independent reviewer | Current source comparison, recursive definition audit and fresh compiled lock |
| Foundation proposal review | Independent reviewer under enabled policy | Source-evidenced proposed entry, notion-specific report, author/reviewer separation and content hash |
| First-chapter checkpoint | Independent reviewer under enabled policy | Complete first definitions and current confirmations of every foundation |
| Explained representative/generality/proof-route deviation | Independent reviewer under enabled policy | Explicit `what`/`why`, substantive comparison and no unresolved disagreement |
| Suspected source error | Agent may investigate and open a dispute | Preserve the source claim and provide concrete evidence |
| Confirming or resolving a source dispute | Human adjudicator | Guarded command and explicit decision |
| Resolving a disputed page | Human adjudicator | Guarded one-page resolution with an explanatory note |
| Creating public issues from unresolved local items | Human operator, per candidate | Preview and explicit confirmation through `homalg escalate` |
| Sensitive GitHub path/metadata changes | Repository ownership process | Required PR approval/checks on the current head; agent mathematical review does not replace it |
| Optional human foundation/fidelity/early review | Human reviewer | Interactive human flow remains available but is not the routine requirement |

A prompt saying “finish automatically” does not authorize an agent to invent a human judgment. Conversely, routine independent reviews must not be stopped just because an older document mentions a human gate. Apply the enabled tracked policy and escalate the actual disagreement, if one remains.

## 2. Where the policy comes from

The owner approved independent agent cross-review on October 28, 2026. The tracked file contains:

```yaml
schema_version: 1
allow_independent_agent_reviews: true
```

If the policy is absent or disabled, the original human boundary applies to the affected gates. Formalization agents cannot enable their own exemption by editing this file. Session scope checks use the policy from the starting ledger commit; PR checks use the trusted base revision. Existing human records cannot be removed or replaced by an agent session.

The policy does not expand a task's file scope: a foundation/checkpoint review also needs authorization for `document.yaml` and its report path, which a narrow node STMT task may not include. Coordinate that metadata review separately rather than enlarging an existing task.

The policy does not turn an agent into a human, disable source fidelity, relax proof honesty, or override protected GitHub paths. [Policy explanation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/docs/REVIEW_POLICY.md), [policy validation and provenance](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/review_policy.py), [scope enforcement](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/scope.py).

## 3. What an independent review must actually do

The reviewer must not have authored the current claim being reviewed. Assign a different agent/session and give it the real author identity. Different strings in a command are necessary audit data, but they are not cryptographic proof of independence. The orchestrator is responsible for genuine delegation.

A reviewer checks:

1. The original page images and currently reviewed transcription, including nearby assumptions and cross-page continuation.
2. Exact Statement and Proof excerpts in the public node, preserving the distinction between the source and editorial explanation.
3. Every object, quantifier, hypothesis, conclusion and intended level of generality in the Lean declarations.
4. Definitions recursively until the document's approved foundation boundary. A familiar name is not evidence that the carrier, action or quotient is the same.
5. The source proof route and declared dependencies, including external cited statements and explained deviations.
6. Current compiled facts, direct/inherited `sorry`, nonstandard axioms, vacuity and hidden assumptions.
7. Every principal declaration, not merely the first one listed in `decls`.

If the reviewer becomes a coauthor by repairing the central statement/proof construction, arrange a new independent review of that resulting content. Keep earlier review history; do not present the coauthor's old verdict as an independent review of their own later change.

## 4. Write review reports that the tools can use

Node reports live at `literature/KEY/reviews/LocalId.md`. Append a new block instead of overwriting earlier findings. The latest block of each kind controls the current verdict.

The following is a **report format template**, not an approval to copy unchanged:

```markdown
## source-fidelity — YYYY-MM-DD — ACTUAL_REVIEW_SESSION
Session: ACTUAL_REVIEW_SESSION
Author-session: ACTUAL_AUTHOR_SESSION
Status: partial
Verdict: The ambient algebra and quantifiers agree; the quotient construction still needs comparison.

| Source text and location | Current node excerpt | Comparison |
| --- | --- | --- |
| [Exact short source excerpt and printed/PDF page] | [Corresponding Statement sentence] | [Specific agreement or discrepancy] |

| Source hypothesis or conclusion | Lean expression | Comparison |
| --- | --- | --- |
| [Each hypothesis and conclusion] | [Exact fragment of current declaration] | [Evidence, including universes and finiteness scope where relevant] |

| Definition used by the statement | Source construction / foundation boundary | Lean meaning |
| --- | --- | --- |
| [Definition name] | [Source location or confirmed boundary entry] | [Actual carrier and operations checked] |
```

Allowed statuses are `satisfactory`, `partial`, `mismatch`, `unverified` and `needs-adjudication`. Use `satisfactory` only after completing the required comparison. A `Verdict:` must state what was checked. A partial review must name the unchecked portion. Describe findings with their evidence, severity and proposed next step.

For a new `structure`, `class` or `instance`, also append an `honesty` block. If an honesty block already exists, its latest verdict must also be satisfactory before locking:

```markdown
## honesty — YYYY-MM-DD — ACTUAL_REVIEW_SESSION
Session: ACTUAL_REVIEW_SESSION
Author-session: ACTUAL_AUTHOR_SESSION
Status: partial
Verdict: The data fields are explicit; the construction of the associativity field remains unchecked.

| Object or assumption | How it is constructed or justified | Honesty assessment |
| --- | --- | --- |
| [Current structure/class/instance] | [Actual definitions, proofs, cited boundary or remaining sorry] | [No hidden target theorem / identified gap / remaining check] |
```

The honesty review asks whether a desired theorem has simply been stored as an assumption field and then “proved” by projection, whether a construction is hollow, and whether an apparently proved result inherits an unreported axiom or `sorry`. Compilation alone cannot answer these questions. [Report parser and lock implementation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/review.py).

## 5. Record a satisfactory statement review

After a real independent review has produced current satisfactory reports:

```sh
homalg review-fidelity Example2000.Thm_1 --by ACTUAL_REVIEWER \
  --session ACTUAL_REVIEW_SESSION --author-session ACTUAL_AUTHOR_SESSION
```

The report's `Session:` and `Author-session:` must match the arguments. The command refuses planned nodes without principal declarations, unresolved open disputes, missing/unsatisfactory required report blocks and attempts to replace an existing human fidelity record with an agent one.

The command runs a fresh Lean export, then records three fingerprints for every principal declaration:

- `statement_sha256`: the analyzed source statement and relevant context;
- `type_hash`: the compiled type;
- `meaning_hash`: the semantic dependencies used to interpret that type.

The command rereads the node and report before writing the lock. If another writer changes either during the export, review is rejected rather than attaching a verdict to different bytes. Coordinate a brief stable-source window for a batch of reviews; do not work around the check by editing hashes manually.

A statement/type change reopens review. A dependency's changed meaning also requires examination even if the displayed type text is unchanged. A new proof of an unchanged statement is not automatically a new source-fidelity problem, but honesty and proof-route obligations still apply. Read current diagnostics instead of inferring approval from an old lock field.

The CLI also exposes `--unlock` and `--relock-all`. These are maintenance operations, not shortcuts to approval. `--relock-all` requires an idle engine and a reason, refreshes toolchain-sensitive hashes only for unchanged source statements, and reports changed statements separately. An agent must not use an unlock operation to remove a protected human record or evade a failed review. See [CLI Authoring](CLI-Authoring) for exact syntax and [Maintenance and Publishing](Maintenance-and-Publishing) for maintenance boundaries.

## 6. Review foundations and the first chapter

Foundation entries describe the document's permitted background. A template is only a draft suggestion. The source may require a nonunital algebra, arbitrary coefficient module or another boundary that contradicts a generic template.

The author records a precise notion, source evidence, justification and actual Mathlib declarations where applicable, then proposes the entry. The independent reviewer writes `literature/KEY/reviews/foundations.md`. Its latest satisfactory source-fidelity comparison must explicitly name the entry's `notion`; generic approval prose is insufficient.

```sh
homalg foundations list Example2000
homalg foundations review Example2000 1 --by ACTUAL_REVIEWER \
  --session ACTUAL_REVIEW_SESSION --author-session ACTUAL_FOUNDATION_AUTHOR_SESSION \
  --report literature/Example2000/reviews/foundations.md
```

Indices are one-based. Inspect each entry before confirming it; do not blindly loop through all entries. An agent confirmation is `confirmation.kind: agent`, with distinct sessions and a hash of all content except the mutable confirmation/status envelope. Changing notion, evidence, justification, Mathlib names or another source field invalidates that confirmation. `confirmed_by` remains human-only. A human-confirmed entry cannot be replaced by an agent confirmation.

After the first definition group is complete and every foundation has current confirmation:

```sh
homalg plan Example2000 --early-review-ok --by ACTUAL_REVIEWER \
  --session ACTUAL_REVIEW_SESSION --author-session ACTUAL_AUTHOR_SESSION
```

This checkpoint checks the existing evidence; it does not create missing node reviews. Newly proposed or stale foundation entries block advancement again. If the first chapter is outside a proposed later-chapter plan, do not assume the document-wide early checkpoint disappears. Inspect the document's existing accepted evidence and coordinate the missing first definitions. [Foundation implementation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/foundations.py), [early review gate](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/planning.py).

## 7. Recognize a genuine adjudication boundary

A slow proof, unfamiliar library API or failed tactic is not by itself a source dispute. Investigate locally and record the real obstruction. A dispute is appropriate when, for example:

- The printed theorem has a counterexample under its stated hypotheses.
- The printed proof invokes an implication that does not follow, and fixing it would change the route or assumptions in a substantive unresolved way.
- Two careful readings of a symbol or source scope remain incompatible.
- An author and independent reviewer disagree about whether a proposed correction preserves the source.

Prepare a decision packet before asking a human to act:

1. Stable node ID, printed and PDF page locations.
2. Literal claim/proof step and the surrounding assumptions.
3. The current Lean claim and any compiled counterexample or smaller witness.
4. Independent mathematical/source review, with exact limits on what Lean has checked.
5. Concrete available outcomes and their consequences: keep an open confirmed error, adopt a documented erratum, approve an explained proof-route change, or withdraw an unconfirmed mistaken report.
6. The specific decision requested. Do not ask for blanket approval of unrelated work.

Keep working on independent tasks that do not rely on the disputed claim as established mathematics.

## 8. Open, confirm and resolve source disputes

An agent may open a dispute inside its authorized node scope:

```sh
homalg dispute open Example2000.Thm_1 --kind statement \
  --reason 'The printed hypotheses allow the counterexample recorded in the node review.' \
  --by ACTUAL_AGENT_ID
```

Use `--kind proof` for a disputed proof route. The reason is a single line without Lean comment delimiters. The command preserves the claim, records an unconfirmed open dispute, adds a `STATEMENT-DISPUTED:` or `PROOF-DISPUTED:` marker to the primary docstring, and creates a local human inbox item. Put detailed evidence in the report and reference it in the reason. An unconfirmed report is not yet a confirmed source error.

After reading the packet, a real human in an idle interactive terminal can confirm it:

```sh
homalg dispute confirm Example2000.Thm_1 --by HUMAN_LOGIN
```

Confirmation can intentionally leave the dispute **open and confirmed**. This says the source error is established, not that the original theorem was proved or an erratum accepted. The Hochschild pilot provides an example: its original Theorem 5.1 was retained with an owner-confirmed source error and a carefully delimited compiled witness. [Actual decision record](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/literature/Hochschild1945/reviews/Thm_5_1-owner-decision.md).

Resolution is a separate human operation:

```sh
homalg dispute resolve Example2000.Thm_1 --via erratum --by HUMAN_LOGIN \
  --note 'Identify the accepted corrected statement and its evidence.'
```

| Route | Required prepared content | Limit |
| --- | --- | --- |
| `erratum` | Explicit erratum deviation; for a statement dispute, a `Statement (corrected)` section | Preserve the original Statement and correction history |
| `proof-route` | Explicit proof-route deviation | Resolves only a proof dispute, not a false statement |
| `withdrawn` | Explanatory note showing why the report was mistaken or unnecessary | Cannot withdraw an already confirmed dispute |

All three routes use the human guard. Agents may prepare the evidence and proposed corrected content within scope; they may not mark the dispute resolved themselves. [Dispute lifecycle](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/disputes.py).

### Applying an owner decision without a terminal command

An owner who has already decided, for example in a conversation with the coordinator, does not need to run `dispute resolve`. The typed relay in `docs/OWNER_DECISION_REPLAY.md` applies the decision through a bounded receipt:

1. The outer operator records the decision and relays it to the local inbox.
2. At an idle boundary the operator adds a profile to `horizon/owner-decision-replays.json` and runs `homalg record-owner-decision`. The profile binds the node, the literal source, the evidence and the adopted correction. It may carry the correction itself in a `correction` field: the erratum deviation and, for a proof dispute, a Formalization-notes paragraph with labelled corrected displays.
3. The native lead that owns the node runs `homalg dispute replay-owner-decision`. A pinned correction is written by the replay, so one session is enough. The unit then compiles and delivers, and independent review follows as usual.

The receipt truthfully records the operator's attestation of the owner's prior direction. It is not a human signature or an independent review. Native sessions cannot mint a profile or receipt, and any change to the bound source or correction makes the receipt stale.

## 9. Resolve a disputed transcription page

Routine mismatches are corrected and independently reviewed without a human. `needs-adjudication` instead marks the page `disputed` and creates a local request. Agents cannot reland/review their way around that decision boundary.

The human inspects the original image and competing readings, then resolves one PDF page:

```sh
homalg transcription resolve Example2000 --page 3 --status satisfactory \
  --by HUMAN_LOGIN --note 'The high-resolution image confirms the minus sign; the current page file now preserves it.'
```

Use the verdict that matches the evidence; a human resolution need not be satisfactory. The command requires a disputed page and a nonempty note. Review evidence remains bound to the current page bytes. Subsequent changes still require renewed review. [Transcription state machine](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/transcription.py).

## 10. The real human terminal procedure

For a guarded human action:

1. Review the concrete report and proposed outcome first.
2. Let active runs finish. Inspect with `horizon ps --json`; if necessary, deliberately stop the identified run with `horizon ps --kill RUN_ID`.
3. Open an actual interactive terminal outside the agent session.
4. Run the appropriate command with the human's real identity.
5. Read the displayed confirmation and type exactly `yes` only if it matches the intended decision.
6. Inspect the resulting source/review change and resume the run when appropriate.

The guard rejects a process with `ARCHON_HORIZON_SESSION` set, non-TTY input, active Horizon runs, or unverifiable inactivity. It rereads relevant files after the prompt where necessary. Do not use `yes | ...`, fabricate a pseudo-terminal, unset the session marker to impersonate a human, or hand-edit protected fields.

Guarded authored human changes are recorded in the engine ledger when it exists. If ledger recording fails after the authored change, the error says the change was written but ledger synchronization failed; inspect and recover that state instead of assuming no change occurred.

Optional human alternatives remain available:

```sh
homalg foundations confirm Example2000 1 --by HUMAN_LOGIN
homalg review-fidelity Example2000.Def_object --human --by HUMAN_LOGIN
homalg plan Example2000 --early-review-ok --by HUMAN_LOGIN
```

These are alternatives for a human who wishes to review, not extra mandatory steps after satisfactory independent agent review. The pilot's explicitly authorized conversation decision was a specific recorded owner authorization; it is not a general license for agents to bypass future command guards. [Human guard implementation](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/human.py).

## 11. Escalate local items to GitHub deliberately

During a formalization run, use the local inbox. When public escalation is appropriate, an idle human runs:

```sh
homalg escalate Example2000
```

The command selects unresolved related items of kind `dispute`, `document-error` or `issue`, plus items with an exact human request comment `escalate: github`. It previews each candidate and asks `Create a GitHub Issue for this item? Type yes:`. There is no noninteractive `--yes` flag. Declining one candidate does not imply approval of another.

Before approving, inspect the complete body and discussion metadata: publication includes the archived item, links and references. Remove accidental private information through the appropriate reviewed workflow before publication, without falsifying the mathematical record.

Successful publication records a local issue cross-reference and a recovery journal, allowing interrupted cross-reference updates to be retried without deliberately creating duplicate issues. No candidates means no public issue and no human prompt.

`homalg submit KEY --release-claim` invokes escalation after creating the formalization PR. If an interactive guard stops that last phase, inspect the already-created PR and run the human escalation separately; do not assume the PR creation was rolled back. [Escalation and submission hooks](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/tools/homalg/lifecycle.py).

## 12. What a reviewer should report back

A useful review result states:

- Which exact nodes, source locations and declaration versions were inspected.
- Whether the reviewer is independent of the current author(s).
- The verdict of each required review kind and the evidence supporting it.
- Every material deviation, unfinished check, remaining named `sorry` and inherited cited boundary.
- Whether the normal review command succeeded, or the precise reason it refused.
- For an unresolved dispute, the specific human decision needed and work that can continue independently.

Do not report “approved” because a report file exists or because a build passed. A current lock, an honest report, a stage result and a GitHub owner approval answer different questions.
