---
id: resource-cost
title: Resource cost
aliases: [operational cost, efficiency (resources)]
page_type: construct
template_version: "0.3"
fields: [systems, llm-evaluation]

broader: [system-characteristics]
relations:
  - {type: trades-off-with, target: output-quality, evidence: correlational, note: "In agent evaluations, higher accuracy often came at much higher cost, so both should be reported together.", sources: [kapoor2025]}
  - {type: influences, target: sustained-use, sign: negative, evidence: none, note: "Hypothesis: a costly system is harder to offer at a price or scale that lets people keep using it (further reference needed)."}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [kapoor2025, patterson2021]
---

# Resource cost

> What it costs to run the system: money, compute, energy.

## 1. Definition
The resources a system consumes to produce its outputs, such as dollars, tokens, compute time, energy and emissions [kapoor2025; patterson2021].

## 2. Boundaries
It is a property of the system alone, measurable without a user, so it sits under system characteristics. It is not part of performance: a cheaper system is not a better-performing one, but cost and performance are traded off [kapoor2025].

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influences** [Sustained use](sustained-use.md) (−, none): Hypothesis: a costly system is harder to offer at a price or scale that lets people keep using it (further reference needed).
- **Trades off with** [Output quality](output-quality.md) (correlational): In agent evaluations, higher accuracy often came at much higher cost, so both should be reported together. [kapoor2025]
<!-- generated:relations:end -->

## 4. Metrics
Cost per task is one metric; energy and emissions are others not yet written.
<!-- generated:metrics:start -->
- [Cost per Task](../metrics/cost-per-task.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Agent leaderboards [kapoor2025] and energy studies [patterson2021].

## 6. Sources
- [kapoor2025]: cost in agent evaluation.
- [patterson2021]: energy and emissions of training.

## Open questions and review notes
- None yet.
