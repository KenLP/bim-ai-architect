# 04 - Seams (contracts), the write gate, and BIM-specific traps

The place where A meets D is where apps break most often. Design the seam first, write the prompt afterwards.

## 1. Five contracts you should have

### 1.1 Intent / QuerySpec (A → D, Interpret stage)
- JSON against a schema, produced with structured output or a tool call; validated before use.
- **Closed enums** for what the model already knows: category, parameter name, level, phase, operator. Take the lists from the real model and put them in the schema or the prompt; do not let A guess names.
- The unit is a separate field (`{value: 900, unit: "mm"}`), not part of a string.
- An exit route: `needs_clarification`, `unsupported`. A is allowed to say "not enough information".
- Structured output guarantees *shape*, not *values*. Min/max ranges, string lengths, cross-references, whether an ID exists: all must be validated in code. Bad output is **rejected**, never coerced into passing.
- **Anchor with quotes.** When A extracts information from speech or text, every value carries the verbatim quote; D checks that the quote is a substring of the input. This catches invented values, not misreadings; misreadings need a person to confirm and a gold set. Before the substring check, D normalises both sides the same way (whitespace, line breaks, soft hyphens at line ends, ligatures, full-width characters; a minus sign, or a hyphen inside an identifier or a range, is kept), and the raw page span is kept as evidence. For tables, the quote is checked against the cell text with its row and column headers, and the evidence is the cell reference. A quote that still fails goes to a person, never to a looser match. A value derived from several quoted numbers (per-floor areas summed into GFA) is quoted part by part and D does the arithmetic.
- **Anchor with image regions.** For image sources (scans, photos, point clouds), D extracts lines, symbol clusters and text and issues IDs with bounding boxes; A only returns labels for those IDs. Coordinates, sizes and counts always come from D's extraction step; the evidence is the image region. For audio, the transcript is itself A output: keep the recording as the evidence and have a person confirm what was understood. A label on a whole photo with no region extracted by D is advisory only: it is shown as an AI suggestion and never sets a status by itself. This is the Label contract; when A picks from a list that exists, it is a Proposal with confidence and evidence.
- **Outcomes of the Interpret and generation stages** are not the four Finding statuses. Use a separate set: `ready` · `needs_clarification` (required information missing, with a `reason` from an enum, for example `ambiguous_scope`) · `unsupported` (outside what the system can do, with a reason from an enum) · `infeasible` (in scope but no valid solution exists). System defaults carry `origin: default`.

### 1.2 Intermediate spec (A → compiler, Decide → Write for many elements)
- Carries domain meaning (rooms, grids, levels, adjacency/connection), not API calls.
- Keep the intent spec (A may write it) apart from the geometric spec with coordinates (only D writes it); see pattern P2.
- Can be validated independently of the authoring software: geometric constraints, cross-references, valid values.
- Versioned. Same spec + same compiler → same model.
- Building a new file: the spec is locked with a hash (`LockedSpec`) and the approval token is bound to that hash. Checks run on the spec produce Findings with the four statuses of section 1.4; the outcome of generating the spec uses the set in section 1.1.

### 1.3 Rule pack (Human + A author → D runs, Judge stage)
Each rule has at least: a stable `id` · a source citation (document, article, clause) · scope · the measured quantity and its **unit** · threshold · severity · whether it can be auto-fixed · passing and failing examples (used as tests).
- Rules are data (YAML/JSON), not in prompts, not in adapters.
- Two separate layers: *source text with citations* and *executable rules*. A threshold changes in one place.
- Several sources for the same requirement (specification, client feedback, revisions): each rule records its source and date; D detects conflicts and superseded items; the order of precedence is configuration a person decides, never A. To compare sources, D needs a shared key (metric + scope). Giving free text that key is an A step with a closed enum of metrics; when the scope is unclear, A returns `needs_clarification` with `reason: ambiguous_scope`, and a person decides. Scopes can nest or overlap (a site-wide target and an exception for one building), so D compares applicability, not only equal keys. The gold set measures both missed conflicts and false merges, with nested, overlapping and disjoint cases.
- **Measurement definitions belong in the rule pack.** How a quantity is measured (height from which datum, what counts toward GFA or FAR, where a setback is measured from, which area a percentage refers to) is written next to the threshold, with its source, and approved by a person. A wrong definition shifts every verdict silently, so planted cases test the definition as well as the threshold. Target sets (competition briefs, client KPIs) are rule-pack-like data and follow the same rules.

