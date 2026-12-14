---
# ---- Identity ----
id: construct-id                 # lowercase-hyphenated; must equal the file name without .md
title: Construct Name            # may carry a field prefix, e.g. "Retrieval effectiveness: topical relevance"
aliases: []                      # "concept" is a plain-language synonym for construct
page_type: construct
template_version: "0.3"
fields: []

# ---- Place in the construct DAG ----
broader: []                      # parent construct ids; more than one allowed. Edit here or in constructs/dag.yaml, then run scripts/sync_constructs.py

# ---- Other relations to constructs (D37) ----
relations: []                    # each item: {type: influences | enables | moderates | trades-off-with, target: <construct id>, evidence: causal | correlational | theoretical | none, note: "...", sources: []}; influences also takes sign: positive | negative | non-monotonic | unknown; moderates also takes from: <construct id> (the link moderated runs from it to target)

# ---- Provenance ----
status: ai-draft
last_reviewed: null
reviewers: []

sources: []
---

# Construct Name

> One-sentence summary of what this construct is about.

## 1. Definition
<!-- What is this construct, in plain language? What would it mean for a system or a person to have
     more or less of it? -->

## 2. Boundaries
<!-- How does it differ from its broader construct(s) and from its siblings? What is it often
     confused with? -->

## 3. Related constructs
<!-- How does this construct relate to others? The hierarchy (3.1) is one kind of relation; the typed
     relations (3.2) are the others. -->

### 3.1 Narrower constructs
<!-- How do the narrower constructs relate to each other: do they add up to this one, trade off,
     or cover different situations? The list itself is generated from their `broader` fields. -->
<!-- generated:narrower:start -->
<!-- generated:narrower:end -->

### 3.2 Other relations
<!-- Typed links besides the hierarchy (D37): what this construct influences, enables or moderates,
     and what it trades off with, plus the same links written on other pages that point here. Write
     each link once, in front matter `relations` of the page it starts from (for trades-off-with,
     either page); the list below is generated on both pages. A link no source supports has
     evidence `none` and a note that starts "Hypothesis:" and ends "(further reference needed)". -->
<!-- generated:relations:start -->
<!-- generated:relations:end -->

## 4. Metrics
<!-- Which metrics measure this construct, and when would you choose one over another? What part of
     the construct does no current metric capture? The list is generated from metric pages'
     construct.measures. -->
<!-- generated:metrics:start -->
<!-- generated:metrics:end -->

## 5. How it is identified
<!-- Where does this construct come from: theory, prior literature, or qualitative work such as
     interviews, diary studies, and observation that showed it matters to users? -->

## 6. Sources
<!-- Rendered list of the keys in front matter `sources`, with what each one supports. -->

## Open questions and review notes
<!-- Placement in the DAG, naming, disagreements, things to verify. -->
