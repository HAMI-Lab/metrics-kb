---
id: instruction-following
title: "Generation performance: instruction following"
aliases: [instruction adherence, constraint following]
page_type: construct
template_version: "0.3"
fields: [llm-evaluation]

broader: [generation-performance]
relations:
  - {type: influences, target: task-efficiency, sign: positive, evidence: none, note: "Hypothesis: outputs that follow the request need fewer retries and corrections (further reference needed)."}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [zhou2023]
---

# Generation performance: instruction following

> Whether generated output does what the input instructed, such as respecting a format, a length or a required keyword.

## 1. Definition
The extent to which a generated output meets the instructions stated in its input. Instructions can be checkable by a program ("answer in under 100 words", "use JSON", "mention X twice") or need judgment ("be formal", "focus on the risks") [zhou2023].

## 2. Boundaries
Not [answer correctness](answer-correctness.md): an output can follow every instruction and still be wrong, or be right while ignoring the format asked for. Not [content adequacy](content-adequacy.md), which asks whether the right content is there. It applies to any output type; it sits under generation for now, and other parents can be added when a metric needs them (D23).

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influences** [Task efficiency](task-efficiency.md) (+, none): Hypothesis: outputs that follow the request need fewer retries and corrections (further reference needed).
- **Trades off with** [Output quality: safety](safety.md) (none): Hypothesis: stricter safety measures also refuse some harmless requests (over-refusal), so following users' instructions suffers (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
Checkable instructions are scored automatically; instructions that need judgment need a human or model judge.
<!-- generated:metrics:start -->
- [Instruction-Following Accuracy](../metrics/instruction-following-accuracy.md)
<!-- generated:metrics:end -->

## 5. How it is identified
LLM evaluation, where following user instructions is a core expected behaviour [zhou2023].

## 6. Sources
- [zhou2023]: IFEval and verifiable instructions.

## Open questions and review notes
- Instructions that need judgment have no metric page yet; IFEval covers only checkable ones.
