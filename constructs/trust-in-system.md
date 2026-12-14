---
id: trust-in-system
title: Trust in the system
aliases: [trust in automation, trust in AI]
page_type: construct
template_version: "0.3"
fields: [hci, human-factors, xai]

broader: [task-characteristics]
relations:
  - {type: influences, target: reliance, sign: positive, evidence: theoretical, note: "Trust shapes reliance but does not determine it; workload, time pressure and alternatives also matter.", sources: [lee2004]}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [lee2004, jian2000]
---

# Trust in the system

> How much a person is willing to depend on a particular system.

## 1. Definition
An attitude: the person's willingness to rely on a system in a situation of uncertainty [lee2004].

## 2. Boundaries
Differs from [trustworthiness](trustworthiness.md), a property of the system and its outputs: a trust questionnaire measures how trustworthy people perceive the system to be. Differs from [reliance](reliance.md), which is what the person does. Trust shapes reliance but does not determine it [lee2004]. A general propensity to trust automation, independent of any system, would be a user characteristic.

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influences** [Reliance on AI](reliance.md) (+, theoretical): Trust shapes reliance but does not determine it; workload, time pressure and alternatives also matter. [lee2004]
- **Influenced by** [Output quality: safety](safety.md) (+, none): Hypothesis: harmful outputs, especially when they become public, lower people's trust in the system (further reference needed).
- **Moderated by** [Literacy: AI literacy](ai-literacy.md), on the link from here to [Reliance on AI](reliance.md) (none): Hypothesis: people who understand what AI systems can and cannot do turn trust into reliance more selectively (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
<!-- generated:metrics:start -->
- [Trust Score (questionnaire)](../metrics/trust-score.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Human factors research on automation [lee2004; jian2000].

## 6. Sources
- [lee2004]: trust and appropriate reliance.
- [jian2000]: a trust scale.

## Open questions and review notes
- Add propensity to trust automation under user characteristics?
