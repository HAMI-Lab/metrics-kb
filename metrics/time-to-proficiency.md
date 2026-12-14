---
id: time-to-proficiency
title: Time to Proficiency (learning curve)
aliases: [learning curve, learnability, trials to criterion, time to learn, initial and extended learnability]
page_type: metric
template_version: "0.5"
fields: [hci]

status: ai-draft
last_reviewed: null
reviewers: []

construct:
  statement: "How much practice people need with a system before they perform a task at a set level."
  measures: [learnability]
  subject: [user-system-team]
  aspect: [ease-of-use]
  perspective: [objective]
  quantity_form: [duration, count]
  context: [task, longitudinal]
  facet_status: provisional

operationalization:
  measure_type: mixed
  research_method: [task-study, logs-telemetry]
  route: [direct-reading, statistical-modeling]
  collection_mode: [in-lab, field]
  data_source: [timing, interaction-logs]
  unit: "trials, sessions or hours to reach the criterion; or the slope of a learning curve"
  range: "0 up"
  better: lower
  target_form: threshold
  diagnostic_reach: narrows
  validity_concern: {level: moderate, note: "The criterion (what counts as proficient) is a choice, and prior experience with similar tools changes the result."}
  instruments: []

cost:
  level: high
  requires: ["participants over several sessions", "a fixed performance criterion"]
  automatable: false

related:
  - {metric: task-completion-time, kind: operational, note: "Learning curves are usually task time (or errors) plotted over repeated trials."}
  - {metric: user-error-rate, kind: operational, note: "Errors over trials are the other common learning curve."}

sources: [grossman2009, nielsen1993, hornbaek2006]
---

# Time to Proficiency (learning curve)

> How many trials, sessions or hours people need with a system before they reach a set level of performance.

## 1. What is measured

### 1.1 Definition
People new to a system do the same kinds of task repeatedly, and their time or errors are recorded on each trial. The metric is the practice needed to reach a criterion (for example task time within 20% of experts), or the rate of improvement fitted to the learning curve. Grossman et al. distinguish initial learnability (first-use performance) from extended learnability (improvement with practice) [grossman2009].

### 1.2 Construct: property of subject in context
The property is learnability. The subject is a person learning the system. The context is repeated use over trials or sessions.

<!-- generated:constructs:start -->
Measures, in the [construct DAG](../constructs/index.md):

- [Usability: learnability](../constructs/learnability.md) (under Task characteristics → Usability)
<!-- generated:constructs:end -->

### 1.3 What it does not measure
Not experts' performance, not retention after a break (memorability), and not the learner's general ability.

## 2. How it is measured

### 2.1 Direct or proxy; construct validity
**Mixed.** Direct for the practice needed to meet the stated criterion; a proxy for learnability in general, which depends on the criterion and the tasks.

**Using a proxy with a known gap.** The number supports comparing onboarding designs or versions on the same tasks with the same criterion. It cannot compare systems whose tasks differ, and it is confounded by experience with similar tools. Before relying on it, record participants' prior experience, fix the criterion before the study, and report the whole learning curve.

### 2.2 Reliability
Individual learning curves are noisy; fitted curves (for example a power law of practice) are more stable than a single crossing point.

### 2.3 Data collection and measurement error
Several sessions in the lab, or logs of real new users over weeks. Dropout and differing task mixes in the field add error.

### 2.4 Computation
Trials (or time) until performance meets the criterion on k consecutive trials; or the fitted improvement rate of time per trial; or first-trial performance for initial learnability.

### 2.5 Unit and scale
Trials, sessions or hours (ratio). Lower is better.

### 2.6 Instruments
None listed.

## 3. Why it is measured

### 3.1 Use cases
- A CAD vendor compares how many sessions new users need with two onboarding designs before they draw a standard part in a target time.
- A call centre estimates training time for a new ticketing system from the learning curves of a pilot group.
- A photo-editing app compares how many tutorial sessions new users need before they retouch a portrait in a target time.

### 3.2 Purposes
Onboarding and training design; estimating training cost; comparing versions for new users.

### 3.3 Assumptions
Performance improves with practice toward a plateau; the criterion is meaningful for the job.

## 4. Who is involved

### 4.1 Measurers and cost of measuring
Usability researchers and training teams; high cost (repeated sessions).

### 4.2 Consumers and decisions informed
Designers, trainers and managers. Learning curves per task narrow the problem to the tasks that are slow to learn.

### 4.3 Risks: misuse, misinterpretation, gaming, Goodhart's law
A lenient criterion makes any system look learnable. Testing only with people who know similar tools hides problems for real newcomers.

## 5. Related metrics

### 5.1 Operationally related metrics
[Task Completion Time](task-completion-time.md) and [User Error Rate](user-error-rate.md) over trials.

### 5.2 Conceptually related metrics
None.

<!-- generated:neighbours:start -->
- Sibling construct: [Task Success Rate (user on task)](task-success-rate-user.md) (Task effectiveness), [User Error Rate](user-error-rate.md) (Task effectiveness), [Task Completion Time](task-completion-time.md) (Task efficiency), [Perceived Usability Score (questionnaire)](perceived-usability-score.md) (Usability: perceived usability)
<!-- generated:neighbours:end -->

### 5.3 Empirical co-movements
None recorded.

## 6. Sources
- [grossman2009]: learnability definitions and metrics.
- [nielsen1993]: learnability as a usability attribute.
- [hornbaek2006]: few studies measure learning over time.

## Open questions and review notes
- Added in the HCI and visualization stress test ([docs/stress-test-hci-vis.md](../docs/stress-test-hci-vis.md)).
