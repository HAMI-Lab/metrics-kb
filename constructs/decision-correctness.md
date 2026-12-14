---
id: decision-correctness
title: "Task effectiveness: decision correctness"
aliases: [decision accuracy, human-AI team accuracy]
page_type: construct
template_version: "0.3"
fields: [hci, xai, healthcare]

broader: [task-effectiveness]
relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [bansal2021, gambetti2025]
---

# Task effectiveness: decision correctness

> Whether the decisions people make with the system's help are correct.

## 1. Definition
The correctness of decisions made by a person who uses a system's advice or outputs, judged against the right answer [bansal2021].

## 2. Boundaries
It judges the person and system together. The system's own accuracy on the same cases is a component property; the team can be better or worse than either alone [bansal2021].

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influenced by** [Projection performance: faithfulness](projection-faithfulness.md) (+, none): Hypothesis: people judge clusters, outliers and neighbours from a projection, so a distorted layout leads to wrong judgments about the data (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
<!-- generated:metrics:start -->
- [Decision Accuracy with AI Assistance](../metrics/decision-accuracy-with-ai.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Human-AI decision-making studies, including clinical ones [bansal2021; gambetti2025].

## 6. Sources
- [bansal2021]: complementary team performance.
- [gambetti2025]: clinical decision support studies.

## Open questions and review notes
- None yet.