### 1.4 Finding (D → everywhere, Judge → Present)
One verdict record shared by every checker. The example below only illustrates the shape; the rule ID and the numbers are made up, not taken from any standard:

```json
{
  "rule_id": "EXAMPLE.DOOR.MIN_CLEAR_WIDTH",
  "element_id": "<stable id, see section 3>",
  "status": "non_compliant",
  "severity": "high",
  "measured": {"value": 780, "unit": "mm"},
  "required": {"op": ">=", "value": 900, "unit": "mm"},
  "evidence": {"tool": "geometry.door_clear_width", "tool_version": "1.4.2", "model_version": "…"},
  "suggested_fix": null
}
```
- **Four statuses, not two:** `compliant` · `non_compliant` · `manual_review` (ambiguous criterion, needs a person) · `missing_data` (not enough data to check). A missing record or test result that a verdict needs gives `missing_data`; whether the absence is itself a breach (an untested lot, a missing certificate) is a separate rule in the rule pack, with its own Finding. Silence is not a pass. A verdict for a whole model or package is a D roll-up of its Findings against a threshold stated in the rule pack; a certificate records the model version and rule pack version it covers and is superseded by the next issue. Every roll-up or report carries a coverage list: what was checked, what was not, and why (missing input, no rule, out of scope). A summary is never shown as compliant or green while its coverage is incomplete.
- The status of the *run* (completed, failed, no response) is a different thing and is recorded separately. A tool timeout or an adapter that does not answer → the affected elements get `missing_data` with a reason, and the run is recorded as incomplete. `stale` is a freshness flag on a record, not a status. A verdict that would use a stale or not-comparable record is `missing_data`, with that reason.
- A reads Findings and other D records to write words; A neither creates nor edits them. Numbers, comparisons and rankings in text trace back to a D record; verdict claims trace back to a Finding.
- D records that are not verdicts (quantity lines, priced lines, query results, changes between two versions) follow the same conventions: stable ID, unit, `origin`, evidence, and `missing_data` when the value cannot be computed, or `manual_review` when a check on it (scale, alignment) fails. Each record also carries the versions of the tables it used (mapping, price book, rule pack), so a comparison between two runs can show table changes as their own cause. Verdicts produced by an outside engine (a clash tool, a checker in the CDE) are ingested as read-only data with their source recorded; this app does not re-judge or edit them.

### 1.5 ChangeSet (D builds it from proposals → write gate)
- A list of changes as data: which element, which parameter, from what value to what value, because of which Finding. Creating new elements in an existing model is also a ChangeSet: there is no before-value, D issues the IDs in the spec, and the approval token covers both the spec and the ChangeSet. The ChangeSet lists every element it will change, connected ones included (fittings, hosted elements), within a configured cap.
- Has a fingerprint. The approval token is bound to the fingerprint; change the content and it must be approved again. A batch may carry one fingerprint per item, so a person can approve some items and send others back.
- Any write, and above all writes to systems that are not the model (issues, RFIs, documents in the CDE): every change carries a de-duplication key so a rerun does not create a second record, and right before writing D checks that the current state still matches what was previewed; if not, stop and ask for approval again.
- Every value carries `origin`: `rule` (lookup table/formula), `llm` (A proposed it), `human` (a person entered it), `default` (a system default). `origin` records who produced the value and does not change on approval (approval is the `actor`); a row a person approved into a lookup table is used later with `origin: rule`, and the log keeps where it came from. A value A proposed and a person approved within the same run keeps `origin: llm`, with the approver as `actor`; only later runs that read it from the table see `rule`. Values written to the model keep this label (in a side parameter or the log), because they may come back as inputs to a verdict; reports sent outside separate results that rely on values the app filled in itself. Who performed or approved the change is a separate field (`actor`), not an origin value.

## 2. The write gate: fixed order

```
validate payload → check scope/permissions → preview (dry run by default) → approve (person or policy)
   → execute in ONE transaction → read-back → append-only log → return warnings as data
```

