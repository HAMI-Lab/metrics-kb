---
id: functional-completeness
title: "Functional suitability: completeness"
aliases: [feature coverage]
page_type: construct
template_version: "0.3"
fields: [software-engineering]

broader: [functional-suitability]

relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [iso25010]
---

# Functional suitability: completeness

> Whether every function the software should provide is there.

## 1. Definition
The degree to which the set of functions covers all the specified tasks and user objectives [iso25010]. A missing function, such as no way to export what was labeled, makes a task impossible however well the rest works.

## 2. Boundaries
It asks whether a function exists; [feature correctness](feature-correctness.md) asks whether it works. Missing functions are often found through users' workarounds, which show up as [interaction breakdowns](interaction-breakdowns.md).

## 3. Related constructs

### 3.1 Narrower constructs
None yet.
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
_None recorded yet._
<!-- generated:relations:end -->

## 4. Metrics
No metric page yet (D38). Requirement Conformance Rate, when planned, will cover it: a missing function fails its check.
<!-- generated:metrics:start -->
_No metric page yet._
<!-- generated:metrics:end -->

## 5. How it is identified
Software product quality models [iso25010].

## 6. Sources
- [iso25010]

## Open questions and review notes
- None yet.
