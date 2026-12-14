---
id: visual-attention-prediction-performance
title: Visual attention prediction performance
aliases: [saliency prediction performance, attention map prediction performance, map prediction performance]
page_type: construct
template_version: "0.3"
fields: [visualization, computer-vision]

broader: [system-performance]
relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [bylinskii2019]
---

# Visual attention prediction performance

> How well a model or system predicts where people will look in an image or display.

## 1. Definition
Output type (D23): the output is an attention (saliency) map, a value for every location of an image or display giving how likely people are to look there [bylinskii2019]. Named for what is predicted, since "map" alone could be read as a geographic map.

## 2. Boundaries
Not [grounding](grounding-performance.md), which outputs one location for one instruction. Not about geographic maps.

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
- [Visual attention prediction performance: accuracy](attention-prediction-accuracy.md)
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
Saliency modelling [bylinskii2019].

## 6. Sources
- [bylinskii2019]: saliency metrics.

## Open questions and review notes
- None yet.
