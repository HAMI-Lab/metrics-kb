---
id: accessibility
title: Accessibility
aliases: [accessibility conformance, a11y]
page_type: construct
template_version: "0.3"
fields: [hci, web]

broader: [system-performance]

relations:
  - {type: enables, target: usability, evidence: theoretical, note: "For people with disabilities, a barrier such as an unlabelled control or missing captions can make a task impossible, whatever the rest of the design.", sources: [wcag22]}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [wcag22, iso25010]
---

# Accessibility

> Whether people with the widest range of abilities can perceive, operate and understand the system.

## 1. Definition
The degree to which a system can be used by people with disabilities and in limiting conditions: content can be perceived (text alternatives, captions, contrast), operated (keyboard access, enough time), understood, and read by assistive technology [wcag22]. Conformance to guidelines such as WCAG is the usual operationalization, checked by automated tools, expert inspection or tests with disabled users.

## 2. Boundaries
- **Conformance is not access.** Passing automated checks does not show that disabled people can complete tasks; task studies with them measure [task effectiveness](task-effectiveness.md) for those users.
- It sits under system performance because the checks judge the system; the outcome for people sits under task characteristics. ISO 25010 groups accessibility with interaction capability (check against [iso25010]).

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
- **Enables** [Usability](usability.md) (theoretical): For people with disabilities, a barrier such as an unlabelled control or missing captions can make a task impossible, whatever the rest of the design. [wcag22]
<!-- generated:relations:end -->

## 4. Metrics
<!-- Which metrics measure this construct, and when would you choose one over another? What part of
     the construct does no current metric capture? The list is generated from metric pages'
     construct.measures. -->
<!-- generated:metrics:start -->
- [Accessibility Violations (automated check)](../metrics/accessibility-violations.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Web accessibility guidelines [wcag22] and the product quality model [iso25010].

## 6. Sources
- [wcag22]
- [iso25010]

## Open questions and review notes
- Added in the HCI and visualization stress test ([docs/stress-test-hci-vis.md](../docs/stress-test-hci-vis.md)).
- Should conformance and access with assistive technology be separate constructs?
