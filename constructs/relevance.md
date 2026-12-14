---
id: relevance
title: "Retrieval effectiveness: relevance"
aliases: [relevance]
page_type: construct
template_version: "0.3"
fields: [information-retrieval, information-science]

broader: [retrieval-effectiveness]
relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [saracevic2007, barry1998]
---

# Retrieval effectiveness: relevance

> How well a retrieved item fits the user's information need, in the many senses that "fit" can take.

## 1. Definition
The relation between an information item and a user's need. Information science treats relevance as having several manifestations, for example system, topical, cognitive, situational, and motivational relevance [saracevic2007].

## 2. Boundaries
Topicality is only one aspect. Users also judge items by criteria such as currency and the quality of the source [barry1998].

## 3. Related constructs

### 3.1 Narrower constructs
The narrower constructs here are aspects users judge separately. They can disagree: a topically perfect item can be outdated or untrustworthy.
<!-- generated:narrower:start -->
- [Retrieval effectiveness: timeliness](timeliness.md)
- [Retrieval effectiveness: topical relevance](topical-relevance.md)
- [Trustworthiness](trustworthiness.md)
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
_None recorded yet._
<!-- generated:relations:end -->

## 4. Metrics
Most relevance metrics in practice operationalize topical relevance only.
<!-- generated:metrics:start -->
- [Normalized Discounted Cumulative Gain (nDCG)](../metrics/ndcg.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Information science reviews and studies of users' relevance criteria [saracevic2007; barry1998].

## 6. Sources
- [saracevic2007]
- [barry1998]

## Open questions and review notes
- Which other aspects (situational, cognitive, novelty) should get pages?
