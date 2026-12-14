---
id: accessibility-violations
title: Accessibility Violations (automated check)
aliases: [accessibility conformance, WCAG violations, axe-core, Lighthouse accessibility score, a11y audit]
page_type: metric
template_version: "0.5"
fields: [hci, web]

status: ai-draft
last_reviewed: null
reviewers: []

construct:
  statement: "Whether a system's interface meets accessibility guidelines, counted as violations found by automated rules."
  measures: [accessibility]
  subject: [system]
  aspect: [ease-of-use]
  perspective: [objective]
  quantity_form: [count]
  context: [system-specific]
  facet_status: provisional

operationalization:
  measure_type: proxy
  research_method: [benchmark]
  route: [direct-reading]
  collection_mode: [offline]
  data_source: ["other: the rendered interface (DOM and styles)"]
  unit: "violations by rule and severity, per page or screen"
  range: "0 up"
  better: lower
  target_form: invariant
  diagnostic_reach: localizes
  validity_concern: {level: high, note: "Automated rules catch only part of the guidelines; zero violations does not mean disabled people can use the system."}
  instruments:
    - {name: "axe-core rule set", kind: scorer, probes: "WCAG success criteria that can be checked from the page's markup and styles", scale: "violations per rule, with impact level", note: "Open-source rule engine; used by many test tools."}
    - {name: "Lighthouse accessibility audit", kind: scorer, probes: "a subset of axe-core rules", scale: "weighted score 0-100 and failing audits", note: "Score weights audits; the list of failing audits is more useful than the score."}

cost:
  level: low
  requires: ["the rendered pages or screens", "a test runner"]
  automatable: true

related:
  - {metric: task-success-rate-user, kind: conceptual, note: "Task success of disabled users is the outcome conformance is meant to support."}

sources: [wcag22]
---

# Accessibility Violations (automated check)

> The number of accessibility guideline violations an automated checker finds in an interface, by rule and severity.

## 1. What is measured

### 1.1 Definition
An automated rule engine runs over each rendered page or screen and reports where it breaks a rule derived from accessibility guidelines such as WCAG [wcag22]: an image without a text alternative, text with too little contrast, a form field without a label, a control that cannot be reached by keyboard. Each violation names the element and the rule.

### 1.2 Construct: property of subject in context
The property is accessibility, as conformance to guidelines. The subject is the system's interface. The context is the set of pages or screens checked.

<!-- generated:constructs:start -->
Measures, in the [construct DAG](../constructs/index.md):

- [Accessibility](../constructs/accessibility.md) (under System characteristics → System performance)
<!-- generated:constructs:end -->

### 1.3 What it does not measure
Not whether disabled people can complete tasks, and not the many guidelines that need human judgment (meaningful alternative text, logical reading order, understandable content).

## 2. How it is measured

### 2.1 Direct or proxy; construct validity
**Proxy** for accessibility.

**Using a proxy with a known gap.** Violations are defects: each one names an element to fix, so the count supports a zero-violation gate in continuous integration. The number cannot show that a system is accessible: automated rules cover only part of the success criteria, and passing them says nothing about tasks with screen readers or other assistive technology. Before claiming accessibility, add expert inspection against the full guidelines and task tests with disabled users.

### 2.2 Reliability
Deterministic for a given page state and rule set version; dynamic content and states not visited are not checked.

### 2.3 Data collection and measurement error
Run in end-to-end tests or in the browser on each page and state. Coverage of states (menus open, dialogs, errors) decides what is checked.

### 2.4 Computation
Count violations by rule and impact (critical, serious, moderate, minor) per page; report pages with any critical or serious violation. As an invariant, the target is zero violations of the rules the team adopts, at the conformance level it targets (for example WCAG AA).

### 2.5 Unit and scale
Counts (ratio). Lighthouse's 0-100 score is a weighted index and is not a count.

### 2.6 Instruments
**Rule sets (scorers, D39).** The rule set decides what counts as a violation, so changing it changes the number:
- **axe-core**: an open-source rule engine mapping rules to WCAG success criteria; reports each violation with its element and impact.
- **Lighthouse accessibility audit**: runs a subset of axe-core rules and reports a weighted score; read the failing audits, not the score.

## 3. Why it is measured

### 3.1 Use cases
- A government benefits portal blocks releases with any serious axe-core violation on its application forms.
- A data visualization library checks that its charts expose labels and keyboard focus to screen readers.
- A university checks its course pages before a legal accessibility deadline.

### 3.2 Purposes
Release gates; regression testing; legal and procurement conformance.

### 3.3 Assumptions
The adopted rules reflect real barriers for the users concerned.

## 4. Who is involved

### 4.1 Measurers and cost of measuring
Developers and QA engineers; low cost once tests run the checker.

### 4.2 Consumers and decisions informed
Developers fix each violation at the element named (localizes). Product owners decide the conformance level and whether to add human audits.

### 4.3 Risks: misuse, misinterpretation, gaming, Goodhart's law
Zero automated violations is read as "accessible". Workarounds that silence a rule (empty alternative text on informative images) pass the check and hurt users.

## 5. Related metrics

### 5.1 Operationally related metrics
None.

### 5.2 Conceptually related metrics
None yet on the wiki for task tests with disabled users.

<!-- generated:neighbours:start -->
- Sibling construct: [Task Success Rate (agent benchmark)](task-success-rate-benchmark.md) (Autonomous task completion), [Action Efficiency Relative to Humans](action-efficiency-vs-humans.md) (Autonomous task efficiency), [pass^k](pass-hat-k.md) (Consistency across runs), [Elo Rating (pairwise comparison)](elo-rating.md) (Output quality), [Judge Rating (model judge)](judge-rating.md) (Output quality), [Win Rate (pairwise comparison)](win-rate.md) (Output quality), [Response Latency](response-latency.md) (System responsiveness), [Performance Drop Rate (PDR)](performance-drop-rate.md) (System robustness)
<!-- generated:neighbours:end -->

### 5.3 Empirical co-movements
None recorded.

## 6. Sources
- [wcag22]: the guidelines the rules are derived from.

## Open questions and review notes
- Added in the HCI and visualization stress test ([docs/stress-test-hci-vis.md](../docs/stress-test-hci-vis.md)).
- Citations for axe-core and Lighthouse are their documentation; not yet in the bibliography.
