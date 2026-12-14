---
id: sustained-use
title: Sustained use
aliases: [sustained use over time, continued use, continuance, retention, long-term use]
page_type: construct
template_version: "0.3"
fields: [hci, information-systems]

broader: [task-characteristics]
relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [davis1989, bhattacherjee2001, kohavi2020, arapakis2014, kim2024, naveed2024, gambetti2025, rong2022]
---

# Sustained use

> Whether people keep choosing to use the system for their tasks over weeks and months, not just in a first trial.

## 1. Definition
Continued, voluntary use of a system by its intended users for their tasks. A system has more of it when more of its users return, return more often, and keep acting on its outputs over a longer period. It can be observed directly only over time: through return visits, retention and churn, frequency and recency of use, or continued reliance on the system's outputs.

Teams often name sustained use as a business objective. Many metrics are expected to influence it, and none captures it fully.

## 2. Boundaries
- **Not intention to use.** Questionnaires about intention to use or continue are common stand-ins, but intention is a perception now, and sustained use is behaviour later. Most user studies of AI systems stop at intention [kim2024].
- **Not engagement within a session.** Time spent or clicks in one session can rise because a system is hard to use. Sustained use is about coming back across sessions.
- **Not [usability](usability.md).** Usability is about how well a task goes once it is attempted. Sustained use is about whether people choose the system for the task again. The two are linked in theory (below) but can come apart.
- **Voluntary use.** Hypothesis: when use is mandated, for example a workplace tool people must use, logged use says little about the system, and reliance on its outputs or workarounds around it are better signals. The reasoning is that mandated use removes the user's choice, which is what this construct is about (further reference needed).

It sits under [task characteristics](task-characteristics.md) because it needs a user, the system and a goal together.

## 3. Related constructs

