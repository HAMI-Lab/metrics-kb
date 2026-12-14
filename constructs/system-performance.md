---
id: system-performance
title: System performance
aliases: [system quality, component performance]
page_type: construct
template_version: "0.3"
fields: [information-retrieval, machine-learning, software-engineering]

broader: [system-characteristics]
relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: []
---

# System performance

> How well the system under evaluation does its job: the quality, speed, and dependability of what it does.

## 1. Definition
Performance of the system, at whatever scope is being evaluated, measured without a user pursuing a goal: the quality of its outputs, how fast it responds, and how reliably it works.

## 2. Boundaries
It mirrors [task performance](task-performance.md) on the task side. A system can perform well on benchmarks while users still struggle with the task; the two are linked by evidence, not by definition. How much it costs to run is [resource cost](resource-cost.md), a sibling.

## 3. Related constructs

### 3.1 Narrower constructs
Two kinds of narrower construct sit here side by side:
- **By what the system takes in and puts out** (D23): classification (a label from a fixed set), closed answers (one correct answer per item), retrieval and recommendation (items for a query or a person), text generation, image generation, transcription (speech or images of text to text), grounding (a location for an instruction), visual attention prediction (where people will look), tool use (a structured call) and explanation (an attribution over the input). What the test data probes, such as knowledge or reasoning, is not a type.
- **Qualities of what is delivered**: output quality, responsiveness, robustness, consistency across runs, and completion of tasks the system does on its own.
- **Whether the software works** (D38): [functional suitability](functional-suitability.md) (functions exist and do what they should) and [reliability](reliability.md) (they keep working under faults, without losing work). These are mostly checked as invariants, requirement by requirement, rather than scored.

Before D36 the first kind sat under a separate component root. A retriever or a classifier is now evaluated here whether it is a part of a larger app or the app itself.
<!-- generated:narrower:start -->
- [Accessibility](accessibility.md)
- [Autonomous task completion](autonomous-task-completion.md)
- [Autonomous task efficiency](autonomous-task-efficiency.md)
- [Classification performance](classification-performance.md)
- [Closed-answer performance](closed-answer-performance.md)
- [Consistency across runs](run-consistency.md)
- [Explanation performance](explanation-performance.md)
- [Functional suitability](functional-suitability.md)
- [Generation performance](generation-performance.md)
- [Grounding performance](grounding-performance.md)
- [Image generation performance](image-generation-performance.md)
- [Output quality](output-quality.md)
- [Projection performance](projection-performance.md)
- [Recommendation performance](recommendation-performance.md)
- [Reliability](reliability.md)
- [Retrieval performance](retrieval-performance.md)
- [System responsiveness](responsiveness.md)
- [System robustness](robustness.md)
- [Tool-use performance](tool-use-performance.md)
- [Transcription performance](transcription-performance.md)
- [Visual attention prediction performance](visual-attention-prediction-performance.md)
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
Added on 2026-10-26 to mirror task performance. The input/output types came from the former component performance construct, merged here on 2026-12-14 (D36).

## 6. Sources
- None yet.

## Open questions and review notes
- Reliability was added under system performance (D38). Is it part of performance, or a sibling of it under system characteristics?
- With both kinds of narrower construct under one parent, a typed construct (such as generation performance) and a quality of what is delivered (such as output quality) can overlap for a model used end to end. Factuality and groundedness already have parents on both sides.
