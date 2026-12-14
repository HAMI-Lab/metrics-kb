---
id: classification-performance
title: Classification performance
aliases: [classifier performance]
page_type: construct
template_version: "0.3"
fields: [machine-learning]

broader: [system-performance]
relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [manning2008]
---

# Classification performance

> How well a classifier assigns items to classes, and at what cost.

## 1. Definition
The performance of a classifier, whether a step inside a larger system or a system on its own: how correctly it assigns classes [manning2008] and, in future pages, how efficiently.

## 2. Boundaries
Judged on reference labels; whether users act better on its outputs is a task characteristic. A classifier chooses from one label set shared by all items. When each item brings its own options, as in a multiple-choice test, it is [closed-answer performance](closed-answer-performance.md).

## 3. Related constructs

### 3.1 Narrower constructs
Accuracy so far; efficiency (latency, cost per item) and calibration of its confidence scores are candidates.
<!-- generated:narrower:start -->
- [Classification performance: accuracy](classification-accuracy.md)
- [Classification performance: calibration](calibration.md)
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
_None recorded yet._
<!-- generated:relations:end -->

## 4. Metrics
Metrics attach to narrower constructs.
<!-- generated:metrics:start -->
_No metric page yet._
<!-- generated:metrics:end -->

## 5. How it is identified
Added on 2026-10-26: classification is a system functionality, like retrieval.

## 6. Sources
- [manning2008]

## Open questions and review notes
- Add classification efficiency and calibration as narrower constructs?