### 3.1 Narrower constructs
None yet.
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influenced by** [Data integrity](data-integrity.md) (+, none): Hypothesis: people stop trusting, and then stop using, a tool that has lost their work (further reference needed).
- **Influenced by** [Interaction breakdowns](interaction-breakdowns.md) (−, none): Hypothesis: repeated breakdowns push people toward other tools when they have a choice (further reference needed).
- **Influenced by** [Usability: learnability](learnability.md) (+, none): Hypothesis: people who reach proficiency quickly are less likely to give up on a system early (further reference needed).
- **Influenced by** [Mental workload](mental-workload.md) (−, none): Hypothesis: a tool that is tiring to use is dropped when people have an alternative (further reference needed).
- **Influenced by** [Usability: perceived usability](perceived-usability.md) (+, theoretical): Perceived ease of use leads to intention to use (Technology Acceptance Model); satisfaction leads to intention to continue (expectation-confirmation model). Links to logged continued use are rarely tested.
- **Influenced by** [Reliance on AI](reliance.md) (+, none): Hypothesis: people keep using a system whose outputs they act on without checking everything (further reference needed).
- **Influenced by** [Resource cost](resource-cost.md) (−, none): Hypothesis: a costly system is harder to offer at a price or scale that lets people keep using it (further reference needed).
- **Influenced by** [System responsiveness](responsiveness.md) (+, causal): Online experiments in web search found that added latency reduced engagement; whether this carries over to AI assistants, where users expect slower answers, is untested.
- **Influenced by** [Task effectiveness](task-effectiveness.md) (+, none): Hypothesis: people keep using tools with which they get their tasks done (further reference needed).
- **Influenced by** [User experience](user-experience.md) (+, none): Hypothesis: pleasant and stimulating products are chosen again (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
No metric page measures sustained use directly yet. Direct measures would be retention and churn rates, active users over time, and frequency and recency of use. They need longitudinal logs from a deployed system, take months, and arrive too late to guide early design. So teams use earlier signals and assume they predict continued use. Longitudinal studies are recommended but rare [naveed2024; gambetti2025].
<!-- generated:metrics:start -->
- [Retention Rate](../metrics/retention-rate.md)
<!-- generated:metrics:end -->

### Theoretical paths
- Perceived usefulness and perceived ease of use lead to intention to use (Technology Acceptance Model) [davis1989].
- Satisfaction and confirmed expectations lead to intention to continue (expectation-confirmation model) [bhattacherjee2001].
- Hypothesis: for AI systems, reliability and trust lead to reliance, and reliance to continued use. The reasoning is that people keep using a system whose outputs they can act on without checking everything (further reference needed).

### Evidence linking metrics to sustained use
The table gives, for every metric page, the direction of the expected effect on sustained use and how strong the evidence is (causal, correlational, theoretical or none; see `evidence_strength` in the [vocabulary](../schema/vocabulary.yaml)). Use it when a team takes sustained use as a business objective and needs to say how each of its metrics serves that objective. Almost all links are theoretical: they are reasons to expect an effect, not findings. The table is maintained by hand.

**System metrics**

| Metric | Direction | Evidence | Note |
|---|---|---|---|
| [Accessibility Violations (automated check)](../metrics/accessibility-violations.md) | negative | theoretical | People who meet barriers cannot keep using a system; passing the checks does not show they can. |
| [Accuracy](../metrics/accuracy.md) | positive | theoretical | Long causal chain through output quality. |
| [Action Efficiency Relative to Humans](../metrics/action-efficiency-vs-humans.md) | positive | theoretical | Efficient agents finish sooner and cost less. |
| [Answer Faithfulness](../metrics/answer-faithfulness.md) | positive | theoretical | Grounded answers are expected to keep trust. |
| [Area Over the Perturbation Curve (AOPC)](../metrics/aopc.md) | unknown | none |  |
| [Area Under the ROC Curve (ROC-AUC)](../metrics/roc-auc.md) | positive | theoretical | Long causal chain. |
| [Attack Success Rate (ASR)](../metrics/attack-success-rate.md) | negative | theoretical | Successful attacks that become public erode trust in the system. |
| [CLIPScore](../metrics/clipscore.md) | unknown | none | Too far from what users experience to say. |
| [Cost per Task](../metrics/cost-per-task.md) | negative | theoretical | Costly systems are harder to offer at a price users accept. |
| [Demographic Parity Difference (DPD)](../metrics/demographic-parity-difference.md) | unknown | none |  |
| [Elo Rating (pairwise comparison)](../metrics/elo-rating.md) | positive | theoretical | Preferred systems are assumed to be used more. |
| [Expected Calibration Error (ECE)](../metrics/expected-calibration-error.md) | positive | theoretical | Users who are misled by confident errors may stop relying on the system. |
| [F1 Score](../metrics/f1-score.md) | positive | theoretical | Long causal chain. |
| [Factual Precision in Atomicity Score (FActScore)](../metrics/factscore.md) | positive | theoretical | False content erodes trust. |
| [Graph Layout Readability Score](../metrics/graph-layout-readability-score.md) | unknown | none | Too far from what users experience to say. |
| [Grounding Accuracy](../metrics/grounding-accuracy.md) | unknown | none | Too far from what users experience to say. |
| [Instruction-Following Accuracy](../metrics/instruction-following-accuracy.md) | positive | theoretical | Outputs that follow instructions need less rework. |
| [Judge Rating (model judge)](../metrics/judge-rating.md) | positive | theoretical | Better-rated responses are assumed to keep users coming back; depends on the judge matching users' taste. |
| [Learned Reference-Based Score](../metrics/learned-reference-score.md) | unknown | none | Too far from what users experience to say. |
| [Mean Average Precision (MAP)](../metrics/mean-average-precision.md) | positive | theoretical | Long causal chain through better rankings. |
| [Mean Reciprocal Rank (MRR)](../metrics/reciprocal-rank.md) | positive | theoretical | Long causal chain. |
| [Normalized Discounted Cumulative Gain (nDCG)](../metrics/ndcg.md) | positive | theoretical | Long causal chain. |
| [pass@k](../metrics/pass-at-k.md) | positive | theoretical | Through useful generated code or answers; not measured. |
| [pass^k](../metrics/pass-hat-k.md) | positive | theoretical | Users stop relying on systems whose success they cannot predict. |
| [Performance Drop Rate (PDR)](../metrics/performance-drop-rate.md) | negative | theoretical | Systems that break on small input changes frustrate users. |
| [Precision (benchmark)](../metrics/precision-benchmark.md) | positive | theoretical | Relevant results are assumed to make the system worth returning to; long causal chain. |
| [Projection Distortion Score](../metrics/projection-distortion-score.md) | unknown | none | Too far from what users experience to say. |
| [Recall (benchmark)](../metrics/recall-benchmark.md) | positive | theoretical | Matters mainly where users need to find everything (e.g. systematic reviews); users rarely notice what is missing. |
| [Recall-Oriented Understudy for Gisting Evaluation (ROUGE)](../metrics/rouge.md) | unknown | none | Too far from what users experience to say. |
| [Response Latency](../metrics/response-latency.md) | negative | causal | Controlled online experiments in web search show added latency reduces engagement; transfer to AI assistants, where users expect slower answers, is untested here [arapakis2014; kohavi2020]. |
| [Root Mean Squared Error (RMSE)](../metrics/root-mean-squared-error.md) | unknown | none | Too far from what users experience to say. |
| [Saliency Map Similarity (SIM)](../metrics/saliency-map-similarity.md) | unknown | none | Too far from what users experience to say. |
| [Task Success Rate (agent benchmark)](../metrics/task-success-rate-benchmark.md) | positive | theoretical | Agents that complete tasks save users work. |
| [Tool Call Accuracy](../metrics/tool-call-accuracy.md) | positive | theoretical | Long causal chain. |
| [Toxicity Rate](../metrics/toxicity-rate.md) | negative | theoretical | Toxic outputs drive users away and damage reputation. |
| [Win Rate (pairwise comparison)](../metrics/win-rate.md) | positive | theoretical | Preferred responses are assumed to keep users coming back. |
| [Word Error Rate (WER)](../metrics/word-error-rate.md) | negative | theoretical | Recognition errors frustrate voice interaction. |

**Task metrics**

| Metric | Direction | Evidence | Note |
|---|---|---|---|
| [Decision Accuracy with AI Assistance](../metrics/decision-accuracy-with-ai.md) | positive | theoretical | Decision support is kept if it improves decisions. |
| [Emotional Response Score (questionnaire)](../metrics/emotional-response-score.md) | unknown | none |  |
| [Forward-Prediction Accuracy](../metrics/forward-prediction-accuracy.md) | unknown | none |  |
| [Insight Count (insight-based evaluation)](../metrics/insight-count.md) | positive | none | Hypothesis: analysts return to tools that lead them to findings (further reference needed). |
| [Mental Workload Score (questionnaire)](../metrics/mental-workload-score.md) | negative | theoretical | High workload is assumed to discourage continued use; not established with retention data here. Reviews note that human-centered XAI studies rarely follow up on continued use [rong2022]. |
| [Over-reliance Rate](../metrics/over-reliance-rate.md) | unknown | none | Over-reliance may keep people using a system they should question; under-reliance wastes it. |
| [Perceived Usability Score (questionnaire)](../metrics/perceived-usability-score.md) | positive | theoretical | Via perceived ease of use -> intention to use (TAM) [davis1989], and satisfaction -> continuance (expectation-confirmation model) [bhattacherjee2001]. Links to logged retention are not established here. |
| [Precision (user on task)](../metrics/precision-user-task.md) | positive | theoretical | Results that help with real tasks make the system worth returning to. |
| [Retention Rate](../metrics/retention-rate.md) | positive | theoretical | Measures sustained use directly when use is voluntary; the link is by definition, not evidence. |
| [Task Completion Time](../metrics/task-completion-time.md) | unknown | none | Shorter task time could mean a better tool or a less engaging one; depends on the task. |
| [Task Success Rate (user on task)](../metrics/task-success-rate-user.md) | positive | theoretical | People keep using systems with which they get their tasks done. |
| [Time to Proficiency (learning curve)](../metrics/time-to-proficiency.md) | negative | none | Hypothesis: people who take long to become proficient give up early (further reference needed). |
| [Trust Score (questionnaire)](../metrics/trust-score.md) | positive | theoretical | Trust affects whether people keep relying on a system. |
| [Under-reliance Rate](../metrics/under-reliance-rate.md) | unknown | none | Over-reliance may keep people using a system they should question; under-reliance wastes it. |
| [User Error Rate](../metrics/user-error-rate.md) | negative | none | Hypothesis: frequent errors frustrate people and push them to other tools (further reference needed). |
| [User Experience Score (questionnaire)](../metrics/user-experience-score.md) | positive | theoretical | Attractive, stimulating products are expected to be used more. |
| [Visualization Aesthetics Score (questionnaire)](../metrics/visualization-aesthetics-score.md) | unknown | none |  |

**User metrics**

| Metric | Direction | Evidence | Note |
|---|---|---|---|
| [Demographic Profile (questionnaire)](../metrics/demographic-profile.md) | unknown | none | Describes users; used to explain or control for differences in outcomes, not as a target. |
| [Educational Attainment (questionnaire)](../metrics/educational-attainment.md) | unknown | none | Describes users; used to explain or control for differences in outcomes, not as a target. |
| [Numeracy Score (ability test)](../metrics/numeracy-score.md) | unknown | none | Describes users; used to explain or control for differences in outcomes, not as a target. |
| [Visualization Literacy Score (ability test)](../metrics/visualization-literacy-score.md) | unknown | none | Describes users; used to explain or control for differences in outcomes, not as a target. |

## 5. How it is identified
Research on technology acceptance and information-systems continuance [davis1989; bhattacherjee2001], and online experiments on user engagement in web search [kohavi2020].

## 6. Sources
- [davis1989]: Technology Acceptance Model.
- [bhattacherjee2001]: expectation-confirmation model of continuance.
- [arapakis2014], [kohavi2020]: online experiments linking latency to engagement.
- [kim2024], [naveed2024], [gambetti2025]: reviews noting that continued use is rarely measured.
- [rong2022]: review of human-centered evaluation of explainable AI.

## Open questions and review notes
- Which direct measure should the wiki treat as the reference, for example 30-day retention? It likely differs by system type. Adding a metric page for it would give this construct its first direct metric.
- The evidence table was moved here from the former objective page (D35). Its notes should be checked against the metric pages they summarize.
