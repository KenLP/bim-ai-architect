# Changelog

## 0.2.3 (2026-12)

Basic gaps found by re-running the scanned-plans-to-Revit case twice on 0.2.2, and a 30-case round (repeats, new cases by two models).

- Context question 3 now asks whether the app writes and where (existing model, new file, another system, or show/send only), since the answer decides the write shape.
- The brief template gains two contract rows: Label (A names D-issued IDs) and Proposal (A picks from a closed list D issued); `04` points the image-region anchor at the Label contract.
- Missing references: when a step needs a reference that is absent (control points, scale reference, shared key), never invent it; deliver what does not depend on it, label it and list the rest in the coverage list.
- New trap, placement conventions: wall location line, door hand and swing, symbol insertion point and rotation, and mounting height are named in the spec, not guessed.
- `origin` of a value A proposed and a person approved in the same run stays `llm` (approver as `actor`); only later runs reading it from the table see `rule`.
- Long briefs: over about 20 rows, a stage summary comes before the full table.
- Context question 4 also asks whether the value sits on the type or the instance (editing a type changes every element that uses it).
- New catalog row: engineering sizing or calculation is D, with the method, formulas and inputs declared by a qualified engineer as versioned data and listed in the brief for confirmation; A never chooses the method or an input.
- Building a new file: when another tool will consume it (BCF, IFC, a ZIP of deliverables), the read-back opens it in that tool and checks links, attachments and text encoding.
- Anti-pattern LA1 now covers life-safety values (fire rating, egress, structural) decided by A instead of a person-approved table; the count stays 53.
- Identifiers: in a federation the key names its source model and revision; location references (grid, chainage with station equations, zones) follow a declared convention and are resolved by D.
- Four statuses: a missing record or test result that a verdict needs gives `missing_data`; whether the absence is itself a breach (an untested lot, a missing certificate) is a separate rule in the rule pack, with its own Finding.

## 0.2.2 (2026-11)

Tested on 26 cases written by a model from another vendor, run blind and graded against its expectations (mode 26/26, 82% of required points, one red flag).

- Read-only apps: a new write shape, **none**, for apps that only show results to their own users (a dashboard is not a send); moving or renaming files in another system counts as a write there.
- "No AI needed": if every sub-task is deterministic, the skill says so first and delivers a short brief with zero LLM calls; the ladder gains rung 0 (No AI); out-of-scope requests get a brief answer, not a brief.
- Coverage: every roll-up or report lists what was checked, what was not, and why; a summary is never green while coverage is incomplete.
- Autonomy policy: a new app starts with an empty policy, so everything needs a person until approved cases exist.
- Review mode: when only a snippet is given, what it cannot show is "not visible in the snippet", never "absent".
- No-egress constraint: the boundary covers embeddings, telemetry, crash reports and fallback providers, not only the LLM call.
- Send gate: the preview shows recipients, attachments and link access; the message ID is recorded and an unknown delivery state is never resent automatically.
- Sandbox exception: geometry, IDs and numbers still come from D when a D step is cheap.
- Point clouds are treated like images and drawings: A labels, D measures.
- Re-run fixes: the sandbox exception never shows an LLM pass/fail opinion as a status, badge or colour on a shared screen; the no-egress constraint also covers backups and per-project access to a shared index.

## 0.2.1 (2026-11)

Tested on four Forma extension ideas (zoning check, text-to-massing, analysis memo, competition brief targets).

