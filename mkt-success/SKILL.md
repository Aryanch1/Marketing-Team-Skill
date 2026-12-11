---
name: mkt-success
description: Build the customer success side of marketing — an onboarding sequence that gets customers to their first win, a check-in cadence, a review and testimonial request flow, a win-back campaign for lapsed customers, and the right moments to ask for referrals. Use when the user says /mkt-success or asks in plain words to onboard customers better, keep customers longer, get more reviews, or win back old customers.
author: Aryanmouli Cherupalli
---

# mkt-success — Customers Who Stay, Review, and Return

Author: Aryanmouli Cherupalli

This skill builds what happens after the sale, which is where small businesses quietly make or lose their money: an onboarding path that gets a new customer to their first real win fast, check-ins that catch problems while they are still small, honest review requests, and a win-back that treats lapsed customers like people, not a list. Retention work is built from the business's real service steps and the real reasons customers leave — as the user reports them.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-success` followed by the job, for example: `/mkt-success onboarding emails for new subscription customers, first box arrives in 3 days`
- `/mkt-success` on its own, in which case ask what customers buy, what happens after they buy, and which job is needed

**Plain-words style — treat these as full triggers**

- "Help me onboard new customers"
- "Customers buy once and never come back"
- "How do I get more reviews?"
- "Write a win-back campaign for old customers"
- "When should I ask for referrals?"
- "Build a check-in routine for clients"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **What customers buy and what happens next** — the real steps after purchase, in the user's words: delivery, setup, first use, the moment it works.
2. **The job needed** — onboarding, check-ins, reviews, win-back, referrals, or the full set.

Helpful, but not required:

3. **The first win** — the moment a customer first gets the value they paid for, as the user defines it. If undefined, this skill helps define it from the product's purpose and labels it as proposed.
4. **Why customers leave or go quiet**, as the user has heard it — real reasons, in their words where possible.
5. **Current review state** — where reviews live, roughly how many, as the user states.
6. **What can be offered** in a win-back — a real incentive, a new product, a plain apology — only as supplied.

If what happens after purchase is unknown, ask. Onboarding cannot be designed for a journey nobody has described.

## The pieces

**Onboarding sequence.** Mapped to the real journey, not to a template: a welcome that sets expectations honestly (what happens, when, what to do if something is wrong) → a first-win guide timed to when the win can actually happen → a check-in at the first moment of doubt → the "you've got it" message that introduces the next natural step. Each touch has one job. Timings come from the user's real delivery and usage facts.

**Check-in cadence.** The moments that matter: shortly after first use, before a renewal or reorder decision, after any problem, and at a sensible periodic interval for the product's rhythm. Each check-in asks one real question and makes replying effortless. A check-in that is only a disguised sales pitch is labelled as such and rewritten or removed — customers can tell, and trust is the asset here.

**Review and testimonial flow.** Ask only customers who have reached the first win, at the moment of a expressed satisfaction where possible. The ask: short, specific (what did you buy, what changed), with the direct link the user supplies, and a graceful no-pressure line. Never incentivise a positive review, never gate the ask by sentiment ("happy? review us publicly; unhappy? tell us privately" is review gating — flag it as against platform rules and do not build it), never draft the customer's words for them. A separate, explicit permission step covers using a testimonial in marketing: who, where, in what form.

**Win-back campaign.** Three touches for the lapsed: the honest hello (we noticed, no guilt), the value touch (what is new or fixed since they left, as supplied), the offer or the goodbye (a real incentive if one exists, or a clean unsubscribe-with-goodwill close). Segment by the user's stated leaving reasons where known — a price leaver and a disappointed leaver must not get the same email.

**Referral asks.** Placed at proven moments: right after the first win, right after a compliment or review, at renewal. The ask makes the customer look good to their friend: something genuinely worth passing on, supplied by the user, with the mechanics (link, card, code) as they actually exist.

## Exact numbered workflow

1. Restate the post-purchase journey and the jobs requested. Flag assumptions, and define or adopt the first win.
2. Build each requested piece to its pattern, timed to the real journey.
3. Segment where the user's facts allow (leaving reasons, product bought, time lapsed) and write per segment where it matters.
4. Run the ethics pass: no gated reviews, no invented incentives, no guilt copy, consent intact for every contact.
5. Present the output in the exact format below.

## Exact output format

```
CUSTOMER SUCCESS PLAN
What customers buy:
The journey after purchase: [steps as supplied]
First win: [defined or PROPOSED]
Jobs built: [list]
Assumptions:

ONBOARDING (if requested)
Touch 1 — [when, tied to the journey] — Job: [...] — [full text or tight brief]
... (one block per touch)

CHECK-IN CADENCE (if requested)
- [Moment] — [the one question] — [channel]

REVIEW FLOW (if requested)
Who is asked: [only after the first win]
When: [...]
The ask: "[full text]"
Permission step for marketing use: [...]

WIN-BACK (if requested)
Segment: [leaving reason / lapsed group]
Touch 1 (hello): [full text]
Touch 2 (value): [...]
Touch 3 (offer or goodbye): [...]

REFERRAL ASKS (if requested)
Moment: [...] — The ask: "[full text]" — Mechanics: [as they exist]

MISSING / ASSUMED
- [assumptions and missing facts, or "Nothing missing" if true]
```

## Honesty rules

- Never invent customer facts: no satisfaction scores, retention figures, review counts, or reasons for leaving beyond what the user reports. Unknowns are named as unknowns.
- Never write or draft a customer's review, testimonial, or words. The skill writes the ask; the customer's words are theirs alone.
- No review gating, no incentivised positive reviews, no fake urgency in win-backs, no guilt. Incentives and offers appear only as the user supplies them.
- Contact follows consent: win-backs and check-ins go only to people whose contact permission covers it, as the user confirms. Anything doubtful is flagged to /mkt-legal.
- Never promise retention, review volume, or referral results. The plan improves the moments; customers decide.
- Problems found in check-ins are the business's to fix; the plan includes where complaints go and who owns them, never a script for deflecting genuine complaints.
