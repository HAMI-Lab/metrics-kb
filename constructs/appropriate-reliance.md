---
id: appropriate-reliance
title: "Reliance on AI: appropriateness"
aliases: [calibrated reliance, over-reliance, under-reliance]
page_type: construct
template_version: "0.3"
fields: [hci, xai]

broader: [reliance]
relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [schemmer2023, cabitza2023]
---

# Reliance on AI: appropriateness

> Whether people follow the system when it is right and override it when it is wrong.

## 1. Definition
Reliance is appropriate when a person accepts correct advice and rejects incorrect advice. Over-reliance is following wrong advice; under-reliance is rejecting right advice [schemmer2023; cabitza2023].

## 2. Boundaries
It needs the right answer for each case, so it can be judged only where ground truth exists.

## 3. Related constructs

### 3.1 Narrower constructs
Over-reliance and under-reliance are its two failure modes, each with its own rate.
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influenced by** [Explanation understanding](explanation-understanding.md) (+, none): Hypothesis: people who can predict when the model errs can reject its wrong advice (further reference needed).
- **Enabled by** [Classification performance: calibration](calibration.md) (none): Hypothesis: people and downstream steps can use confidence to decide when to rely or defer only if the confidence can be taken at face value (further reference needed).
- **Enabled by** [Generation performance: groundedness](groundedness.md) (none): Hypothesis: answers traced to sources let people check claims before acting on them (further reference needed).
- **Moderated by** [Literacy: numeracy](numeracy.md), on the link from [Classification performance: calibration](calibration.md) to here (none): Hypothesis: people who handle probabilities poorly may not use well-calibrated confidence to decide when to rely (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
<!-- generated:metrics:start -->
- [Over-reliance Rate](../metrics/over-reliance-rate.md)
- [Under-reliance Rate](../metrics/under-reliance-rate.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Human-AI decision research [schemmer2023; cabitza2023].

## 6. Sources
- [schemmer2023]: appropriateness of reliance.
- [cabitza2023]: beneficial and detrimental reliance.

## Open questions and review notes
- None yet.
