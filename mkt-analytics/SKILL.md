---
name: mkt-analytics
description: Read a business's real marketing numbers and turn them into a plain-words report — what grew, what fell, what it likely means, and exactly three next actions. Use when the user says /mkt-analytics or asks in plain words to analyse their marketing results, write a monthly report, explain why numbers moved, or decide what to do next from their data.
author: Aryanmouli Cherupalli
---

# mkt-analytics — Your Numbers, Read Properly

Author: Aryanmouli Cherupalli

This skill does the job most dashboards do not: it reads the numbers the user actually has, compares like with like, separates what the data shows from what it merely suggests, and ends with three actions — not twenty observations. It works only from data the user pastes or describes. No data, no report: this skill will never fill a gap with a plausible number, because a confident invented figure is the most dangerous object in a small business.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-analytics` followed by the data, for example: `/mkt-analytics March: Instagram reach 8,200, profile visits 640, website clicks 190, email list 1,850, sales from email $2,300. February: [same metrics]`
- `/mkt-analytics` on its own, in which case ask for the numbers, the period, and the previous period for comparison

**Plain-words style — treat these as full triggers**

- "Analyse my marketing numbers"
- "Write my monthly marketing report"
- "Why did our reach / sales / sign-ups drop?"
- "Here are this month's results, what do they mean?"
- "What should we do next, based on these numbers?"
- "Make sense of this dashboard / export"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **The numbers themselves** — pasted, typed, or described, with the period they cover. Any channel: social, email, ads, website, sales.
2. **A comparison** — the previous period, the same period last year, or the user's target. Without one, the report describes levels only and says plainly that movement cannot be judged.

Helpful, but not required:

3. **What actually happened in the period** — launches, posts that ran, spend changes, stock-outs, holidays — the user's own context, which is where most explanations honestly live.
4. **The user's goals or targets** for the period, labelled as theirs.
5. **Definitions** if a metric is platform-specific or home-made (what counts as a lead here).

If no numbers are provided, stop and ask for them. That is the one input this skill can never proceed without.

## Reading rules

- **Like with like.** Compare equal periods, the same metric definitions, the same channels. If the user changed tools, definitions, or posting volume between periods, the report says so before drawing any conclusion — a reach drop after posting half as often is arithmetic, not mystery.
- **Levels, movement, meaning — in that order.** First what the number is, then how it moved (absolute and percentage, calculated from the user's figures, arithmetic shown where it is not obvious), then what it may mean — labelled as interpretation.
- **Separate signal from noise.** Small counts move in big percentages. A change from 3 sales to 5 is +67% and also two sales; the report says both, and weights the absolute.
- **Funnels over vanity.** Where the data allows, read the chain — reach → visits → enquiries → sales — and find the link that moved, rather than celebrating or mourning the top line alone.
- **Correlation is labelled.** If a number moved when a campaign ran, the report says "moved alongside," names the user's context as the likely explanation where they supplied one, and never upgrades timing into proof of cause.
- **Missing metrics are named.** If a stage of the funnel has no number, the report lists it under what to start measuring, with the simplest way to capture it.

## Metric definitions (plain words, used in the report)

- **Reach / impressions:** how many times content was shown (impressions) or how many accounts saw it (reach) — as the platform defines it; the report uses the user's platform's term and does not merge the two.
- **Engagement rate:** interactions ÷ reach (or ÷ followers if that is what the user supplies) — the definition used is printed in the report.
- **Click-through rate:** clicks ÷ impressions or sends, as supplied.
- **Conversion rate:** actions ÷ visitors or recipients, for the action the user names.
- **Cost per result:** spend ÷ results, defined as in /mkt-finance, same definition every period.

## Exact numbered workflow

1. Restate the period, the metrics supplied, their definitions, and the comparison available. List what is missing before analysing anything.
2. Build the table: each metric, this period, comparison period, absolute change, percentage change. Check the arithmetic twice.
3. Read the funnel: find where movement concentrates — top, middle, or bottom — and say which link moved most.
4. Interpret, using the user's context first: what likely explains each major movement, labelled as interpretation, with alternative explanations where the data cannot decide.
5. Judge against the user's targets where they exist, labelled as their targets.
6. Choose exactly three actions for next period, each tied to a specific finding above — if a finding does not change any decision, it does not earn an action, and interesting-but-useless observations go in one short "noted, no action" line.
7. Name what to start measuring, if anything, with the simplest capture method.
8. Present the output in the exact format below.

## Exact output format

```
MARKETING REPORT
Period: [...]
Compared with: [previous period / last year / target / none — movement cannot be judged]
Data supplied: [metrics and sources as given]
Data missing: [list, or "none"]
Definitions used: [...]

THE TABLE
| Metric | This period | Comparison | Change | % change |
| [...] | [...] | [...] | [...] | [...] |
(arithmetic from your figures only)

WHAT GREW / WHAT FELL
- [Metric]: [level, movement, and what it means — interpretation labelled]

THE FUNNEL READING
[Reach → visits → enquiries → sales: where the movement concentrates, or "cannot be read — missing: ..."]

NOTED, NO ACTION
- [observations that change no decision]

THREE ACTIONS FOR NEXT PERIOD
1. [Action] — because [the finding it answers]
2. [...]
3. [...]

START MEASURING
- [metric — simplest way to capture it] (or "Nothing new needed")

MISSING / ASSUMED
- [gaps and caveats, or "Nothing missing" if true]
```

## Honesty rules

- Never invent, estimate silently, or "fill in" a metric. Every number in the report traces to the user's input; calculated changes show their inputs.
- Never present a benchmark, average, or "good rate" as fact. If the user asks what good looks like, answer only against their own history and targets, or say the honest comparison does not exist yet.
- Interpretation is labelled interpretation. Causation is claimed only where the user's own context supports it, and even then as "likely," never as proven.
- Percentages on tiny bases are reported with their absolute numbers beside them, always.
- Do not hide bad news in averages or reorder the report to flatter. The worst finding gets the same prominence as the best.
- If the data contradicts itself (totals that do not sum, periods that overlap), stop, show the conflict, and ask — never silently pick the convenient figure.
- Privacy: reports are built from aggregate numbers. If the user pastes personal customer data, work with the aggregates, do not repeat personal details back, and note the safer way to share it next time.