| Gate | Rule | Reason |
|---|---|---|
| Validate + scope | The payload matches the schema; elements, project and change type are within the allowed scope; the writer may actually edit them (ownership, worksets, links are read-only) | Stops invented payloads before they reach the software |
| Dry run by default | Writing for real needs an explicit flag | A wrong default must fail safe |
| Preview | Show the person *what will change* (before/after table, colours in a view, number of instances affected); for large batches, group by signature and approve per group with every instance listed | People approve what they can see |
| Autonomy policy | A D table: severity × change type → automatic / needs approval / only a person decides; a policy may auto-apply only cases identical to ones a person approved before; a new app starts with an empty policy, so everything needs a person until approved cases exist | Do not let A decide its own level of autonomy |
| Approval token | Bound to the payload hash, single use, with an expiry; for approvals captured offline see "Time passes between approval and writing" | Once approved, the content cannot be changed |
| One transaction | The whole batch is one undo step; a target with no transaction follows the rule under "Time passes between approval and writing" | The user reverts with one Ctrl+Z; a failure halfway does not leave the model half-changed |
| Read-back | After writing, read back and compare with the ChangeSet; also confirm that nothing outside the ChangeSet changed (hosted, joined or connected elements) | An API that returns OK does not guarantee the value went in (read-only parameter, type vs instance, pushed back by a constraint) |
| Warnings as data | Software warnings returned to the caller with element IDs; errors cause a rollback | Modal dialogs hang unattended runs; swallowed warnings are hidden defects |
| Log | Append-only: who, approved what, which payload, what result | Explaining it later |
| Change cap | A cap on changes per run / per minute | Stops a runaway agent loop |

An app that only reads and shows results inside itself to its own users writes nothing: its shape is **none**, and its only gate is the run record. A dashboard others open is still **none**; it becomes a send only when it pushes a message, a report or a record to someone. Sending results to people who will act on them (email, message, a report; internal teams included) is also a write: there is no transaction and no undo, so the minimum gate is preview, an approver or an automatic send policy, and a log. Creating or updating records in another system (issues, RFIs, statuses) is a ChangeSet write, not a send; a send is a message or report that leaves no record to read back. Moving or renaming files in another system is a write in that system (reversible order, log), not a send. A send that can be repeated (a reissued fix list, a daily summary) still carries a de-duplication key. The send preview shows the recipients, the attachments, and whether each recipient can open the linked items. The message ID is recorded, and when the delivery state is unknown, the app never resends automatically.

**Time passes between approval and writing.** Whatever the target (model, CDE, a queue filled offline), D checks right before writing that the affected items still match what was approved; if they changed, the approval is void and the proposal is regenerated or re-approved. Two writers who disagree about the same item go to manual review; last write wins is never the rule. When the target has no transaction (a CDE API, one call per record), write in an order that is safe to repeat, stop at the first mismatch, report what was and was not written, and ask for approval again for the remainder. Proposals prepared by an unattended run are stored with their fingerprint and re-checked when the person approves. An approval captured offline has no useful clock expiry: it lapses when this check fails or when a configured maximum queue age is reached. Where the target has no undo, prefer reversible actions (close with a back-link, never delete) and keep the inverse change in the log.

**Building from scratch** (a compiler creating a model in a new file) reads the table above by analogy: there is no "before/after", so the preview is a drawing of the spec (floor plans, a draft 3D view); what gets approved is the locked spec with its hash; instead of one transaction, build into a fresh copy of the seed file, never retry midway, and leave a failed run in its failed state; the read-back compares the model with the spec. When the output is a file another tool will consume (BCF, IFC, a ZIP of deliverables), the read-back opens it in that tool and checks the links, attachments and text encoding.

**Adding a parallel option** (a new proposal, design option or branch next to the existing ones) is a ChangeSet that only creates: the scope check lists every change to existing elements as a dependent change, each new option is previewed and approved, the read-back checks what was created, and a de-duplication key stops a rerun from adding a second copy. Where the platform has no transaction, follow the no-transaction rule above. Creating can bring dependent changes with it (a hosted element, a join, a host that has to move with the new element). The adapter checks dependents before the preview; if the creation cannot be isolated, the preview shows the full ChangeSet and the approval covers all of it.

**Saving approved configuration** (a target set, weights, a mapping table) in the app's own store is not a model write but is still versioned: draft until approved, approval bound to its hash, the previous version kept. Activation checks that the active version is still the one the approver saw, so two approvals cannot silently overwrite each other, and every result records the configuration version it used.

