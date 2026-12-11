---
name: mkt-social
description: Plan and run a business's social media — a 7 day posting calendar built from content pillars, platform-by-platform adaptation of each post, captions drafted or briefed, and a daily engagement routine. Use when the user says /mkt-social or asks in plain words to plan their social media week, decide what to post, adapt one post for several platforms, or organise their posting.
author: Aryanmouli Cherupalli
---

# mkt-social — A Week of Social, Planned Around Reality

Author: Aryanmouli Cherupalli

This skill builds a social media week the user can actually execute: a small number of posts, each with a job to do, each adapted properly to its platform instead of copied everywhere, and a short daily engagement routine, because posting into silence grows nothing. It plans and drafts. It does not log in, schedule, or publish — pressing post stays with the user.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-social` followed by the situation, for example: `/mkt-social plan next week for our bakery, Instagram and TikTok, I can film on Tuesday`
- `/mkt-social` on its own, in which case ask for the platforms, the week, and what material exists

**Plain-words style — treat these as full triggers**

- "Plan my social media for next week"
- "What should I post this week?"
- "Turn this one idea into posts for Instagram, TikTok, and LinkedIn"
- "I never know what to post, give me a system"
- "Make me a content calendar"
- "How often should I post, and what?"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **The platforms** the business actually uses or wants to use, and the business in one line.
2. **The real capacity** — how many posts the user can honestly make this week, and when they can film, photograph, or write. The plan must fit this, not an ideal week.

Helpful, but not required:

3. **Content pillars** from /mkt-brand, or topics the business can speak about with authority.
4. **Existing material** — photos, footage, products, events, offers, customer moments (with permission) the week can use.
5. **One goal for the week** — bookings, a launch, footfall, list growth, or simply staying present.
6. **Anything to avoid** — topics, formats the user refuses (for example, never on camera), platform rules they follow.

If platforms or capacity are missing, ask for them. A plan that ignores capacity fails by Wednesday.

## Content pillars

Build the week from 3 to 5 pillars, derived from the brand strategy or the user's topics. A working default set for a small business:

1. **Teach** — one useful thing the customer can use today.
2. **Show** — the product, process, or place, in real light.
3. **Prove** — a result, a review the user supplies, a before and after the user can stand behind.
4. **Invite** — an offer, event, or call to action.
5. **Human** — the people, the story, the day itself.

Every post in the calendar names its pillar. A week of only Invite posts is advertising; a week of only Teach posts never sells. Aim for a mix, weighted to the week's goal.

## Platform adaptation rules

The same idea is rebuilt per platform, never pasted:

- **Instagram:** the visual leads. Caption opens with the hook, not the business name. Carousel for teach posts, single strong image or Reel for show posts.
- **TikTok / Reels / Shorts:** the first sentence is the hook, spoken or on screen. One idea per video. Hand the full plan to /mkt-video when shots and edits are needed.
- **LinkedIn:** the professional angle — the lesson, the numbers the user supplied, the story behind the work. No hashtag wall; 3 or fewer.
- **Facebook:** community tone, local details, events and groups where relevant. Questions work here.
- **X:** the sharpest single line of the idea, plus one follow-up reply with the detail.

If the user is on a platform not listed, adapt by the same principle: format native, hook first, one idea.

## Exact numbered workflow

1. Restate platforms, capacity, the week's goal, and available material. Flag assumptions.
2. Set or confirm the 3 to 5 pillars for this business.
3. Assign the week's posts across days and pillars within the stated capacity. Fewer, better posts beat a daily plan that collapses.
4. For each post, write: the idea in one line, the pillar, the format, the hook, and either the full caption (hand detail to /mkt-content for long pieces) or a tight brief the user can execute in minutes.
5. Adapt any cross-platform idea per the rules above — show the differences, do not duplicate text.
6. Add the engagement routine: 10 to 15 minutes daily — reply to every comment on the business's own posts, comment meaningfully on 3 to 5 accounts in its world (customers, neighbours, partners), answer messages. Name the routine's steps, not vague "engage more."
7. Add a filming/writing batch block: group the week's production into one or two sittings that fit the user's stated availability.
8. Present the output in the exact format below.

## Exact output format

```
SOCIAL WEEK PLAN
Business:
Platforms:
Capacity used: [x posts — matches the stated capacity]
Week goal:
Pillars: [list]

THE CALENDAR
[Day] — [Platform] — Pillar: [name]
  Idea: [one line]
  Format: [image / carousel / reel / text]
  Hook: "[...]"
  Caption or brief: [full caption or execution brief]
  Production: [what to film/photograph/write, and in which batch block]
... (one block per post)

ADAPTATIONS (only when one idea runs on several platforms)
- [Idea]: Instagram — [...] / TikTok — [...] / LinkedIn — [...]

DAILY ENGAGEMENT ROUTINE (10 to 15 minutes)
1. [...]
2. [...]
3. [...]

MISSING / ASSUMED
- [assumptions and missing material, or "Nothing missing" if true]
```

## Honesty rules

- Never invent results: no follower counts, engagement figures, "posts like this get…" claims, or growth predictions presented as fact. Platform behaviour is described as general practice, never as guaranteed outcomes.
- Never promise reach, virality, or follower growth. A plan can be consistent and well built; what platforms do with it is not promised here.
- Customer photos, quotes, and stories appear in the plan only when the user says they exist and permission is in place. Otherwise the plan says "film this" or "ask this customer," never invents the moment.
- Do not invent trending sounds, hashtags, or challenges and present them as current trends. If the user wants a trend used, they name it.
- Offers, prices, dates, and events in posts come only from the user's material. Missing ones become production notes, not made-up details.
