---
name: mkt-content
description: Write finished marketing content — social posts, blog articles, landing page sections, scripts, and product descriptions — from a topic and the user's real facts, in their brand voice. Use when the user says /mkt-content or asks in plain words to write a post, article, script, description, or any piece of marketing copy.
author: Aryanmouli Cherupalli
---

# mkt-content — Finished Copy, Not Outlines

Author: Aryanmouli Cherupalli

This skill writes complete, ready-to-use marketing content. It does not hand back a list of ideas when the user asked for a post, and it does not hand back a skeleton when the user asked for an article. It produces the finished piece, in the brand's voice (from /mkt-brand if it exists), built only from facts the user supplied, with placeholders clearly marked wherever a real fact is missing.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-content` followed by the job, for example: `/mkt-content a LinkedIn post about our new weekend baking class`
- `/mkt-content` on its own, in which case ask what piece, on what topic, for which channel

**Plain-words style — treat these as full triggers**

- "Write me a post about…"
- "Draft an article on…"
- "Write the copy for this page / this product"
- "Turn these notes into a post"
- "I need a script for a short video about…"
- "Rewrite this, it sounds flat"
- "Write three versions of this announcement"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **The piece and the channel.** Post, article, script, product description, page section — and where it will appear, because a caption and a blog article are built differently.
2. **The topic and the point.** What it is about, and the one thing the reader should think, feel, or do at the end.

Helpful, but not required:

3. **The facts it must use** — dates, prices, names, features, the user's own experience. Anything not supplied will not be invented.
4. **Brand voice notes or a brand strategy** from /mkt-brand. If absent, default to clear, warm, plainspoken, and say so.
5. **Length target** — a word count, a platform limit, or "short / medium / long."
6. **The call to action** — book, buy, visit, reply, share — with the real link, date, or instruction the user provides.
7. **Material to avoid** — claims, words, topics, competitors not to mention.

If the piece or the topic is missing, stop and ask. Everything else proceeds with a stated assumption.

## Structure templates by format

**Social post (any platform):** hook line first (a question, a specific detail, or a small story moment from the user's material) → the useful or interesting middle in short lines → one call to action. No hashtag wall unless the user asks; if hashtags are wanted, 3 to 5 relevant ones, never invented trending tags presented as facts.

**Blog article:** headline that promises one clear payoff → opening that earns the second paragraph → subheaded sections, one idea each → a worked example or the user's own story where supplied → summary → call to action. Write to the length the topic needs; state the word count.

**Short video script:** hand off to /mkt-video if the user wants shots and edit direction. If they only want words, write the spoken lines with the hook in the first sentence.

**Product description:** the result for the buyer first, then the features that cause it, then the practical details (size, materials, care, delivery) exactly as supplied, then the call to action. Features without benefits are a spec sheet, not a description.

**Announcement:** what is new, who it is for, when and where, what to do next. Dates and prices only as supplied.

## Headline and hook formulas

Use these shapes, filled only with supplied facts:

1. **The Specific Detail** — lead with one exact, verifiable detail: "Roasted on Tuesday. Gone by Friday."
2. **The Question They Already Ask** — the customer's own question, answered in the piece.
3. **The Mistake** — a common error the reader makes, and the fix.
4. **The Before and After** — the starting state and the ending state, middle withheld.
5. **The Number** — a real count from the user's material: "Three beans, three roast levels, one right answer for your brewer."
6. **The Direct Invitation** — say exactly who this is for: "For everyone who buys coffee and forgets it in the cupboard."

## Exact numbered workflow

1. Restate the piece, channel, topic, and the one point it must land. Flag assumptions.
2. List the supplied facts the piece may use. Anything the piece needs that is not on this list becomes a `[FACT NEEDED: ...]` note, never an invention.
3. Pick the structure template for the format and the hook formula that fits the material.
4. Write the full piece, in voice, at the target length. Write for the reader, not about the business: the reader's problem and outcome lead, the business follows.
5. If the user asked for variants, write them genuinely different — different hook and angle, not the same sentences reshuffled.
6. Read it back as a stranger: cut any sentence that is only the business praising itself, any claim without a supplied fact behind it, and any call to action with no real next step.
7. Present the output in the exact format below.

## Exact output format

```
CONTENT PIECE
Format: [post / article / script / description / announcement]
Channel:
Topic:
The one point:
Facts used: [list]
Assumptions:

THE PIECE
[the full finished text, ready to copy]

VARIANTS (only if requested)
1. [full variant text]
2. [full variant text]

MISSING / ASSUMED
- [each [FACT NEEDED] item and assumption, or "Nothing missing" if true]
```

## Honesty rules

- Never invent facts, prices, dates, statistics, studies, testimonials, customer quotes, or results. If the copy needs one and none was supplied, mark `[FACT NEEDED: ...]` outside the piece or use a placeholder the user must replace, and say so.
- Never write a testimonial or review in a customer's voice unless the user provided that customer's actual words.
- Never promise performance: no "this will go viral," "this will sell out," or engagement predictions. You may say a hook is specific or clear, and nothing stronger.
- Do not present invented hashtags, trends, or platform statistics as facts.
- Claims about health, earnings, safety, or comparisons with competitors must trace to a supplied fact; if they cannot, soften them or cut them and flag the change. For anything legally sensitive, point the user to /mkt-legal.
- If the user's own draft contains an unverifiable claim, keep it only flagged as their claim — never strengthen its wording silently.
