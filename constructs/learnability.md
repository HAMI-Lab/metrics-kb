---
id: learnability
title: "Usability: learnability"
aliases: [ease of learning, time to proficiency, learning curve]
page_type: construct
template_version: "0.3"
fields: [hci]

broader: [usability]

relations:
  - {type: influences, target: sustained-use, sign: positive, evidence: none, note: "Hypothesis: people who reach proficiency quickly are less likely to give up on a system early (further reference needed)."}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [grossman2009, hornbaek2006, nielsen1993]
---

# Usability: learnability

> How quickly and easily people become able to use a system well.

## 1. Definition
The ease with which people reach a given level of performance with a system, and how fast their performance improves with use. Grossman et al. separate initial learnability (performance on first use) from extended learnability (improvement over time) [grossman2009]. Memorability of how to use a system after a break is a related quality [nielsen1993].

## 2. Boundaries
- Part of [usability](usability.md), measured over repeated use rather than one session. Hornbæk found few usability studies measure learning or retention over time [hornbaek2006].
- Not a user's ability: it belongs to the system for a given population, though users' background moderates it.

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
- **Influences** [Sustained use](sustained-use.md) (+, none): Hypothesis: people who reach proficiency quickly are less likely to give up on a system early (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
<!-- Which metrics measure this construct, and when would you choose one over another? What part of
     the construct does no current metric capture? The list is generated from metric pages'
     construct.measures. -->
<!-- generated:metrics:start -->
- [Time to Proficiency (learning curve)](../metrics/time-to-proficiency.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Usability engineering [nielsen1993], the learnability survey [grossman2009], and the review of usability measures [hornbaek2006].

## 6. Sources
- [grossman2009]
- [hornbaek2006]
- [nielsen1993]

## Open questions and review notes
- Added in the HCI and visualization stress test ([docs/stress-test-hci-vis.md](../docs/stress-test-hci-vis.md)).
- Should memorability (performance after a break) be a separate narrower construct?
