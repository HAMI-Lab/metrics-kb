---
id: retention-rate
title: Retention Rate
aliases: [user retention, N-day retention, churn rate, cohort retention, HEART retention, returning users]
page_type: metric
template_version: "0.5"
fields: [hci, web]

status: ai-draft
last_reviewed: null
reviewers: []

construct:
  statement: "The share of a system's users who keep using it over a given period."
  measures: [sustained-use]
  subject: [user-population]
  aspect: [adoption]
  perspective: [objective]
  quantity_form: [proportion]
  context: [longitudinal]
  facet_status: provisional

operationalization:
  measure_type: mixed
  research_method: [logs-telemetry]
  route: [direct-reading]
  collection_mode: [online, field]
  data_source: [interaction-logs]
  unit: "share of a cohort active in a later period"
  range: "0-1"
  better: higher
  target_form: graded
  diagnostic_reach: signals
  validity_concern: {level: moderate, note: "Direct for return behaviour; a proxy for voluntary continued use when use is mandated, seasonal, or driven by notifications."}
  instruments: []

cost:
  level: low
  requires: ["user identifiers and activity logs over weeks or months"]
  automatable: true

related:
  - {metric: perceived-usability-score, kind: empirical, note: "Expected to move together in theory (technology acceptance, expectation-confirmation); see the sustained use page for evidence."}

sources: [rodden2010, kohavi2020]
---

# Retention Rate

> Of the people who used the system in one period, the share who use it again in a later one.

## 1. What is measured

### 1.1 Definition
Take a cohort, for example everyone who first used the system in a given week, and count the share who are active again N days or weeks later. Churn is the complement. Retention is the R of Google's HEART framework, beside Happiness, Engagement, Adoption and Task success [rodden2010].

### 1.2 Construct: property of subject in context
The property is sustained use. The subject is the population of users. The context is longitudinal: weeks or months of logged use.

<!-- generated:constructs:start -->
Measures, in the [construct DAG](../constructs/index.md):

- [Sustained use](../constructs/sustained-use.md) (under Task characteristics)
<!-- generated:constructs:end -->

### 1.3 What it does not measure
Not satisfaction, not how much people use the system within a session (engagement), and not why they leave.

## 2. How it is measured

### 2.1 Direct or proxy; construct validity
**Mixed.** Direct for return behaviour; a proxy for voluntary continued use.

**Using a proxy with a known gap.** The number can support tracking whether changes to a product keep more users over time, compared between cohorts or in controlled experiments with long enough horizons [kohavi2020]. It cannot be read as choice when use is mandated (a workplace tool), when activity is driven by notifications, or when use is seasonal. Before relying on it, define "active" by a meaningful action rather than a login, and check the definition with the team that owns the product.

### 2.2 Reliability
Stable for large cohorts; small cohorts and short windows give noisy values.

### 2.3 Data collection and measurement error
From logs with persistent user identifiers. Errors come from identity changes (new devices, cleared cookies), bots, and the definition of an active day.

### 2.4 Computation
N-day retention = users in the cohort active on day N (or in week N) ÷ cohort size. Variants: bracketed retention (active in a window), unbounded retention (active on day N or later), rolling retention. Report a retention curve over several N.

### 2.5 Unit and scale
Proportion 0-1 (ratio scale).

### 2.6 Instruments
None listed.

## 3. Why it is measured

### 3.1 Use cases
- A note-taking app compares 30-day retention between cohorts before and after a redesign of onboarding.
- An internal analytics portal checks whether analysts keep opening the new dashboard after launch, or drift back to spreadsheets.
- A team running an A/B test on a recommender checks that a gain in clicks does not come with lower 8-week retention.

### 3.2 Purposes
Tracking a sustained-use objective; guarding against short-term metrics that hurt long-term use.

### 3.3 Assumptions
Return visits reflect value to users; the cohort definition is stable over time.

## 4. Who is involved

### 4.1 Measurers and cost of measuring
Product analysts; low cost once logging exists.

### 4.2 Consumers and decisions informed
Product managers and leadership. When retention falls, the number alone does not say why: drill down by cohort, feature used, or the step where people stop, and use surveys or interviews for reasons.

### 4.3 Risks: misuse, misinterpretation, gaming, Goodhart's law
Notifications and dark patterns raise retention without raising value. Redefining "active" changes the number.

## 5. Related metrics

### 5.1 Operationally related metrics
Adoption (share of eligible users who start using a feature) and engagement frequency (sessions per user per week), the A and E of HEART [rodden2010], are computed from the same logs.

### 5.2 Conceptually related metrics
None yet on the wiki.

<!-- generated:neighbours:start -->
- Sibling construct: [Forward-Prediction Accuracy](forward-prediction-accuracy.md) (Explanation understanding), [Trust Score (questionnaire)](trust-score.md) (Trust in the system), [User Experience Score (questionnaire)](user-experience-score.md) (User experience)
<!-- generated:neighbours:end -->

### 5.3 Empirical co-movements
See the evidence table on [sustained use](../constructs/sustained-use.md).

## 6. Sources
- [rodden2010]: the HEART framework.
- [kohavi2020]: online controlled experiments and long-term effects.

## Open questions and review notes
- Added in the HCI and visualization stress test ([docs/stress-test-hci-vis.md](../docs/stress-test-hci-vis.md)).
- Adoption and engagement frequency: own pages or variants here?
