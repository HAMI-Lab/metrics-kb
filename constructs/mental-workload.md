---
id: mental-workload
title: Mental workload
aliases: [cognitive load, task load, effort]
page_type: construct
template_version: "0.3"
fields: [hci, human-factors]

broader: [task-efficiency]
relations:
  - {type: influences, target: sustained-use, sign: negative, evidence: none, note: "Hypothesis: a tool that is tiring to use is dropped when people have an alternative (further reference needed)."}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [hart1988, iso9241-11]
---

# Mental workload

> The mental demand a task places on a person using a system.

## 1. Definition
How much mental (and physical and temporal) demand doing a task with the system places on a person [hart1988].

## 2. Boundaries
It is about the person's state during the task, not about the system's qualities ([perceived usability](perceived-usability.md)). It is placed under [task efficiency](task-efficiency.md) because ISO 9241-11 counts human effort as a resource [iso9241-11].

## 3. Related constructs

### 3.1 Narrower constructs
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influences** [Sustained use](sustained-use.md) (−, none): Hypothesis: a tool that is tiring to use is dropped when people have an alternative (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
Self-report questionnaires such as NASA-TLX are cheapest; physiological measures and secondary-task methods are alternatives.
<!-- generated:metrics:start -->
- [Mental Workload Score (questionnaire)](../metrics/mental-workload-score.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Human factors research on workload [hart1988].

## 6. Sources
- [hart1988]
- [iso9241-11]

## Open questions and review notes
- Is task efficiency the right parent, or should mental workload be a root construct shared with human factors?
