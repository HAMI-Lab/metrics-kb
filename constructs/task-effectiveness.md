---
id: task-effectiveness
title: Task effectiveness
aliases: [task effectiveness]
page_type: construct
template_version: "0.3"
fields: [hci]

broader: [task-performance, usability]
relations:
  - {type: influences, target: sustained-use, sign: positive, evidence: none, note: "Hypothesis: people keep using tools with which they get their tasks done (further reference needed)."}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [iso9241-11]
---

# Task effectiveness

> The accuracy and completeness with which users reach their goals.

## 1. Definition
Here a *task* is the combined setting in which a user uses a system to achieve a certain goal: properties of a task belong to the user, the system, and the goal together. Task effectiveness is the accuracy and completeness with which users achieve specified goals [iso9241-11]. More effectiveness means the outcome the user produced with the system is more correct and more complete.

## 2. Boundaries
It judges the *outcome* of the user and system together, unlike [output quality](output-quality.md), which judges what the system produces by itself. It ignores the effort spent, which is [task efficiency](task-efficiency.md).

## 3. Related constructs

### 3.1 Narrower constructs
Narrower constructs are field-specific forms of outcome quality, such as how relevant search results are to the user's own task.
<!-- generated:narrower:start -->
- [Task effectiveness: decision correctness](decision-correctness.md)
- [Task effectiveness: insight generation](insight-generation.md)
- [Task effectiveness: situational relevance](situational-relevance.md)
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influences** [Sustained use](sustained-use.md) (+, none): Hypothesis: people keep using tools with which they get their tasks done (further reference needed).
- **Influenced by** [Output quality](output-quality.md) (+, none): Hypothesis: better outputs give people better material to finish their tasks with, if they can tell good outputs from bad (further reference needed).
- **Influenced by** [Retrieval effectiveness](retrieval-effectiveness.md) (+, correlational): Large gains in batch retrieval effectiveness did not always improve users' task performance; the link is weaker than often assumed.
- **Moderated by** [Literacy: information literacy](information-literacy.md), on the link from [Retrieval effectiveness](retrieval-effectiveness.md) to here (none): Hypothesis: skilled searchers can make up for weaker rankings by reformulating queries and judging sources (further reference needed).
- **Moderated by** [Literacy: visualization literacy](visualization-literacy.md), on the link from [Output quality](output-quality.md) to here (none): Hypothesis: for visual outputs, readers with low visualization literacy may gain less from better charts (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
Gap: there is no general task-success-rate page yet, although task success is the most common effectiveness metric in usability studies.
<!-- generated:metrics:start -->
- [Task Success Rate (user on task)](../metrics/task-success-rate-user.md)
- [User Error Rate](../metrics/user-error-rate.md)
<!-- generated:metrics:end -->

## 5. How it is identified
Standard definition [iso9241-11].

## 6. Sources
- [iso9241-11]

## Open questions and review notes
- Two parents: task performance (outcomes and resources) and usability (the ISO decomposition). Keep both?
- Add a Task Success Rate metric page.
