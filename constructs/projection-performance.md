---
id: projection-performance
title: Projection performance
aliases: [dimensionality reduction performance, embedding quality, projection quality]
page_type: construct
template_version: "0.3"
fields: [visualization, machine-learning]

broader: [system-performance]

relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [jeon2023, behrisch2018]
---

# Projection performance

> How well a dimensionality reduction method turns high-dimensional data into a low-dimensional layout that people look at.

## 1. Definition
The quality of a projection: a method such as PCA, MDS, t-SNE or UMAP takes points in many dimensions and returns positions in two or three, which are drawn as a scatterplot. The input is the data; the output is the layout. In scope because people read structure from the layout (D29).

## 2. Boundaries
Typed by input and output (D23), like retrieval or classification. It is about the layout as computed, not about whether people read it correctly ([task effectiveness](task-effectiveness.md)), nor about how it is drawn (colour, point size, overplotting), which is [layout readability](layout-readability.md).

## 3. Related constructs
<!-- How does this construct relate to others? The hierarchy (3.1) is one kind of relation; the typed
     relations (3.2) are the others. -->

### 3.1 Narrower constructs
<!-- How do the narrower constructs relate to each other: do they add up to this one, trade off,
     or cover different situations? The list itself is generated from their `broader` fields. -->
<!-- generated:narrower:start -->
- [Projection performance: faithfulness](projection-faithfulness.md)
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- Typed links besides the hierarchy (D37): what this construct influences, enables or moderates,
     and what it trades off with, plus the same links written on other pages that point here. Write
     each link once, in front matter `relations` of the page it starts from (for trades-off-with,
     either page); the list below is generated on both pages. A link no source supports has
     evidence `none` and a note that starts "Hypothesis:" and ends "(further reference needed)". -->
<!-- generated:relations:start -->
_None recorded yet._
<!-- generated:relations:end -->

## 4. Metrics
<!-- Which metrics measure this construct, and when would you choose one over another? What part of
     the construct does no current metric capture? The list is generated from metric pages'
     construct.measures. -->
<!-- generated:metrics:start -->
_No metric page yet._
<!-- generated:metrics:end -->

## 5. How it is identified
Visualization research on dimensionality reduction for visual analytics; the distortion measures collected in libraries such as ZADU [jeon2023] and surveyed with other view quality metrics [behrisch2018].

## 6. Sources
- [jeon2023]
- [behrisch2018]

## Open questions and review notes
- Added in the HCI and visualization stress test ([docs/stress-test-hci-vis.md](../docs/stress-test-hci-vis.md)).
- Should cluster-level and global faithfulness be separate narrower constructs? ZADU groups its measures as local, cluster-level and global [jeon2023]; for now they are instrument groups on one metric page.
