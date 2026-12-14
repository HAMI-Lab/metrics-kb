---
id: response-latency
title: Response Latency
aliases: [response time, latency, time to first token, TTFT, end-to-end latency]
page_type: metric
template_version: "0.5"
fields: [hci, information-retrieval, visualization, llm-evaluation, systems]

status: ai-draft
last_reviewed: null
reviewers: []

construct:
  statement: "How long the system takes to respond after the user acts."
  measures: [responsiveness]
  subject: [system]
  aspect: [responsiveness, efficiency]
  perspective: [objective]
  quantity_form: [duration]
  context: [task, time-location]
  facet_status: provisional

operationalization:
  measure_type: direct
  research_method: [logs-telemetry]
  route: [direct-reading]
  collection_mode: [offline, online]
  data_source: [system-telemetry, timing]
  unit: "milliseconds"
  range: "> 0"
  better: lower
  target_form: threshold
  diagnostic_reach: narrows
  validity_concern: {level: low, note: "Direct for system waiting time; perceived speed can differ from measured latency."}
  instruments:
    - {name: "Core Web Vitals: Largest Contentful Paint (LCP) and Interaction to Next Paint (INP)", kind: content, sources: [webvitals2024, webvitals2024], probes: "loading and input responsiveness of web pages as real visitors experience them", scale: "milliseconds at the 75th percentile of page loads", note: "Threshold targets: LCP good at 2.5 s or less, INP good at 200 ms or less; measured in the field from browsers."}

cost:
  level: low
  requires: [instrumentation of request and response events]
  automatable: true

related:
  - {metric: task-completion-time, kind: operational, note: "Latency is part of the time users spend on a task."}
  - {metric: perceived-usability-score, kind: empirical, note: "Delays plausibly lower perceived usability."}

sources: [webvitals2024, miller1968, card1983, nielsen1993, dean2013, arapakis2014, liu2014, kohavi2020, liang2022, chang2024, mohammadi2025, kapoor2025]
---

# Response Latency

> The time between a user's action and the system's response, usually reported as a median and a high percentile.

## 1. What is measured

### 1.1 Definition
The elapsed time from a user action (a click, a query, a prompt) to the system's response. For streaming AI systems, two readings are common: **time to first token (TTFT)** (when output starts appearing) and **end-to-end latency** (when the response is complete).

