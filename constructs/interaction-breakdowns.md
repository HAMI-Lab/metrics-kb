---
id: interaction-breakdowns
title: Interaction breakdowns
aliases: [breakdowns, usability problems encountered, error encounters, dead ends, workarounds]
page_type: construct
template_version: "0.3"
fields: [hci]

broader: [task-characteristics]

relations:
  - {type: influences, target: task-efficiency, sign: negative, evidence: none, note: "Hypothesis: each breakdown costs time to notice, diagnose and work around (further reference needed)."}
  - {type: influences, target: perceived-usability, sign: negative, evidence: none, note: "Hypothesis: people rate a system lower after it has failed them in ways they had to work around (further reference needed)."}
  - {type: influences, target: sustained-use, sign: negative, evidence: none, note: "Hypothesis: repeated breakdowns push people toward other tools when they have a choice (further reference needed)."}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [winograd1986]
---

# Interaction breakdowns

> Moments when using the system is interrupted because it does not respond as the person expects.

## 1. Definition
A breakdown is a moment when the tool stops being transparent and becomes the object of attention: the person must notice that something went wrong and repair it [winograd1986]. Examples: an error message, a click that does nothing, a dead end, a result that has to be redone, a workaround such as reloading the page or re-entering data. Breakdowns are counted as events, each with a place in the interface where it happened.

## 2. Boundaries
It is the task-side counterpart of defects: a defect in [feature correctness](feature-correctness.md) becomes a breakdown when someone runs into it. Breakdowns also come from design problems where the system works as specified but not as people expect. Unlike [task efficiency](task-efficiency.md) or [perceived usability](perceived-usability.md), which summarize a whole task, breakdowns are located, so each one points to a screen, a control or a step.

## 3. Related constructs

### 3.1 Narrower constructs
None yet.
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influences** [Task efficiency](task-efficiency.md) (−, none): Hypothesis: each breakdown costs time to notice, diagnose and work around (further reference needed).
- **Influences** [Usability: perceived usability](perceived-usability.md) (−, none): Hypothesis: people rate a system lower after it has failed them in ways they had to work around (further reference needed).
- **Influences** [Sustained use](sustained-use.md) (−, none): Hypothesis: repeated breakdowns push people toward other tools when they have a choice (further reference needed).
- **Influenced by** [Functional suitability: feature correctness](feature-correctness.md) (−, none): Hypothesis: a function that does not do what it should interrupts the work of anyone who uses it (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
No metric page yet (D38). Planned: Breakdown Incidence (breakdown events per session or per task, from logs: error events, dead clicks, repeated clicks, undo bursts, reloads) and Usability Problems Found by Severity (from usability inspection or think-aloud sessions, coded and rated by severity). Both narrow the search to a place in the interface.
<!-- generated:metrics:start -->
_No metric page yet._
<!-- generated:metrics:end -->

## 5. How it is identified
The notion of breakdown comes from phenomenology applied to design [winograd1986]; usability testing practice records the same events as usability problems. Added on 2026-12-14 (D38).

## 6. Sources
- [winograd1986]: breakdowns in the use of tools.

## Open questions and review notes
- Should workarounds be a narrower construct of their own? They show missing or broken functions that users have learned to live with, so they no longer appear as errors.
