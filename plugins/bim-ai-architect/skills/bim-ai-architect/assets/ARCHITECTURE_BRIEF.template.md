# Architecture Brief: <app name>

- **Date:** <yyyy-mm-dd> · **Status:** DRAFT | FINAL
- **One line:** <what the app does, for whom, on which platform (Revit / IFC / ACC / …)>
- **Current level → target level:** <0-4, see the maturity ladder; when adding to an existing system, give the new layer and the core separately>

## 1. Context

When adding to an existing system, start with two lists, each line with a path: **Already in the code** · **Only planned** (unexecuted specs, reports). Drop this for a brand-new app.

| Item | Answer |
|---|---|
| Users and what they currently do by hand | |
| Data sources (model, CDE, documents, drawings) and typical size | |
| Does the app WRITE anywhere | |
| Who is accountable for the result; does it have to be explained | |
| Volume and run frequency | |
| Constraints (budget, latency, data that must not leave the machine) | |

## 2. Task-split table (the heart of the brief)

| # | Sub-task | Stage | Mode (D/A/H/Human) | Reason (Q1-Q7) | Output contract | How it is checked |
|---|---|---|---|---|---|---|
| 1 | | Read / Interpret / Judge / Decide / Write / Present / Design-time | | | | |

Expected split: <x> D sub-tasks · <y> A · <z> H · <n> Human.
Table over about 20 rows: put a stage summary first (one line per stage: count per mode + the one decision that matters), then the full table.
(Counted after splitting; a mixed row such as "D scores, Human chooses" is two rows.)

## 3. Flow diagram

One diagram per way of running (interactive chat, scheduled job, design-time step); delete the ones that do not exist.

```
<ASCII drawing: [square brackets] = D, (round brackets) = A, ◆ = a person approves; name the contract on each arrow>
```

Patterns used: <P1…P10, and where each one is used>.
Rung of the A part: <none | one call | workflow | agent | multi-agent>, because <reason; what the lower rung lacks>.

## 4. Contracts

Delete the rows you do not use.

| Contract | From → to | Main fields | Schema owner | Validated by |
|---|---|---|---|---|
| QuerySpec / Intent | A → D | | | |
| Label (A names D-issued IDs: image regions, symbol clusters, point-cloud segments, unfamiliar names) | A → D | | | |
| Proposal (A picks from a closed list D issued: family, code, preset) | A → D | | | |
| Intermediate spec | A → compiler | | | |
| Rule pack | Human+A → engine | | | |
| Finding | engine → everywhere | | | |
| ChangeSet | D (from A or Human proposals) → write gate | | | |
| Locked spec (LockedSpec) | D → compiler → new file | | | |

Units decision: <internal standard system, where it is normalised>.
ID decision: <which stable ID is the key>.

## 5. Write path (drop this section only if the app writes nothing and sends nothing to anyone)

The same gates as `references/04-contracts-guardrails.md` section 2. Give a reason for any gate you drop.

Pick the shape of the write, then read the table for that shape: **change an existing model** (ChangeSet, one transaction; creating new elements in it included) · **build a new file** (locked spec with a hash → copy of the seed → new file, never the live model; approval token bound to the spec hash) · **only send results** (preview, an approver or a send policy, a log) · **none** (read-only; keep only the run record and delete the gate table). Adding a parallel option is a variant of "change an existing model"; saved configuration follows the versioning rule in `04` section 2. A parallel option adds rows for "de-duplication key" and "dependents checked". Saved configuration records: draft, approval bound to its hash, activation checked against the active version, previous version kept.

| Gate | Present? | How |
|---|---|---|
| Validate + scope | | |
| Dry run by default | | |
| Preview for a person | | |
| Autonomy policy (automatic / needs approval / only a person decides) | | |
| Approval token bound to the payload | | |
| One transaction / one undo step | | |
| Read-back | | |
| Warnings returned as data | | |
| Log | | |
| Change cap | | |

Sending outside (reports, messages, email): <who approves, where it is logged>.
Origin label (`origin`) for values the app fills in: <where it is recorded>.

## 6. Measurement plan

| Check | Data | Metrics and acceptance threshold | When it runs |
|---|---|---|---|
| Deterministic checks (unit) | Planted-defect model: <description, number of planted defects> | | Every commit |
| Evals for the adaptive part | Gold set: <source, number of cases, who labels> | | Every change of prompt/model |
| Live run | <which real model, a copy> | | Before release |

Baselines to measure first: (a) the adaptive part switched off; (b) one LLM call.
Recorded on every run: <input, spec/code A produced, tools called, Findings, ChangeSet and approver, versions>.

## 7. Cost and models

| Adaptive sub-task | How it runs (chat / job / design-time) | Model class (small-fast / strong) | Calls per run | How to reduce (cache, batch, ratchet) |
|---|---|---|---|---|

Specific model names and prices: look them up in the provider's documentation at implementation time; do not hard-code them here.

Ratchet plan: <which A decisions will be lowered to a lookup table, tracked by which metric>.

## 8. Risks and unknowns

| Risk / assumption | Earliest check | What changes if it is wrong |
|---|---|---|

If the brief is too long, shorten in this order: section 7, section 6, section 8. Never shorten sections 2, 3, 4.

## 9. Next steps (at most 5)

1. <the smallest piece of work that proves the A/D boundary is right, usually: contracts + 20 gold cases + a planted-defect model>
