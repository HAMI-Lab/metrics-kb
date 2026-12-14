---
id: rating-prediction-accuracy
title: "Recommendation performance: rating prediction accuracy"
aliases: [rating prediction error, numeric prediction accuracy]
page_type: construct
template_version: "0.3"
fields: [recommender-systems]

broader: [recommendation-performance]
relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [koren2009, cremonesi2010]
---

# Recommendation performance: rating prediction accuracy

> How close a recommender's predicted ratings are to the ratings people actually gave.

## 1. Definition
The distance between the ratings a recommender predicts and the ratings people gave, averaged over held-out ratings [koren2009].

## 2. Boundaries
Being close on average does not mean ranking the right items first [cremonesi2010]. It says nothing about items people never rated.

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
_None recorded yet._
<!-- generated:relations:end -->

## 4. Metrics
RMSE and mean absolute error are the usual metrics.
<!-- generated:metrics:start -->
- [Root Mean Squared Error (RMSE)](../metrics/root-mean-squared-error.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Recommender-systems research [koren2009].

## 6. Sources
- [koren2009]: RMSE in rating prediction.
- [cremonesi2010]: rating error vs top-N quality.

## Open questions and review notes
- None yet.
