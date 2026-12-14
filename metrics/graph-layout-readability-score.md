---
id: graph-layout-readability-score
title: Graph Layout Readability Score
aliases: [graph drawing aesthetics, edge crossings, crossing angle, angular resolution, layout stress, node occlusion, readability metrics]
page_type: metric
template_version: "0.5"
fields: [visualization]

status: ai-draft
last_reviewed: null
reviewers: []

construct:
  statement: "How free a drawn network or layout is of features known to make it hard to read, computed from the drawing."
  measures: [layout-readability]
  subject: [system]
  aspect: [effectiveness]
  perspective: [objective]
  quantity_form: [count, proportion, composite-index]
  context: [task]
  facet_status: provisional

operationalization:
  measure_type: proxy
  research_method: [benchmark]
  route: [direct-reading]
  collection_mode: [offline]
  data_source: ["other: the system's output itself (layout coordinates)"]
  unit: "per criterion: count, angle or 0-1 score"
  range: "0-1 for normalized criteria (1 = best)"
  better: context-dependent
  target_form: graded
  diagnostic_reach: narrows
  validity_concern: {level: moderate, note: "Criteria are proxies for people's reading performance; only some (notably edge crossings) have user evidence, and weighted sums of criteria are arbitrary."}
  instruments: []

cost:
  level: low
  requires: ["node and edge coordinates of the drawing"]
  automatable: true

related:
  - {metric: projection-distortion-score, kind: conceptual, note: "Faithfulness to the data rather than readability of the drawing."}
  - {metric: visualization-aesthetics-score, kind: conceptual, note: "Felt aesthetic pleasure, reported by people."}
  - {metric: task-completion-time, kind: empirical, note: "Fewer edge crossings went with better performance on graph reading tasks [purchase1997]."}

sources: [purchase2002, purchase1997, mooney2024, behrisch2018]
---

# Graph Layout Readability Score

> Counts and scores of the layout features, such as edge crossings, that make a node-link drawing hard to read.

## 1. What is measured

### 1.1 Definition
Computed criteria on a drawing of a graph: how many edges cross, at what angles, how evenly edges leave a node, how much nodes overlap, how well drawn distances match graph distances (stress), and others [purchase2002; mooney2024]. Each criterion is reported on its own, or several are combined into a weighted score.

### 1.2 Construct: property of subject in context
The property is layout readability. The subject is the layout algorithm and settings that produced the drawing, on a given graph. The context is offline evaluation of drawings.

<!-- generated:constructs:start -->
Measures, in the [construct DAG](../constructs/index.md):

- [Output quality: layout readability](../constructs/layout-readability.md) (under System characteristics → System performance → Output quality)
<!-- generated:constructs:end -->

### 1.3 What it does not measure
Not whether people actually read the graph correctly or quickly, not how pleasing it looks, and not whether the drawing represents the data faithfully.

## 2. How it is measured

### 2.1 Direct or proxy; construct validity
**Proxy** for how readable people find the drawing.

**Using a proxy with a known gap.** It can support comparing layout algorithms or settings on the same graphs, for criteria with user evidence: fewer edge crossings went with better task performance in user experiments [purchase1997]. It cannot show that a drawing is easy to read for a given task, and a weighted sum of criteria has no tested meaning. Criteria also conflict (fewer crossings can cost uniform edge lengths) [mooney2024]. Before relying on it, report criteria separately, and check the most important ones against a small task study with the graphs and tasks that matter.

### 2.2 Reliability
Deterministic for a given drawing; layouts from force-directed or stochastic methods vary between runs, so report the spread.

### 2.3 Data collection and measurement error
Offline from coordinates. Normalization differs between implementations (raw counts vs scores scaled to 0-1), so values from different tools are not comparable [mooney2024].

### 2.4 Computation
Common criteria [purchase2002; mooney2024]:
- **Edge crossings** (count, or 1 minus the share of possible crossings).
- **Crossing angle** (how close crossings are to 90 degrees).
- **Angular resolution** (how evenly edges around a node are spread).
- **Node occlusion and edge-node occlusion.**
- **Stress** (agreement between drawn distances and graph-theoretic distances).
- **Edge length uniformity, aspect ratio.**

**Implementations.** The graphreadability package computes several criteria and a weighted sum, reusing code from [mooney2024]; geg-metrics computes normalized criteria in [0, 1] for straight and curved edges. These implement the formulas; they are not instruments (D39).

### 2.5 Unit and scale
Per criterion: counts (ratio), angles (degrees), or normalized scores 0-1. Combined scores are composite indexes with arbitrary weights.

### 2.6 Instruments
None listed. Benchmark graph collections used to compare layouts would be content instruments.

## 3. Why it is measured

### 3.1 Use cases
- A network security dashboard compares two force-directed layouts on its typical alert graphs by crossings and node occlusion.
- A graph drawing researcher reports crossings, angular resolution and stress for a new algorithm against baselines.
- A knowledge-graph explorer flags drawings with many crossings and offers a different layout.

### 3.2 Purposes
Comparing layout algorithms; tuning settings; choosing a layout automatically.

### 3.3 Assumptions
The criteria with user evidence carry over to the graphs, tasks and readers at hand.

## 4. Who is involved

### 4.1 Measurers and cost of measuring
Developers of graph visualization tools and graph drawing researchers; seconds per drawing.

### 4.2 Consumers and decisions informed
Tool builders. Per-criterion values narrow a problem to a feature of the drawing (crossings, occlusion) and often to the nodes and edges involved.

### 4.3 Risks: misuse, misinterpretation, gaming, Goodhart's law
Optimizing one criterion degrades others. A composite score can rise while the drawing gets harder to read for the actual task.

## 5. Related metrics

### 5.1 Operationally related metrics
None.

### 5.2 Conceptually related metrics
[Projection Distortion Score](projection-distortion-score.md) for faithfulness; [Visualization Aesthetics Score (questionnaire)](visualization-aesthetics-score.md) for reported pleasure.

<!-- generated:neighbours:start -->
- Broader construct: [Elo Rating (pairwise comparison)](elo-rating.md) (Output quality), [Judge Rating (model judge)](judge-rating.md) (Output quality), [Win Rate (pairwise comparison)](win-rate.md) (Output quality)
- Sibling construct: [Demographic Parity Difference (DPD)](demographic-parity-difference.md) (Output quality: fairness), [Attack Success Rate (ASR)](attack-success-rate.md) (Output quality: safety), [Toxicity Rate](toxicity-rate.md) (Output quality: safety)
<!-- generated:neighbours:end -->

### 5.3 Empirical co-movements
Fewer edge crossings went with better performance on graph reading tasks (check against [purchase1997]).

## 6. Sources
- [purchase2002]: formal metrics for graph drawing aesthetics.
- [purchase1997]: user experiment on which aesthetic matters most.
- [mooney2024]: landscape of graph drawing metrics; code used by graphreadability.
- [behrisch2018]: survey of quality metrics across visualization types.

## Open questions and review notes
- Added in the HCI and visualization stress test ([docs/stress-test-hci-vis.md](../docs/stress-test-hci-vis.md)).
- Quality metrics for other views (scatterplot clutter, parallel-coordinates crossings, matrix reordering) [behrisch2018] measure the same construct; add them here as criteria grouped by view type, or give each view type a page?
