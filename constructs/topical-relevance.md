---
id: topical-relevance
title: "Retrieval effectiveness: topical relevance"
aliases: [topicality, aboutness]
page_type: construct
template_version: "0.3"
fields: [information-retrieval]

broader: [relevance]
relations:
  - {type: influences, target: situational-relevance, sign: positive, evidence: correlational, note: "Results judged on topic by assessors are only weakly linked to what helps users with their own tasks.", sources: [hersh2000, turpin2006]}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [saracevic2007, manning2008, hersh2000, turpin2006]
---

# Retrieval effectiveness: topical relevance

> Whether a retrieved item is about the topic of the query.

## 1. Definition
The match between what an item is about and the topic of the query [saracevic2007]. It is what most test-collection relevance judgments record [manning2008].

## 2. Boundaries
It ignores whether the item is new to the user, current, credible, or usable for the task. Those are sibling aspects of [relevance](relevance.md).

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influences** [Task effectiveness: situational relevance](situational-relevance.md) (+, correlational): Results judged on topic by assessors are only weakly linked to what helps users with their own tasks. [hersh2000; turpin2006]
<!-- generated:relations:end -->

## 4. Metrics
Precision and recall are its classic metrics. They capture two different properties, exactness (no false hits) and completeness (no misses), which could become narrower constructs.
<!-- generated:metrics:start -->
- [F1 Score](../metrics/f1-score.md)
- [Mean Average Precision (MAP)](../metrics/mean-average-precision.md)
- [Mean Reciprocal Rank (MRR)](../metrics/reciprocal-rank.md)
- [Precision (benchmark)](../metrics/precision-benchmark.md)
- [Recall (benchmark)](../metrics/recall-benchmark.md)
<!-- generated:metrics:end -->

## 5. How it is identified
IR test-collection practice [manning2008].

## 6. Sources
- [saracevic2007]
- [manning2008]

## Open questions and review notes
- Split into exactness and completeness as narrower constructs? Proposed, not decided.
