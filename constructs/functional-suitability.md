---
id: functional-suitability
title: Functional suitability
aliases: [functionality, functional quality]
page_type: construct
template_version: "0.3"
fields: [software-engineering, hci]

broader: [system-performance]

relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [iso25010]
---

# Functional suitability

> Whether the software provides the functions it should, and whether they work as specified.

## 1. Definition
The degree to which the software provides functions that meet stated and implied needs when used under specified conditions [iso25010]. It asks whether a function exists and does what it is specified to do. That is a matter of requirements being met or not: a save that loses part of the work is a defect, not a lower score.

## 2. Boundaries
It differs from the graded qualities of outputs under [system performance](system-performance.md), such as [output quality](output-quality.md) or [retrieval effectiveness](retrieval-effectiveness.md), where any improvement counts. Here most requirements are invariants: the target is that every check passes (D38). It differs from [reliability](reliability.md), which asks whether the functions keep working over time and under faults. It also differs from [usability](usability.md): a function can work as specified and still be hard to use.

## 3. Related constructs

### 3.1 Narrower constructs
[Completeness](functional-completeness.md) asks whether every specified function is there; [feature correctness](feature-correctness.md) asks whether each one does what it should. [Data integrity](data-integrity.md) is the requirement that work is never lost or corrupted; it also sits under reliability.
<!-- generated:narrower:start -->
- [Data integrity](data-integrity.md)
- [Functional suitability: completeness](functional-completeness.md)
- [Functional suitability: feature correctness](feature-correctness.md)
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
_None recorded yet._
<!-- generated:relations:end -->

## 4. Metrics
No metric page yet (D38). Planned: Requirement Conformance Rate (share of specified behaviours whose check passes, with critical invariants required to pass), Open Defects by Severity, Escaped Defect Rate (defects found by users that no test caught) and Critical-Flow Check Coverage (share of critical user flows with an automated check). Counting bugs fixed is a measure of effort, not of the software's state; use it only as a secondary process measure.
<!-- generated:metrics:start -->
_No metric page yet._
<!-- generated:metrics:end -->

## 5. How it is identified
Software product quality models [iso25010]. Added on 2026-12-14 because applying the wiki to labeling tools showed that broken functions, not degrees of quality, were what blocked users (D38).

## 6. Sources
- [iso25010]: functional suitability and its sub-characteristics.

## Open questions and review notes
- Should accessibility and compatibility (other product quality characteristics in [iso25010]) get constructs when a metric needs them?
