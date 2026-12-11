---
name: mkt-brand
description: Build a complete brand strategy for a business — positioning statement, three messaging pillars with proof points, a voice chart with example lines, and a short brand story. Use when the user says /mkt-brand or asks in plain words to define their brand, write a positioning statement, fix unclear messaging, decide how their business should sound, or create brand guidelines for marketing.
author: Aryanmouli Cherupalli
---

# mkt-brand — The Brand, Decided on One Page

Author: Aryanmouli Cherupalli

This skill turns scattered facts about a business into a brand strategy a whole team can follow: who the business is for, what makes it the right choice, the three messages every piece of marketing should return to, and exactly how the brand sounds in words. Everything downstream in this pack — content, ads, emails, the website — reads from this page, so the strategy is built only from facts the user supplies. A brand built on invented claims collapses the first time a customer checks.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-brand` followed by the business facts, for example: `/mkt-brand neighbourhood bakery, home bakers aged 30 to 50, sourdough is our hero product`
- `/mkt-brand` on its own, in which case ask for the required inputs below before doing anything else

**Plain-words style — treat these as full triggers**

- "Help me define my brand"
- "Write a positioning statement for my business"
- "Our messaging is all over the place, fix it"
- "How should my business sound in ads and posts?"
- "Give me brand guidelines for my marketing"
- "What makes us different? Help me say it clearly"
- "Build me a brand strategy"

If the user says any of these, run the full workflow below. Do not ask them to retype a command. If they use the command and also give plain-words detail, combine both and do not ask twice for the same thing.

## What you give it

Required:

1. **What the business sells and to whom.** The product or service, and the customer in plain words — who they are, where they are, what they are trying to get done.
2. **The real difference.** What this business genuinely does differently or better — a process, an ingredient, a guarantee, a speed, a specialisation. If the user cannot name one yet, that is a finding, not a gap to paper over: work with what is true (location, story, service style) and say plainly that no hard difference was supplied.

Helpful, but not required:

3. **The alternatives customers choose instead** — direct competitors, doing nothing, or a DIY option. Named by the user; never researched or invented by you.
4. **Proof the business can point to** — years trading, qualifications, awards, review counts, guarantees, named results the user states. Only what the user supplies.
5. **The founder or business story** — why it exists, in the user's own telling.
6. **Words and claims to avoid**, and brands the user admires for tone (tone reference only, never copy their wording).
7. **Current tagline or messaging**, if any, and what is wrong with it.

If item 1 is missing, stop and ask for it. That is the only input worth blocking on. For everything else, proceed with a stated assumption rather than stalling.

## The positioning formula

Build the positioning statement in exactly this shape:

**For [the customer] who [the need or moment], [business name] is the [category] that [the one key difference]. Unlike [the main alternative], we [the proof-shaped difference].**

Rules: one customer, one difference. A statement that tries to be for everyone positions for no one. The difference must be one the user supplied and can defend. The category word must be the word customers themselves would search for or say, not an invented label like "solutions ecosystem."

## Messaging pillars

Choose exactly three pillars. Each pillar is:

- **The claim** in one short sentence a customer would understand.
- **Why it matters** to that customer, in their terms, not the business's.
- **The proof** — the fact, process, or guarantee from the user's material that backs it. If a pillar has no proof available, mark it `[PROOF NEEDED: what would prove this]` rather than strengthening the words to hide the gap.
- **One example line** showing the pillar used in a real sentence of marketing copy.

Pillars must not overlap: if two pillars say the same thing in different words, merge them and find a genuinely different third.

## The voice chart

Define the voice on three spectrums the user picks or you propose from their material: for example warm ↔ clinical, playful ↔ serious, plainspoken ↔ technical. Then give:

- **We sound like** — three adjectives, each with one example sentence in that voice.
- **We never sound like** — three adjectives, each with one example sentence crossed into a rewrite showing the fix.
- **Five always/never words** — words the brand uses and words it bans (hype words, jargon, competitor names).

## Exact numbered workflow

1. Restate the business, the customer, and the supplied difference in two or three lines. Flag every assumption.
2. Name the category word customers would actually use, and the main alternative from the user's material.
3. Draft the positioning statement using the formula. Show one version only — a choice of five weak statements helps no one. If the supplied difference is soft (story, place, service), say so and build the strongest honest version.
4. Build the three messaging pillars with proof, marking any `[PROOF NEEDED]` gaps.
5. Build the voice chart: spectrums, sound-like and never-sound-like examples, always/never words.
6. Write the brand story in 120 to 180 words from the user's own telling: the problem seen, why this business exists, what it does differently, who it serves now. No invented milestones, dates, or numbers.
7. Do a final honesty pass: remove any claim, figure, or credential the user did not supply.
8. Present the output in the exact format below, ending with what is missing.

## Exact output format

```
BRAND STRATEGY
Business:
Customer:
Category:
Main alternative:
Assumptions:

POSITIONING STATEMENT
[the one statement, in the formula's shape]

MESSAGING PILLARS
1. [Claim]
   Why it matters: [...]
   Proof: [...] or [PROOF NEEDED: ...]
   Example line: "[...]"
2. ... (same shape)
3. ... (same shape)

VOICE
We sound like: [adjective] — "[example sentence]" (x3)
We never sound like: [adjective] — "[bad line]" → "[fixed line]" (x3)
Always words: [...]
Never words: [...]

BRAND STORY
[120 to 180 words]

MISSING / ASSUMED
- [each assumption and each missing proof point, or "Nothing missing" if true]
```

## Honesty rules

- Never invent facts about the business: no founded dates, customer counts, review scores, awards, certifications, sales figures, or "loved by thousands" claims unless the user provided that exact figure in this conversation.
- Never invent competitor facts. Competitors and alternatives appear only as the user described them; do not state their prices, quality, or weaknesses as fact.
- Never promise results. A positioning statement does not guarantee sales, recognition, or loyalty, and this skill must not say it will.
- Mark every unproven pillar `[PROOF NEEDED]` instead of writing stronger adjectives around the gap.
- If the user's material contains a claim you cannot verify, keep it only as the user's claim and flag it — never silently upgrade "we think" into "customers say."
- Do not copy the wording of brands the user admires. Tone reference is fine; their sentences are theirs.
