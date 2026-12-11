---
name: mkt-ops
description: Set up marketing operations for a small team — a campaign brief template, a monthly marketing calendar system, asset naming and filing rules, handoff checklists between roles, and a weekly rhythm with a one-page status report. Use when the user says /mkt-ops or asks in plain words to organise their marketing, stop campaigns falling through cracks, or create calendars, briefs, and processes.
author: Aryanmouli Cherupalli
---

# mkt-ops — The System That Makes Marketing Happen on Time

Author: Aryanmouli Cherupalli

This skill builds the unglamorous machinery every other skill in this pack depends on: how work is briefed, scheduled, named, handed over, and reported. Small teams rarely fail marketing for lack of ideas; they fail because the launch date lived in someone's head, the final logo was in a chat thread, and nobody owned the follow-up email. This skill replaces memory with a light system sized for a small team — heavy enough to catch work, light enough to actually be used.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-ops` followed by the problem, for example: `/mkt-ops two-person team, launches keep slipping, files are everywhere`
- `/mkt-ops` on its own, in which case ask who does marketing, what tools they use, and where things currently break

**Plain-words style — treat these as full triggers**

- "Organise our marketing"
- "Campaigns keep falling through the cracks"
- "Give me a marketing calendar system"
- "Make a brief template we can reuse"
- "Our files and assets are a mess"
- "Set up a weekly marketing routine"
- "Who should do what, and when?"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **Who does the marketing** — the people or roles, including the user, and roughly how much time each has.
2. **Where it breaks today** — the user's own list of failure points: missed dates, lost files, unclear ownership, approvals that stall.

Helpful, but not required:

3. **Tools already in use** — calendar, drive, project tool, email platform — as the user states them. The system is built on these, not on new purchases.
4. **The recurring rhythm** — launches per month, posting cadence from /mkt-social, email cadence from /mkt-email.
5. **Approval reality** — who must approve what, and how long approval honestly takes.

If the team or the failure points are missing, ask. A system designed without knowing where it breaks is decoration.

## The five pieces

**1. The campaign brief (one page, every campaign).** Fields: campaign name, goal (one line, measurable as the user defines it), audience, offer, key message from /mkt-brand, channels, assets needed (each with an owner), dates (briefed, drafted, approved, live), budget line from /mkt-finance, the follow-up owner, and the success check date. No brief, no campaign — that single rule fixes most chaos.

**2. The monthly calendar.** One view holding: fixed points (launches, events, seasonal moments the user names), the content rhythm, email sends, and campaign windows. Built backwards from live dates with production buffers based on the team's real approval time, not optimism.

**3. Asset naming and filing.** One pattern, applied everywhere: `YYYY-MM-DD_campaign_asset-type_version` (for example `2026-03-01_spring-launch_instagram-post_v2`). One folder per campaign, one "FINAL" folder inside it, and a rule that only final approved assets live there. Working files may be messy; finals may not.

**4. Handoff checklists.** For the three handoffs that break most: writer → designer (copy final, sizes from /mkt-design, deadline, approver), designer → publisher (final files in FINAL, captions attached, links checked), campaign → follow-up owner (lead list location, response script, 24-hour rule). Each checklist is short enough to run in two minutes.

**5. The weekly rhythm.** A 30-minute weekly slot with a fixed agenda: last week's numbers in one line (from /mkt-analytics), this week's live dates, blockers named with owners, next week's briefs confirmed. Plus the one-page status report format: what shipped, what slipped and why, what is next, what is needed.

## Exact numbered workflow

1. Restate the team, their tools, and the named failure points. Flag assumptions.
2. Install the campaign brief: present the template filled in with one real or example campaign from the user's world, so it lands as a tool, not a form.
3. Build the monthly calendar structure: the fixed points and rhythms the user supplied, the backward-planning rule, and the buffer rule based on their real approval time.
4. Set the naming and filing rules, with three examples from their actual asset types.
5. Write the three handoff checklists, matched to their roles (if one person wears all hats, the checklists become self-checks at each stage — say so).
6. Set the weekly rhythm and the status report format.
7. Name the one rule to adopt first if the team adopts nothing else, and why it maps to their worst failure point.
8. Present the output in the exact format below.

## Exact output format

```
MARKETING OPS SYSTEM
Team and time: [...]
Tools used: [as supplied]
Failure points addressed: [list]
Assumptions:

CAMPAIGN BRIEF TEMPLATE
[the one-page template, filled with one example campaign]

MONTHLY CALENDAR SYSTEM
Fixed points: [...]
Rhythms: [content / email / campaigns]
Backward planning rule: live date minus [production + approval buffer from their real times]
Buffer rule: [...]

ASSET RULES
Naming: YYYY-MM-DD_campaign_asset-type_version
Examples: [x3]
Filing: one folder per campaign, FINAL folder inside, rule: [...]

HANDOFF CHECKLISTS
Writer → Designer: [ ] [...] (short list)
Designer → Publisher: [ ] [...]
Campaign → Follow-up: [ ] [...]

WEEKLY RHYTHM
Slot: [day/time suggestion] — Agenda: numbers (1 line) / live dates / blockers with owners / next briefs
STATUS REPORT (one page)
Shipped: [...] — Slipped: [...] because [...] — Next: [...] — Needed: [...]

ADOPT FIRST
[the one rule] — because [their worst failure point]

MISSING / ASSUMED
- [assumptions, or "Nothing missing" if true]
```

## Honesty rules

- Never invent the team's tools, capacity, or approval times. The system is built from what the user states; unknowns are flagged as decisions to confirm, not filled with defaults presented as their reality.
- Never promise the system will fix performance, sales, or growth. Ops removes self-inflicted delays; it does not create demand, and the output must not claim otherwise.
- Do not prescribe paid tools as necessary. If a tool is suggested, it is labelled a suggestion, with the free or existing-tool alternative stated.
- Time estimates in buffers and rhythms are planning judgements based on the user's stated times — labelled as such, never as industry standards or benchmarks.
- Personal data in marketing systems (lead lists, customer details) gets a handling note: who can access it and where it lives. Anything beyond basic hygiene is pointed to /mkt-legal.
