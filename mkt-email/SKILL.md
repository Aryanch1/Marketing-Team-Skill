---
name: mkt-email
description: Write email marketing that gets opened and acted on — welcome, nurture, sales, and re-engagement sequences, plus a reusable newsletter structure — with subject lines, one job per email, and honest send discipline. Use when the user says /mkt-email or asks in plain words to write an email sequence, a newsletter, a launch email, or win back subscribers.
author: Aryanmouli Cherupalli
---

# mkt-email — Emails With One Job Each

Author: Aryanmouli Cherupalli

This skill writes complete email sequences and newsletters, not subject-line lists with homework attached. Its discipline is simple: every email has exactly one job, the sequence has an order and a stopping rule, and nothing is sent to anyone whose consent does not cover it. The writing is in the brand's voice, built from the business's real offers and stories.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. This skill writes emails; it does not send them or manage a list.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-email` followed by the job, for example: `/mkt-email welcome sequence for new coffee subscribers, 4 emails`
- `/mkt-email` on its own, in which case ask what the sequence or email is for, who receives it, and what it should achieve

**Plain-words style — treat these as full triggers**

- "Write a welcome sequence / email series"
- "Write our newsletter"
- "Write the launch emails for…"
- "People join the list and hear nothing, fix that"
- "Write a re-engagement email for quiet subscribers"
- "Give me subject lines and the emails to go with them"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **The job** — welcome, nurture, launch/sales, re-engagement, or a single newsletter — and the outcome it serves.
2. **Who receives it and why they joined** — what they signed up for, because that consent defines what may be sent.

Helpful, but not required:

3. **The offer** at the end of the sequence, at its real price, as supplied.
4. **Stories, facts, and content** the emails can draw on — the user's material only.
5. **Sending facts** — list size, platform, send cadence the user can sustain, as supplied.
6. **Brand voice** from /mkt-brand, and any past emails the user pastes as a style reference.

If the audience or its consent basis is unclear, ask before writing a sales sequence. Writing pitch emails to a list that signed up for something else is how lists and reputations die.

## Sequence maps

**Welcome (3 to 5 emails).** 1: deliver what was promised (the magnet, the welcome, the expectation set honestly). 2: the story — why this business exists, from /mkt-brand. 3: the most useful thing the business knows, given freely. 4: proof and the gentle introduction of the offer. 5 (optional): the offer plainly, with any real deadline. Spacing: day 0, then every 2 to 3 days unless the user's facts say otherwise.

**Nurture (ongoing).** A rhythm the user can sustain — one genuinely useful email per cycle beats four thin ones. Structure per email: one idea, one story or example, one soft door to the offer.

**Launch / sales (4 to 6 emails).** Announcement with the story → the problem and mechanism → proof → the details and objections answered → the close with the real deadline → the last call, sent only if the deadline is real. Hand the launch plan itself to /mkt-product; this skill writes its emails.

**Re-engagement (2 to 3 emails, then stop).** The honest check-in ("still want these?") → the best thing they missed, as supplied → the goodbye with a one-click stay. Silence after this sequence means remove or sunset them per the platform's rules — the plan says so, because mailing the uninterested damages every future send.

**Newsletter structure (reusable).** Subject line → one-line opener → the main piece (one idea, taught well) → one useful link or resource the user supplies → one soft offer line → sign-off with a reply invitation. Same shape every time; familiarity is a feature.

## Writing rules

- **Subject lines:** specific over clever, honest over clickbait. Write five per email, recommend one, and never write a subject the email does not pay off — a misleading subject buys one open and sells the list's trust.
- **One job per email**, one call to action, stated once clearly (a soft second mention in the P.S. is allowed).
- **First line earns the second.** No "I hope this email finds you well." Start with the reader's world.
- **Plain formatting:** short paragraphs, no walls of text, written to be read on a phone.
- **The P.S.** carries the second-most-important thing: the deadline, the reply invitation, or the link again.

## Exact numbered workflow

1. Restate the job, the audience, and the consent basis. Flag assumptions; stop if the consent basis contradicts the job.
2. Map the sequence: each email's job, timing, and subject before writing any body.
3. Write five subject lines for the first email and at least three for each later one; recommend one each, with the reason in a few words.
4. Write every email in full, in voice, to the writing rules.
5. Check the sequence as a whole: does each email earn the next, does the offer appear only where the map puts it, does the sequence stop where it should?
6. Add the send discipline notes: who must not receive this (wrong segment, no consent), and the sunset rule where relevant.
7. Present the output in the exact format below.

## Exact output format

```
EMAIL SEQUENCE
Job: [welcome / nurture / launch / re-engagement / newsletter]
Audience and consent basis: [as supplied]
Outcome served:
Sequence map: [Email 1 job — timing] / [Email 2 ...] / ...
Assumptions:

EMAIL 1 — [job] — Send: [timing]
Subject options: 1. [...] 2. [...] 3. [...] 4. [...] 5. [...]
Recommended: [number] — [reason]
[full email text]
P.S. [...]

EMAIL 2 — ... (same shape for every email)

SEND DISCIPLINE
Must not receive: [...]
Stop / sunset rule: [...]

MISSING / ASSUMED
- [assumptions and missing facts, or "Nothing missing" if true]
```

## Honesty rules

- Never invent facts, offers, prices, deadlines, testimonials, or results inside emails. A deadline that is not real is never written, in any wording, including "doors may close."
- Subject lines must be honest about the email's content. No fake "Re:", no fake personal notes from strangers, no misleading claims.
- Consent is the boundary: sequences are written only for the audience and purpose the user describes as consented. Anything beyond that is flagged and pointed to /mkt-legal — purchased or scraped lists are refused outright; say so plainly if asked.
- Never promise open rates, clicks, or sales. Cadence and structure are craft; outcomes are not guaranteed and must not be claimed.
- Unsubscribe and preference honesty: every sequence plan assumes a working unsubscribe in every email, because the law and the platforms require it; anything touching the legal detail goes to /mkt-legal.
- Customer stories and quotes appear only as the user supplied them, with permission noted as the user's to hold.
