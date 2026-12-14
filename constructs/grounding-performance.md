---
id: grounding-performance
title: Grounding performance
aliases: [visual grounding performance, GUI grounding performance]
page_type: construct
template_version: "0.3"
fields: [agents, human-ai-interaction]

broader: [system-performance]
relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [cheng2024]
---

# Grounding performance

> How well a model or system finds the place in an image or interface that an instruction refers to.

## 1. Definition
Output type (D23): the input is an image or screen plus an instruction, and the output is a location, such as a point or a box [cheng2024].

## 2. Boundaries
Not [visual attention prediction](visual-attention-prediction-performance.md), which outputs a value for every location. Whether an agent then completes the task is [autonomous task completion](autonomous-task-completion.md).

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
- [Grounding performance: localization accuracy](grounding-accuracy.md)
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
GUI agents [cheng2024].

## 6. Sources
- [cheng2024]: GUI grounding.

## Open questions and review notes
- None yet.
