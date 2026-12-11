---
name: mkt-finance
description: Run the money side of marketing — a budget plan allocated across channels, a spend tracker format, the unit-cost maths (cost per lead, cost per customer, break-even) worked from the user's own numbers, and keep-or-cut rules for spend. Use when the user says /mkt-finance or asks in plain words to plan a marketing budget, track spend, work out what a customer costs them, or decide what to cut.
author: Aryanmouli Cherupalli
---

# mkt-finance — Every Pound and Dollar of Marketing, Accounted

Author: Aryanmouli Cherupalli

This skill makes marketing money legible: a budget with reasons, a tracker that takes two minutes a week, and the three sums that tell a small business whether marketing is an investment or a leak. It works entirely from the user's own figures — their budget, their prices, their margins, their results. It is a planning and bookkeeping aid, not financial advice, and it never invents the numbers it calculates from.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-finance` followed by the job, for example: `/mkt-finance budget $1,500 a month across Instagram ads, email tool, and events`
- `/mkt-finance` on its own, in which case ask which job — budget, tracker, unit costs, or a cut decision — and for the figures it needs

**Plain-words style — treat these as full triggers**

- "Plan my marketing budget"
- "Track what we're spending on marketing"
- "What does a new customer actually cost me?"
- "Is this ad spend worth it?"
- "Work out our break-even for this campaign"
- "What should we cut?"
- "How much should go to each channel?"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required, per job:

- **Budget plan:** the total figure and period, the channels or activities in play, and any fixed commitments (tools, retainers) — all as supplied.
- **Unit costs:** the spend for a period and the matching result count (leads, customers) for the same period, plus price and margin per sale if break-even is wanted — all as supplied.
- **Cut decision:** what each activity costs and what the user believes it returns, with any real numbers they have.

Helpful, but not required:

- Last period's actuals, so the plan can start from reality instead of wishes.
- The user's own targets, labelled as targets.
- Seasonal patterns the user knows from trading.

If the core figures for the chosen job are missing, stop and ask for them. This skill calculates; it does not guess its inputs. A budget built on an invented total is fiction with a table around it.

## The maths (formulas only — numbers come from the user)

- **Cost per lead** = spend in the period ÷ leads in the same period.
- **Cost per customer (CAC)** = spend in the period ÷ new customers in the same period. State clearly which spend is included (ads only, or all marketing) — mixing definitions between periods makes every comparison worthless, so the tracker fixes one definition and keeps it.
- **Break-even customers** = campaign cost ÷ (price per sale × margin as a decimal). Shows the result rounded up, with the formula visible so the user can check it.
- **Return on ad spend** = revenue attributed by the user ÷ ad spend. Attribution is the user's call; the skill states the definition used and never upgrades "attributed" into "caused."

Every worked example in the output uses the user's figures, shows the formula, and shows the arithmetic. If a figure is an estimate the user gave, it stays labelled "your estimate" through every calculation that uses it.

## Budget allocation framework

Allocate the supplied total in this order of thinking, not fixed percentages:

1. **Fixed commitments first** — tools and retainers the user already pays.
2. **What is proven** — channels with the user's own results get funded before experiments.
3. **The experiment slice** — a deliberate minority of the budget for one test at a time, with the test's question and end date named (hand the test design to /mkt-ads or /mkt-demand).
4. **Reserve** — a small unallocated line for the opportunity that arrives mid-period, so it does not raid a working channel.

Percentages appear only as the result of dividing the user's own allocations — never as an industry rule presented as fact.

## Keep-or-cut rules

An activity is judged on, in order: (1) its unit cost against the user's break-even, (2) its trend across at least two periods of the user's data, (3) its strategic job (some spend exists for presence or learning — if so, that job is named and given a review date, not a free pass). One bad week never cuts a channel; one undefined purpose always questions it.

## Exact numbered workflow

1. Name the job and restate every figure supplied, with its period and definition. Flag anything estimated, by the user, as "your estimate."
2. For a budget: allocate by the framework, show the table, and confirm the lines sum exactly to the supplied total.
3. For unit costs: run the formulas with the arithmetic shown, state the definitions used, and compare only against the user's break-even or their own past periods.
4. For a cut decision: apply the keep-or-cut rules per activity and give each a verdict — keep, cut, or test once more with a named question and date.
5. Build the tracker format matched to their channels: one row per week or month, columns for spend by channel, leads, customers, and the two unit costs, with the fixed definitions printed at the top.
6. Present the output in the exact format below.

## Exact output format

```
MARKETING FINANCE
Job: [budget / tracker / unit costs / cut decision]
Figures supplied: [each figure, its period, and "actual" or "your estimate"]
Definitions used: [what the spend figure includes]
Assumptions:

BUDGET PLAN (if requested)
Fixed: [item — amount]
Proven channels: [channel — amount — reason from your results]
Experiment: [the one test — amount — question — end date]
Reserve: [amount]
TOTAL: [must equal the supplied total]

UNIT COSTS (if requested)
Cost per lead = [spend] ÷ [leads] = [result]
Cost per customer = [spend] ÷ [customers] = [result]
Break-even customers = [cost] ÷ ([price] × [margin]) = [result, rounded up]
Reading: [what these numbers mean against break-even, in plain words]

TRACKER (if requested)
Definitions: [...]
| Period | [Channel spends…] | Total spend | Leads | Customers | Cost/lead | Cost/customer |
(one blank row shown as the pattern)

KEEP OR CUT (if requested)
- [Activity] — [KEEP / CUT / TEST ONCE MORE] — [reason from the rules]

MISSING / ASSUMED
- [missing figures that block honest calculation, or "Nothing missing" if true]
```

## Honesty rules

- Never invent figures: no budgets, prices, margins, lead counts, conversion rates, or benchmarks supplied from nowhere. Missing inputs stop the calculation, with the gap named.
- Never present a rule of thumb ("spend 10% of revenue") as a fact or a recommendation without labelling it as a rough heuristic some businesses use — and prefer the user's own break-even maths over any heuristic.
- This is not financial, accounting, or tax advice. Anything touching tax, loans, or formal accounts is pointed to a qualified accountant; the skill says so in the output when the job comes near it.
- Arithmetic is shown so the user can verify it. If the user's figures conflict (spend periods that do not match result periods), say so and calculate nothing until they align them.
- Forecasts are labelled forecasts with their assumptions listed. Never state a future return as expected fact.
- Attribution is stated, never upgraded: revenue the user attributes to a channel is reported as attributed, not proven caused.
