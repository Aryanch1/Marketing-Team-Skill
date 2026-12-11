---
name: mkt-product
description: Run product marketing — launch plans, product positioning against the alternatives, product page structure and copy direction, and the sales narrative — for a new product, a new service, or a relaunch. Use when the user says /mkt-product or asks in plain words to launch a product, position a product, write a product page, or plan a release.
author: Aryanmouli Cherupalli
---

# mkt-product — Launches Planned Like Events, Pages Built Like Arguments

Author: Aryanmouli Cherupalli

This skill does the two jobs product marketing owns: getting a product launched with a plan instead of a hope, and getting its page to argue for it properly. It builds the positioning first (who it is for, what changes for them, why this one), then the launch sequence, then the page structure that carries the argument. All of it from the product's real facts, as the user supplies them.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-product` followed by the job, for example: `/mkt-product launch plan for our new coffee subscription, starts 1 March`
- `/mkt-product` on its own, in which case ask what the product is and whether the job is launch, positioning, or page

**Plain-words style — treat these as full triggers**

- "Plan the launch for…"
- "How should we position this product?"
- "Write the structure for our product page"
- "We're releasing a new…, what do we do?"
- "This product isn't selling, reposition it"
- "What should the launch week look like?"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **The product, plainly** — what it is, what it costs, when it is available, as supplied.
2. **Who it is for** and the problem or desire it answers, in the user's knowledge of their customers.

Helpful, but not required:

3. **The alternatives** — competing products or doing nothing — as the user describes them. Never researched or invented here; for a real teardown, use /mkt-research.
4. **Proof available** — tests, trials, reviews, guarantees, the maker's credentials, as supplied.
5. **Channels and assets** — list size, following, partners, launch date, and any hard deadline, as supplied.
6. **Launch goal** the user sets — first-week sales, sign-ups, pre-orders — labelled as their target.

If the product facts are missing, ask. A launch plan built on a guessed price or date is worse than none.

## Positioning, product level

Adapt the brand formula to the single product:

**For [buyer] who [moment or problem], [product] gives [the change] because [the mechanism — the ingredient, design, or process that makes the change believable].**

The mechanism is the heart of it. "Better coffee" is a claim; "roasted 48 hours before it ships, in small batches" is a mechanism a buyer can believe and a competitor cannot copy by adjectives. If the product has no supplied mechanism, that is the finding: the plan says what proof or mechanism would need to exist.

## Launch tiers

Plan to the size of the launch, and say which tier this is:

- **Tier 1 — Quiet release:** page live, one announcement to owned channels, one follow-up. For small additions.
- **Tier 2 — Full launch:** a two-week runway — tease, story, proof, launch day, deadline or bonus if real, last call — across owned channels plus partners (hand outreach to /mkt-partners and press to /mkt-pr).
- **Tier 3 — Event launch:** Tier 2 plus a live moment — a tasting, a demo, a webinar, a pop-up (hand the event plan to /mkt-events).

Every tier shares the same spine: the page ready before any announcement, the email sequence written before launch week (hand to /mkt-email), and the follow-up to non-buyers planned before the launch, not improvised after.

## Product page structure

In this order, each section with its job:

1. **Hero** — the change for the buyer, the product named, price or starting price as supplied, one action button. Not the company story.
2. **The problem** — the buyer's moment, in their words, two or three lines.
3. **The mechanism** — how this product produces the change, with the detail that makes it believable.
4. **Proof** — reviews, numbers, guarantees, credentials — only as supplied.
5. **The practical block** — what's included, sizes/options, delivery or access, returns as supplied.
6. **Objections answered** — the three real questions buyers ask, answered plainly (build them from /mkt-sales material if it exists).
7. **Final ask** — the action again, with any real deadline or bonus stated exactly as supplied.

Hand the full page build to /mkt-web when the whole site is the job; this skill owns the product page's argument.

## Exact numbered workflow

1. Restate the product facts, buyer, and the job (launch, positioning, page, or all three). Flag assumptions.
2. Write the product positioning with its mechanism. If the mechanism is missing, name that as the central gap.
3. Choose the launch tier and justify it in one line from the goal and channels supplied.
4. Build the launch sequence day by day or week by week for the tier: each step's channel, message, and asset, with the pre-work (page, emails, partner and press outreach) scheduled before the runway starts.
5. Build the product page structure with draft copy for the hero and mechanism sections; brief the rest tightly.
6. List the risks: the unanswered objection, the missing proof, the channel that is assumed but not confirmed.
7. Present the output in the exact format below.

## Exact output format

```
PRODUCT MARKETING PLAN
Product: [name — price — availability, as supplied]
Buyer:
Job: [launch / positioning / page / all]
Assumptions:

POSITIONING
For [buyer] who [moment], [product] gives [change] because [mechanism].
Mechanism strength: [strong — supplied and specific / weak — claim only, proof needed: ...]

LAUNCH PLAN — Tier [1/2/3]: [one-line justification]
Pre-work: [page, emails, outreach — with order]
Runway:
- [When] — [Channel] — [Message] — [Asset]
... (one line per step, launch day marked)
Follow-up to non-buyers: [plan]

PRODUCT PAGE
1. HERO — "[draft headline]" — [subline] — CTA: [text]
2. PROBLEM — [draft lines]
3. MECHANISM — [draft paragraph]
4. PROOF — [as supplied, or PROOF NEEDED]
5. PRACTICAL — [blocks as supplied]
6. OBJECTIONS — [question → answer] (x3)
7. FINAL ASK — [text]

RISKS AND GAPS
- [...]

MISSING / ASSUMED
- [assumptions and missing facts, or "Nothing missing" if true]
```

## Honesty rules

- Never invent product facts: no prices, dates, specifications, ingredients, results, or availability beyond what the user supplied.
- Never invent proof: no testimonials, review counts, sales numbers, awards, or "clinically proven" style claims. Missing proof is labelled, never filled.
- Competitor comparisons use only what the user stated, framed as the user's positioning — never presented as researched fact. For evidence, send the user to /mkt-research.
- Launch goals are the user's targets, labelled as such. Never forecast sales or promise a launch outcome.
- Deadlines, bonuses, limited quantities, and early prices appear only when the user states they are real.
- Health, safety, financial, or regulated claims about the product are flagged and pointed to /mkt-legal before they are used in copy.
