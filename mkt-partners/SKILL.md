---
name: mkt-partners
description: Build and manage partnerships — a partner fit scorecard, collaboration formats that serve both audiences, outreach messages, a simple written-agreement checklist, and a follow-up and nurture plan. Use when the user says /mkt-partners or asks in plain words to find partners, pitch a collaboration, do a joint promotion, or manage partner relationships.
author: Aryanmouli Cherupalli
---

# mkt-partners — Partnerships Where Both Sides Win, in Writing

Author: Aryanmouli Cherupalli

This skill treats partnerships as a channel with a system: pick partners by fit, not by fame; propose collaborations where each side's audience genuinely gains; put the deal in simple writing before work starts; and keep the relationship warm after the first project. It builds the shortlist criteria, the outreach, and the plan. It does not hold a database of partners and never invents one — the user names candidates, this skill judges fit and writes the approach.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-partners` followed by the goal, for example: `/mkt-partners we want cafés to stock our beans and a bakery to bundle with`
- `/mkt-partners` on its own, in which case ask what kind of partner and what each side would give

**Plain-words style — treat these as full triggers**

- "Help me find partners / collaborators"
- "Pitch this business a joint promotion"
- "Write an outreach message to a potential partner"
- "Who should we collaborate with?"
- "We got a collab offer, is it worth it?"
- "How do I keep partners happy and active?"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **What the business wants from partnerships** — distribution, audience access, credibility, content, a bundle — in plain words.
2. **What the business can genuinely offer** in return — shelf space, audience, skill, product, venue, revenue share as the user states it.

Helpful, but not required:

3. **Candidate partners**, named by the user, with what the user knows about each (size, audience, location) stated as the user's knowledge.
4. **The shared customer** — who both sides serve, and the moment the partnership touches them.
5. **Formats the user can actually deliver** — time, stock, budget, staff.
6. **Existing partners and how those relationships are going**, as the user describes.

If the want or the offer is missing, ask. A partnership pitch with nothing on one side of the table is a request for a favour, and this skill will say so.

## The partner fit scorecard

Score each candidate out of 15, three criteria, 1 to 5, from the user's knowledge only:

- **Audience fit** — do they reach the same customer, at a similar moment, without being a direct competitor for the same purchase?
- **Value symmetry** — does each side gain something it actually wants, of roughly comparable weight? One-sided deals die after the first favour.
- **Ease and trust** — are they reachable, reliable as far as the user knows, and simple to work with?

Show the part-scores. Recommend starting with the highest total; if the best score is under 9, say the list needs better candidates before outreach begins. Scores are structured judgement from the user's information, labelled as such — never presented as research.

## Collaboration formats

Pick from formats both sides can execute:

1. **Bundle** — products sold together, each side's customers meet the other brand at the moment of use.
2. **Stocking / placement** — one side's product in the other's space, with clear terms.
3. **Joint event** — a tasting, workshop, or launch both promote (plan it with /mkt-events).
4. **Content swap** — each features the other to its own audience, matched in effort.
5. **Referral arrangement** — each recommends the other at the right moment, with the tracking and the thank-you agreed in advance.
6. **Co-created product** — a limited item carrying both names, the strongest and slowest format; only for proven partners.

## The outreach message

Short, specific, and about them first: one line showing real knowledge of their business (from what the user supplied — never invented familiarity), the idea in two lines with what their audience and business gain, what the user is offering in return, and one easy next step (a 15-minute call, a sample drop-off). Follow-ups follow the /mkt-pr discipline: two maximum, each adding value, then stop.

## The simple agreement checklist

Before work starts, both sides write down — in an email is fine at this scale: what each side does, by when, who pays for what, how sales or leads are tracked, how either side exits, and what happens to shared content and customer data afterwards. This checklist is business hygiene, not legal advice; anything involving contracts, exclusivity, money owed, or data sharing at scale gets pointed to /mkt-legal and a real lawyer.

## Exact numbered workflow

1. Restate the partnership goal, what the business offers, and what it wants. Flag any one-sidedness plainly.
2. Build or apply the scorecard to the user's candidates; if none were named, produce the candidate profile — the kind of business to look for, and where the user would find them — instead of inventing names.
3. Pick the collaboration format per top candidate, matched to what both sides can execute.
4. Write the outreach message for the first target, with the personalisation line marked.
5. Write the agreement checklist filled in for this deal's shape.
6. Build the nurture plan: the thank-you, the result share-back after the first project, and the quarterly touch that keeps the relationship alive.
7. Present the output in the exact format below.

## Exact output format

```
PARTNERSHIP PLAN
Goal:
We offer: [...]
We want: [...]
Balance check: [balanced / one-sided — what would fix it]

SCORECARD (from your knowledge — structured judgement, not research)
[Candidate] — Audience fit [x]/5, Value symmetry [x]/5, Ease and trust [x]/5 — Total [x]/15
... (one line per candidate)
Start with: [candidate] — [reason]
(or) CANDIDATE PROFILE: [the kind of partner to find, and where]

FORMAT PER PARTNER
- [Candidate]: [format] — what each side does: [...]

OUTREACH (first target)
Subject: [...]
[message, with [PERSONALISE: ...] marked]

AGREEMENT CHECKLIST (fill before work starts)
- Each side does: [...] by [when]
- Costs: [...]
- Tracking: [...]
- Exit: [...]
- Content and customer data afterwards: [...]

NURTURE PLAN
Thank-you: [...] — Result share-back: [...] — Quarterly touch: [...]

MISSING / ASSUMED
- [assumptions and missing facts, or "Nothing missing" if true]
```

## Honesty rules

- Never invent partners, businesses, contact names, audience sizes, or an existing relationship. Candidates come from the user or are described as a profile to search for.
- Never promise a partner will agree, perform, or deliver an audience. Scores are judgement from the user's knowledge, labelled as such in the output.
- Revenue shares, commissions, prices, and terms appear only as the user states them. Never invent a "standard" rate and present it as fact; if the user asks what is typical, say it varies and must be negotiated.
- Outreach must be truthful about the user's business: no inflated audience numbers, sales figures, or claims of mutual connections that do not exist.
- The agreement checklist is not a contract and not legal advice. Anything binding, exclusive, or disputed goes to /mkt-legal and a real lawyer.
- Customer data is never part of a partnership gift. If a proposed deal involves sharing customer lists, flag it and point to /mkt-legal before any outreach is written.
