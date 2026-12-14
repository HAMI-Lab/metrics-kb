---
id: data-integrity
title: Data integrity
aliases: [work preservation, no data loss, data loss]
page_type: construct
template_version: "0.3"
fields: [software-engineering, hci]

broader: [functional-suitability, reliability]

relations:
  - {type: influences, target: task-efficiency, sign: positive, evidence: none, note: "Hypothesis: lost work has to be redone, which adds time and effort (further reference needed)."}
  - {type: influences, target: sustained-use, sign: positive, evidence: none, note: "Hypothesis: people stop trusting, and then stop using, a tool that has lost their work (further reference needed)."}

status: ai-draft
last_reviewed: null
reviewers: []

sources: []
---

# Data integrity

> Whether the work people do in the system is saved completely and stays as they left it.

## 1. Definition
Work a person has done in the system (labels, edits, settings, drafts) is stored completely and correctly, and is there, unchanged, when they come back. It is an invariant: the requirement is that no work is ever lost or corrupted, so a single loss is a defect to fix, not a lower score (D38).

## 2. Boundaries
It sits under both [functional suitability](functional-suitability.md) (saving must work as specified) and [reliability](reliability.md) (it must keep working when something fails). It differs from security integrity in software quality models, which is about preventing unauthorized changes. It is about the user's own work, not about the correctness of the system's outputs.

## 3. Related constructs

### 3.1 Narrower constructs
None yet.
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influences** [Task efficiency](task-efficiency.md) (+, none): Hypothesis: lost work has to be redone, which adds time and effort (further reference needed).
- **Influences** [Sustained use](sustained-use.md) (+, none): Hypothesis: people stop trusting, and then stop using, a tool that has lost their work (further reference needed).
- **Enabled by** [Reliability: fault tolerance and recovery](fault-tolerance.md) (none): Hypothesis: work survives crashes, closed tabs and lost connections only if the system saves or restores state when they happen (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
No metric page yet (D38). Planned: Data-Loss Incidence (share of sessions, or of scripted save-and-reload tests, in which any work is lost), with target form invariant and diagnostic reach localizes when the scripted tests name the failing save path.
<!-- generated:metrics:start -->
_No metric page yet._
<!-- generated:metrics:end -->

## 5. How it is identified
Added on 2026-12-14 (D38) from applying the wiki to annotation tools, where lost work was a main complaint.

## 6. Sources
- None yet.

## Open questions and review notes
- None yet.
