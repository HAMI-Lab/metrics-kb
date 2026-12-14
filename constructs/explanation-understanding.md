---
id: explanation-understanding
title: Explanation understanding
aliases: [explanation comprehension, mental model of the AI]
page_type: construct
template_version: "0.3"
fields: [xai, hci]

broader: [task-characteristics]
relations:
  - {type: influences, target: appropriate-reliance, sign: positive, evidence: none, note: "Hypothesis: people who can predict when the model errs can reject its wrong advice (further reference needed)."}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [doshivelez2017, kim2024, hase2020]
---

# Explanation understanding

> Whether people understand how the system behaves after seeing its explanations.

## 1. Definition
The accuracy of a person's understanding of a model, shown for example by whether they can predict what it will output [doshivelez2017; hase2020].

## 2. Boundaries
Differs from [explanation faithfulness](explanation-faithfulness.md), which is judged without people. Self-reported understanding and satisfaction with explanations are related but subjective [kim2024].

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influences** [Reliance on AI: appropriateness](appropriate-reliance.md) (+, none): Hypothesis: people who can predict when the model errs can reject its wrong advice (further reference needed).
- **Enabled by** [Explanation performance: faithfulness](explanation-faithfulness.md) (none): Hypothesis: an explanation that misstates what the model relies on can only teach a wrong picture of the model (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
<!-- generated:metrics:start -->
- [Forward-Prediction Accuracy](../metrics/forward-prediction-accuracy.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Human-grounded evaluation of interpretability [doshivelez2017; kim2024].

## 6. Sources
- [doshivelez2017]: forward simulation.
- [hase2020]: simulatability tests.
- [kim2024]: human-centered XAI evaluation.

## Open questions and review notes
- None yet.