Operating rule while experimenting: use a copy or a test model; when you open a real model, do not edit it and close it without saving.

## 3. BIM-specific traps (put them on the design checklist)

**Units.** Revit stores feet internally; IFC declares its units in the file and they can differ between files; users say mm or m. Convention: normalise to one system right at the adapter, every contract carries a `unit` field, and A never converts units itself.

**Identifiers.** Revit's ElementId can change; UniqueId and IFC GlobalId are more stable but still change when an element is recreated or re-exported badly. Pick one stable ID as the key in Findings and ChangeSets. A may only *choose* IDs from a list D provides. With files from several consultants or repeated re-exports, GlobalIds can change: comparing versions needs a fallback key (type + location + main properties) and a reported match rate. When building a new file, the software's IDs exist only after the build: D issues its own ID in the spec and stores it on the element. A reference made against one model version (a pin, a clash record) is re-checked against the current version; if the element is gone or changed, the item goes to `manual_review`. In a federation the key names its source model and revision. Location references (grid, chainage with station equations, zones) follow a declared convention and are resolved by D.

**Type and instance.** The same parameter name can live on the type or on the instance. Editing the type edits every instance. A ChangeSet must say which one it changes; the preview must count the affected instances. An empty string is not the same as no value.

**Placement conventions.** A placed element has reference conventions the drawing may not show: wall location line (face or centreline), door hand and swing, a symbol's insertion point and rotation, mounting height. The spec names each convention explicitly. D derives what the drawing shows. What it cannot show is asked for or set to `manual_review`, never guessed (a 180° symmetric symbol is a typical case).

**Hidden model state.** Phases, design options, worksets, links, the active view, hidden elements. A query for "all walls" gives different answers depending on these. The query contract must state its scope explicitly, and the result must return the scope that was used.

**Model size.** A real model has 10⁴-10⁶ elements, each with dozens of parameters. Never put raw data in the context. Tools must count and group on the server side, select fields, paginate, and return a sample + totals. For analytical questions use P10.

**Geometry.** LLMs reason poorly and inconsistently about space. Every measurement, intersection, containment and path goes through a kernel. Tolerance is a rule parameter, not a gut feeling.

**Local naming.** Category, family and parameter names depend on the UI language, company templates and project habits. Use internal IDs/enums as keys (for example BuiltInCategory, IFC entity) and display names only for presentation. Mapping tables are versioned data (P5).

**Software with a UI.** Modal dialogs, models that need upgrading, unsigned add-ins, one process per version. Unattended runs need a policy for answering dialogs and must record the dialogs they met.

**Versions.** The API differs between release years; IFC2x3 and IFC4 schemas differ. The adapter hides the differences; the contracts above it do not change.

**IFC export loses information.** The export settings decide what is present. Data missing from the IFC must give `missing_data`, not `non_compliant`.

**Materials.** A material can live on the type, the instance, each layer of a wall/floor/roof build-up, a surface paint, an MEP system, or just be "By Category"; linked models carry their own. The query contract must say which level it reads, and material names need a mapping table to the names in the specification (P5).

**2D drawings are not enough for 3D.** Plans may lack heights, the scale of a scan may be wrong, and old drawings may differ from what was built. Missing values are entered by a person at setup (`origin: human`) or defaulted (`origin: default`); A does not guess. Elevations or heights printed on the drawing are extracted by D with their evidence; each missing vertical value the output needs (level elevation, wall height, mounting height) is asked for separately. The result is labelled as built "from drawings". **Scale:** D proposes candidates per sheet (printed scale, scale bar, dimension strings read by OCR); a person confirms a reference distance. A value read by OCR keeps `origin: rule` and its source region, and the confirming person is recorded as `actor`; a distance the person supplies carries `origin: human`. The derived scale is recorded on its own; D cross-checks with a second known distance and with plausible ranges (door widths, wall thicknesses) and gives `manual_review` on a mismatch. A sheet with no confirmed scale stays `needs_clarification` (reason: scale) and is not built, and anything measured from it is `missing_data`; the run carries a coverage list of which storeys were built and which were not, and a whole-building deliverable is blocked unless the approved scope names the storeys left out. One PDF page can mix vector geometry, raster symbols and details at another scale. D first finds the plan viewports and classifies each as vector, raster or mixed, keeps vector geometry as it is, and calibrates each viewport separately. **Stacking storeys:** a person picks at least three shared control points per sheet, spread across the plan (grid, columns, stair or shaft), plus one check point that is not used in the fit. D fits a stated transform model (for example shift, rotation and scale) and reports the error at the check point in model units. An error above tolerance, or too few independent points, gives `manual_review`, and the storey is not stacked. When a reference a step needs is missing (control points, a scale reference, a shared key), never invent it: deliver what does not depend on it, label it, and list the rest in the coverage list (for example, storeys built one by one and not stacked).

