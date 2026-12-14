---
id: fault-tolerance
title: "Reliability: fault tolerance and recovery"
aliases: [recoverability, fault recovery, crash recovery]
page_type: construct
template_version: "0.3"
fields: [software-engineering, systems]

broader: [reliability]

relations:
  - {type: enables, target: data-integrity, evidence: none, note: "Hypothesis: work survives crashes, closed tabs and lost connections only if the system saves or restores state when they happen (further reference needed)."}

status: ai-draft
last_reviewed: null
reviewers: []

sources: [iso25010]
---

# Reliability: fault tolerance and recovery

> Whether the system keeps working, or recovers without loss, when something fails.

## 1. Definition
The degree to which the system operates as intended despite faults, and the degree to which it can recover data and restore its state after an interruption [iso25010]. Typical faults in interactive apps: a lost network connection, a closed browser tab, a server restart, a media file that fails to load.

## 2. Boundaries
Narrower than [reliability](reliability.md), which also includes availability over time. It is tested by injecting faults on purpose (closing the tab mid-task, cutting the network) and checking what survives.

## 3. Related constructs

### 3.1 Narrower constructs
None yet.
<!-- generated:narrower:start -->
_None yet._
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- generated:relations:start -->
- **Enables** [Data integrity](data-integrity.md) (none): Hypothesis: work survives crashes, closed tabs and lost connections only if the system saves or restores state when they happen (further reference needed).
<!-- generated:relations:end -->

## 4. Metrics
No metric page yet (D38). Planned: Fault-Injection Pass Rate (share of scripted fault scenarios after which the app recovers with no loss); a target form of invariant for faults the team commits to handling.
<!-- generated:metrics:start -->
_No metric page yet._
<!-- generated:metrics:end -->

## 5. How it is identified
Software product quality models [iso25010].

## 6. Sources
- [iso25010]

## Open questions and review notes
- None yet.
