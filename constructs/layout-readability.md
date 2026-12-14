---
id: layout-readability
title: "Output quality: layout readability"
aliases: [graph drawing aesthetics, layout quality, visual clutter, readability criteria]
page_type: construct
template_version: "0.3"
fields: [visualization]

broader: [output-quality]

relations:
  - {type: influences, target: task-efficiency, sign: positive, evidence: causal, note: "In user experiments on graph drawings, fewer edge crossings improved people's performance on path and connectivity tasks (check against the paper).", sources: [purchase1997]}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [purchase2002, purchase1997, behrisch2018, mooney2024]
---

# Output quality: layout readability

> How free a rendered visualization is of the layout features known to make it hard to read, computed from the drawing itself.

## 1. Definition
Properties of the layout that a system produces (a node-link diagram, a scatterplot, a parallel-coordinates plot, a reordered matrix) that make reading it easier or harder: edge crossings, crossing angles, angular resolution, overlapping marks, overplotting and clutter, node spacing, aspect ratio [purchase2002; behrisch2018]. It is computed from the drawing, without people.

## 2. Boundaries
- **Not perceived readability.** What people report about a chart's readability is a user-experience judgment under task characteristics; this construct is the computed side. The two should agree, and the computed criteria earn their place only to the extent they do [behrisch2018].
- **Not [visualization aesthetics](visualization-aesthetics.md)**, which is felt pleasure. Graph drawing calls its criteria "aesthetics", but they are readability criteria.
- **Not [projection faithfulness](projection-faithfulness.md)**: a layout can be readable and still misrepresent the data.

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
- **Influences** [Task efficiency](task-efficiency.md) (+, causal): In user experiments on graph drawings, fewer edge crossings improved people's performance on path and connectivity tasks (check against the paper). [purchase1997]
<!-- generated:relations:end -->

## 4. Metrics
<!-- Which metrics measure this construct, and when would you choose one over another? What part of
     the construct does no current metric capture? The list is generated from metric pages'
     construct.measures. -->
<!-- generated:metrics:start -->
- [Graph Layout Readability Score](../metrics/graph-layout-readability-score.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Graph drawing research on aesthetic criteria and their effect on understanding [purchase1997; purchase2002], and the survey of view quality metrics across data types [behrisch2018].

## 6. Sources
- [purchase2002]
- [purchase1997]
- [behrisch2018]
- [mooney2024]

## Open questions and review notes
- Added in the HCI and visualization stress test ([docs/stress-test-hci-vis.md](../docs/stress-test-hci-vis.md)).
- The name: graph drawing says "aesthetics"; this wiki keeps aesthetics for felt pleasure and uses readability.
- Should perceived readability (questionnaires such as PREVis) get its own construct under user experience?
