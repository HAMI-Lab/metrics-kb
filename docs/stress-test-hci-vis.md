# Stress test: HCI and visualization metrics mapped onto the wiki

> Run on 2026-12-14 against wiki commit `d1d79e1` (51 metrics, 77 constructs, decisions D1-D38). Candidates gathered from surveys, community repositories and metric libraries, then hand-classified by an AI assistant; treat each row as a judgment to check. Sources marked `verified: false` in the bibliography have not been checked against the papers.

## Why

The first stress test ([Every Eval Ever](stress-test-eee.md)) drew on AI benchmark results, so it tested the system side of the wiki. This one asks the same question for the human side and for visualization: if the metrics collected in HCI and visualization surveys, questionnaire repositories and metric libraries came into this wiki, would the schema hold, and what is missing?

## Collections found

There is no HCI or visualization counterpart of Every Eval Ever: no shared schema and registry of evaluation results. The closest things are surveys and reviews that catalogue measures, community repositories of questionnaires, and libraries of computed metrics.

**Surveys and reviews**

| Source | What it collects | Use for the wiki |
|---|---|---|
| Hornbæk 2006, *Current practice in measuring usability* [hornbaek2006] | Usability measures used in 180 studies, grouped by effectiveness, efficiency and satisfaction; challenges such as measuring learning and long-term use | Checklist for the task side; most measures already have pages |
| Lam et al. 2012, *Seven scenarios* [lam2012]; Isenberg et al. 2013 [isenberg2013] | Evaluation scenarios in visualization, from over 800 papers | Coverage check by scenario (below), not a metric list |
| Behrisch et al. 2018, *Quality metrics for information visualization* [behrisch2018] | Computed quality metrics for views of high-dimensional, relational, sequential, geospatial and text data | Source for computed visual-output metrics |
| Saket, Endert and Stasko 2016 [saket2016] | Visualization evaluations of memorability, enjoyment, engagement | User-experience constructs beyond usability |
| Kosch et al. 2023 [kosch2023] | Workload measures in HCI: self-report, performance, physiological | Instruments for mental workload |
| Hoffman et al. 2018 [hoffman2018] | Measures for explainable AI: explanation satisfaction, trust, mental models, curiosity | Explanation constructs |
| Perrig et al. 2024 [perrig2024] | How CHI papers use scales; quality of the scales is rarely examined | Supports high validity concern for unchecked custom scales |

**Community repositories of questionnaires**
- HMI-Questionnaires (HCI International 2026 poster; open GitHub project): scales for human-machine interaction.
- OpenScales (openscales.net): open psychological scales in a structured format.
- hmisurveys (TU Delft) and UX Scale Labs: runnable or scorable versions of SUS, UMUX, UEQ, NASA-TLX and others.

These hold instruments (D25, D27): they map to the wiki's questionnaire metric pages, which can point to them as external catalogs. None records validation evidence consistently, so the wiki's pages remain the place to say what each scale measures and how well.

**Metric libraries**

| Library | Metrics | Wiki page |
|---|---|---|
| scikit-learn [pedregosa2011] | `sklearn.metrics` (classification, ranking, regression) and `sklearn.manifold.trustworthiness` | Accuracy, F1, ROC-AUC, nDCG, RMSE and others; new [Projection Distortion Score](../metrics/projection-distortion-score.md) |
| ZADU [jeon2023] | About twenty distortion measures for dimensionality reduction, local, cluster-level and global | [Projection Distortion Score](../metrics/projection-distortion-score.md) |
| graphreadability, geg-metrics [mooney2024] | Graph drawing readability criteria | [Graph Layout Readability Score](../metrics/graph-layout-readability-score.md) |
| axe-core, Lighthouse | Accessibility rule checks; web performance | [Accessibility Violations](../metrics/accessibility-violations.md); Core Web Vitals on [Response Latency](../metrics/response-latency.md) [webvitals2024] |

**Industry frameworks.** Google's HEART (Happiness, Engagement, Adoption, Retention, Task success) [rodden2010] maps product goals to signals and metrics; its Goals-Signals-Metrics process is close to what metric-chat does with business objectives.

