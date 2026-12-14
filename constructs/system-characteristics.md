---
id: system-characteristics
title: System characteristics
aliases: [system properties, component characteristics, machine characteristics]
page_type: construct
template_version: "0.3"
fields: [information-retrieval, machine-learning, software-engineering]

broader: []
relations: []

status: ai-draft
last_reviewed: null
reviewers: []

sources: [hersh2000, turpin2006]
---

# System characteristics

> Properties of the system under evaluation, at whatever scope, that can be stated without a particular user doing a particular task.

## 1. Definition
Properties of what builders design and can change: the quality of its outputs, its speed, its reliability and its cost, measured with test data, benchmarks, or telemetry. The system under evaluation can be at any scope: a model, a module such as a retriever or a classifier, or the whole app as delivered.

## 2. Boundaries
**Scope is relative, so it is not a root.** A module is a system in its own right, and most systems are parts of larger systems: a retriever is a system to the team that builds it and a component of the question-answering app that uses it, which is in turn one tool inside an analyst's workflow. The wiki therefore no longer separates component from system characteristics (D36, which replaces D28). The scope of a measurement is stated where it is made: in the metric page's construct statement and in the evaluation plan.

What scope still changes is what a number can show. Errors that accumulate between parts appear only when the larger system is measured, and gains in a part do not automatically become gains in the whole: in IR, large gains in batch effectiveness did not always improve users' task performance [hersh2000; turpin2006].

Unlike [task characteristics](task-characteristics.md), system characteristics do not need a user pursuing a goal. Unlike [user characteristics](user-characteristics.md), they are designed, not sampled (D24).

## 3. Related constructs

### 3.1 Narrower constructs
[System performance](system-performance.md) covers how well the system does its job; [resource cost](resource-cost.md) sits beside it. Effects of system characteristics on task characteristics, such as faster responses shortening tasks, are recorded as relations between constructs, not as narrower constructs.
<!-- generated:narrower:start -->
- [Resource cost](resource-cost.md)
- [System performance](system-performance.md)
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
_None recorded yet._
<!-- generated:relations:end -->

## 4. Metrics
Metrics attach to narrower constructs. Metrics of small parts are usually the cheapest to compute and the furthest from what users experience.
<!-- generated:metrics:start -->
_No metric page yet._
<!-- generated:metrics:end -->

## 5. How it is identified
Top-level split decided by the team on 2026-10-26; the separate component root was merged into this one on 2026-12-14 (D36).

## 6. Sources
- [hersh2000], [turpin2006]: batch gains that did not reach users.

## Open questions and review notes
- Should scope get a facet value (model, module, app) so that metric pages can be filtered by it? For now the `subject` facet has a single `system` value and scope is stated in prose.
