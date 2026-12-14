---
id: user-error-rate
title: User Error Rate
aliases: [error rate (usability), errors per task, number of errors, slips and mistakes]
page_type: metric
template_version: "0.5"
fields: [hci]

status: ai-draft
last_reviewed: null
reviewers: []

construct:
  statement: "How often people make errors while doing tasks with a system."
  measures: [task-effectiveness]
  subject: [user-system-team]
  aspect: [effectiveness]
  perspective: [objective]
  quantity_form: [count, rate, proportion]
  context: [task]
  facet_status: provisional

operationalization:
  measure_type: direct
  research_method: [task-study, observation-think-aloud, logs-telemetry]
  route: [direct-reading, qualitative-coding]
  collection_mode: [in-lab, field, online]
  data_source: [observation, interaction-logs]
  unit: "errors per task, or share of tasks with at least one error"
  range: "0 up; 0-1 as a share"
  better: lower
  target_form: graded
  diagnostic_reach: narrows
  validity_concern: {level: moderate, note: "What counts as an error must be defined per task; recovered slips and harmful mistakes are often counted alike."}
  instruments: []

cost:
  level: medium
  requires: ["participants", "an error definition for each task", "observers or instrumented logs"]
  automatable: false

related:
  - {metric: task-success-rate-user, kind: conceptual, note: "Errors can be recovered from; success counts only the end state."}
  - {metric: task-completion-time, kind: empirical, note: "Errors and their recovery add time."}

sources: [hornbaek2006, hornbaek2007, nielsen1993, sauro2016]
---

# User Error Rate

> How many errors people make doing a task with a system, per task or per attempt.

## 1. What is measured

### 1.1 Definition
In a task study or from logs, each action that departs from a correct path to the goal is counted as an error: a wrong menu, a wrong entry, an action undone. The rate is errors per task (or per opportunity), or the share of tasks with at least one error. It is one of the most common effectiveness measures in usability studies [hornbaek2006; sauro2016].

### 1.2 Construct: property of subject in context
The property is task effectiveness, seen through the errors on the way. The subject is the person working with the system. The context is a defined task.

<!-- generated:constructs:start -->
Measures, in the [construct DAG](../constructs/index.md):

- [Task effectiveness](../constructs/task-effectiveness.md) (under Task characteristics → Task performance; Task characteristics → Usability)
<!-- generated:constructs:end -->

### 1.3 What it does not measure
Not whether the task finally succeeded, and not system defects: an error is a person's action, though a design flaw often causes it. A system failure is a defect (see [functional suitability](../constructs/functional-suitability.md)).

## 2. How it is measured

### 2.1 Direct or proxy; construct validity
**Direct** for errors as defined for the task.

**Using a proxy with a known gap.** Counts can support comparing designs on the same tasks with the same error definitions. They cannot compare tasks with different numbers of opportunities for error, and they mix harmless slips with costly mistakes. Before relying on the number, classify errors by severity and by whether they were recovered, and record where each happened.

### 2.2 Reliability
Depends on observers agreeing on what counts as an error; check agreement on a sample of sessions.

### 2.3 Data collection and measurement error
Observation, video coding, or logs of undo, back and error messages. Logs miss errors people never notice; observers miss fast corrections.

### 2.4 Computation
Errors per task; errors per opportunity (when the number of opportunities is known); share of tasks with one or more errors. Report by error type and severity.

### 2.5 Unit and scale
Counts and rates (ratio); shares 0-1. Lower is better.

### 2.6 Instruments
None listed.

## 3. Why it is measured

### 3.1 Use cases
- A hospital compares two medication-ordering screens by wrong-dose entries in a simulated ordering task.
- A tax-filing site finds which form fields cause most entry errors before the filing season.
- An airline check-in kiosk team counts wrong selections and backtracks per passenger before and after a redesign.

### 3.2 Purposes
Finding and fixing error-prone parts of a design; comparing designs; safety-critical evaluation.

### 3.3 Assumptions
There is a known correct path, or at least a known correct outcome for each step.

## 4. Who is involved

### 4.1 Measurers and cost of measuring
Usability researchers; medium cost (participants and coding).

### 4.2 Consumers and decisions informed
Designers and developers. Errors recorded with the screen and action where they happened narrow the search to a control or step.

### 4.3 Risks: misuse, misinterpretation, gaming, Goodhart's law
Designs that hide errors (no feedback) can lower the count while harm grows.

## 5. Related metrics

### 5.1 Operationally related metrics
None.

### 5.2 Conceptually related metrics
[Task Success Rate (user on task)](task-success-rate-user.md).

<!-- generated:neighbours:start -->
- Same construct: [Task Success Rate (user on task)](task-success-rate-user.md) (Task effectiveness)
- Narrower construct: [Decision Accuracy with AI Assistance](decision-accuracy-with-ai.md) (Task effectiveness: decision correctness), [Insight Count (insight-based evaluation)](insight-count.md) (Task effectiveness: insight generation), [Precision (user on task)](precision-user-task.md) (Task effectiveness: situational relevance)
- Sibling construct: [Task Completion Time](task-completion-time.md) (Task efficiency), [Time to Proficiency (learning curve)](time-to-proficiency.md) (Usability: learnability), [Perceived Usability Score (questionnaire)](perceived-usability-score.md) (Usability: perceived usability)
<!-- generated:neighbours:end -->

### 5.3 Empirical co-movements
Hornbæk and Law report that efficiency, effectiveness and satisfaction measures correlate only modestly (check against [hornbaek2007]).

## 6. Sources
- [hornbaek2006]: errors among the usability measures in use.
- [nielsen1993]: errors as a usability attribute.
- [sauro2016]: computing and reporting error rates.

## Open questions and review notes
- Added in the HCI and visualization stress test ([docs/stress-test-hci-vis.md](../docs/stress-test-hci-vis.md)).
