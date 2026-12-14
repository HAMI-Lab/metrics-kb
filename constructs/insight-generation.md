---
id: insight-generation
title: "Task effectiveness: insight generation"
aliases: [insight, visualization insight, knowledge discovery]
page_type: construct
template_version: "0.3"
fields: [visualization, hci]

broader: [task-effectiveness]

relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [north2006, saraiya2005, lam2012]
---

# Task effectiveness: insight generation

> How much a person learns about the data, and how deep and correct it is, while exploring it with a system.

## 1. Definition
Insight here is an individual observation about the data that the person did not know before: a pattern, an outlier, a relation, a hypothesis. A system supports more insight generation when people working with it find more such observations, and deeper, more correct and more relevant ones [saraiya2005; north2006]. It applies to open-ended exploration, where no task fixes the right answer.

## 2. Boundaries
- Narrower than [task effectiveness](task-effectiveness.md): it is effectiveness for open-ended exploration. When the task has a right answer, use decision correctness or task success instead.
- Not the same as the number of observations: depth, correctness and relevance are part of the construct, and a count alone misses them [north2006].
- Lam et al. call the scenario "visual data analysis and reasoning" [lam2012].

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
_None recorded yet._
<!-- generated:relations:end -->

## 4. Metrics
<!-- Which metrics measure this construct, and when would you choose one over another? What part of
     the construct does no current metric capture? The list is generated from metric pages'
     construct.measures. -->
<!-- generated:metrics:start -->
- [Insight Count (insight-based evaluation)](../metrics/insight-count.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Insight-based evaluation in visualization [saraiya2005; north2006], and the evaluation scenarios of Lam et al. [lam2012].

## 6. Sources
- [north2006]
- [saraiya2005]
- [lam2012]

## Open questions and review notes
- Added in the HCI and visualization stress test ([docs/stress-test-hci-vis.md](../docs/stress-test-hci-vis.md)).
- Whether insight is best treated as a construct of the person-with-system (here) or of the user.
