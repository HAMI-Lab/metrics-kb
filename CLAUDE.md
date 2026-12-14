# Instructions for AI assistants working in this repo

Read `README.md` first. This file adds the rules for AI edits.

## Before editing anything
- Run `git log --oneline -20` and `git diff HEAD~5 --stat` (or since the last commit you made) to see what humans changed since your last session.
- For any page you are about to edit, run `git log -p -- <file>` and read the human changes. **Human edits are authoritative.** Do not revert, reword, or "tidy" text a human wrote or changed unless asked. If you think a human edit is wrong, say so in the page's "Open questions and review notes" section or in chat, and leave the text.
- Pages with `status: human-reviewed` or `expert-verified`: propose changes in chat or in review notes; do not edit the body unless asked.

## Writing rules
- Follow the template for the page type exactly (`schema/metric-template.md`, `construct-template.md`, `strategy-template.md`): same headings, same order, same front matter keys.
- One metric page per operationalization, and one per computation per root: all of a page's `construct.measures` must sit under the same root of the construct DAG (D20). Qualify the title when the same name exists under another root, e.g. "Precision (benchmark)" and "Precision (user on task)". Method changes within a root do not make a new page.
- Scope (D29): add a metric only if the system or component it evaluates produces output that people consume or interact with. Root (D36): a model, a module, and a whole app are all evaluated under system characteristics; there is no separate component root. State the scope (a step inside an app, or the app end to end) in the construct statement.
- Do not make a page for a standardized questionnaire, test or benchmark (D25). Put it on the page for its construct and method, e.g. "Perceived Usability Score (questionnaire)": list it in `operationalization.instruments` (with `probes` and `scale` where known), describe it in section 2.6, and add its name to `aliases`. A metric page is a class and instruments are its objects (D27): keep sections 2.1-2.5 about the whole family, put instrument-specific scales and scoring rules in 2.6, group 2.6 by what instruments probe, and list representative instruments, not all. Give each instrument a `kind` (D30): content, scorer (learned metric, classifier, LLM judge) or suite. For a suite, state in bold that the aggregate measures no single construct.
- Write `construct.statement` at the level of the "spirit" of the measurement; put field-specific uses in 3.1, not in separate pages or separate statements.
- Every metric links to at least one construct (`construct.measures`) and one strategy (`operationalization.route`). If no construct fits, add one (in `constructs/dag.yaml` or a new page) and say so in chat.
- Name libraries that compute a formula in 2.4 under "**Implementations.**", not as instruments; rule sets (accessibility checkers, linters) are scorer instruments. A computed metric that stands in for what people perceive says in 2.1 which human judgment or performance it was checked against (D39).
- Set `target_form` and `diagnostic_reach` (D38) on every metric page. Use invariant only when a single failure is a defect to fix; use localizes only when a failing reading names the faulty behaviour, not just the failing item.
- Set `validity_concern` honestly. Use `high` when the number is a proxy that is easy to game or when judges (human or model) go unchecked.
- Never edit between `<!-- generated:...:start -->` and `<!-- generated:...:end -->` markers, `constructs/index.md`, `schema/page-guide.md`, or `docs/wiki-map.md`; run `python scripts/build.py` instead.
- State relations between constructs other than broader and narrower in the `relations` front matter of the page the relation starts from (D37): influences (with a sign), enables, moderates (with `from`), trades-off-with (on one page only). Give the evidence strength honestly; a relation no source supports has evidence `none` and a note "Hypothesis: ... (further reference needed)." Never edit the generated list in section 3.2.
- Change the construct DAG through `scripts/sync_constructs.py` (after editing `constructs/dag.yaml` or a page's `broader`). If sync reports a conflict or a removal, ask a person; do not delete construct pages yourself.
- Record schema changes, with reasons and alternatives, in `schema/DECISIONS.md`.
- Use only values from `schema/vocabulary.yaml`. If none fits, use `other: <description>` and flag it.
- `construct.statement` is the authoritative definition; tags are aids.
- Every factual claim that is not common knowledge cites a key from `references/bibliography.yaml` in the form `[key]`. Never invent a citation. If you add a reference, mark it `verified: false`, and never add details (page numbers, figures) you are not sure of; write "(check against the paper)" instead.
- Tell findings from hypotheses. Use "(check against the paper)" only for a finding you attribute to a cited source but whose details you have not verified. If a claim is a hypothesis (plausible, but no source you know states it), say so: write "Hypothesis:", give the reasoning for why it could be true, and end with "(further reference needed)". Never dress a hypothesis as a reported finding.
- When a metric is a proxy with a known gap (`measure_type` proxy or mixed, `validity_concern` moderate or high), say in 2.1 under "**Using a proxy with a known gap.**" which decisions the number can support, which it cannot, and what check to run before relying on it.
- State evidence strength honestly in the evidence tables on the sustained use and usability construct pages. Theoretical links must be called theoretical.
- Plain language. Short sentences. Explain jargon on first use.
- A metric known by an acronym gets the title "Full Name (ACRONYM)", e.g. "Normalized Discounted Cumulative Gain (nDCG)", and its full name is spelled out again in the first sentence of 1.1. Keep the acronym in `aliases`.
- Link to other pages with relative links, e.g. `[SUS](perceived-usability-score.md)`.

## Status handling
- New or AI-rewritten pages: `status: ai-draft`.
- Never raise a page's status yourself.

## After editing
- Run `python scripts/sync_constructs.py` (if constructs changed), `python scripts/build.py`, then `python scripts/validate.py`; it must pass.
- Commit in small steps, one topic per commit, with a message that says what changed and why. Do not commit changes mixed with a human's uncommitted work; ask first if the working tree is dirty.
- Update the evidence tables on [sustained use](constructs/sustained-use.md) and [usability](constructs/usability.md) when you add a metric page or learn new evidence about how a metric relates to them (D35).
