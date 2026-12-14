# Interactive Systems Evaluation Metrics Wiki

A wiki of evaluation metrics for human-facing intelligent and interactive systems: human-AI interaction, information retrieval, recommender systems, visualization, LLM and agent evaluation, and related fields. A metric is in scope when the system or component it evaluates produces output that people consume or interact with, in any modality (D29). It helps researchers and practitioners decide which metrics to use, what each one actually measures, and what can go wrong when they rely on it.

Every metric page answers the same questions: **what** is measured, **how**, **why**, **who** is involved, and **which metrics are related**. Business objectives, such as sustained use or improved usability, belong to a specific app and are set with its team (see [D35](schema/DECISIONS.md)); the wiki holds the general evidence on how metrics relate to the two most common ones, on the construct pages [Sustained use](constructs/sustained-use.md) and [Usability](constructs/usability.md).

**Start here:** the [wiki map](docs/wiki-map.md) links every page from one place, grouped by root and by strategy layer. Looking for a specific questionnaire, test or benchmark, such as SUS, VLAT or MMLU? Its [instruments table](docs/wiki-map.md#4-instruments) gives the metric page that holds it. The [construct DAG](constructs/index.md) shows the same structure as a diagram.

## Design philosophy

The short version: a metric is where a question about something (a **construct**) meets a reusable way of measuring (a **strategy**). The wiki keeps the two apart, so that each metric page can say exactly which question it answers and how, and so that what is shared across metrics is written once.

The reasons for each decision are in [`schema/DECISIONS.md`](schema/DECISIONS.md); the numbers below (D1, D20 …) point there.

### What is a construct?

A construct is the thing you actually want to know about, as opposed to the number you compute to find out.

- You want to know whether a search engine finds the right documents. That is **relevance**, the construct. Precision is one number that measures it.
- You want to know whether people find an app easy to use. That is **perceived usability**. A SUS score is one number that measures it.

Keeping the two apart matters because a number can drift away from what you meant to measure: a team can push precision up and still leave users unhappy with their searches.

Three quick checks tell you whether something is a construct (D32, D33):
1. **About the what, not the how.** You can name it without saying how it is measured. "Relevance" passes; "word overlap with a reference text" does not, because it describes a way of measuring.
2. **Something that varies.** Things can have more or less of it, or a different kind of it: a part of a system, the whole system, a person using the system, or the person alone. Perceived usability varies by degree; a person's first language varies by kind.
3. **Measurable in more than one way.** More than one method could measure it, at least in principle. Relevance can be measured with judged test queries or with people's own searches.

Some entries in the construct tree are headings that group constructs rather than constructs themselves, such as the three top-level groups (system, task and user characteristics) and *User background*. The wiki does not treat these as constructs either: what one particular test happens to cover (GSM8K tests math, which is described with the test itself), the goals of one specific product, and how much judges agree with each other (that is about the measurement, not the thing measured).

A construct can have several facets measured in different ways. Trustworthiness, for example, covers factuality and groundedness, which are measured on outputs; how trustworthy people *perceive* a system to be is a separate construct, trust in the system, measured with questionnaires.

### 1. Constructs, strategies and metrics, read like a research project
Think of how an empirical study is put together:

| In a study | In the wiki | How many |
|---|---|---|
| The variables a research question asks about | **Constructs**: what we want to know about, such as relevance, perceived usability or trust | Open-ended: there is no end to what one can ask about |
| The methodology | **Strategies**: how data is gathered and turned into a number | Few, and heavily reused, often renamed or rediscovered across fields, like popular software libraries |
| The measures defined to answer the question | **Metrics**: one page per operationalization, read as a class | Many: every study defines or reuses some |
| The concrete questionnaires, tests and data sets used | **Instruments**: objects of a metric, listed and compared on its page | Very many; the wiki lists representative ones |

Metrics are the meeting points. A metric page names the constructs it measures and the method and route it uses, and inherits the caveats on those strategy pages instead of repeating them (D1, D10).

What follows from the cardinalities:
- **The construct DAG is curated, not complete.** It should have enough depth and breadth to show the structure, but it will never contain every possible construct. Constructs are added when a metric needs one.
- **Strategy pages are where care pays off most**, because one good page serves many metrics.
- **Metric pages should be cheap to write**, because they lean on the other two.
- **Instrument lists stay short.** Complete catalogs, such as benchmark registries, live elsewhere and are cited.

### 2. Constructs form a DAG with three roots
Constructs are arranged from broad to narrow. A construct can have several broader constructs (a DAG, not a tree), so a concept like trustworthiness can sit under both retrieval relevance and output quality without being duplicated (D3). Metrics have no hierarchy of their own: what looks like one is usually variants, parts or derivations, which the metric pages record as relations (D4).

The three roots are sorted by **what you need in order to measure the construct** (D12–D15):

| Root | What it covers | Measured with |
|---|---|---|
| [System characteristics](constructs/system-characteristics.md) | What builders design, at any scope (a model, a module such as a retriever or classifier, or the whole app): output quality, safety, fairness, robustness, responsiveness, cost | Test data or telemetry, no user pursuing a goal |
| [Task characteristics](constructs/task-characteristics.md) | A user using the system to reach a goal: effectiveness, efficiency, usability, experience, trust, reliance | People doing tasks |
| [User characteristics](constructs/user-characteristics.md) | The person alone, independent of any system: literacy, numeracy, background such as education | Tests of the person, or questions about them |

The roots also differ in **who controls the variable** (D24). Builders design and change systems. Task characteristics are outcomes of use. User characteristics are attributes no one controls: a study can only select or sample people, and uses these variables to explain differences in outcomes. That is why latent abilities such as numeracy are constructs for people, while machine capabilities such as math or reasoning are not (D23).

**Inside the system root**, system performance has two kinds of narrower constructs. Some are typed by what the system takes in and puts out: classification (a label from a fixed set), closed answers (one correct answer per item), retrieval and recommendation (items for a query or a person), text generation, image generation, transcription (speech or images of text to text), grounding (a location for an instruction), visual attention prediction (where people will look), tool use and explanation. What the test data probes, such as knowledge or reasoning, is not a construct in the DAG; it belongs to the test data and is named in prose (D23). The others are qualities of what is delivered: output quality, responsiveness, robustness, consistency across runs.

**Scope is not a root** (D36). A module is a system in its own right, and most systems are parts of larger systems: a retriever is a component of a question-answering app, which is one tool in an analyst's workflow. So the wiki has no separate component root; a model is evaluated under system characteristics whether it is a step inside an app or the whole app. The scope of a measurement is stated on the metric page and in the evaluation plan.

The split between roots matters because **gains do not automatically carry over**: from a part to the whole, where errors pile up between parts, or from the system to its users. Effects that cross roots, such as faster responses improving usability, are recorded as typed relations between constructs (below).

**Constructs are related in more ways than broader and narrower** (D37). The hierarchy says what is a kind or a part of what. Other relations say how constructs bear on each other, and each construct page lists them in section 3.2:

| Relation | Meaning | Example |
|---|---|---|
| influences (+ or −) | Changing this construct is expected to change the other | responsiveness → usability (+) |
| enables | This construct is a precondition for the other: necessary, not sufficient | calibration → appropriate reliance |
| moderates | This construct changes the strength of a link between two others | numeracy moderates calibration → appropriate reliance |
| trades off with | Improving one tends to cost the other | resource cost ↔ output quality |

Each relation states its evidence on the same scale as everywhere else (causal, correlational, theoretical, none); a relation with no source is a hypothesis and says so. A relation is written once, on the page it starts from, and listed on both pages. The [construct DAG page](constructs/index.md) draws them in a separate diagram.

**Not every metric is a matter of degree** (D38). Most metrics are graded: any improvement counts. Some requirements are invariants: no saved work may be lost, every button must do what it promises. For those, the target is zero failures, and each failure is a defect to fix, not a lower score. Constructs such as [functional suitability](constructs/functional-suitability.md), [reliability](constructs/reliability.md), [data integrity](constructs/data-integrity.md) and [interaction breakdowns](constructs/interaction-breakdowns.md) cover them. Two fields on every metric page make the difference visible:
- `target_form`: graded, threshold, or invariant.
- `diagnostic_reach`: how far a bad reading points to a fix. A failed check that names the faulty behaviour **localizes**; per-item failures or drop-off at one step **narrows**; an overall score that only moves **signals**. A metric that only signals, such as task efficiency or a questionnaire score, should be paired with metrics that narrow or localize, so that a worse number leads to a next step.

### 3. One metric page per computation per root
A page describes one operationalization. Variants that differ only in a parameter (precision@k, macro vs micro averaging) stay on the same page, and uses of the same computation in different fields go in section 3.1 (D5). A page can measure several constructs, as long as they sit under the same root (D6, D20).

When the same formula measures constructs under **different roots**, it gets one page per root, with titles qualified by how the number is obtained (D20). The canonical example is precision:

- [Precision (benchmark)](metrics/precision-benchmark.md): fixed queries and assessor judgments; measures a retrieval component's topical relevance.
- [Precision (user on task)](metrics/precision-user-task.md): the user's own queries and judgments; measures situational relevance of results for the user's task.

Only the formula is shared. Who sets the inputs, who judges, the construct, and the method all differ. The gap between them is a principal-agent problem: builders optimize the cheap benchmark number, users experience the task-level one, and the two are linked only empirically and weakly. Two pages let that link be stated as evidence. Method changes within a root (explicit judgments vs clicks) do not make a new page. The validator enforces the rule.

**Instruments are grouped, not paged** (D25). A standardized questionnaire or test is an instantiation of a metric. Instruments that measure the same construct with the same method share one page, titled by construct and method: [Perceived Usability Score (questionnaire)](metrics/perceived-usability-score.md) holds SUS, UMUX and UMUX-LITE. Each page lists its instruments in front matter and compares them in section 2.6; instrument names stay searchable as aliases.

**A metric page is a class; instruments are its objects** (D27). The page fixes what every instrument shares: construct, method, route, the computation with its parameters, and the caveats. An instrument fixes the content: the items, or the benchmark's inputs and references. What an instrument probes, such as math reasoning for GSM8K, belongs to the instrument, so the 2.6 lists are grouped by it. The lists are representative, not complete.

Instruments come in three kinds (D30): **content** fixes what is measured on (items, a benchmark), **scorer** fixes how outputs are judged (a learned metric such as COMET, a toxicity classifier, an LLM judge), and **suite** is an aggregate over benchmarks. **An average over benchmarks measures no single construct**: it mixes demands, scales and chance levels, and a change can come from any member. Read the member scores first.

### 4. Strategies have two layers
- **Methods** say how data is gathered: benchmarks (also called test collections or labeled datasets), logs and telemetry, questionnaires, task studies, ability tests, adversarial testing, controlled comparison. The full list is `research_method` in the vocabulary; not every method has a page yet (D18).
- **Routes** say how data becomes a number: direct reading, self-report, external judgment, comparison against reference data, comparative judgment, difference scoring, coding qualitative data, statistical modeling (D10).

Keeping the layers apart matters because the same data can be scored in different ways (questionnaire answers can be self-reports, coded text or test answers scored against a key), and each layer carries its own caveats: sampling and recording on method pages, scoring on route pages.

**Comparisons.** When a metric *is* a difference between conditions, such as a drop under perturbed inputs or a gap between groups, the method is [controlled comparison](strategies/controlled-comparison.md) and the route is [difference scoring](strategies/difference-scoring.md). When a comparison only tests whether a metric differs (an A/B test on task time), that is study design and stays out of scope; so does the significance test itself, which is analysis rather than measurement (D21).

**Agreement statistics** such as Cohen's kappa, Krippendorff's alpha and the intraclass correlation describe the judges, not the system, task or user. They live in the reliability sections of route pages, not on metric pages (D21).

### 5. What the wiki deliberately does not model
- **Instrument details.** Instruments are listed and compared on metric pages (D25), but they get no pages of their own. The exact wording and layout of a questionnaire, or the code of an evaluation tool, stay with their authors and are cited.
- **Individual studies.** There are no records per paper. Relations between constructs are stated as claims with their sources (D37), not built from per-study records; other evidence is cited on metric pages and in the evidence tables of the sustained use and usability construct pages (D22, D35).
- **Complete catalogs and individual runs.** Metric pages list representative instruments, not every benchmark (D27). Records of individual evaluation runs, with their scores and settings, belong to result repositories such as [Every Eval Ever](https://github.com/evaleval/every_eval_ever) [batzner2026].

### 6. Validity: light on the page, deep in conversation
Pages carry just enough validity content: whether the number is a direct or proxy measure (2.1), how reliable it is (2.2), what happens when people optimize it (4.3), and a `validity_concern` flag (low, moderate, high). The full set of validity questions belongs to an interactive interview, which asks them when they matter (D11).

When a metric is **a proxy with a known gap**, its page says so in plain terms: which decisions the number can support, which it cannot, and what to check before relying on it.

### 7. Honesty about evidence
- Every claim that is not common knowledge cites a source in [`references/bibliography.yaml`](references/bibliography.yaml), using author-year keys such as `[jarvelin2002]`. Citations are never invented.
- **Findings and hypotheses are kept apart.** A finding attributed to a paper whose details have not been checked is marked "(check against the paper)". A claim that no known source states is written as "Hypothesis:", followed by why it could be true and "(further reference needed)".
- Evidence strength for links from metrics to sustained use and usability is stated as causal, correlational, theoretical or none; theoretical links are called theoretical.
- References added by AI are marked `verified: false` until a person checks them.

### 8. Writing for readers
Plain language and short sentences, with jargon explained on first use. A metric known by an acronym is titled "Full Name (ACRONYM)", such as [Normalized Discounted Cumulative Gain (nDCG)](metrics/ndcg.md), and the full name appears again in its definition. Every heading in every template carries a note on the question it answers, collected in the [page guide](schema/page-guide.md) (D8).

## Layout

| Folder | Contents |
|---|---|
| [`docs/`](docs/wiki-map.md) | `wiki-map.md` (generated): every page linked from one place, and a table of every instrument. `stress-test-eee.md`: 50 metrics from the Every Eval Ever registry mapped onto the wiki, the evidence for D28-D30. `stress-test-hci-vis.md`: 50 HCI and visualization metrics from surveys, questionnaire repositories and libraries mapped onto the wiki, with the collections found; the evidence for D39. |
| [`constructs/`](constructs/index.md) | One page per construct; `dag.yaml` (the DAG, hand-editable); `index.md` (generated diagram and tree). |
| `metrics/` | One page per metric, with its instruments listed in front matter and section 2.6. |
| `strategies/` | One page per route, and one per research method that has a page so far. |
| `schema/` | Templates for the three page types, `vocabulary.yaml` (allowed tag values), `page-guide.md` (generated), `DECISIONS.md` (decisions and their reasons). |
| `references/` | `bibliography.yaml`: every source that pages may cite. |
| `scripts/` | `validate.py` (checks everything), `build.py` (regenerates derived content), `sync_constructs.py` (keeps `dag.yaml` and construct pages in sync). |

Page types considered for later: task pages (for example "document search and summarization") and decision guides.

## How a page is structured

Each page has two parts:
1. **Front matter** (the YAML block at the top): short, comparable facts. On metric pages: the construct statement and the constructs it measures, direct vs proxy, research method and route, named instruments, how much validity deserves attention, cost, and related metrics. Scripts use these to build tables and lists.
2. **Body**: one section per question, with the same headings on every page of that type. The [page guide](schema/page-guide.md) lists every heading and the question it answers.

On metric pages, sections 2.1-2.5 describe the whole family of instruments: validity, reliability, data collection, computation, and scale. Section 2.6 describes each instrument: what it contains and probes, its unit and range, and its scoring rules, grouped by what the instruments probe (D27).

On metric pages, the construct is described as *property of subject in context*, tagged with five facets: `subject`, `aspect`, `perspective`, `quantity_form` and `context`. The free-text `construct.statement` is the authoritative definition, written at the level of the "spirit" of the measurement; tags are aids.

Related metrics (section 5) come in three kinds: operationally related (shared computation), conceptually related (same or related construct), and empirical co-movements (evidence of moving together), kept apart because evidence often contradicts what concepts suggest (D7).

### Generated content

Some content is generated and must not be edited by hand: blocks between `<!-- generated:...:start -->` and `<!-- generated:...:end -->` markers, `constructs/index.md`, `schema/page-guide.md` and `docs/wiki-map.md`. Run `python scripts/build.py` after changing front matter or templates.

### Editing the construct DAG

Edit structure (title, `broader`) either in a construct page or in `constructs/dag.yaml`, then run `python scripts/sync_constructs.py`. It compares both with the last synced state and copies the change across (D9). If both sides changed the same construct differently, or a construct was removed from the YAML, it stops without writing anything and says what to fix by hand; it never deletes a page. To rename, change the id in the YAML and add `renamed_from: <old id>`.

## Status and trust

Every page carries a `status`: `ai-draft` → `human-edited` → `human-reviewed` → `expert-verified`. Treat `ai-draft` pages as unchecked. Human edits are authoritative; AI assistants follow the rules in [`CLAUDE.md`](CLAUDE.md).

## Adding or editing a page

1. Copy the template from `schema/` (`metric-template.md`, `construct-template.md` or `strategy-template.md`) to the matching folder as `<id>.md`. For a new construct, adding an entry to `constructs/dag.yaml` and syncing creates the stub for you.
2. Fill in the front matter using values from `schema/vocabulary.yaml`.
3. Cite only keys that exist in `references/bibliography.yaml`; add new sources there first.
   To add a questionnaire, test or benchmark, do not make a new page: add it to the metric page for its construct and method, in `operationalization.instruments` and section 2.6, and add its name to `aliases`.
4. Run `python scripts/sync_constructs.py` (if constructs changed), then `python scripts/build.py`, then `python scripts/validate.py`, and fix what it reports.

## Viewing

The pages read well on GitHub, including the Mermaid diagrams. For a searchable site for readers who do not use GitHub, the plan is to publish with MkDocs Material (not set up yet).
