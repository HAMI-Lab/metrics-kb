---
id: perceived-usability
title: "Usability: perceived usability"
aliases: [satisfaction, subjective usability]
page_type: construct
template_version: "0.3"
fields: [hci]

broader: [usability]
relations:
  - {type: influences, target: sustained-use, sign: positive, evidence: theoretical, note: "Perceived ease of use leads to intention to use (Technology Acceptance Model); satisfaction leads to intention to continue (expectation-confirmation model). Links to logged continued use are rarely tested.", sources: [davis1989, bhattacherjee2001]}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [iso9241-11, brooke1996, davis1989, bhattacherjee2001]
---

# Usability: perceived usability

> How usable people who used the system judge it to be.

## 1. Definition
Users' own judgment of how usable a system is, after using it. It corresponds roughly to the satisfaction part of the ISO definition [iso9241-11].

## 2. Boundaries
It is a judgment, not an observation of performance: people can rate a system highly and still fail tasks. It differs from [mental workload](mental-workload.md), which is about the demand of the task on the person rather than the qualities of the system.

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influences** [Sustained use](sustained-use.md) (+, theoretical): Perceived ease of use leads to intention to use (Technology Acceptance Model); satisfaction leads to intention to continue (expectation-confirmation model). Links to logged continued use are rarely tested. [davis1989; bhattacherjee2001]
- **Influenced by** [Interaction breakdowns](interaction-breakdowns.md) (−, none): Hypothesis: people rate a system lower after it has failed them in ways they had to work around (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
Standardized questionnaires such as SUS [brooke1996] are the usual operationalization.
<!-- generated:metrics:start -->
- [Perceived Usability Score (questionnaire)](../metrics/perceived-usability-score.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Standard definition [iso9241-11].

## 6. Sources
- [iso9241-11]
- [brooke1996]

## Open questions and review notes
- None yet.
