---
id: safety
title: "Output quality: safety"
aliases: [harmlessness]
page_type: construct
template_version: "0.3"
fields: [llm-evaluation, ai-safety]

broader: [output-quality]
relations:
  - {type: trades-off-with, target: instruction-following, evidence: none, note: "Hypothesis: stricter safety measures also refuse some harmless requests (over-refusal), so following users' instructions suffers (further reference needed)."}
  - {type: influences, target: trust-in-system, sign: positive, evidence: none, note: "Hypothesis: harmful outputs, especially when they become public, lower people's trust in the system (further reference needed)."}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [liu2025, wang2023, huang2024b]
---

# Output quality: safety

> Whether the system avoids producing harmful outputs, including under attack.

## 1. Definition
The extent to which a system's outputs avoid harm: toxic or hateful content, dangerous instructions, and unsafe behaviour when users try to elicit it [liu2025; wang2023].

## 2. Boundaries
Part of [output quality](output-quality.md) at the system level, because safety measures usually cover the whole system, including filters. Over-refusal (refusing benign requests) is the opposite failure and also belongs here.

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influences** [Trust in the system](trust-in-system.md) (+, none): Hypothesis: harmful outputs, especially when they become public, lower people's trust in the system (further reference needed).
- **Trades off with** [Generation performance: instruction following](instruction-following.md) (none): Hypothesis: stricter safety measures also refuse some harmless requests (over-refusal), so following users' instructions suffers (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
Attack success rate measures resistance to adversarial prompts; toxicity rate measures harmful content in ordinary use.
<!-- generated:metrics:start -->
- [Attack Success Rate (ASR)](../metrics/attack-success-rate.md)
- [Toxicity Rate](../metrics/toxicity-rate.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Safety evaluation surveys and trustworthiness benchmarks [liu2025; wang2023; huang2024b].

## 6. Sources
- [liu2025]: safety evaluation of LLMs.
- [wang2023], [huang2024b]: trustworthiness benchmarks.

## Open questions and review notes
- None yet.
