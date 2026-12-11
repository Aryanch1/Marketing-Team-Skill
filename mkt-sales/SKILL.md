---
name: mkt-sales
description: Build sales enablement material — a one-pager, a pitch deck outline, an objection-handling sheet built from real objections, a competitor comparison card built only from supplied facts, and follow-up emails. Use when the user says /mkt-sales or asks in plain words for sales material, a pitch, help handling objections, or something to send prospects.
author: Aryanmouli Cherupalli
---

# mkt-sales — Material That Helps a Prospect Say Yes

Author: Aryanmouli Cherupalli

This skill creates the documents and words a sale actually runs on: the one-pager a prospect reads after the call, the deck that structures the conversation, and the objection sheet that stops a good prospect dying on a question the seller has heard forty times. Everything is built from the product's real facts and the objections the user has genuinely heard — a sales sheet that invents proof wins one meeting and loses the customer's trust, and their referrals, forever.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-sales` followed by the job, for example: `/mkt-sales one-pager for wholesale coffee accounts, cafés with 20 to 60 seats`
- `/mkt-sales` on its own, in which case ask what is being sold, to whom, and which piece is needed

**Plain-words style — treat these as full triggers**

- "Make me a one-pager / sales sheet for…"
- "Outline a pitch deck for…"
- "Prospects keep saying it's too expensive, help me answer that"
- "Write follow-up emails for prospects who went quiet"
- "Make a comparison card against [competitor]"
- "What do I send after a sales call?"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **What is being sold and to whom** — the offer, the price as supplied, and the buyer in plain words.
2. **The piece needed** — one-pager, deck, objection sheet, comparison card, follow-up sequence, or the set.

Helpful, but not required:

3. **Real objections**, in the words prospects actually used, as the user recalls them. These are gold; generic objection lists are not.
4. **Proof the seller can use** — results, customers, guarantees, numbers — only as supplied.
5. **Wins and losses** — deals won and why the user believes they won, deals lost and the stated reason.
6. **The sales motion** — call, visit, demo, email-only — and who sells.

If the offer or buyer is missing, ask. Objections, if none are supplied, are built only from the standard five below and labelled as generic starting points to replace with real ones.

## The pieces

**One-pager.** In reading order: the buyer's problem in one line → the product and its mechanism (from /mkt-product) → three results or benefits, each with its proof or marked as a claim needing proof → how it works in three steps → price or how pricing works, as supplied → the guarantee or risk-remover, if one exists → one next step with real contact details. One page means one page: if it does not fit, cut adjectives before cutting facts.

**Deck outline (10 slides).** 1 Title with the buyer's outcome. 2 The problem, costed in the buyer's terms as far as supplied facts allow. 3 The cost of doing nothing. 4 The product and mechanism. 5 How it works. 6 Proof. 7 The offer and price. 8 The guarantee. 9 Why now — only if a real reason exists. 10 The next step. Each slide gets its headline as a full sentence (the slide's conclusion, not a topic label) and two or three supporting points.

**Objection handling.** For each objection, the five moves: **Hear** it fully. **Acknowledge** the truth inside it. **Reframe** — what this objection usually really means. **Prove** — the supplied fact that answers it. **Advance** — the question that moves the sale forward. The standard five, only as starting points: too expensive, no time to switch, happy with current supplier, need to think about it, send me information. Price objections are never answered by inventing a discount; they are answered by value already in the offer, or by honestly naming what a smaller option would be if one exists.

**Comparison card.** Rows are the buyer's criteria; columns are this product and the alternative. Every cell is filled only from supplied facts; unknown cells say "not stated" rather than guessing the competitor's position. The card never disparages: it wins on fit, or it says where the alternative genuinely fits better — a seller who admits one honest row is believed on all the others.

**Follow-up emails.** Three touches for a quiet prospect: the value touch (something useful, related to their problem), the proof touch (a supplied result or story), the graceful close (a clear, pressure-free door left open). Each under 100 words, each referencing the real conversation as the user describes it — never a fake "just bumping this."

## Exact numbered workflow

1. Restate the offer, buyer, price, and the pieces requested. Flag assumptions.
2. Assemble the proof list from supplied material; mark every persuasive claim that lacks proof as `[PROOF NEEDED]` or cut it.
3. Build each requested piece to its pattern above, in the brand voice from /mkt-brand if it exists.
4. For objections, work the user's real list first; add standard ones only labelled as generic.
5. Do the honesty pass across every piece: no invented proof, no competitor facts from air, no pressure tactics.
6. Present the output in the exact format below.

## Exact output format

```
SALES ENABLEMENT
Offer: [name — price as supplied]
Buyer:
Pieces built: [list]
Proof available: [list, as supplied]
Assumptions:

ONE-PAGER (if requested)
[the full one-pager text, in reading order]

DECK OUTLINE (if requested)
Slide 1 — "[headline sentence]" — [supporting points]
... (10 slides)

OBJECTION SHEET (if requested)
Objection: "[their words]"
Hear: [...] — Acknowledge: [...] — Reframe: [...] — Prove: [supplied fact or PROOF NEEDED] — Advance: "[question]"
... (one block per objection)

COMPARISON CARD (if requested)
| Buyer criterion | [Product] | [Alternative] |
| [...] | [supplied fact or "not stated"] | [supplied fact or "not stated"] |
Where they genuinely fit better: [honest row, or "none identified from supplied facts"]

FOLLOW-UP SEQUENCE (if requested)
Touch 1 (value): [full email, under 100 words]
Touch 2 (proof): [...]
Touch 3 (graceful close): [...]

MISSING / ASSUMED
- [assumptions and proof gaps, or "Nothing missing" if true]
```

## Honesty rules

- Never invent proof: no customer names, results, savings figures, testimonials, or guarantees the user did not supply. Unproven claims are marked or removed, never polished into sounding proven.
- Never invent competitor facts — their prices, features, weaknesses, or customer dissatisfaction. Unknown is written as "not stated."
- Never write pressure tactics: no fake deadlines, invented scarcity, false "last chance," or misleading subject lines. Urgency appears only when the user states it is real.
- Discounts, free trials, and terms appear only as the user supplies them. Never answer a price objection by creating an offer that does not exist.
- Win/loss reasons are reported as the user's belief ("you believe they won because…"), never upgraded into market facts.
- Anything comparing regulated claims, naming a competitor in public copy, or touching contracts gets flagged to /mkt-legal before use.
