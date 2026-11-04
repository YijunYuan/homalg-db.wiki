# Website User Guide

The [production website](https://yijunyuan.github.io/homalg-db/) is a read-only view of generated public data. It lets you inspect what a paper says, what was formalized in Lean, which dependencies remain open, and how concepts relate across documents. It is not a web-based claim editor or an agent-control dashboard.

For claiming work, use [Task Claiming and Collaboration](Task-Claiming-and-Collaboration). For the separate local Horizon dashboard, use [Agent Workflows](Agent-Workflows).

## Start from the library

The Library page lists documents with bibliography, source-item counts, proof/status summaries, and claim information. Open a document to inspect its Blueprint, Fidelity audit, or List. Counts of source items and counts of every graph node are different: auxiliary, bridge, and cited nodes support the formalization but are not additional numbered source theorems.

The Hochschild1945 pilot illustrates this distinction. At the documented source revision, it has 44 total nodes covering 29 source items: 27 proof-complete source items, one statement-complete item, and one confirmed source error. This is a bounded formalization result, not a claim that every original assertion is true or every cited external result has been reconstructed locally.

## Routes and shareable links

The application uses hash routes. Append these paths after the site's `#`:

| Route | Use |
| --- | --- |
| `#/` | Document library |
| `#/doc/Hochschild1945` | Document page; desktop initially uses Blueprint |
| `#/doc/Hochschild1945?view=blueprint` | Explicit Blueprint selection, including mobile |
| `#/doc/Hochschild1945?view=list` | Keyboard-accessible document list |
| `#/doc/Hochschild1945/fidelity` | Fidelity audit |
| `#/doc/Hochschild1945/node/Lem_4_1?view=blueprint` | Graph with a selected node and details |
| `#/node/Hochschild1945/Lem_4_1` | Standalone node details |
| `#/search?q=cohomology&doc=Hochschild1945` | Shareable global search/filter state |
| `#/tags` or `#/tags/TAG` | Tag hierarchy and tagged records |
| `#/concepts` or `#/concepts/CONCEPT` | Concepts, versions and conceptual evidence |
| `#/timeline` | Chronological/global views |
| `#/claims` | Current snapshot claim and progress display |
| `#/about` | Build identity, downloads, licenses and data health |

There is no separate registered `#/doc/KEY/list` route in this implementation; select the List tab or use `?view=list`. On mobile, a document initially selects List unless the URL explicitly selects Blueprint.

For a local API-mode installation, data-source parameters belong **before** the hash, for example:

```text
http://127.0.0.1:8787/?source=api#/doc/Hochschild1945?view=blueprint
```

## Read a Blueprint

### Navigate the canvas

The default reading view displays complete wrapped content titles at a readable size. Source-number prefixes such as “Lemma 4.1” are available in the details panel rather than repeated on every card. A large graph is a pannable canvas; preserving readable text can mean not every node fits on screen at once.

| Control or gesture | Result |
| --- | --- |
| Drag the canvas | Pan across the graph |
| Mouse wheel / supported touch zoom | Change zoom |
| `−` and `+` | Zoom around the visible canvas center |
| **Read labels** | Restore a readable title scale, anchored to the selected or first source item |
| **Fit all** | Show the full displayed graph as an overview; small text may disappear at extreme reduction |
| **Focus view** | Hide site/document chrome and the chapter sidebar to enlarge the map |
| **Exit focus** | Restore the ordinary workspace |
| Click a source node | Open details; preserve node positions, zoom, and auxiliary expansion |
| Double-click a node | Read/focus that node and highlight its neighborhood |
| Click a chapter group/summary or use chapter controls | Explicitly collapse or expand that chapter |

Focus view is an application layout mode, not a request to change the operating system's fullscreen state. A chapter selector remains available when the chapter sidebar is hidden.

The compact layout reserves most of the viewport for the graph. At the measured 1440×1000 desktop size, the visible canvas occupies about 78% of screen height, or 88% in Focus view. This is an example measurement, not a fixed ratio for every screen size.

### Chapters, filtering, and auxiliary nodes

Use the chapter sidebar to select a source chapter or All chapters. On mobile or in Focus view, use the chapter selector. Chapter grouping follows authored source membership; the interface does not invent mathematical clusters from inferred similarity.

The document search field filters visible nodes by identity, source label, or title. It is a local graph/list filter, not the global full-text search. Selecting a deep-linked node clears conflicting document filters so the selected item can be shown.

Open **View options** for:

- Headline-status filtering.
- Expansion of auxiliary nodes.
- All, declared, or verified edge selection.
- Top-to-bottom or left-to-right layout.
- Collapsing or expanding chapters.

A selected parent with hidden helpers has an explicit **Expand this node's auxiliaries** control. Ordinary node clicks do not expand helpers automatically. A `+N aux` line reports collapsed helpers. Bridges and cited nodes remain visible in the normal auxiliary-collapsed graph. Chapter/auxiliary expansion preferences persist per document in session storage; a direct node link can override collapse to expose its target.

For documents larger than the default graph threshold, chapters start collapsed. In local API mode, very large documents first load chapter metadata and then the requested chapter. This changes how much data is transferred; it does not mean the remaining chapters are absent from the database.

### Understand the legend

Open **Legend** to see the actual color, shape, outline, and edge conventions. It is available in both page themes and supports keyboard expansion. The detailed graph deliberately keeps a light canvas in dark page mode so the status palette remains consistent.

| Fill | Headline interpretation |
| --- | --- |
| White | In progress |
| Pale green | Statement complete |
| Dark green | Proof complete, with detailed qualifications available on the node |
| Pale red | Confirmed error |
| Gray | Informal/pruned display state |

| Shape/outline | Interpretation |
| --- | --- |
| Ordinary rounded rectangle | Source item |
| Smaller rounded rectangle | Technical auxiliary |
| Diamond | Bridge/comparison between constructions |
| Dashed hexagon | Cited external result |
| Dashed external-document card | A referenced node outside the current document |

Additional borders distinguish foundations, explained deviations, unresolved disputes, extra axioms, and completion conditional on citations or dependencies. Color alone is not the complete mathematical status. Read badges, original/corrected statements, fidelity notes, and axiom/citation evidence. The exact status priority rules are in [Status and Fidelity](Status-and-Fidelity).

### Interpret edges correctly

A visual arrow points **from a prerequisite to the result that uses it**. Stored JSON uses `from=consumer`, `to=dependency`; the renderer reverses that pair when drawing the arrow.

Statement and proof dependencies are distinct. A hollow arrowhead marks a proof dependency; solid/hollow and line/border conventions are explained in Legend. Dashed lines mark edges not verified by Lean; the undeclared-edge accent identifies compiled dependencies missing from the authored declarations. A combined edge can carry count or `via` evidence when collapsed helpers are projected onto their parent.

Each chapter's internal DAG is laid out independently, and chapter rectangles are packed in source order. Cross-chapter edges remain present and can run in any direction between rectangles. Do not infer dependency direction from screen position alone.

### Export a graph

Open **Export**:

- **Export PNG** downloads the displayed Cytoscape graph, including its current filtered/collapsed structure.
- **Copy Mermaid** copies a text representation of the displayed graph to the clipboard.

Clipboard access can be restricted by the browser; the interface reports success or failure. The very-large-graph WebGL renderer uses a compact overview with its own export controls: PNG captures the viewport, and Mermaid represents the complete filtered graph. It is not the same full fidelity rendering as the detailed canvas.

## Inspect node details

Desktop shows a side panel. Mobile uses a modal bottom drawer. Use its close button or Escape to close it. Graph width is synchronized when the desktop drawer changes the available space; opening a node should not turn the graph into a narrow vertical strip.

A node's detail view can include:

1. Source label, human title, stable ID, bibliography, chapter/section, and printed pages.
2. Natural-language statement, and original/corrected variants when required by a source dispute.
3. Lean signature and expandable full source with syntax highlighting.
4. GitHub source and blame links bound to the generated snapshot commit.
5. Fidelity classification, reviewer/provenance information, deviations, and reasons.
6. Dispute status, confirmation information, and correction/rejection boundary.
7. Mathlib correspondence and declaration links.
8. Tags, defined/used concepts, conceptual relations, source proof, dependency links, and explanatory notes where present.
9. Direct and transitive dependency/dependent views, with a bounded depth and explicit truncation notice when relevant.

A highlighted signature does not establish proof completion. A locally complete proof can still have a cited boundary, extra axiom, or retained source-only dependency. The detail page exposes those distinctions.

Historical moved or merged IDs can resolve to a current node with a retirement notice. A pruned or unavailable target is described as unavailable; it is not replaced by an invented result.

## Fidelity and List tabs

The **Fidelity** tab summarizes fidelity/review counts and lists foundations, explained deviations, dependency mismatches, bridges, unreviewed nodes and reopened nodes. Open a node's details for its reviewer and dispute information. This helps evaluate whether a formalization matches the paper's definitions and route, beyond whether Lean accepted a theorem.

The **List** tab is the accessible alternative to a canvas. Use it for keyboard navigation, scanning titles/statuses, and selecting node details. Large lists are virtualized. On mobile, this is the default document view; choose Blueprint explicitly when you want the diagram.

The website does not grant a review approval by viewing a panel or changing a filter. Actual review records are created through the guarded contributor workflow.

## Search the whole database

Open Search or press `/` to focus an available search field. Enter text, a node ID, a local ID such as `Thm_1`, or a Lean declaration name. Results can link to either standalone details or the corresponding Blueprint node.

Use facets for document, author, year/range, kind, headline, detailed status, tags, concepts, fidelity, Mathlib association, and auxiliary status. Tags include descendants. Merged vocabulary IDs resolve to their surviving entries. The URL records the query/filter state and can be shared.

For dependency searches, the direction `up` follows prerequisites and `down` follows dependents. Depth is limited to 1–3; traversal caps are reported rather than silently treated as the complete closure. Search pages contain 30 records. [HTTP API Reference](HTTP-API-Reference) documents the exact parameter contract shared with API mode.

## Concepts, tags, timelines, and evolution

Tags organize vocabulary hierarchically. Concepts distinguish what nodes **define** from what they **use**. Related nodes and generated evolution summaries can connect differently named or differently formulated versions of a notion.

Timeline/global views show chronological document information, concept lanes, document-level edges, and available definition comparisons. An edition linked by `previous_edition` shares the intended document lane. Conceptual relations are not interchangeable with Lean dependency edges.

Unreviewed relations are hidden from conceptual graphs by default; the reader can opt into them. Rejected relations do not become graph edges. Evolution summaries expose their version, provenance, review status, evidence hash and stale flag. A model-produced paragraph is a proposal until reviewed. See [Taxonomy and Evolution](Taxonomy-and-Evolution).

## Claims and progress

The Claims page displays the holder, effective expiry, claim PR, source-item progress and optional numeric run snapshot. The browser recomputes expiry as time passes; an old generated page does not keep an expired claim active. Old progress snapshots can carry a stale warning.

The public run snapshot contains limited numeric progress. It is not the full private transcript, task lease, source PDF, or a guarantee that a process is currently running. The authoritative claim workflow reads current remote main and relevant status evidence.

There is no **Claim** write action on this page. Use [Task Claiming and Collaboration](Task-Claiming-and-Collaboration) from an authenticated local workspace.

## About, downloads, and freshness

About shows the exact build commit, schema version, Lean toolchain, Mathlib revision, an index download, licenses, and health diagnostics. Check it when comparing screenshots, reporting a problem, or verifying that a deployment contains a fix.

The client revalidates the manifest, caches documents by graph hash and nodes by commit, and retries once when a deployment replaces a content-addressed file. If a refresh still fails, inspect About/manifest and the network error rather than assuming the mathematical record was removed.

External GitHub, Mathlib, source, and other links require an explicit user click. The interface does not load private PDFs or silently fetch remote Markdown images.

## Accessibility and keyboard use

Use the skip link to focus the main content, Tab to move through controls, Enter/Space to activate native details menus, and Escape to close node details. Graph arrow-key navigation follows neighboring nodes; it is not a promise of geometric arrow-key movement through every card. The List tab is the principal non-canvas alternative. Theme and reduced-motion preferences are respected.

If an export fails, a filtered graph is empty, or the source was redeployed, the interface should report that state rather than invent data. See [Troubleshooting](Troubleshooting) for diagnostic steps.

## Sources

[Actual routes](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/site/src/app/routes.tsx), [Blueprint](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/site/src/features/blueprint/Blueprint.tsx), [legend](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/site/src/features/blueprint/BlueprintLegend.tsx), [node details](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/site/src/features/node/NodeDetails.tsx), [claims](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/site/src/features/claims/Claims.tsx), [site implementation notes](https://github.com/YijunYuan/homalg-db/blob/553c3187b3f572cb1d6ed2cfcbef94a87f42715a/docs/SITE.md).
