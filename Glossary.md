# Glossary

These terms refer to the implemented HomAlgDB workflow. Their distinctions matter when interpreting an agent's progress report or a green node on the website.

| Term | Meaning | Read more |
| --- | --- | --- |
| Authored metadata | Human/agent-maintained claims about the source, intended formalization, dependencies, classification, fidelity and reviews. It is not compiled evidence. | [Node Metadata](Node-Metadata-Reference) |
| Auxiliary | A registered implementation node subordinate to a source node. It has an explicit parent, kind and reason, and is counted separately from source items. | [Authoring](Authoring-and-Formalization) |
| Blueprint | The navigable dependency graph, labels, chapter structure and detail views built from registered nodes. It is a view of the records, not an independent proof checker. | [Website Guide](Website-User-Guide) |
| Bridge | An auxiliary proving a relationship between the source-faithful object/result and another formulation, often Mathlib. A correspondence label alone is not a bridge proof. | [Node Metadata](Node-Metadata-Reference) |
| Chapter | A document structure ID used for planning, scope and graph navigation. It need not equal a printed chapter number. | [Document Contracts](Document-and-Data-Contracts) |
| Cited node | A result the source invokes but does not prove, recorded with explicit provenance and a formal statement. Its unresolved proof boundary remains visible. | [Authoring](Authoring-and-Formalization) |
| Claim | The public, time-limited document ownership record established through a merged claim PR and current activity policy. A pending PR is not ownership. | [Task Claiming](Task-Claiming-and-Collaboration) |
| Claim scope | The document/chapters authorized by a claim. It is broader than, and does not replace, an individual task's write scope. | [Task Claiming](Task-Claiming-and-Collaboration) |
| Closure | Nodes reachable through the relevant dependency graph. Distinguish authored/verified graph reachability from Lean's actual transitive axiom evidence. | [Status and Fidelity](Status-and-Fidelity) |
| Concept | A stable vocabulary entry whose defining and using nodes can be linked across papers and editions. A concept is distinct from a hierarchical tag. | [Taxonomy and Evolution](Taxonomy-and-Evolution) |
| Counterexample | Evidence that a source claim fails under its stated assumptions. A compiled witness establishes only the precise proposition formalized, not every prose interpretation around it. | [Human Reviews](Human-Intervention-and-Reviews) |
| Declaration / principal declaration | A Lean name, or a name explicitly listed in a node's `decls`. All listed principal declarations participate in the node's status/review checks. | [Node Metadata](Node-Metadata-Reference) |
| Declared dependency | A source/formalization route recorded in `deps.statement` or `deps.proof`. It may be justified source evidence even when a different formal proof does not use it. | [Node Metadata](Node-Metadata-Reference) |
| Derived metadata | Facts extracted from source analysis and compiled exports, such as declarations, hashes, actual uses, local state and diagnostics. Regenerate these; do not author desired results. | [Architecture](System-Architecture) |
| Detailed status | `global.status`, such as `stated`, `proved-pending-deps`, or `proved-modulo-citations`. Its exact precedence is documented separately. | [Status and Fidelity](Status-and-Fidelity) |
| Deviation | A deliberate source/formalization difference recorded with its kind, exact change and reason. It must not be hidden behind a faithful label. | [Status and Fidelity](Status-and-Fidelity) |
| Dispute | An explicit open or resolved source-statement/proof disagreement. An unconfirmed report is distinct from a confirmed source error. | [Human Reviews](Human-Intervention-and-Reviews) |
| DocKey | The stable registered document identifier, such as `Hochschild1945`. It names the document's Lean and literature paths. | [Document Contracts](Document-and-Data-Contracts) |
| Early review | The checkpoint after the first source definitions and foundation boundary are ready. Enabled policy allows genuine independent-agent review. | [Agent Workflows](Agent-Workflows) |
| Effective expiry | Claim expiry evaluated with the accepted activity evidence and policy, rather than merely the date displayed in an old checkout. | [Task Claiming](Task-Claiming-and-Collaboration) |
| Evidence bundle | A versioned selection of indexed records and hashes used to support an evolution proposal. Building it does not itself make a paid model call or approve the proposal. | [Taxonomy and Evolution](Taxonomy-and-Evolution) |
| Export | Lean-derived declaration/type/dependency/axiom facts produced by the exporter and joined into node data. An export must match current source and toolchain. | [CLI Pipeline](CLI-Pipeline) |
| Fidelity | Whether a formal statement represents the source's actual notions and assumptions: `faithful`, `foundation`, or explicitly `deviates`. It is independent of proof completion. | [Status and Fidelity](Status-and-Fidelity) |
| Fidelity lock | A satisfactory review record bound to every principal declaration's source interface, compiled type and semantic meaning hashes. Changed evidence can reopen it. | [Human Reviews](Human-Intervention-and-Reviews) |
| Finding | A validation or review observation with a rule/kind, location, severity and explanation. CLI validation severity and transcription-finding severity are different enums. | [CLI Reference](CLI-Reference) |
| Foundation | An explicitly justified source background boundary with evidence and a proposed/confirmed state, sometimes corresponding to accepted Mathlib constants. Confirmed entries require current confirmation. | [Document Contracts](Document-and-Data-Contracts) |
| Global index | The joined public snapshot of documents, nodes, graph, status, vocabulary and related evidence from which site/API data is built. | [Architecture](System-Architecture) |
| Headline | The reader-facing completion category: `in-progress`, `statement-complete`, `proof-complete`, `error`, or null for excluded informal/pruned items. | [Status and Fidelity](Status-and-Fidelity) |
| Hollow definition | A data-valued construction containing sorry/placeholder content. Storing the desired conclusion in an assumed structure field is the separate hypothesis-packaging diagnostic; both need honesty scrutiny beyond elaboration. | [Human Reviews](Human-Intervention-and-Reviews) |
| Human inbox | Local recorded requests for genuine attention/adjudication. It is not automatically a public GitHub issue. | [Agent Workflows](Agent-Workflows) |
| Independent reviewer | A real different authoring/reviewing agent or person who examines the current evidence. Different session strings alone do not establish independence. | [Human Reviews](Human-Intervention-and-Reviews) |
| Informal node | A registered source item deliberately represented as informal, with an explanation. It does not receive an ordinary completion headline. | [Node Metadata](Node-Metadata-Reference) |
| Inventory | The page/source-item accounting that prevents definitions, remarks, footnotes or continuation text from silently disappearing. | [Authoring](Authoring-and-Formalization) |
| Lease | A local scheduler coordination record for running work. It does not grant public document ownership. | [Task Claiming](Task-Claiming-and-Collaboration) |
| Ledger | Local engine execution/audit state used to associate tasks, sessions, starting revisions and authorized changes. Deleting it is not a scope-repair method. | [Agent Workflows](Agent-Workflows) |
| Local ID / node ID | The local identifier such as `Def_extension`, and its globally qualified form `Hochschild1945.Def_extension`. These are separate from titles and printed labels. | [Node Metadata](Node-Metadata-Reference) |
| Local status | `derived.local_status`: planned, stated or proved according to the current principal declarations and direct gaps. It does not settle the whole dependency closure. | [Status and Fidelity](Status-and-Fidelity) |
| Manifest | Either the public site generation descriptor or the private PDF-page transcription manifest. Read the path/context; their contents and visibility differ. | [Document Contracts](Document-and-Data-Contracts) |
| Meaning hash | The exported fingerprint of semantic dependencies relevant to a declaration's statement. It can change without visibly different type text. | [Status and Fidelity](Status-and-Fidelity) |
| Numeric status | A limited public progress snapshot on a `status/<DocKey>` branch. It excludes full private discussions and does not submit source changes. | [CLI Lifecycle](CLI-Lifecycle) |
| Owner approval | A GitHub governance decision for sensitive changes, checked against trusted policy and the required head revision. It is separate from mathematical fidelity review. | [Maintenance](Maintenance-and-Publishing) |
| Printed page / PDF page | The source's printed pagination versus the one-based physical page index in the PDF. The mapping records their relationship. | [Authoring](Authoring-and-Formalization) |
| Private snapshot | A local pre-session rollback baseline for private source changes. It is not a remote backup. | [CLI Engine](CLI-Engine) |
| Proof-complete | A headline requiring the applicable current lock and an accepted detailed completion category. It can still carry an explicit citation or extra-axiom boundary. | [Status and Fidelity](Status-and-Fidelity) |
| PROOF stage complete | A task-level settled-work judgment that can retain honestly documented gaps or confirmed errors. It does not mean every source theorem has a complete proof. | [Agent Workflows](Agent-Workflows) |
| Reopened | Earlier statement review no longer grants current completion because relevant source/type/meaning evidence changed. | [Status and Fidelity](Status-and-Fidelity) |
| Retired ID / tombstone | Permanent identity history for moved, merged or pruned nodes. It prevents silent reuse and supports historical links where a survivor exists. | [Node Metadata](Node-Metadata-Reference) |
| Review report | The substantive source-to-formalization comparison and honesty findings. The metadata lock records the outcome; it does not replace the report. | [Human Reviews](Human-Intervention-and-Reviews) |
| Scope | The exact files/private pages a task may change, evaluated against its recorded starting state and policy. General permission to work on a document does not enlarge it. | [Agent Workflows](Agent-Workflows) |
| Session | One actual engine/agent execution context used for attribution, attempts, hooks and review provenance. | [Agent Workflows](Agent-Workflows) |
| Sorry / admit | Lean placeholders that leave obligations unproved. Compiled direct/transitive evidence, rather than a raw text count, controls status. | [Status and Fidelity](Status-and-Fidelity) |
| Source item | A registered item from the paper, counted separately from implementation auxiliaries and cited external results. | [Status and Fidelity](Status-and-Fidelity) |
| Source error | A claim/proof problem established through the adjudication process. Retaining the original and counterexample is an honest completed outcome, not a fabricated proof. | [Human Reviews](Human-Intervention-and-Reviews) |
| Stale | Evidence whose inputs no longer match its recorded fingerprint/time. The meaning depends on context: review, evolution summary, cached data or progress snapshot. | [Document Contracts](Document-and-Data-Contracts) |
| Static mode / API mode | Browser data retrieval from generated files versus the optional local read-only HTTP service backed by a SQLite snapshot. Both derive from public indexed data. | [Local Deployment](Local-Deployment) |
| Tag | A hierarchical classification ID with retained merge aliases and descendants used in browsing/filtering. It is distinct from a defined/used concept. | [Taxonomy and Evolution](Taxonomy-and-Evolution) |
| Task | A local engine work unit with state, dependencies, stage metadata and scope. Marking it done cannot create missing compiled or review evidence. | [Agent Workflows](Agent-Workflows) |
| Type hash | Lean's structural expression fingerprint for an exported type. It is not an independent theorem that two formulations are definitionally or mathematically equivalent. | [Status and Fidelity](Status-and-Fidelity) |
| Verified dependency | An actual declaration use discovered from compiled type/value evidence, with relevant helper expansion. It complements declared source dependencies. | [Node Metadata](Node-Metadata-Reference) |

The chapter-stage sequence is `T` (transcription), `INV` (inventory), `DAG` (source graph), `CITED` (external statements), `STMT` (source definitions/statements), then `PROOF` (proof work and honest settled outcomes), with the documented dependency and early-review gates. See [Agent Workflows](Agent-Workflows) for the precise planner behavior rather than treating this list as a single unconditional queue.
