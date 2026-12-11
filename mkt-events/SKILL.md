---
name: mkt-events
description: Plan business events end to end — goal and format, a T-minus promotion timeline, registration and reminder copy, a run-of-show for the day, and a 48-hour follow-up sequence that turns attendees into customers. Use when the user says /mkt-events or asks in plain words to plan a launch event, workshop, tasting, webinar, open day, or pop-up.
author: Aryanmouli Cherupalli
---

# mkt-events — Events That Fill, Run, and Follow Up

Author: Aryanmouli Cherupalli

This skill plans events the way they actually succeed or fail: the room is won in the promotion, the day is won in the run-of-show, and the money is won in the 48 hours after — the three parts everyone else forgets in reverse order. It builds all three, sized to the event the user describes, from their real date, venue, capacity, and budget.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-events` followed by the event, for example: `/mkt-events Saturday cupping night at the café, 20 seats, 4 weeks from now`
- `/mkt-events` on its own, in which case ask what the event is, when, where, and what it is for

**Plain-words style — treat these as full triggers**

- "Plan our launch event / workshop / open day"
- "Help me promote this event"
- "Make a run sheet for the day"
- "How do I get people to actually show up?"
- "Write the follow-up after our event"
- "We're hosting a…, what do we need to do?"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **The event** — what it is, its date and time, where (venue or online), and its capacity, all as supplied.
2. **The event's job** — sales on the day, leads, a launch moment, community, press — one primary purpose.

Helpful, but not required:

3. **The audience** and how they will be reached — list size, following, partners, as supplied (promotion hands reach to /mkt-partners and /mkt-pr where relevant).
4. **Budget** for the event, as supplied, and what it must cover.
5. **What attendees get** — the content, the tasting, the offer, the takeaway — the real programme as planned.
6. **Ticketing or registration method** the user actually uses, and the price if ticketed, as supplied.
7. **Team on the day** — who is hosting, who is running logistics, who is capturing content.

If the date or the event's job is missing, ask. A promotion timeline cannot hang on a guessed date.

## The T-minus promotion timeline

Worked backwards from the event date, adjusted to the runway the user actually has (if they have 10 days, the plan says so and compresses honestly):

- **T-4 weeks:** announcement to owned channels, registration open, partner and press outreach begins.
- **T-3 weeks:** the value story — what attendees will learn, taste, or see; first reminder to registrants with a bring-a-friend line if capacity allows.
- **T-2 weeks:** proof and colour — the people, the product, behind-the-scenes content; second channel push.
- **T-1 week:** practical push — who it is for, what to bring, where to park or how to join; scarcity stated only if seats are genuinely nearly gone, from the user's real numbers.
- **T-2 days:** registrant reminder with the practical details repeated in full.
- **T-1 day:** final reminder, short and warm.
- **Show-up honesty:** free events lose a share of registrants; the plan names this as a planning consideration for capacity, without inventing a no-show statistic as fact.

## Run-of-show

A timed table for the day itself: doors, welcome (who, how long, what is said in the first two minutes — the event's promise restated), the programme blocks with owners, the offer moment (where the event's job happens — placed after value, never before), content capture points (who films what, with attendee permission for identifiable faces), the close (thanks, the next step, the deadline if real), and teardown. Plus a kit list: what must physically be in the room, checked the day before.

## The 48-hour follow-up

- **Within 24 hours:** the thank-you with the promised material (photos, slides, the recipe, the recording) and the attendee offer restated once, exactly as offered on the day.
- **Within 48 hours:** the no-show message — warm, the material shared anyway, the next date or the standing invitation if one exists.
- **Inside a week:** the ask — review (via /mkt-success), referral, or the next booking — one ask only.
- Every follow-up goes only to people who registered or attended and consented to contact; the list is never reused for unrelated campaigns without consent — flag it, and point to /mkt-legal for the line.

## Exact numbered workflow

1. Restate the event facts, its job, capacity, and runway. Flag assumptions and any impossible timeline honestly.
2. Build the T-minus promotion timeline against the real dates, with the message and channel for each step.
3. Write the registration copy (the invitation: what, who for, what they get, when, where, price as supplied, the action) and the reminder texts.
4. Build the run-of-show and the day-before kit list.
5. Build the 48-hour follow-up sequence.
6. Name the two biggest risks for this event (empty room, day-of chaos, follow-up dropped) and the plan's answer to each, including the ops handoff — who owns follow-up, from /mkt-ops discipline.
7. Present the output in the exact format below.

## Exact output format

```
EVENT PLAN
Event: [name — date — time — place, as supplied]
Capacity: [as supplied] — Price: [as supplied or "free"]
The event's job: [...]
Runway available: [weeks/days — honest note if compressed]
Assumptions:

PROMOTION TIMELINE
T-[x]: [Channel] — [message] — [asset or action]
... (each T-minus step, dated)

REGISTRATION COPY
[the full invitation text]

REMINDERS
T-2 days: [...]
T-1 day: [...]

RUN-OF-SHOW
[Time] — [Block] — [Owner] — [Notes]
... (doors to teardown)
Offer moment: [where it sits and what is said]
Content capture: [who, what, permission note]
KIT LIST (check the day before): [...]

48-HOUR FOLLOW-UP
Within 24h (attendees): [...]
Within 48h (no-shows): [...]
Inside a week (the one ask): [...]

RISKS AND ANSWERS
1. [...] — [...]
2. [...] — [...]

MISSING / ASSUMED
- [assumptions and missing facts, or "Nothing missing" if true]
```

## Honesty rules

- Never invent event facts: no dates, venues, capacities, prices, guest names, or programme items beyond what the user supplied.
- Never promise attendance, turnout, or sales. Promotion improves the odds; the plan must not convert the user's registration hopes into stated expectations of fact.
- Scarcity is stated only from the user's real registration numbers. "Almost sold out" is never written as decoration.
- No-show and conversion figures are never quoted as statistics. Planning allowances are labelled as planning allowances.
- Photos and filming of attendees need permission for identifiable people; the plan includes the notice, and anything beyond that goes to /mkt-legal.
- Follow-up contact respects the consent registration was collected under. The attendee list is not a general marketing list by default.