- Fix: the skill no longer reads an empty argument when invoked without text after its name; mode is chosen from the user's request.
- Catalog: five new rows (zoning/planning limit checks, environmental and performance analysis, ranking options against several criteria, generating options and adding them to the platform).
- Rule pack: how a quantity is measured (datum, what counts toward GFA/FAR, where a setback is measured from) is written next to the threshold and approved by a person.
- Quotes from real PDFs: both sides are normalised before the substring check; table quotes are checked with their headers and cited by cell; sums are quoted part by part with D doing the arithmetic.
- Write gate: two more cases, adding a parallel option (create-only ChangeSet with de-duplication) and saving approved configuration (versioned, bound to a hash).
- Event-driven runs: a recompute on every change keeps LLM calls off the live path.
- Matching the same requirement across sources: shared key (metric + scope) with an `ambiguous_scope` exit; recall on conflicting pairs is measured.
- Traceable numbers: A writes text with typed slots that D fills; D rejects any digit outside a slot.
- Prose quality: memos and summaries are measured by the approver's edit rate against a D-template baseline.
- Scale and storeys from scans: D proposes scale candidates, a person confirms a reference distance, D cross-checks and gives `manual_review` on mismatch; stacking sheets uses person-picked control points with a residual check. New catalog row.
- Counting: compound catalog modes ("D scores, Human chooses", "Human declares, D computes") are split into a D row and a Human row before the brief's split line is counted.
- Stages: generating options or geometry belongs to Decide; assembling and validating the final spec or ChangeSet belongs to Write, before the gate.
- Cross-reviewed by a model from another vendor; findings checked against the files before fixing.
  - Claims in slots: comparisons, rankings and statuses are filled by D, not written by A.
  - Storey stacking and coverage: independent check point, and a list of which storeys were built.
  - Zoning applicability: each boundary segment carries its role; unclear control gives `manual_review`.
  - Create-only writes: dependents are checked before the preview.
  - Analysis results carry the geometry revision and region; incomparable results are reported as such.
  - Ranking configuration is versioned together, and a person or an approved D policy chooses. A no longer ranks; without configured scoring, D returns the options unranked.
  - `ambiguous_scope` is a clarification reason; nested and overlapping scopes; false merges measured.
  - Statuses: `needs_clarification` carries a `reason`; `stale` is a flag, not a status; `manual_review` for non-verdict records; `origin` is unchanged on approval.
  - Quote normalisation keeps meaning, mixed PDFs, vertical data on plans, unresolved library matches.

## 0.2.0 (2026-11)

Generalised after running the skill on drawings-to-BIM, materials checking, IFC Q&A, CDE issue handling and cost estimating.

- Image sources: "A labels, D measures". D extracts lines, symbols and text and issues IDs; the LLM only labels them. Evidence is the image region.
- LLM calls per signature (distinct name, symbol cluster), not per element.
- New general catalog row: match a source item to an existing library entry (block to family, material name to material, spec item to product). The single "CAD/PDF/photo to BIM" row is split into six.
- Sources that disagree (specification, client feedback, revisions): code detects conflicts, a person sets precedence.
- Two new context items in Step 1: what the source lacks, and what to do when input is ambiguous.
- Three shapes of write in the brief template: change an existing model, build a new file from a locked spec, only send results. Sending to internal teams counts.
- Writes to non-model systems: de-duplication key and a stale-state check before writing.
- New BIM traps: where materials live; 2D drawings lack heights and scale; GlobalId drift across consultants.
- Catalog rows for cost codes and unit rates, unmodelled cost items, duplicate issues, owner and due date, viewer highlighting, site progress by voice or photo.
- Clarified: Step 1 lists ten context items (ask at most five); how to count hybrid rows; "design time" means before a rule takes effect.
- Write gate: the LLM proposes values or an intent and code builds the ChangeSet; creating elements in a live model is a ChangeSet; targets with no transaction; offline approvals; large batches approved per group; ownership and connected elements.
- Sending versus writing: a message or report is a send; creating an issue or RFI record is a write.
- Removed contradictions found by repeated test runs and two read-only audits (who generates options, who chooses, which status set applies, values of `origin`, when a policy may act automatically).

## 0.1.0 (2026-11)

First public release.

- Three modes: design (Architecture Brief), review (anti-pattern checklist), ask (short answer).
- Rubric: six stages, seven questions.
- Ten combination patterns.
- Task catalog of about 45 common BIM tasks.
- Contracts, write gate, BIM-specific traps, rules for adding an LLM layer to a deterministic core.
- Evaluation and cost guidance.
- 53 coded anti-patterns and five path traces for reviews.
- Field notes with sources.
