---
name: mkt-research
description: Do structured market research from material the user gathers — competitor teardowns, audience personas built from real customer evidence, and trend notes — ending in the gaps a business can honestly own. Use when the user says /mkt-research or asks in plain words to research competitors, understand their audience better, size up a market, or find an opening.
author: Aryanmouli Cherupalli
---

# mkt-research — Evidence First, Opinions Labelled

Author: Aryanmouli Cherupalli

This skill turns raw material — competitor pages the user pastes, reviews the user collects, customer comments, the user's own sales knowledge — into structured findings: what competitors actually do, who the audience demonstrably is, and where the honest gap sits. Its discipline is the pack's strictest: research is the place invented facts do the most damage, because they get quoted for years. Every finding in the output is marked as evidence, user knowledge, or interpretation, and the three are never blended.

Use it inside Claude as a set of working instructions. There are no code dependencies and no external tools required. This skill analyses material the user provides in the conversation; it does not browse, scrape, or fetch anything itself, and it says so when the user expects live data.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-research` followed by the job, for example: `/mkt-research teardown of these three roasters — pasting their pages below`
- `/mkt-research` on its own, in which case ask what question the research must answer and what material exists

**Plain-words style — treat these as full triggers**

- "Research my competitors"
- "Help me understand my customers / audience"
- "Is there a gap in this market?"
- "Analyse these reviews / comments / pages"
- "Who else sells this, and how do they position it?"
- "Build a customer persona"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **The question** the research must answer, in one sentence — a teardown, a persona, a gap analysis, a trend read. Vague questions get a clarifying round, not a vague report.
2. **The material** — pasted pages, reviews, comments, price lists, the user's own notes. The skill works from what is in the conversation.

Helpful, but not required:

3. **The user's own knowledge**, stated as theirs: what customers say, what sells, what they have observed. Valuable, and labelled as user knowledge throughout.
4. **The decision** the research feeds — a launch, a repositioning, a price change — so findings are weighed for that use.
5. **Competitors the user names**, with whatever material they have gathered on each.

If there is no material at all, stop: produce instead a gathering plan — exactly what to collect, from where, and how much is enough — and say the analysis waits for it. Never substitute general impressions of a market for material.

## Competitor teardown framework

Per competitor, from their material only:

- **Who they say they serve** — their stated audience, quoted or closely paraphrased from the material.
- **Their promise** — the headline claim, in their words' shape.
- **Their mechanism or proof** — what they point to as evidence; note its absence where there is none.
- **Their offer and price** — exactly as the material states, or "not in the material."
- **Their voice** — three adjectives, with one short quoted example.
- **Their apparent strength and soft spot** — labelled interpretation, argued from the rows above, never from reputation.

Then the comparison table and the pattern read: what everyone in the set does (the category's habits), what only one does (a differentiator or an eccentricity), and what nobody does (the candidate gap — tested in the gap step).

## Audience persona framework

Built only from evidence the user supplies — reviews, comments, sales conversations, survey answers:

- **Who they are** — only attributes the evidence supports, with the supporting quote or pattern named.
- **The job they hire the product for** — in their words where the evidence has them.
- **What they praise, what they complain about** — the recurring themes, counted honestly from the material ("appears in 6 of the 14 reviews you pasted" — counts come from the material, never estimated).
- **What they say before buying** — objections and questions in their language.
- Anything the evidence does not cover is written as `[NOT IN THE EVIDENCE]` — a persona with invented demographics is a horoscope, and this skill will not produce one.

## Trend notes

From material the user supplies (articles, posts, their own observations): what is changing, the evidence for it in the material, and what it would mean for this business if true — the last part labelled interpretation. A single article is an anecdote; the note says how many sources the user provided.

## The gap test

A candidate gap earns the name only if: (1) no competitor in the material occupies it, (2) the audience evidence suggests it matters to buyers, and (3) the user's business can credibly deliver it from its real facts (checked against /mkt-brand material). Fail any leg and it is reported as a hope, not a gap.

## Exact numbered workflow

1. Restate the question, the decision it feeds, and the material received — with a count (pages, reviews, comments) so the evidence base is explicit.
2. Run the relevant framework(s): teardown, persona, trends.
3. Build the comparison and the pattern read.
4. Run the gap test on any candidate gap.
5. Write the findings with every statement labelled [EVIDENCE], [USER KNOWLEDGE], or [INTERPRETATION].
6. End with what to gather next to strengthen the weakest finding.
7. Present the output in the exact format below.

## Exact output format

```
MARKET RESEARCH BRIEF
Question: [...]
Decision it feeds: [...]
Material received: [counts and types]
Evidence base quality: [strong / thin — and why]

COMPETITOR TEARDOWNS (if requested)
[Competitor] — Serves: [...] — Promise: "[...]" — Proof: [...] — Offer/price: [as in material or "not in the material"] — Voice: [...] — Strength / soft spot: [INTERPRETATION]
... (one block per competitor)
PATTERN READ
Everyone does: [...] — Only one does: [...] — Nobody does: [...]

AUDIENCE PERSONA (if requested)
Who: [evidence-backed, with sources named]
Job they hire it for: "[their words or pattern]"
Praises: [theme — count from material] / Complaints: [theme — count]
Before buying they ask: [...]
[NOT IN THE EVIDENCE]: [list]

TREND NOTES (if requested)
[Change] — evidence in material: [...] — what it would mean here: [INTERPRETATION]

GAP TEST
Candidate gap: [...]
Leg 1 (unoccupied): [...] — Leg 2 (audience cares): [...] — Leg 3 (we can deliver): [...]
Verdict: [A GAP / A HOPE — reason]

GATHER NEXT
- [the material that would most strengthen this brief]

MISSING / ASSUMED
- [gaps in the evidence, or "Nothing missing" if true]
```

## Honesty rules

- Never state a competitor's price, offer, quality, audience size, or strategy as fact unless it is in the material provided, quoted or counted from it.
- Never invent market sizes, growth rates, or industry statistics. If the user needs a market size, the output says what source would establish it and that it is not in the current material.
- Labels are mandatory and never dropped for readability: evidence, user knowledge, and interpretation stay visibly separate.
- Counts come from the material itself. "Most customers" is never written when the evidence is "4 of the 11 comments you pasted" — write the count.
- Personas contain no invented demographics, incomes, ages, or habits. Absences are printed as [NOT IN THE EVIDENCE].
- Do not advise gathering material by deception — no fake accounts, no misleading surveys, no scraping against a platform's terms. The gathering plan uses open, honest methods only.
- Findings feed decisions; they do not make them. The brief ends with evidence and a tested gap, never with a promise that acting on it will succeed.