### 1.2 Construct: property of subject in context
The property is **responsiveness**. The subject is the **system**, including its network path. The context is the kind of request (a simple lookup vs. a long generation) and the time and place (load, network conditions, the user's device).

<!-- generated:constructs:start -->
Measures, in the [construct DAG](../constructs/index.md):

- [System responsiveness](../constructs/responsiveness.md) (under System characteristics → System performance)
<!-- generated:constructs:end -->

### 1.3 What it does not measure
It does not measure how fast the response *feels*: progress indicators and streaming change perception without changing latency. It does not measure the quality of the response; a fast wrong answer scores well. It does not include the user's own time to read or act; see [Task Completion Time](task-completion-time.md).

## 2. How it is measured

### 2.1 Direct or proxy; construct validity
**Direct** measure of system responsiveness. Validity issues come from choosing the start and end events: server-side timings miss network and rendering time, which users do experience.

### 2.2 Reliability
Individual measurements are noisy and have long tails. Distribution summaries over many requests are stable when load and conditions are controlled; they drift with load, hardware, and deployment.

### 2.3 Data collection and measurement error
Offline: benchmark runs on fixed inputs [liang2022; chang2024]. Online: telemetry from the deployed system. Client-side measurement is closer to experience but harder to collect; server-side is easy but partial. Clock differences between machines and sampling of logs introduce error.

### 2.4 Computation
Collect per-request durations and report percentiles, typically the median (p50) and a tail value (p95 or p99), not only the mean. Tail latency matters because users of large systems regularly hit the slow cases [dean2013]. For AI agents, also report latency per completed task, which includes all intermediate steps and tool calls [mohammadi2025; kapoor2025].

Variants on this page: time to first token (TTFT) and end-to-end latency for streaming responses [mohammadi2025]; server-side inference time, which leaves out the network and the client [liang2022]; and per-step and whole-run latency for agents.

### 2.5 Unit and scale
Milliseconds or seconds (ratio scale). Classic rules of thumb for interactive systems: about 0.1 s feels instantaneous, about 1 s keeps the flow of thought, and about 10 s is the limit for holding attention [miller1968; card1983; nielsen1993]. These predate AI assistants and should be treated as guidance, not thresholds.

### 2.6 Instruments
- **Core Web Vitals** [webvitals2024]: field measurements from visitors' browsers, judged at the 75th percentile of page loads. Largest Contentful Paint (LCP) is the time until the largest content element is drawn; Interaction to Next Paint (INP) is the delay from a user input to the next frame, and replaced First Input Delay in 2024. Each comes with thresholds for good and poor (check against the page for current values). The third vital, Cumulative Layout Shift, measures visual stability rather than latency and has no page yet. Read as a threshold target (D38): the share of page loads meeting it matters more than the mean.

## 3. Why it is measured

### 3.1 Use cases
- A search engine team sets a latency SLO (e.g., p95 under 200ms) and gates backend releases on it.
- An LLM chatbot product team reports time-to-first-token to decide whether to switch model providers or batch sizes for a snappier feel.
- A visualization tool team measures pan/zoom interaction latency, since prior lab studies tie this kind of delay to perceived usability.
- A data platform team compares server-side versus client-side latency to diagnose a complaint about slow dashboard loads despite healthy backend metrics.

### 3.2 Purposes
Service-level monitoring and alerting; choosing models or hardware under a quality-cost-latency trade-off [liang2022; kapoor2025]; checking that a new feature does not slow the product; A/B testing the effect of speed on user behavior [kohavi2020].

### 3.3 Assumptions
That faster is always better, which may not hold where users read a delay as care or effort, or where speed costs quality. That the user is waiting on this response (background tasks tolerate more delay). That the thresholds from command-line and web interaction carry over to conversational AI.

## 4. Who is involved

### 4.1 Measurers and cost of measuring
Engineering and infrastructure teams. Very cheap once instrumented.

### 4.2 Consumers and decisions informed
Engineers (capacity, optimization), product managers (is the product fast enough?), researchers (latency-quality trade-offs).

### 4.3 Risks: misuse, misinterpretation, gaming, Goodhart's law
Reporting the mean hides tail problems. Measuring server time only hides client and network delays. Optimizing time to first token can make the start fast while the full answer stays slow. Cutting latency by switching to a weaker model trades away quality without showing it on this metric.

## 5. Related metrics

### 5.1 Operationally related metrics
Component of [Task Completion Time](task-completion-time.md).

### 5.2 Conceptually related metrics
Complementary: perceived speed ratings, [SUS](perceived-usability-score.md).

<!-- generated:neighbours:start -->
- Sibling construct: [Accessibility Violations (automated check)](accessibility-violations.md) (Accessibility), [Task Success Rate (agent benchmark)](task-success-rate-benchmark.md) (Autonomous task completion), [Action Efficiency Relative to Humans](action-efficiency-vs-humans.md) (Autonomous task efficiency), [pass^k](pass-hat-k.md) (Consistency across runs), [Elo Rating (pairwise comparison)](elo-rating.md) (Output quality), [Judge Rating (model judge)](judge-rating.md) (Output quality), [Win Rate (pairwise comparison)](win-rate.md) (Output quality), [Performance Drop Rate (PDR)](performance-drop-rate.md) (System robustness)
<!-- generated:neighbours:end -->

### 5.3 Empirical co-movements
Trade-off with output quality metrics such as [Precision (benchmark)](precision-benchmark.md) and task success, and with compute cost [kapoor2025]. In web search, controlled experiments that added delay found reduced user engagement [arapakis2014; kohavi2020]. In exploratory visual analysis, added latency of 500 ms changed how people interacted with the data and reduced the amount of exploration [liu2014] (check the exact figures against the paper).

## 6. Sources
- [miller1968], [card1983], [nielsen1993]: response-time guidelines.
- [dean2013]: tail latency.
- [arapakis2014], [kohavi2020]: effects of latency on user behavior in web search.
- [liu2014]: effects of latency in visual analytics.
- [liang2022], [chang2024], [mohammadi2025], [kapoor2025]: efficiency and cost reporting in LLM and agent evaluation.

## Open questions and review notes
- Verify the specific figures attributed to [liu2014] and add figures from [arapakis2014].
- Should time to first token be a separate page? No: it differs only in the end point of the interval, so it stays here as a variant (D5).
