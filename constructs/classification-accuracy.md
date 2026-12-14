---
id: classification-accuracy
title: "Classification performance: accuracy"
aliases: [classification accuracy]
page_type: construct
template_version: "0.3"
fields: [machine-learning]

broader: [classification-performance]
relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [manning2008]
---

# Classification performance: accuracy

> Whether a classifier assigns items to the right classes.

## 1. Definition
The agreement between the classes a system assigns and the true classes [manning2008].

## 2. Boundaries
It treats the reference labels as truth; if they are wrong, so is the measure.

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
_None recorded yet._
<!-- generated:relations:end -->

## 4. Metrics
Precision and recall per class, and their combinations, are the usual metrics.
<!-- generated:metrics:start -->
- [Accuracy](../metrics/accuracy.md)
- [Area Under the ROC Curve (ROC-AUC)](../metrics/roc-auc.md)
- [F1 Score](../metrics/f1-score.md)
- [Precision (benchmark)](../metrics/precision-benchmark.md)
- [Recall (benchmark)](../metrics/recall-benchmark.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Machine learning practice.

## 6. Sources
- [manning2008]

## Open questions and review notes
- None yet.
