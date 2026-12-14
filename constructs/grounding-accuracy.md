---
id: grounding-accuracy
title: "Grounding performance: localization accuracy"
aliases: [click accuracy, localization accuracy]
page_type: construct
template_version: "0.3"
fields: [agents, human-ai-interaction]

broader: [grounding-performance]
relations:
  - {type: enables, target: autonomous-task-completion, evidence: none, note: "Hypothesis: a GUI agent that points at the wrong element cannot complete the steps of its task (further reference needed)."}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [cheng2024]
---

# Grounding performance: localization accuracy

> Whether the predicted location falls on the right target.

## 1. Definition
The share of instructions for which the predicted point or box falls on the target element or region [cheng2024].

## 2. Boundaries
A hit on the right element does not mean the action was right in context.

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Enables** [Autonomous task completion](autonomous-task-completion.md) (none): Hypothesis: a GUI agent that points at the wrong element cannot complete the steps of its task (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
Grounding accuracy is the share of hits.
<!-- generated:metrics:start -->
- [Grounding Accuracy](../metrics/grounding-accuracy.md)
<!-- generated:metrics:end -->

## 5. How it is identified
GUI agent benchmarks [cheng2024].

## 6. Sources
- [cheng2024]: ScreenSpot.

## Open questions and review notes
- None yet.
