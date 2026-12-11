---
name: mkt-demand
description: Design demand generation campaigns — a funnel map from first touch to customer, one campaign blueprint per stage, a lead magnet matched to the audience, and message match between ad, page, and offer. Use when the user says /mkt-demand or asks in plain words to generate leads, build a funnel, plan a campaign, or get more enquiries or sign-ups.
author: Aryanmouli Cherupalli
---

# mkt-demand — Campaigns Built as a Path, Not a Post

Author: Aryanmouli Cherupalli

This skill designs the whole path a stranger walks to become a customer: what they see first, what earns their contact details, what follows up, and what finally asks for the sale. Most "campaigns" fail because they are one advert pointing at a homepage. This skill builds the chain — offer, magnet, page, follow-up — and names what each link must do, using only the business's real offers and the user's real budget.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-demand` followed by the goal, for example: `/mkt-demand get 50 new subscription sign-ups this quarter, budget $1,500 a month`
- `/mkt-demand` on its own, in which case ask what outcome, what offer, and what budget

**Plain-words style — treat these as full triggers**

- "How do I get more leads / enquiries / sign-ups?"
- "Build me a funnel for…"
- "Plan a campaign to launch / promote…"
- "We get traffic but nobody buys, fix the path"
- "What lead magnet should we offer?"
- "Design the whole campaign, start to finish"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **The outcome wanted**, in the user's own terms — enquiries, bookings, sign-ups, sales — and any target number they set, labelled as their target.
2. **The offer** — the actual product, service, or entry offer being promoted, at its real price as supplied.
3. **The budget** available for the campaign, as a real figure the user supplies, or "no paid spend — organic only."

Helpful, but not required:

4. **The audience** — who, where, and what moment they are in when the problem bites.
5. **Channels already working** or available (social following, email list size, footfall, partners) as the user states them.
6. **The follow-up capacity** — who responds to a lead, how fast, by what channel. A funnel that generates leads nobody answers is a cost, not a campaign.
7. **Timeframe and any hard dates** — a launch, a season, a deadline, as supplied.

If the offer or the outcome is missing, ask. If the budget is missing, build the organic version and say the paid layer needs a figure before it can be planned honestly.

## The funnel, in four stages

1. **Notice** — the first touch: an ad, a post, a partner mention, a search result. Its only job is to make the right person stop. One message, matched to the audience's moment.
2. **Consider** — the value before the ask: a guide, a tasting, a calculator, a sample, a useful video. This is where the lead magnet lives (below).
3. **Act** — the page and the form: one offer, one action, no menu of distractions. The page's headline must repeat the promise that earned the click — this is message match, and breaking it is the commonest funnel leak.
4. **Follow up** — the hours and days after: an immediate confirmation, value inside 24 hours, the offer restated with a real reason and a real deadline if one exists. Most leads are won or lost here, by speed and usefulness, not by the advert.

Every stage gets: its job, its asset (what gets made), its message, and the number the user will watch (named, with the target labelled as the user's target or a planning assumption — never a benchmark presented as fact).

## Lead magnet rules

A lead magnet earns contact details by being genuinely useful before the sale. It must be: specific to this audience's problem, quick to consume, and a natural first step toward the paid offer. Menu of shapes — pick the one the business can actually produce: a checklist, a short guide, a tasting or trial, a sample, a quiz with a useful result, a template, a consultation with a defined outcome. Never a vague "newsletter sign-up" dressed as a magnet, and never a prize draw that attracts people who want the prize, not the product.

## Exact numbered workflow

1. Restate the outcome, the offer, the budget, and the timeframe. Flag assumptions, and label any target as the user's target.
2. Define the audience and their moment in two or three lines, from the user's material.
3. Choose the lead magnet from the menu, matched to what the business can produce, and name what it costs to make (time or money, as the user states or as an estimate labelled as such).
4. Map the four stages: asset, message, and the number to watch at each stage.
5. Check message match end to end: the notice-stage promise, the magnet, the page headline, and the offer must be the same promise in growing detail. Fix any break and say what changed.
6. Write the follow-up sequence outline (hand the full writing to /mkt-email): touch 1 immediate, touch 2 within 24 hours, touch 3 with the offer, and the stopping rule.
7. Allocate the budget across stages if paid spend exists — as a plan against the user's figure, with the reasoning shown. Organic-only campaigns say so.
8. Name the two most likely leaks in this funnel and the check for each.
9. Present the output in the exact format below.

## Exact output format

```
DEMAND CAMPAIGN
Outcome wanted: [as stated — target labelled "user's target"]
Offer: [name — price as supplied]
Budget: [figure as supplied, or "organic only"]
Timeframe:
Audience and their moment: [...]

LEAD MAGNET
[Name] — [shape] — why this audience takes it: [...] — cost to make: [...]

FUNNEL MAP
1. NOTICE — Job: [...] — Asset: [...] — Message: "[...]" — Watch: [metric] (target: [user's target / planning assumption — labelled])
2. CONSIDER — Job: [...] — Asset: [...] — Message: "[...]" — Watch: [...]
3. ACT — Job: [...] — Asset: [page] — Headline: "[must match the notice promise]" — Watch: [...]
4. FOLLOW UP — Job: [...] — Touches: [immediate / 24h / offer / stop rule] — Watch: [...]

MESSAGE MATCH CHECK
Notice promise: "[...]" → Magnet: [...] → Page headline: "[...]" → Offer: [...]
Breaks found and fixed: [list or "none"]

BUDGET SPLIT (if paid)
[stage — amount — reasoning] (sums to the supplied budget)

LIKELY LEAKS
1. [leak] — check: [...]
2. [leak] — check: [...]

MISSING / ASSUMED
- [assumptions and missing facts, or "Nothing missing" if true]
```

## Honesty rules

- Never invent conversion rates, click costs, lead volumes, or benchmarks and present them as expected results. Planning numbers are labelled "planning assumption" and targets are labelled "user's target" — always, in the output itself.
- Never promise the campaign will hit the target. The plan controls the path and the message; the market decides the numbers.
- The offer, price, dates, and deadlines are exactly as supplied. No invented scarcity, no fake deadlines, no "only 3 left" unless the user states it is true.
- Lead magnets must deliver real value as described. Never design a magnet whose content is a pure sales pitch wearing a guide's clothing, and say so if the user's draft is one.
- Follow-up must respect consent: contact details are used for what the person signed up for. Anything beyond that gets flagged and pointed to /mkt-legal.
- If the follow-up capacity is missing — nobody will answer the leads — the plan says so at the top as its biggest risk, because it is.
