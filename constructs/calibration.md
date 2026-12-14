---
id: calibration
title: "Classification performance: calibration"
aliases: [confidence calibration]
page_type: construct
template_version: "0.3"
fields: [machine-learning, llm-evaluation]

broader: [classification-performance]
relations:
  - {type: enables, target: appropriate-reliance, evidence: none, note: "Hypothesis: people and downstream steps can use confidence to decide when to rely or defer only if the confidence can be taken at face value (further reference needed)."}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [guo2017, liang2022, brier1950]
---

# Classification performance: calibration

> Whether a model's stated confidence matches how often it is right.

## 1. Definition
A model is calibrated when, among predictions made with confidence *p*, about a share *p* are correct [guo2017]. More calibration means its confidence can be taken at face value, for example to decide when to defer to a person.

## 2. Boundaries
Distinct from [accuracy](classification-accuracy.md): a model can be accurate but overconfident, or poorly accurate but honest about it. It applies to any model or system that outputs a probability or confidence, including language models answering questions [liang2022].

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Enables** [Reliance on AI: appropriateness](appropriate-reliance.md) (none): Hypothesis: people and downstream steps can use confidence to decide when to rely or defer only if the confidence can be taken at face value (further reference needed).
- **Moderated by** [Literacy: numeracy](numeracy.md), on the link from here to [Reliance on AI: appropriateness](appropriate-reliance.md) (none): Hypothesis: people who handle probabilities poorly may not use well-calibrated confidence to decide when to rely (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
Expected calibration error summarizes the gap over confidence bins; the Brier score [brier1950] mixes calibration with accuracy.
<!-- generated:metrics:start -->
- [Expected Calibration Error (ECE)](../metrics/expected-calibration-error.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Probability forecasting [brier1950] and machine learning [guo2017].

## 6. Sources
- [guo2017]: calibration of modern neural networks.
- [liang2022]: calibration in language-model evaluation.
- [brier1950]: the Brier score.

## Open questions and review notes
- Is calibration a classification property only, or should it sit directly under system performance for anything that outputs confidence?
