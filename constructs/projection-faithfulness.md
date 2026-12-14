---
id: projection-faithfulness
title: "Projection performance: faithfulness"
aliases: [projection distortion, neighborhood preservation, embedding faithfulness]
page_type: construct
template_version: "0.3"
fields: [visualization, machine-learning]

broader: [projection-performance]

relations:
  - {type: influences, target: decision-correctness, sign: positive, evidence: none, note: "Hypothesis: people judge clusters, outliers and neighbours from a projection, so a distorted layout leads to wrong judgments about the data (further reference needed)."}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [jeon2023, venna2001]
---

# Projection performance: faithfulness

> Whether the neighbours, clusters and distances people see in a projection are the ones in the data.

## 1. Definition
A projection is faithful when relations in the layout match relations in the original data: points that look close are close in the data (trustworthiness), points close in the data stay close in the layout (continuity), clusters keep their membership and separation, and large distances keep their order [venna2001; jeon2023]. Less faithful projections show structure that is not there, or hide structure that is.

## 2. Boundaries
Not the same as cluster quality of the data itself, nor as a pleasing layout. A projection can be faithful locally and distorted globally (t-SNE is the usual example), so one number rarely settles it.

## 3. Related constructs
<!-- How does this construct relate to others? The hierarchy (3.1) is one kind of relation; the typed
     relations (3.2) are the others. -->

### 3.1 Narrower constructs
<!-- How do the narrower constructs relate to each other: do they add up to this one, trade off,
     or cover different situations? The list itself is generated from their `broader` fields. -->
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- Typed links besides the hierarchy (D37): what this construct influences, enables or moderates,
     and what it trades off with, plus the same links written on other pages that point here. Write
     each link once, in front matter `relations` of the page it starts from (for trades-off-with,
     either page); the list below is generated on both pages. A link no source supports has
     evidence `none` and a note that starts "Hypothesis:" and ends "(further reference needed)". -->
<!-- generated:relations:start -->
- **Influences** [Task effectiveness: decision correctness](decision-correctness.md) (+, none): Hypothesis: people judge clusters, outliers and neighbours from a projection, so a distorted layout leads to wrong judgments about the data (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
<!-- Which metrics measure this construct, and when would you choose one over another? What part of
     the construct does no current metric capture? The list is generated from metric pages'
     construct.measures. -->
<!-- generated:metrics:start -->
- [Projection Distortion Score](../metrics/projection-distortion-score.md)
<!-- generated:metrics:end -->

## 5. How it is identified
The neighbourhood-preservation literature [venna2001] and later distortion measures collected in ZADU [jeon2023].

## 6. Sources
- [jeon2023]
- [venna2001]

## Open questions and review notes
- Added in the HCI and visualization stress test ([docs/stress-test-hci-vis.md](../docs/stress-test-hci-vis.md)).
- The relation to decision correctness is a hypothesis; studies of people's cluster judgments on distorted projections would test it.
