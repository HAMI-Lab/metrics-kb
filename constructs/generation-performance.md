---
id: generation-performance
title: Generation performance
aliases: [text generation quality, generation quality]
page_type: construct
template_version: "0.3"
fields: [nlp, llm-evaluation]

broader: [system-performance]
relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [liang2022, chang2024]
---

# Generation performance

> How good the content a generative model or system produces is, judged on its own.

## 1. Definition
Properties of text (or other content) produced by a generative model or system, such as a language model, judged without a user doing a task with it [liang2022; chang2024]. The generator may be a step inside a larger app or the whole system, as a chatbot is; the construct is the same at either scope (D36).

## 2. Boundaries
It judges the generated content itself. The end-to-end quality of what the whole system delivers is [output quality](output-quality.md); what users achieve with it is [task effectiveness](task-effectiveness.md).

## 3. Related constructs

### 3.1 Narrower constructs
The narrower constructs cover different questions about generated output: does it carry the right content, is it true, is it supported by the given sources, and, for code, does it run correctly. Short answers checked against a key are a separate type, [closed-answer performance](closed-answer-performance.md) (D23).
<!-- generated:narrower:start -->
- [Generation performance: content adequacy](content-adequacy.md)
- [Generation performance: factuality](factuality.md)
- [Generation performance: functional correctness](functional-correctness.md)
- [Generation performance: groundedness](groundedness.md)
- [Generation performance: instruction following](instruction-following.md)
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
_None recorded yet._
<!-- generated:relations:end -->

## 4. Metrics
<!-- generated:metrics:start -->
_No metric page yet._
<!-- generated:metrics:end -->

## 5. How it is identified
LLM evaluation frameworks and surveys [liang2022; chang2024].

## 6. Sources
- [liang2022], [chang2024]: dimensions of LLM evaluation.

## Open questions and review notes
- Fluency and coherence are candidates for further narrower constructs.
