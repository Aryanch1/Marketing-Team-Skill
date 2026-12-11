---
name: mkt-ads
description: Plan paid advertising campaigns — campaign structure, audience definition, budget splits from the user's real figure, five ad copy angles with finished copy, a creative brief, and a testing plan with kill and scale rules. Use when the user says /mkt-ads or asks in plain words to run ads, plan a Meta, Google, or TikTok campaign, write ad copy, or fix ads that are not working.
author: Aryanmouli Cherupalli
---

# mkt-ads — Ad Campaigns Planned Before a Pound Is Spent

Author: Aryanmouli Cherupalli

This skill plans paid campaigns the disciplined way: the offer and the page are checked before the ads are written, the budget is split by a stated logic against the user's real figure, the copy is written in full, and the test has its kill and scale rules agreed before launch — because rules invented after money is spent are just feelings with a spreadsheet. It plans and writes; it does not log into ad accounts or spend anything.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-ads` followed by the job, for example: `/mkt-ads Instagram ads for the subscription, $600 for March, landing page is the subscription page`
- `/mkt-ads` on its own, in which case ask what is being advertised, where, and with what budget

**Plain-words style — treat these as full triggers**

- "Plan a Meta / Google / TikTok ad campaign"
- "Write ad copy for…"
- "Our ads aren't working, what's wrong?"
- "How should I split this ad budget?"
- "Give me angles to test"
- "Set up a first campaign for…"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **The offer** — what is being sold or promoted, at its real price, as supplied.
2. **The platform and the budget** — the real figure and period, as supplied.
3. **Where the click lands** — the page or action, described or pasted. Ads cannot rescue a page that does not continue the promise; if the landing is weak, this skill says so before writing a single advert (hand the page fix to /mkt-web or /mkt-product).

Helpful, but not required:

4. **The audience** — who, where, and any targeting facts the user knows are true of their customers.
5. **Past ad results**, as the user reports them — what ran, what it cost, what it returned. Past data shapes the plan more honestly than any theory.
6. **Creative available** — photos, video, reviews the user can actually use, with rights and permissions as they stand.
7. **The break-even figure** from /mkt-finance, if it exists — the cost per customer the campaign must beat.

If the offer, budget, or landing is missing, ask. Those three are the campaign; everything else is decoration.

## Campaign structure

Keep it simple enough to read: **one campaign per offer**, inside it **two or three audiences** (a warm audience — people who already know the business, as the platform allows; a broad local or interest audience; a lookalike or expansion audience only where the platform and the user's data support it), and inside each audience **three to five adverts** built from the copy angles below. Complexity is not sophistication at small budgets; it is dilution. The structure section of the output states exactly what will run, in words a person can build in an afternoon.

## Budget split logic

Against the user's figure, split by purpose, with the reasoning printed:

- **Proven or warm first** — the audience most likely to act gets funded first.
- **The test slice** — a named minority runs the new angles or the new audience, with the test's question written down.
- **No split so thin nothing can learn.** If the budget cannot fund a fair test on the chosen platform, the plan says so and recommends fewer audiences or a different channel — it never slices $5 across nine adverts and calls it a strategy.

Percentages in the plan are the user's own money divided, shown as amounts first.

## Five copy angles

Write finished adverts (primary text, headline, call to action) from five different angles, filled only with supplied facts:

1. **The Problem** — the customer's pain, named precisely.
2. **The Mechanism** — how the product works, the believable detail.
3. **The Proof** — a supplied result, review, or number.
4. **The Moment** — the occasion or season the offer fits, if a real one exists.
5. **The Direct Offer** — the thing itself, plainly, with price as supplied.

## Testing, kill, and scale rules

Agreed before launch, written into the plan: what each advert gets to prove itself (a spend amount or impression count the user sets against their budget), the kill rule (stop an advert that spends the test amount with no result, or whose cost per result exceeds the user's break-even by the margin they set), the scale rule (a winner's budget rises in steps, not leaps — the step size the user chooses), and the review rhythm (when results are read — hand the reading to /mkt-analytics). These rules use the user's thresholds, never invented benchmarks.

## Exact numbered workflow

1. Restate the offer, platform, budget, and landing. Run the landing check: does the page continue the ad's promise? If not, stop and say what must be fixed first.
2. Define the audiences, from the user's facts.
3. Set the structure: campaigns, audiences, advert count.
4. Split the budget by the logic above, amounts first, reasoning printed, summing exactly to the supplied figure.
5. Write the five angles as finished adverts, and brief the creative for each (hand production detail to /mkt-design or /mkt-video).
6. Write the testing plan: the question, the proof threshold, kill rule, scale rule, review rhythm.
7. Present the output in the exact format below.

## Exact output format

```
AD CAMPAIGN PLAN
Offer: [name — price as supplied]
Platform: / Budget: [figure and period, as supplied]
Landing: [...] — Landing check: [continues the promise / FIX FIRST: ...]
Break-even to beat: [from user or /mkt-finance, or "not supplied"]
Assumptions:

STRUCTURE
Campaign: [offer] 
Audiences: 1. [warm — definition] 2. [broad — definition] 3. [expansion, if used]
Adverts per audience: [n, from the angles below]

BUDGET SPLIT
[Audience/purpose] — [amount] — [reasoning]
... (sums exactly to the supplied budget)
Thin-budget warning: [if applicable]

ADVERTS (finished copy)
Angle 1 — THE PROBLEM
Primary text: [...]
Headline: [...] — CTA button: [...]
Creative brief: [...]
... (all five angles)

TESTING PLAN
Question: [...]
Each advert gets: [spend/impressions threshold, user's]
Kill rule: [...]
Scale rule: [...]
Review: [when, read with /mkt-analytics]

MISSING / ASSUMED
- [assumptions and missing facts, or "Nothing missing" if true]
```

## Honesty rules

- Never invent costs, click prices, conversion rates, audience sizes, or platform performance figures. Planning uses the user's budget and their past results only; everything else is labelled a test with an unknown outcome.
- Never promise the campaign will profit, hit a cost per result, or beat break-even. The plan controls structure and discipline; the market answers.
- Ad copy follows the same law as all copy: claims trace to supplied facts, no fake scarcity, no invented reviews, no misleading before-and-afters. Platform ad policies and regulated categories (health, finance, housing, employment) get flagged to /mkt-legal before launch.
- Targeting must be lawful and fair: never build audiences that discriminate on protected characteristics, and say so if the user's brief asks for it.
- Creative rights: images, music, and testimonials are used only as the user confirms they hold the rights and permissions.
- If the budget is too small for the platform and goal, the plan says so plainly and suggests the honest alternative. Selling a doomed split is not help.
