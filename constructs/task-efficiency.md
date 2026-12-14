---
id: task-efficiency
title: Task efficiency
aliases: [resource efficiency]
page_type: construct
template_version: "0.3"
fields: [hci]

broader: [task-performance, usability]
relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [iso9241-11, hornbaek2006]
---

# Task efficiency

> Resources spent (time, effort, waiting) relative to the outcome achieved.

## 1. Definition
The resources used in relation to the results achieved [iso9241-11]. Resources include the user's time, mental and physical effort, and time spent waiting for the system.

## 2. Boundaries
Efficiency is only meaningful at a given level of [task effectiveness](task-effectiveness.md): a quick but failed task is not efficient. Time is the most common resource measured, but not the only one [hornbaek2006].

## 3. Related constructs

### 3.1 Narrower constructs
The person's effort is split out as [mental workload](mental-workload.md). The system's speed ([system responsiveness](responsiveness.md)) is a system characteristic, not a narrower construct here; how much waiting adds to task time is an empirical link, recorded on metric pages.
<!-- generated:narrower:start -->
- [Mental workload](mental-workload.md)
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influenced by** [Data integrity](data-integrity.md) (+, none): Hypothesis: lost work has to be redone, which adds time and effort (further reference needed).
- **Influenced by** [Generation performance: instruction following](instruction-following.md) (+, none): Hypothesis: outputs that follow the request need fewer retries and corrections (further reference needed).
- **Influenced by** [Interaction breakdowns](interaction-breakdowns.md) (−, none): Hypothesis: each breakdown costs time to notice, diagnose and work around (further reference needed).
- **Influenced by** [Output quality: layout readability](layout-readability.md) (+, causal): In user experiments on graph drawings, fewer edge crossings improved people's performance on path and connectivity tasks (check against the paper).
- **Influenced by** [Transcription performance: accuracy](transcription-accuracy.md) (+, none): Hypothesis: fewer recognition errors mean less correction by the user (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
Time-based metrics are cheap but ignore effort; pair them with a workload measure when effort matters.
<!-- generated:metrics:start -->
- [Task Completion Time](../metrics/task-completion-time.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Standard definition [iso9241-11].

## 6. Sources
- [iso9241-11]
- [hornbaek2006]

## Open questions and review notes
- None yet.
