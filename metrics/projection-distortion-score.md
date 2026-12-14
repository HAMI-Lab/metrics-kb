---
id: projection-distortion-score
title: Projection Distortion Score
aliases: [trustworthiness and continuity, T&C, neighborhood preservation, distortion measures, steadiness and cohesiveness, Kruskal stress, DR quality metrics, ZADU]
page_type: metric
template_version: "0.5"
fields: [visualization, machine-learning]

status: ai-draft
last_reviewed: null
reviewers: []

construct:
  statement: "How faithfully a low-dimensional projection keeps the neighbours, clusters and distances of the original data."
  measures: [projection-faithfulness]
  subject: [system]
  aspect: [effectiveness]
  perspective: [objective]
  quantity_form: [proportion]
  context: [task]
  facet_status: provisional

operationalization:
  measure_type: mixed
  research_method: [benchmark]
  route: [reference-comparison]
  collection_mode: [offline]
  data_source: [reference-answers]
  unit: "score per measure"
  range: "0-1 for most local and cluster measures; stress from 0 up"
  better: context-dependent
  target_form: graded
  diagnostic_reach: narrows
  validity_concern: {level: moderate, note: "Each measure covers one kind of distortion; few have been checked against the judgments people make from the layout."}
  instruments: []

cost:
  level: low
  requires: ["the original data and the projected coordinates"]
  automatable: true

related:
  - {metric: saliency-map-similarity, kind: conceptual, note: "Another computed quality of a visual output, judged against a reference without people."}
  - {metric: graph-layout-readability-score, kind: conceptual, note: "Readability of the drawing, as opposed to faithfulness to the data."}

sources: [jeon2023, venna2001, pedregosa2011, behrisch2018]
---

# Projection Distortion Score

> How much a 2D or 3D projection of high-dimensional data misplaces neighbours, clusters and distances.

## 1. What is measured

### 1.1 Definition
A family of scores comparing a projection (from PCA, MDS, t-SNE, UMAP and similar methods) with the original data. Each score checks one kind of distortion: false neighbours in the layout, lost neighbours, merged or split clusters, or misordered large distances [venna2001; jeon2023].

### 1.2 Construct: property of subject in context
The property is faithfulness of the projection. The subject is the projection method with its settings, on a given data set. The context is offline evaluation before the layout is shown to people.

<!-- generated:constructs:start -->
Measures, in the [construct DAG](../constructs/index.md):

- [Projection performance: faithfulness](../constructs/projection-faithfulness.md) (under System characteristics → System performance → Projection performance)
<!-- generated:constructs:end -->

### 1.3 What it does not measure
Not whether people read the layout correctly, and not how readable the drawing is (overlap, clutter): see [Graph Layout Readability Score](graph-layout-readability-score.md) for that kind of measure. A high score does not mean the data has clusters.

## 2. How it is measured

### 2.1 Direct or proxy; construct validity
**Mixed.** Each measure is direct for the distortion it defines, and a proxy for faithfulness as a whole.

**Using a proxy with a known gap.** The number can support choosing between methods or settings for one data set, when several measures (local, cluster, global) agree. It cannot show that people will draw the right conclusions from the layout: few of these measures have been validated against people's judgments of clusters or neighbours [behrisch2018]. Before relying on it, report at least one local and one global measure, and look at where the distortion sits (per-point contributions), not only at the total.

### 2.2 Reliability
Deterministic for a fixed projection. Projections from stochastic methods (t-SNE, UMAP) change with the random seed, so report the spread over several seeds.

### 2.3 Data collection and measurement error
Offline, on stored data and coordinates. Error comes from the choice of neighbourhood size k, the distance metric in the original space, and the class labels used by label-based measures.

### 2.4 Computation
Measures are grouped by the scale of structure they check, as ZADU does [jeon2023]:
- **Local.** Trustworthiness: penalizes points that are neighbours in the layout but not among the k nearest in the data. Continuity: the reverse, neighbours in the data lost in the layout [venna2001]. Both 0-1, higher is better. Also mean relative rank error, and neighbourhood hit with class labels.
- **Cluster-level.** Steadiness and cohesiveness: whether clusters in the layout are clusters in the data, and the reverse; label-based measures of class separation.
- **Global.** Kruskal stress (lower is better), correlation between distances in data and layout, KL divergence between distance distributions.

The parameter k (neighbourhood size) belongs with every local score.

**Implementations.** scikit-learn computes trustworthiness (`sklearn.manifold.trustworthiness`, default k = 5) [pedregosa2011]. ZADU computes about twenty distortion measures with shared preprocessing and per-point contributions [jeon2023]. These implement the formulas; they are not instruments (D39). State the defaults used.

### 2.5 Unit and scale
Most local and cluster measures are proportions from 0 to 1 (higher is better); stress is unbounded (lower is better). Values from different measures are not comparable.

### 2.6 Instruments
None listed: the measures in 2.4 are formulas computed on the team's own data. Public data sets used to compare projection methods would be content instruments.

## 3. Why it is measured

### 3.1 Use cases
- A visual analytics team picks UMAP settings for an embedding explorer of customer support tickets, checking trustworthiness and continuity at k = 10 and 50.
- A single-cell biology tool shows per-point distortion on its t-SNE plot so analysts know which apparent clusters to distrust.
- A researcher compares a new projection method with t-SNE and UMAP on benchmark data sets, reporting local, cluster and global measures.

### 3.2 Purposes
Choosing a method and its settings; warning readers about distorted regions; comparing methods in research.

### 3.3 Assumptions
The original-space distance is the right notion of similarity; the neighbourhood size k matches the structure people will look for.

## 4. Who is involved

### 4.1 Measurers and cost of measuring
Developers of visual analytics tools and machine learning engineers; computed in seconds to minutes.

### 4.2 Consumers and decisions informed
Tool builders choose methods and settings. When the score worsens, the per-point contributions narrow the search to the regions or clusters that are distorted; they do not say why.

### 4.3 Risks: misuse, misinterpretation, gaming, Goodhart's law
Tuning a method to one local measure can wreck global structure. A single number invites the reading "faithful" for a layout that is faithful only at one scale.

## 5. Related metrics

### 5.1 Operationally related metrics
None.

### 5.2 Conceptually related metrics
[Graph Layout Readability Score](graph-layout-readability-score.md) judges the drawing; this page judges faithfulness to the data.

<!-- generated:neighbours:start -->
_None found from the construct DAG yet._
<!-- generated:neighbours:end -->

### 5.3 Empirical co-movements
None recorded.

## 6. Sources
- [venna2001]: trustworthiness and continuity.
- [jeon2023]: ZADU and its grouping into local, cluster-level and global measures.
- [pedregosa2011]: scikit-learn's implementation of trustworthiness.
- [behrisch2018]: survey of visualization quality metrics; call for validation against perception.

## Open questions and review notes
- Added in the HCI and visualization stress test ([docs/stress-test-hci-vis.md](../docs/stress-test-hci-vis.md)).
- Should the three groups (local, cluster, global) become narrower constructs with their own pages?