## 4. Layer boundaries (keep the app from tangling as it grows)

```
Channel (web, chat, add-in)
Product (business flow, policy, reports)
Core (verdict engine, compiler, solver)       ← receives extracted data, does NOT call the authoring software/CDE directly
Adapter (Revit, IFC, ACC/APS, Speckle…)       ← does NOT contain standards or verdict logic
Outside world
```
- Data flows up, actions flow down. The product reads through the adapter, calls the core to judge, and writes back through a gated adapter.
- Rules live in one place (the rule pack). Adapters and UIs only *serve* the rules.
- A may sit in the Product and Channel layers. The Core and Adapter layers are D.

**No-egress constraint.** When model data must not leave the organisation, the boundary covers every path, not only the LLM call: embeddings and vector indexes, telemetry and logs, crash reports, and fallback providers. Check it with configuration plus a test that runs with egress blocked. Backups count as a path too. A shared index answers only from projects the asking user may open, and a test checks that one project cannot read another.

## 5. Rules for an add-on AI layer on a deterministic core

These apply whenever A proposes values or actions to a deterministic core, whether the core already existed or is being designed at the same time (fix suggestions, diagnosis, orchestration):

1. **It can be switched off with a flag.** With the A layer off, the D core runs and gives exactly the same result as before A existed. This is also the baseline for measuring whether A is worth its cost.
2. **A proposes; the same rule that detected the problem re-checks it.** A proposal that fails the rule is not applied and goes to a person.
3. **An "advisory only" role must be enforced by the core, not just written in the docs.** An advisory A has no path to write to the Finding list, statuses or coverage. Test it: have a fake A return destructive data; the core must ignore it.
4. **A's failures must not break D's work.** Timeouts, network errors, wrong-schema output in the A layer → record, skip, continue. Above all after the model has already been written to.
5. **Autonomy is computed from the rule, never taken from A.** Values A produced (`origin: llm`) are never applied automatically. The one exception is the autonomy policy of section 2: a case identical to one a person already approved. Life-safety items are "a person decides": a person chooses each value; the system may still write them in bulk after approval, and A's suggestions reach the model only through a lookup table a person has approved.
6. **Fallback behind the same interface, and say who ran.** When A fails → fall back to the rule/keyword version behind the same interface; the result records `origin` (rule or llm) so users and whoever debugs it know.
7. **No path bypasses the validator.** Cache, memo, batch calls and fallbacks all return values through the same validator; the cache key includes every input the validator uses. Batch answers must carry IDs and be matched against the elements that were asked about.
8. **The validator must mean something.** A rule that only checks form ("not empty", correct format) does not prove a value is right. Limit which kinds of rules accept proposals from A, check type and size in the core, and leave the rest to a person.
9. **Switches fail safe.** An unknown model provider name stops the run instead of falling back to the cloud. A mistyped flag for enabling A raises a warning instead of silently running without A. The run record says whether A took part.

Also check: an A layer or plugin released separately needs its own compatibility tests. A green core test suite says nothing about the A layer.

## 6. Designing tools for an agent (when using P7)

- Few tools, named after what the user wants to do, not after API function names. Group them into a profile per role.
- Tool descriptions say clearly: when to use it, when not to, units, default scope, result size.
- Results are compact and structured; errors have a code and a suggested next step.
- Read tools and write tools are kept apart; write tools always have a dry-run parameter.
- Keep stable what clients depend on: tool names, result shapes, error codes. Changing them breaks clients, even when your own tests stay green.

For interactive apps (Q&A, 3D viewer): index the model once at load and run questions against the index only; set a latency budget per question; answer in the asker's language while query keys use internal IDs/enums; the list of elements to highlight is returned by D (IDs, with a cap).
