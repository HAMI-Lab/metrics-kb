---
id: reliability
title: Reliability
aliases: [software reliability, dependability]
page_type: construct
template_version: "0.3"
fields: [software-engineering, systems]

broader: [system-performance]

relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [iso25010]
---

# Reliability

> Whether the system keeps performing its functions over time and under faults.

## 1. Definition
The degree to which the system performs its functions under specified conditions for a specified period [iso25010]: it stays available, tolerates faults, and recovers from them without losing state.

## 2. Boundaries
[Functional suitability](functional-suitability.md) asks whether functions work when conditions are normal; reliability asks whether they keep working when the network drops, the browser tab is closed, or a server fails. It differs from [robustness](robustness.md) (outputs under perturbed inputs) and [consistency across runs](run-consistency.md) (the same output for the same input), which are about output quality rather than continued operation.

## 3. Related constructs

### 3.1 Narrower constructs
[Fault tolerance and recovery](fault-tolerance.md) covers what happens when something fails. [Data integrity](data-integrity.md) also sits here because lost work is the most costly failure of recovery.
<!-- generated:narrower:start -->
- [Data integrity](data-integrity.md)
- [Reliability: fault tolerance and recovery](fault-tolerance.md)
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
_None recorded yet._
<!-- generated:relations:end -->

## 4. Metrics
No metric page yet (D38). Common measures in software engineering are availability (share of time the service is usable), failure rate, and time to recover.
<!-- generated:metrics:start -->
_No metric page yet._
<!-- generated:metrics:end -->

## 5. How it is identified
Software product quality models [iso25010]. Added on 2026-12-14 (D38); it answers the open question on [system performance](system-performance.md) about where reliability sits.

## 6. Sources
- [iso25010]: reliability and its sub-characteristics.

## Open questions and review notes
- Should robustness and consistency across runs move under reliability?
