---
id: retrieval-effectiveness
title: Retrieval effectiveness
aliases: [search effectiveness]
page_type: construct
template_version: "0.3"
fields: [information-retrieval]

broader: [retrieval-performance]
relations:
  - {type: influences, target: task-effectiveness, sign: positive, evidence: correlational, note: "Large gains in batch retrieval effectiveness did not always improve users' task performance; the link is weaker than often assumed.", sources: [hersh2000, turpin2006]}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [manning2008, saracevic2007, hersh2000, turpin2006]
---

# Retrieval effectiveness

> How well a retrieval system returns information that serves the user's need.

## 1. Definition
The degree to which a search or retrieval system returns information that meets the information need behind a query [manning2008].

## 2. Boundaries
It concerns the system's results, measured without a particular user pursuing a goal. Its sibling [retrieval efficiency](retrieval-efficiency.md) covers what returning them costs. User-side outcomes, such as finding an answer faster, belong under [task performance](task-performance.md).

## 3. Related constructs

### 3.1 Narrower constructs
[Relevance](relevance.md) is the central narrower construct; other candidates (coverage, diversity, novelty) are not yet added.
<!-- generated:narrower:start -->
- [Retrieval effectiveness: relevance](relevance.md)
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Influences** [Task effectiveness](task-effectiveness.md) (+, correlational): Large gains in batch retrieval effectiveness did not always improve users' task performance; the link is weaker than often assumed. [hersh2000; turpin2006]
- **Moderated by** [Literacy: information literacy](information-literacy.md), on the link from here to [Task effectiveness](task-effectiveness.md) (none): Hypothesis: skilled searchers can make up for weaker rankings by reformulating queries and judging sources (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
<!-- generated:metrics:start -->
_No metric page yet._
<!-- generated:metrics:end -->

## 5. How it is identified
IR literature [manning2008; saracevic2007].

## 6. Sources
- [manning2008]
- [saracevic2007]

## Open questions and review notes
- Placed under retrieval performance (decided 2026-10-26), so it is a level in the DAG, not just a prefix on titles.
