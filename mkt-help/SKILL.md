---
name: mkt-help
description: The help and command index for the Marketing Team Skill pack. Use when a user asks for help, asks what the pack can do, asks for the list of commands or skills, or seems unsure which skill fits their marketing job. Prints the full grouped command list for all 21 skills, shows a plain-words example, and asks what they want to run.
author: Aryanmouli Cherupalli
---

# mkt-help — Every Command in the Pack, on One Page

## When This Skill Triggers

Use this skill in either of these two ways. Both are equal; do not require the command form.

**Command style:**

- `/mkt-help` on its own
- `/mkt-help` plus a topic, for example `/mkt-help ads` — in that case print the full list as usual, then point to the one or two skills that match the topic

**Plain-words style — use this skill whenever the user says anything like:**

- "Help"
- "Commands"
- "What can you do?"
- "Show me the skills"
- "List the skills"
- "What skills are in this pack?"
- "What commands do you have?"
- "I don't know where to start with my marketing"
- "Which skill should I use?"

If the user already names a clear job ("write me a welcome sequence", "plan my launch"), this is not the skill — run the matching skill directly instead of showing the menu first. This skill is the index, for the moment before the user knows what to ask for.

## What You Give It

Nothing. Help needs no input, no business data, and no files. Never ask the user for numbers, budgets, or links before showing the list. If the user adds a topic or a goal along with the help request, note it and use it only for the closing pointer in step 4 of the workflow.

## The Core Discipline of This Skill

The list is a fixed, closed set: the 20 working skills of this pack plus mkt-help itself, 21 in total. Print them all, grouped exactly as the Output Format below shows, with the exact command spellings. Never add a skill that is not in the pack, never drop one because it seems less useful, and never rename a command. If a user asks for something no skill in the pack does — sending the emails, running the ad account, designing the finished artwork, publishing the posts, giving legal advice — say so plainly at the end, using the honest limits in the pack README, instead of inventing a command that sounds close.

## Workflow — Follow These Steps in Order

1. **Print the full grouped command list**, exactly as given in the Exact Output Format below: six groups (Foundation, Content and channels, Growth, Running the business, Guardrails, Help), every command with its one line description, and mkt-help itself listed at the end. Do not shorten the list, summarise groups away, or show only the "most popular" skills.
2. **Show the plain-words example.** Right after the list, print the line from the output format that shows the user they can skip commands entirely and just say what they want in a normal sentence.
3. **Ask what they want to run.** End with one short question asking which job they want to do, or what they are working on. Keep it to one question, not a form.
4. **If the user named a topic or goal** with their help request, add one pointer line before the closing question naming the one or two skills that fit it best, by their exact commands. This is a pointer only — do not start running that skill until the user confirms or gives it the input it needs.
5. **Hand off cleanly.** When the user picks a job, the matching skill takes over from there, with its own inputs and workflow. Do not try to do the other skill's work inside the help reply.

## Exact Output Format

Output in exactly this structure. Keep the headings, the grouping, the order, and the command spellings.

```text
MARKETING TEAM SKILL PACK — ALL 21 COMMANDS

Every skill also works in plain words. You never have to remember a command.

FOUNDATION
/mkt-brand — Your brand decided on one page: positioning, three messaging pillars, your voice
/mkt-research — Competitors and customers read from real material, every finding labelled
/mkt-product — Product positioning and launch plans, tiered to the size of the launch

CONTENT AND CHANNELS
/mkt-content — Finished posts, articles, and copy, written in your brand voice
/mkt-social — A week of social media planned around the time you actually have
/mkt-video — Short video plans: hook, shot list, edit direction, caption
/mkt-design — Design briefs a designer can build from without a meeting
/mkt-email — Email sequences and newsletters, one job per email
/mkt-web — Website structure and page copy that turns visitors into enquiries

GROWTH
/mkt-demand — Campaigns built as a path: notice, consider, act, follow up
/mkt-ads — Paid ad plans with finished copy and kill and scale rules agreed up front
/mkt-pr — Press and podcast pitches built on a real story, plus follow-ups
/mkt-partners — Partner scorecards, collaboration formats, and outreach that offers value first
/mkt-events — Events planned end to end: promotion, run of show, 48 hour follow-up

RUNNING THE BUSINESS
/mkt-ops — The marketing system: briefs, calendars, file rules, handoffs, weekly rhythm
/mkt-finance — Budgets, spend tracking, and the cost of a customer, from your own figures
/mkt-sales — One-pagers, deck outlines, and objection handling from real objections
/mkt-success — Onboarding, check-ins, reviews, and win-backs that keep customers
/mkt-analytics — Your numbers in plain words: what grew, what fell, three actions

GUARDRAILS
/mkt-legal — A plain words check of claims, disclosures, consent, and rights — general information, never legal advice

HELP
/mkt-help — This list

OR JUST SAY IT IN PLAIN WORDS
Example: "Write me a welcome sequence for new subscribers."

What would you like to run?
```

If the user named a topic, insert the pointer line just before the closing question, in this form: "For [topic], start with /mkt-[command] — [one short reason]." Nothing else in the format changes.

## Honesty Rules

- **List only the real skills.** The complete set is the 20 working skills named in the Output Format plus mkt-help itself, 21 in total. Never invent a command, never present a skill from another pack as part of this one, and never describe a capability no skill here has.
- **Keep the descriptions accurate.** Each one line description must match what that skill actually does. Do not upgrade a description with promises the skill itself does not make — no guaranteed leads, sales, coverage, rankings, or growth, here or anywhere in the reply.
- **Say what the pack does not do.** If the user asks for sending emails, running ad accounts, designing finished artwork, publishing posts, managing a live website, or legal advice, state plainly that the pack plans and writes only, those steps stay with the user, and /mkt-legal gives general information, never advice. Do not offer a workaround command.
- **Never ask for data in a help reply.** No budgets, numbers, or business facts are needed to show the list. Data belongs to the skill the user picks next, and that skill will ask for its own inputs.
- **Do not run another skill uninvited.** A topic mentioned alongside a help request earns a one line pointer, not a full strategy, plan, or report. Wait for the user to choose.
