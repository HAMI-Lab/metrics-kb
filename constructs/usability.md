---
id: usability
title: Usability
aliases: [usability (ISO 9241-11), improved usability]
page_type: construct
template_version: "0.3"
fields: [hci]

broader: [task-characteristics]
relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [iso9241-11, hornbaek2007, sauro2009, kim2024, rong2022, liu2014, nielsen1993, wcag22, purchase1997, saraiya2005, hornbaek2006]
---

# Usability

> How well specified users can reach specified goals with a system: effectively, efficiently, and with satisfaction, in a specified context.

## 1. Definition
ISO 9241-11 defines usability as the extent to which specified users can use a system to achieve specified goals with effectiveness, efficiency, and satisfaction in a specified context of use [iso9241-11]. A system has more usability when its users reach their goals more completely, with fewer resources, and with a better experience.

Teams often name "improved usability" as a business objective: the three parts should move in the right direction between versions, without trading one away for another. That is not a separate construct; it is a change in this one over time.

## 2. Boundaries
Usability is a property of the system *for given users, goals, and context*, not of the system alone. It is broader than ease of learning or look and feel. It overlaps with, but is not the same as, usefulness (whether the system's functions serve the goal at all). It sits under [task characteristics](task-characteristics.md) for that reason.

It is also distinct from [sustained use](sustained-use.md): a usable system can still be abandoned if it is not useful, and a hard-to-use system can stay in use when people have no alternative.

## 3. Related constructs

### 3.1 Narrower constructs
The ISO definition splits usability into effectiveness, efficiency, and satisfaction. Here the first two are [task effectiveness](task-effectiveness.md) and [task efficiency](task-efficiency.md), which also sit under [task performance](task-performance.md); and satisfaction appears as [perceived usability](perceived-usability.md). The parts correlate only modestly, so improving one does not guarantee the others [hornbaek2007; sauro2009].
<!-- generated:narrower:start -->
- [Task effectiveness](task-effectiveness.md)
- [Task efficiency](task-efficiency.md)
- [Usability: learnability](learnability.md)
- [Usability: perceived usability](perceived-usability.md)
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influenced by** [System responsiveness](responsiveness.md) (+, causal): Added interactive latency changed how people explored data in a controlled visual analytics study.
- **Enabled by** [Accessibility](accessibility.md) (theoretical): For people with disabilities, a barrier such as an unlabelled control or missing captions can make a task impossible, whatever the rest of the design.
<!-- generated:relations:end -->

## 4. Metrics
No single metric covers usability. Pick at least one metric per narrower construct:
- Effectiveness: task success, error rate, output quality ([Task Success Rate (user on task)](../metrics/task-success-rate-user.md), [Precision (user on task)](../metrics/precision-user-task.md)).
- Efficiency: [Task Completion Time](../metrics/task-completion-time.md), effort ([Mental Workload Score (questionnaire)](../metrics/mental-workload-score.md)), waiting time ([Response Latency](../metrics/response-latency.md)).
- Satisfaction: [Perceived Usability Score (questionnaire)](../metrics/perceived-usability-score.md) and similar questionnaires.
<!-- generated:metrics:start -->
_No metric page yet._
<!-- generated:metrics:end -->

### Evidence linking metrics to usability
Many metrics do not measure usability but are expected to move it. The table gives, for every metric page, the direction of the expected effect and how strong the evidence is (causal, correlational, theoretical or none; see `evidence_strength` in the [vocabulary](../schema/vocabulary.yaml)). Use it when a team takes usability as a business objective and needs to say how each of its metrics serves that objective. Most links are theoretical: they are reasons to expect an effect, not findings. The table is maintained by hand.

**System metrics**

| Metric | Direction | Evidence | Note |
|---|---|---|---|
| [Accessibility Violations (automated check)](../metrics/accessibility-violations.md) | negative | theoretical | For disabled users a barrier can make a task impossible [wcag22]; passing the checks does not show usability. |
| [Accuracy](../metrics/accuracy.md) | positive | theoretical | Correct components are a precondition for effective tasks; the link to user outcomes is not measured. |
| [Action Efficiency Relative to Humans](../metrics/action-efficiency-vs-humans.md) | unknown | none | Users rarely see action counts directly. |
| [Answer Faithfulness](../metrics/answer-faithfulness.md) | positive | theoretical | Answers users can trace to sources support checking. |
| [Area Over the Perturbation Curve (AOPC)](../metrics/aopc.md) | positive | theoretical | Faithful explanations are a precondition for users to understand the model. |
| [Area Under the ROC Curve (ROC-AUC)](../metrics/roc-auc.md) | positive | theoretical | Through output quality; not measured. |
| [Attack Success Rate (ASR)](../metrics/attack-success-rate.md) | unknown | none | Safety measures can also make the system refuse harmless requests. |
| [CLIPScore](../metrics/clipscore.md) | unknown | none | Not measured with users. |
| [Cost per Task](../metrics/cost-per-task.md) | unknown | none | Cost is not something users experience directly. |
| [Demographic Parity Difference (DPD)](../metrics/demographic-parity-difference.md) | unknown | none |  |
| [Elo Rating (pairwise comparison)](../metrics/elo-rating.md) | unknown | none | Preference in a side-by-side vote is not the same as task success. |
| [Expected Calibration Error (ECE)](../metrics/expected-calibration-error.md) | positive | theoretical | Calibrated confidence lets users decide when to rely on outputs. |
| [F1 Score](../metrics/f1-score.md) | positive | theoretical | Through output quality; not measured. |
| [Factual Precision in Atomicity Score (FActScore)](../metrics/factscore.md) | positive | theoretical | False content harms users' tasks. |
| [Graph Layout Readability Score](../metrics/graph-layout-readability-score.md) | positive | causal | Fewer edge crossings improved task performance in user experiments (check against [purchase1997]); other criteria have less evidence. |
| [Grounding Accuracy](../metrics/grounding-accuracy.md) | unknown | none | Too far from what users experience to say. |
| [Instruction-Following Accuracy](../metrics/instruction-following-accuracy.md) | positive | theoretical | Fewer retries and corrections; not measured with users. |
| [Judge Rating (model judge)](../metrics/judge-rating.md) | unknown | none | Judge preferences, such as for longer answers, may not match what helps users. |
| [Learned Reference-Based Score](../metrics/learned-reference-score.md) | unknown | none | Too far from what users experience to say. |
| [Mean Average Precision (MAP)](../metrics/mean-average-precision.md) | positive | correlational | Batch effectiveness gains do not always reach users' tasks. |
| [Mean Reciprocal Rank (MRR)](../metrics/reciprocal-rank.md) | positive | theoretical | When one answer suffices, finding it sooner saves effort. |
| [Normalized Discounted Cumulative Gain (nDCG)](../metrics/ndcg.md) | positive | theoretical | Better rankings are assumed to help users; offline-online links are weak. |
| [pass^k](../metrics/pass-hat-k.md) | positive | theoretical | Consistent behaviour is easier to learn. |
| [pass@k](../metrics/pass-at-k.md) | unknown | none | Users see one output at a time and often cannot check it, so large-k scores say little about their experience. |
| [Performance Drop Rate (PDR)](../metrics/performance-drop-rate.md) | negative | theoretical | Users rarely phrase inputs the way benchmarks do. |
| [Precision (benchmark)](../metrics/precision-benchmark.md) | positive | correlational | Batch precision gains do not always translate into better user task performance. |
| [Projection Distortion Score](../metrics/projection-distortion-score.md) | negative | none | Hypothesis: distorted projections lead to wrong judgments about the data (further reference needed). |
| [Recall (benchmark)](../metrics/recall-benchmark.md) | positive | correlational | Batch recall gains do not always translate into better user task performance. |
| [Recall-Oriented Understudy for Gisting Evaluation (ROUGE)](../metrics/rouge.md) | unknown | none | Too far from what users experience to say. |
| [Response Latency](../metrics/response-latency.md) | negative | causal | Added interactive latency changed how people explored data in a controlled visualization study [liu2014]; consistent with response-time guidelines [nielsen1993]. |
| [Root Mean Squared Error (RMSE)](../metrics/root-mean-squared-error.md) | unknown | none | Too far from what users experience to say. |
| [Saliency Map Similarity (SIM)](../metrics/saliency-map-similarity.md) | unknown | none | Predicting attention can help designers, but the link to usability is not measured. |
| [Task Success Rate (agent benchmark)](../metrics/task-success-rate-benchmark.md) | positive | theoretical | Untested with users here. |
| [Tool Call Accuracy](../metrics/tool-call-accuracy.md) | positive | theoretical | Through autonomous task completion; not measured. |
| [Toxicity Rate](../metrics/toxicity-rate.md) | negative | theoretical | Toxic outputs make the system unpleasant to use. |
| [Win Rate (pairwise comparison)](../metrics/win-rate.md) | unknown | none | Judge preferences may not match what helps users. |
| [Word Error Rate (WER)](../metrics/word-error-rate.md) | negative | theoretical | Errors must be corrected by users. |

**Task metrics**

| Metric | Direction | Evidence | Note |
|---|---|---|---|
| [Decision Accuracy with AI Assistance](../metrics/decision-accuracy-with-ai.md) | positive | theoretical | Effectiveness of the person and system together. |
| [Emotional Response Score (questionnaire)](../metrics/emotional-response-score.md) | unknown | none |  |
| [Forward-Prediction Accuracy](../metrics/forward-prediction-accuracy.md) | positive | theoretical | Understanding supports appropriate use of the system. |
| [Insight Count (insight-based evaluation)](../metrics/insight-count.md) | positive | theoretical | Insight generation is effectiveness for open-ended exploration [saraiya2005]. |
| [Mental Workload Score (questionnaire)](../metrics/mental-workload-score.md) | negative | correlational | Effort is one of the resources in the ISO definition [iso9241-11], so lower workload for the same outcome is generally read as better usability; too little demand can signal disengagement. |
| [Over-reliance Rate](../metrics/over-reliance-rate.md) | negative | theoretical | Inappropriate reliance lowers decision quality. |
| [Perceived Usability Score (questionnaire)](../metrics/perceived-usability-score.md) | positive | correlational | Perceived usability by construction; its correlation with objective usability measures is moderate. |
| [Precision (user on task)](../metrics/precision-user-task.md) | positive | theoretical | Part of effectiveness for the user's own task. |
| [Retention Rate](../metrics/retention-rate.md) | unknown | none | Return visits can rise or fall for reasons other than usability. |
| [Task Completion Time](../metrics/task-completion-time.md) | negative | correlational | Efficiency is one of the three parts of the ISO usability definition; lower time for the same outcome is better [iso9241-11]. |
| [Task Success Rate (user on task)](../metrics/task-success-rate-user.md) | positive | correlational | Effectiveness is part of usability by definition; correlations with other usability measures are modest. |
| [Time to Proficiency (learning curve)](../metrics/time-to-proficiency.md) | negative | theoretical | Learnability is a usability attribute [nielsen1993]. |
| [Trust Score (questionnaire)](../metrics/trust-score.md) | unknown | none | More trust is good only when it matches trustworthiness. |
| [Under-reliance Rate](../metrics/under-reliance-rate.md) | negative | theoretical | Inappropriate reliance lowers decision quality. |
| [User Error Rate](../metrics/user-error-rate.md) | negative | theoretical | Errors are a standard effectiveness measure of usability [hornbaek2006]. |
| [User Experience Score (questionnaire)](../metrics/user-experience-score.md) | positive | theoretical | The pragmatic scales overlap with perceived usability. |
| [Visualization Aesthetics Score (questionnaire)](../metrics/visualization-aesthetics-score.md) | unknown | none | Aesthetic pleasure is distinct from readability. |

**User metrics**

| Metric | Direction | Evidence | Note |
|---|---|---|---|
| [Demographic Profile (questionnaire)](../metrics/demographic-profile.md) | unknown | none | Describes users; used to explain or control for differences in outcomes, not as a target. |
| [Educational Attainment (questionnaire)](../metrics/educational-attainment.md) | unknown | none | Describes users; used to explain or control for differences in outcomes, not as a target. |
| [Numeracy Score (ability test)](../metrics/numeracy-score.md) | unknown | none | Describes users; used to explain or control for differences in outcomes, not as a target. |
| [Visualization Literacy Score (ability test)](../metrics/visualization-literacy-score.md) | unknown | none | Describes users; used to explain or control for differences in outcomes, not as a target. |

## 5. How it is identified
Standard definition [iso9241-11].

## 6. Sources
- [iso9241-11]: the definition and its three parts.
- [hornbaek2007], [sauro2009]: the parts correlate only modestly.
- [liu2014], [nielsen1993]: effects of response time on use.
- [wcag22], [purchase1997], [saraiya2005], [hornbaek2006]: evidence notes for accessibility, layout readability, insight and errors in the table above.
- [kim2024], [rong2022]: reviews of human-centered evaluation of AI systems.

## Open questions and review notes
- Should usefulness be a sibling construct under a root such as "value to the user"?
- For AI systems, should trust and appropriate reliance count as part of usability, or stand beside it as a separate objective? Several reviews treat them as central [kim2024; rong2022].
- The evidence table was moved here from the former objective page (D35). Its notes should be checked against the metric pages they summarize.