## Method

- **Sample.** 50 candidate metrics: 11 from Hornbæk's usability measures, 7 from Behrisch et al.'s view quality metrics, 4 from dimensionality reduction libraries, 3 from graph drawing libraries, 4 from visualization UX and insight work, 6 from HEART and product analytics, 4 from web performance and accessibility, 3 from workload measures, 4 from explainable AI measures, 4 from questionnaire repositories. Chosen to cover each source, not at random.
- **Scope** and **fit** as in the first test: **existing** (a page, a parameter variant or a new instrument), **new page**, **new construct**, **object** (an instrument), **not a metric**. **Built** marks pages added in this round.

## Mapping

| # | Candidate (source) | Scope | Fit | Wiki target / note | Built |
|---|---|---|---|---|---|
| 1 | Task completion (Hornbæk) | in | existing | [Task Success Rate (user on task)](../metrics/task-success-rate-user.md) | |
| 2 | Errors (Hornbæk) | in | new page | [User Error Rate](../metrics/user-error-rate.md), task effectiveness | yes |
| 3 | Quality of outcome, expert-graded (Hornbæk) | in | new page | Expert rating of a person's output (user on task); the wiki has a model-judge page only (system root, D20) | |
| 4 | Recall of information (Hornbæk) | in | new construct | Memory of content shown; overlaps memorability (#27) | |
| 5 | Task completion time (Hornbæk) | in | existing | [Task Completion Time](../metrics/task-completion-time.md) | |
| 6 | Mental effort (Hornbæk) | in | existing | [Mental Workload Score (questionnaire)](../metrics/mental-workload-score.md) | |
| 7 | Usage patterns: actions, use frequency (Hornbæk) | in | new page | Action counts per task (efficiency); frequency belongs with engagement (#32) | |
| 8 | Learning, time to proficiency (Hornbæk) | in | new construct | [Time to Proficiency](../metrics/time-to-proficiency.md), new construct [learnability](../constructs/learnability.md) | yes |
| 9 | Standardized satisfaction questionnaires (Hornbæk) | in | existing | [Perceived Usability Score (questionnaire)](../metrics/perceived-usability-score.md) | |
| 10 | Preference between interfaces (Hornbæk) | in | new page | Users' choice between systems after use; [Win Rate](../metrics/win-rate.md) covers judged outputs on the system root, so a user-root page is needed (D20) | |
| 11 | Retention of skill after a break (Hornbæk) | in | existing | Learnability construct (new, #8); memorability left as an open question there | |
| 12 | Scatterplot clutter and overplotting (Behrisch) | in | new page | [Layout readability](../constructs/layout-readability.md); listed as an open question on the graph page | |
| 13 | Class separation in scatterplots (Behrisch) | in | existing | [Projection Distortion Score](../metrics/projection-distortion-score.md), label-based cluster measures | yes |
| 14 | Scagnostics, view interestingness (Behrisch) | border | strain | Ranks views for recommendation; measures how patterned a view is, not its quality. No construct fits | |
| 15 | Parallel-coordinates crossings (Behrisch) | in | new page | Layout readability, another view type | |
| 16 | Matrix reordering quality (Behrisch) | in | new page | Layout readability, another view type | |
| 17 | Colour palette discriminability (Behrisch, related) | in | new construct | Perceptual discriminability of encodings; computed, so a proxy (D39) | |
| 18 | Text and word-cloud layout quality (Behrisch) | in | new page | Layout readability | |
| 19 | Trustworthiness and continuity (sklearn, ZADU) | in | new construct | [Projection Distortion Score](../metrics/projection-distortion-score.md), new constructs [projection performance](../constructs/projection-performance.md) and [faithfulness](../constructs/projection-faithfulness.md) | yes |
| 20 | Kruskal stress (ZADU) | in | existing | Same page, global group | yes |
| 21 | Steadiness and cohesiveness (ZADU) | in | existing | Same page, cluster group | yes |
| 22 | KL divergence of distances (ZADU) | in | existing | Same page, global group | yes |
| 23 | Edge crossings (graphreadability) | in | new construct | [Graph Layout Readability Score](../metrics/graph-layout-readability-score.md), new construct layout readability | yes |
| 24 | Angular resolution (graphreadability) | in | existing | Same page | yes |
| 25 | Layout stress (geg-metrics) | in | existing | Same page | yes |
| 26 | Insight count and depth (Saraiya, North) | in | new construct | [Insight Count](../metrics/insight-count.md), new construct [insight generation](../constructs/insight-generation.md) | yes |
| 27 | Memorability of visualizations (Saket; Borkin) | in | new construct | Recognition or recall of a chart later; under user experience or task effectiveness | |
| 28 | Enjoyment and flow (Saket) | in | existing | [User Experience Score (questionnaire)](../metrics/user-experience-score.md) as instruments | |
| 29 | Graphical perception error (Lam: user performance) | in | new page | Error of people's judgments of encoded values; task effectiveness, a chart-reading task | |
| 30 | Happiness (HEART) | in | existing | Satisfaction questionnaires | |
| 31 | Engagement frequency (HEART) | in | new page | Sessions per user per week; sustained use, listed as a variant on [Retention Rate](../metrics/retention-rate.md) for now | |
| 32 | Adoption (HEART) | in | new page | Share of eligible users who start using a feature; same | |
| 33 | Retention (HEART) | in | new page | [Retention Rate](../metrics/retention-rate.md), sustained use | yes |
| 34 | Task success from logs (HEART) | in | existing | Task Success Rate (user on task), logs method | |
| 35 | Net Promoter Score | in | new page | Stated likelihood to recommend: an intention, not sustained use (see the boundaries of [sustained use](../constructs/sustained-use.md)) | |
| 36 | Largest Contentful Paint (Core Web Vitals) | in | existing | [Response Latency](../metrics/response-latency.md), instrument | yes |
| 37 | Interaction to Next Paint (Core Web Vitals) | in | existing | Same | yes |
| 38 | Cumulative Layout Shift (Core Web Vitals) | in | new construct | Visual stability of an interface; system performance | |
| 39 | WCAG violations (axe-core) | in | new construct | [Accessibility Violations](../metrics/accessibility-violations.md), new construct [accessibility](../constructs/accessibility.md); an invariant that localizes (D38) | yes |
| 40 | NASA-TLX (Kosch) | in | existing | Mental Workload Score | |
| 41 | Physiological workload: pupil, EEG, heart rate (Kosch) | in | new page | Mental workload by physiological sensing; same construct, different method and route | |
| 42 | Secondary-task reaction time (Kosch) | in | new page | Mental workload by dual-task performance | |
| 43 | Explanation Satisfaction Scale (Hoffman) | in | new page | Explanation understanding or user experience of explanations | |
| 44 | Trust scale (Hoffman; Jian) | in | existing | [Trust Score (questionnaire)](../metrics/trust-score.md) | |
| 45 | Mental model elicitation (Hoffman) | in | existing | [Forward-Prediction Accuracy](../metrics/forward-prediction-accuracy.md) | |
| 46 | Curiosity checklist (Hoffman) | in | new construct | Why people seek explanations; a user state, not an outcome | |
| 47 | UMUX-Lite (questionnaire repositories) | in | object | Perceived Usability Score | |
| 48 | Single Ease Question (repositories) | in | object | Perceived Usability Score, task-level | |
| 49 | UEQ, AttrakDiff (repositories) | in | object | User Experience Score | |
| 50 | Perceived usefulness, TAM (repositories) | in | new construct | Perceived usefulness has no construct; TAM is cited on sustained use [davis1989] | |

### Counts

| Fit | n | Built this round |
|---|---|---|
| existing (page, variant or instrument) | 19 | 8 (variants absorbed by new pages; Core Web Vitals on Response Latency) |
| object (instrument on an existing page) | 3 | — |
| new page, existing construct | 16 | 2 (User Error Rate, Retention Rate) |
| new construct | 11 | 5 (projection distortion, layout readability, insight, accessibility, learnability) |
| strain (no fit) | 1 | — |
| out of scope | 0 | — |

Every candidate was in scope (D29): HCI and visualization metrics evaluate what people consume or interact with by definition.

### Coverage by Lam et al.'s scenarios [lam2012]

| Scenario | Coverage after this round |
|---|---|
| Understanding environments and work practices | Qualitative; no metrics expected |
| Visual data analysis and reasoning | Insight Count (new) |
| Communication through visualization | Gap: memorability (#27), comprehension |
| Collaborative data analysis | Gap: no construct for collaboration |
| User performance | Task time, success, errors (new), graphical perception (#29, gap) |
| User experience | Questionnaires; aesthetics; gaps for engagement and memorability |
| Automated evaluation of algorithms | Projection distortion and layout readability (new); saliency |

## Findings

**What held**
- The three roots placed every candidate without argument. Computed view metrics (projection distortion, layout readability) sit on the system side; insight, errors and learnability on the task side; nothing new was needed on the user side.
- The class and instrument split (D27) absorbed the questionnaire repositories: UMUX-Lite, SEQ, UEQ and AttrakDiff are instruments on existing pages.
- One page per construct and method (D25) absorbed metric families: ZADU's twenty measures and the graph readability criteria each fit one page, grouped by what they check.
- The invariant form (D38) fit accessibility checks well: each violation names an element to fix.
- The subject value `user-population` (retention) and the context `longitudinal` were already in the vocabulary.

**What strained**
- **Libraries are neither content nor scorers.** scikit-learn, ZADU and graphreadability implement formulas; a correct implementation does not change the number, so they are not objects in the D27 sense. Rule engines such as axe-core and Lighthouse are different: their rule set decides what counts, like a scorer, but they are not learned. D30's kinds did not say where either goes.
- **Computed proxies of perception.** View quality metrics stand in for what people would see or do. Behrisch et al. ask that they be checked against perception [behrisch2018]; the wiki had no rule saying where to state that check.
- **Coverage.** The task side was thin for HCI basics: errors, learnability, preference, engagement and adoption had no pages, and the visualization scenarios of communication and collaboration have no constructs.
- **One strain left open.** Scagnostics and other "interestingness" measures rank views by how patterned they look. They are not quality and not faithfulness; they serve view recommendation. No construct fits yet.

## Outcome

- **D39**: implementations are named in 2.4, not listed as instruments; rule sets are scorers; computed proxies of perception name the human evidence they were checked against.
- Pages added: [Projection Distortion Score](../metrics/projection-distortion-score.md), [Graph Layout Readability Score](../metrics/graph-layout-readability-score.md), [Insight Count](../metrics/insight-count.md), [Retention Rate](../metrics/retention-rate.md), [User Error Rate](../metrics/user-error-rate.md), [Accessibility Violations](../metrics/accessibility-violations.md), [Time to Proficiency](../metrics/time-to-proficiency.md).
- Constructs added: [projection performance](../constructs/projection-performance.md) and [projection faithfulness](../constructs/projection-faithfulness.md), [layout readability](../constructs/layout-readability.md), [accessibility](../constructs/accessibility.md) (system); [insight generation](../constructs/insight-generation.md), [learnability](../constructs/learnability.md) (task).
- Instruments added: Core Web Vitals (LCP, INP) on [Response Latency](../metrics/response-latency.md).
- Evidence tables on [sustained use](../constructs/sustained-use.md) and [usability](../constructs/usability.md) updated.

### Still open, in order of value
1. Memorability and comprehension (communication scenario): construct and page.
2. Preference between interfaces (user root) and expert-graded outcome quality (user on task).
3. Adoption and engagement frequency (HEART): own pages, or variants on Retention Rate.
4. Mental workload by physiological sensing and by dual-task performance.
5. Perceived usefulness (TAM) as a construct; Explanation Satisfaction Scale as a page.
6. Visual stability (Cumulative Layout Shift); colour discriminability; layout readability for scatterplots, parallel coordinates and matrices.
7. A construct for collaboration; the place of view-interestingness measures.
