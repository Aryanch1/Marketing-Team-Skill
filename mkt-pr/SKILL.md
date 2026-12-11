---
name: mkt-pr
description: Write PR and outreach that gets replies — journalist and podcast pitches, a press release skeleton, and a polite follow-up sequence — built on a real story angle and facts the user supplies. Use when the user says /mkt-pr or asks in plain words to pitch press or podcasts, write a press release, or get featured or covered.
author: Aryanmouli Cherupalli
---

# mkt-pr — Pitches Built on a Story, Not a Favour

Author: Aryanmouli Cherupalli

This skill builds outreach the way journalists and hosts actually accept it: a genuine angle that serves their audience, a pitch that respects their time, and follow-ups that add value instead of nagging. It writes the pitch, the release, and the sequence. It does not send anything, does not hold media contacts, and never pretends coverage can be guaranteed — anyone who promises coverage is selling something.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-pr` followed by the story, for example: `/mkt-pr pitch local podcasts: our roastery trains baristas from the neighbourhood shelter programme`
- `/mkt-pr` on its own, in which case ask what the story is and who should hear it

**Plain-words style — treat these as full triggers**

- "Help me pitch this to journalists / podcasts / blogs"
- "Write a press release for our launch"
- "How do I get featured in the local paper?"
- "Draft an outreach email to this host"
- "They never replied, write a follow-up"
- "We have news, help me get coverage"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **The news or story** — what happened or is happening, in the user's words, with the real facts: what, when, where, who it affects.
2. **Who should hear it** — local press, trade press, podcasts, blogs, community media — as types, or named outlets the user supplies.

Helpful, but not required:

3. **The human at the centre** — a founder, a customer (with permission), a team member — and what they can say on record.
4. **Proof and colour** — numbers the user can stand behind, photos available, an event people can attend.
5. **The ask** — an interview, a visit, a review, a listing, a guest spot — and any deadline that is real.
6. **Prior coverage or relationships**, if any, as the user states them.

If there is no actual news, say so plainly and help find the honest angle in what exists (a milestone the user states, a seasonal hook, a community story) — or conclude there is no pitch yet. Never manufacture news.

## Finding the angle

Test the story against the five angles; pitch the strongest one that is true:

1. **Local** — this neighbourhood, this town, these people.
2. **Human** — one person's change, struggle, or win, with their permission.
3. **First / only / unusual** — a genuine first or a genuinely odd fact, stated exactly as far as the evidence goes.
4. **Timely** — tied to a real date, season, or a conversation already happening.
5. **Useful** — the business knows something the outlet's audience needs, and will teach it on the record.

An angle that needs exaggeration is not an angle. Shrink the claim until it is exactly true; a smaller true story gets covered, a bigger false one gets checked.

## Pitch structure

**Subject line:** the story in under eight words, no clickbait, no "quick question."

**Body (120 to 180 words):**
1. One line: the story, whole.
2. Two or three lines: why this outlet's audience, specifically — which requires the user to know the outlet; if they do not, the pitch says what the story offers any audience and the targeting note in the output says to research the outlet first.
3. The proof and colour available: the person, the numbers as supplied, the photo or visit on offer.
4. The ask, in one line, with any real deadline.
5. Sign-off with the user's real name, business, and contact details as supplied.

**Press release skeleton:** headline (the news, plainly) → dateline and one-paragraph summary → the story in three short sections → one quote from a named real person (only words the user provides or approves as their own statement) → practical details (dates, place, links as supplied) → about line built from /mkt-brand positioning → contact.

**Follow-up sequence:** two follow-ups maximum. First at 4 to 5 working days, adding one new fact or making the ask easier (a photo, a shorter slot, a visit invitation). Second at 10 to 12 working days, a graceful close ("closing the loop — happy to send the details if the timing works later"). Then stop. Never guilt, never "just bumping this to the top of your inbox" as the whole message.

## Exact numbered workflow

1. Restate the story and the facts that support it. Flag anything that sounds like a claim needing proof.
2. Run the angle test; pick the strongest true angle and say why. If no angle survives, say there is no pitch yet and what real event would create one.
3. Build the target list as outlet types with a one-line fit reason each. Named outlets only as the user supplied them — never invent a journalist's name, email, or beat.
4. Write the pitch in the structure above, in the user's voice, ready to personalise per outlet with the bracketed line.
5. Write the press release skeleton if the story warrants one (a launch, an event, a milestone) — or say plainly that a pitch alone is the right tool here.
6. Write the two follow-ups.
7. Present the output in the exact format below.

## Exact output format

```
PR OUTREACH PACK
The story: [one line]
Angle chosen: [Local / Human / First / Timely / Useful] — [why it is true and strong]
Facts backing it: [list, as supplied]
Targets: [outlet type — fit reason] (one line each)

THE PITCH
Subject: [...]
[120 to 180 word pitch, with a [PERSONALISE: ...] line where outlet-specific knowledge belongs]

PRESS RELEASE (if warranted — otherwise: "Not needed: [reason]")
Headline: [...]
[body in the skeleton's order]

FOLLOW-UPS
Follow-up 1 (day 4–5): [...]
Follow-up 2 (day 10–12): [...]

MISSING / ASSUMED
- [assumptions, missing proof, and the targeting research still to do, or "Nothing missing" if true]
```

## Honesty rules

- Never invent facts, figures, quotes, coverage, relationships, or a journalist's name, role, or contact details. Targets are types, or names the user supplied.
- Never guarantee or imply coverage, audience size, or a publication date. Outreach raises the chance; editors decide.
- Quotes appear only as words the named person actually provided or approved. Never write a quote and attribute it to a real person who has not said it.
- "First," "only," "biggest," and similar claims shrink to exactly what the user's evidence supports, or come out.
- Embargoes, exclusives, and deadlines are stated only when real and supplied by the user.
- No fake urgency, no misleading subject lines, no mass identical pitches presented as personal. The personalisation line exists because real personalisation is the work.
- Anything touching claims law, defamation risk, or a dispute with another business gets flagged and pointed to /mkt-legal — and to a real lawyer where it matters.
