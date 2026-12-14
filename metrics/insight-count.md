---
id: insight-count
title: Insight Count (insight-based evaluation)
aliases: [insight-based evaluation, number of insights, insight score, insight depth]
page_type: metric
template_version: "0.5"
fields: [visualization, hci]

status: ai-draft
last_reviewed: null
reviewers: []

construct:
  statement: "How many observations about the data, and of what depth and correctness, people make while exploring it with a system."
  measures: [insight-generation]
  subject: [user-system-team]
  aspect: [effectiveness]
  perspective: [objective]
  quantity_form: [count, rating-score]
  context: [task, session]
  facet_status: provisional

operationalization:
  measure_type: mixed
  research_method: [task-study, observation-think-aloud]
  route: [qualitative-coding]
  collection_mode: [in-lab, field]
  data_source: [observation]
  unit: "insights per session; optional depth and correctness ratings"
  range: "0 up"
  better: higher
  target_form: graded
  diagnostic_reach: narrows
  validity_concern: {level: moderate, note: "Depends on coders' definition of an insight and on how talkative participants are; counts alone miss depth."}
  instruments: []

cost:
  level: high
  requires: ["participants", "domain experts to code insights", "recordings or notes of open-ended sessions"]
  automatable: false

related:
  - {metric: decision-accuracy-with-ai, kind: conceptual, note: "Correctness when the task has a right answer; insight counts are for open-ended exploration."}
  - {metric: task-success-rate-user, kind: conceptual, note: "Benchmark-task success; insight-based results can agree or disagree with it."}

sources: [saraiya2005, north2006, lam2012]
---

# Insight Count (insight-based evaluation)

> The number, depth and correctness of the findings people report while exploring data with a visualization.

## 1. What is measured

### 1.1 Definition
People explore a data set with a visualization tool, with no fixed questions, and say what they notice (think-aloud or notes). Coders, usually with domain experts, split the record into individual insights, and count them; they often also rate each insight's depth, correctness and domain value, and note the time to each insight [saraiya2005].

### 1.2 Construct: property of subject in context
The property is insight generation. The subject is the person working with the tool. The context is an open-ended exploration session on a given data set.

<!-- generated:constructs:start -->
Measures, in the [construct DAG](../constructs/index.md):

- [Task effectiveness: insight generation](../constructs/insight-generation.md) (under Task characteristics → Task performance → Task effectiveness; Task characteristics → Usability → Task effectiveness)
<!-- generated:constructs:end -->

### 1.3 What it does not measure
Not performance on predefined tasks, not long-term understanding, and not whether the insights lead to decisions.

## 2. How it is measured

### 2.1 Direct or proxy; construct validity
**Mixed.** Direct for the insights people voice; a proxy for insight generation as a whole, since people do not voice everything and coders' rules shape what counts.

**Using a proxy with a known gap.** The number can support comparing tools on the same data with the same coding scheme and coders, especially with depth and correctness ratings beside the count. It cannot compare studies with different coding schemes, and a raw count rewards many shallow remarks [north2006]. Before relying on it, fix the coding scheme in advance, report agreement between two coders on a sample, and report depth and correctness, not just the count.

### 2.2 Reliability
Depends on inter-coder agreement on segmenting and rating insights; report it (see [qualitative coding](../strategies/qualitative-coding.md)). Individual differences between participants are large.

### 2.3 Data collection and measurement error
In the lab or field, with think-aloud or written notes, typically 30-90 minute sessions. Thinking aloud and talkativeness affect counts.

### 2.4 Computation
Per session: number of distinct insights; optionally the sum or mean of depth ratings (for example 1-5), the share rated correct, the time to the first insight, and insights per domain category [saraiya2005]. Compare conditions per participant or with mixed models.

### 2.5 Unit and scale
Counts (ratio); depth ratings are ordinal.

### 2.6 Instruments
None listed. A coding scheme and the data set together form the instrument for a study; few are reused across studies.

## 3. Why it is measured

### 3.1 Use cases
- A bioinformatics group compares two microarray visualization tools by the insights biologists report in a session [saraiya2005].
- A business intelligence vendor checks whether a new automatic-insights panel leads analysts to more correct findings, or just more findings.
- A visual analytics team in a newsroom compares exploratory tools for reporters looking for stories in public data.

### 3.2 Purposes
Evaluating exploratory tools where benchmark tasks would miss the point; complementing task-based studies.

### 3.3 Assumptions
Voiced findings reflect what people learned; coders can judge depth and correctness, which usually needs domain expertise.

## 4. Who is involved

### 4.1 Measurers and cost of measuring
Researchers with domain experts; high cost per participant (session plus coding).

### 4.2 Consumers and decisions informed
Tool designers. A low count narrows the search when insights are tagged with the view or feature that produced them; otherwise it only signals.

### 4.3 Risks: misuse, misinterpretation, gaming, Goodhart's law
Counting rewards shallow observations; tools that surface many automatic "insights" can raise counts without raising understanding.

## 5. Related metrics

### 5.1 Operationally related metrics
None.

### 5.2 Conceptually related metrics
[Task Success Rate (user on task)](task-success-rate-user.md) and [Decision Accuracy with AI](decision-accuracy-with-ai.md) measure effectiveness when the task has a right answer.

<!-- generated:neighbours:start -->
- Broader construct: [Task Success Rate (user on task)](task-success-rate-user.md) (Task effectiveness), [User Error Rate](user-error-rate.md) (Task effectiveness)
- Sibling construct: [Decision Accuracy with AI Assistance](decision-accuracy-with-ai.md) (Task effectiveness: decision correctness), [Precision (user on task)](precision-user-task.md) (Task effectiveness: situational relevance)
<!-- generated:neighbours:end -->

### 5.3 Empirical co-movements
Insight-based and benchmark-task results for the same tools can agree or disagree (check against [north2006]).

## 6. Sources
- [saraiya2005]: the insight-based method.
- [north2006]: the case for measuring insight.
- [lam2012]: the visual data analysis and reasoning scenario.

## Open questions and review notes
- Added in the HCI and visualization stress test ([docs/stress-test-hci-vis.md](../docs/stress-test-hci-vis.md)).
- LLM-generated "insights" in visual analytics tools: is their correctness a system-level metric under output quality?
