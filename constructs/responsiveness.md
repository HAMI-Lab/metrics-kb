---
id: responsiveness
title: System responsiveness
aliases: [system speed, latency]
page_type: construct
template_version: "0.3"
fields: [hci, information-retrieval, visualization]

broader: [system-performance]
relations:
  - {type: influences, target: usability, sign: positive, evidence: causal, note: "Added interactive latency changed how people explored data in a controlled visual analytics study.", sources: [liu2014]}
  - {type: influences, target: sustained-use, sign: positive, evidence: causal, note: "Online experiments in web search found that added latency reduced engagement; whether this carries over to AI assistants, where users expect slower answers, is untested.", sources: [arapakis2014, kohavi2020]}
  - {type: trades-off-with, target: output-quality, evidence: none, note: "Hypothesis: larger models and more reasoning steps tend to improve outputs and also slow responses (further reference needed)."}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [liu2014, arapakis2014, kohavi2020]
---

# System responsiveness

> How quickly the system reacts to a person's input.

## 1. Definition
The speed with which a system responds to user actions.

## 2. Boundaries
It is a property of the system, measurable without a user pursuing a goal, so it sits under [system characteristics](system-characteristics.md). Waiting time is one part of task time; how much it affects [task efficiency](task-efficiency.md) is an empirical question.

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influences** [Usability](usability.md) (+, causal): Added interactive latency changed how people explored data in a controlled visual analytics study. [liu2014]
- **Influences** [Sustained use](sustained-use.md) (+, causal): Online experiments in web search found that added latency reduced engagement; whether this carries over to AI assistants, where users expect slower answers, is untested. [arapakis2014; kohavi2020]
- **Trades off with** [Output quality](output-quality.md) (none): Hypothesis: larger models and more reasoning steps tend to improve outputs and also slow responses (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
Response latency is the direct metric; perceived speed ratings are a complement.
<!-- generated:metrics:start -->
- [Response Latency](../metrics/response-latency.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Systems and HCI practice.

## 6. Sources
- None yet.

## Open questions and review notes
- Should perceived speed be its own narrower construct?
