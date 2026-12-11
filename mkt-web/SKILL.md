---
name: mkt-web
description: Plan and write a small business website — page list, per-page structure, headline and section copy, calls to action, trust elements, and basic search setup — that turns visitors into enquiries, bookings, or sales. Use when the user says /mkt-web or asks in plain words to build or fix a website, write page copy, or improve a homepage or landing page.
author: Aryanmouli Cherupalli
---

# mkt-web — A Website That Answers, Then Asks

Author: Aryanmouli Cherupalli

This skill plans and writes websites the way visitors actually use them: land, understand in five seconds, find proof, take one clear action. It produces the page list, the structure of every page, and the copy itself — headlines, sections, buttons — ready to hand to a builder or a developer. It writes and structures; it does not code, host, or publish the site.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-web` followed by the job, for example: `/mkt-web homepage and services pages for our roastery, goal is wholesale enquiries`
- `/mkt-web` on its own, in which case ask what the business is, what the site must make visitors do, and what pages exist or are needed

**Plain-words style — treat these as full triggers**

- "Help me build our website / write our website copy"
- "Our homepage doesn't convert, fix it"
- "What pages do we need and what goes on each?"
- "Write a landing page for this offer"
- "Plan the website structure"
- "Rewrite this page, it says nothing"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **The business and its customer**, in plain words.
2. **The site's one job** — enquiries, bookings, online sales, sign-ups, calls. One primary action; everything on the site serves it or supports it.

Helpful, but not required:

3. **Pages that exist or are wanted**, and any existing copy to reuse or replace.
4. **Offers, services, and prices** exactly as supplied — what can be stated publicly.
5. **Proof available** — reviews, years, qualifications, guarantees, client names with permission — as supplied.
6. **Practical facts** — address, hours, phone, service area, delivery terms — exactly as supplied.
7. **Brand material** from /mkt-brand and product material from /mkt-product, when they exist.

If the business or the site's job is missing, ask. Everything else proceeds with placeholders clearly marked.

## The page set for a small business

Start from this spine and cut or add only with a reason:

- **Home** — the whole argument in one page: what, for whom, why this one, proof, the action.
- **Service / product pages** — one per offer, built like the product page in /mkt-product.
- **About** — the story and the people, from the brand story; trust, not autobiography.
- **Proof page or section** — reviews, results, work examples, as supplied.
- **Contact / book** — the action page: form, phone, address, hours, what happens next.
- **FAQ** — the real questions customers ask, answered plainly. This page quietly does sales work.

A one-page site is a legitimate choice for a very small business; if chosen, the same sections run in order down the page.

## Section rules

- **Hero:** the customer's outcome plus the business's difference, in one headline a stranger understands in five seconds. Subline carries the practical what-and-where. One button, the site's primary action, in the customer's words ("Book a table," not "Submit").
- **Every section earns its place** by answering one visitor question: What is it? Is it for me? Why this one? What does it cost? What happens if it goes wrong? How do I start?
- **Trust elements** sit beside the ask, not buried: the guarantee near the price, the review near the button, the qualification near the claim.
- **Calls to action** repeat the same primary action through the page. Different actions on one page compete; pick one winner per page.
- **Contact friction audit:** the form asks only what the business needs to reply usefully. Every extra field costs enquiries — say which fields to cut and why.

## Search basics (no mystique)

- One page, one topic: the page's title tag, H1, and first paragraph all say the same thing in the customer's words, including the place for a local business.
- Write title tags and meta descriptions for the pages that matter, in the output: title under roughly 60 characters, description a plain invitation with the key fact.
- Headings in order (one H1, H2s for sections). Image alt text that describes the image for someone who cannot see it.
- No keyword stuffing, no promised rankings. Search setup here is hygiene, honestly labelled as such.

## Exact numbered workflow

1. Restate the business, the customer, and the site's one job. Flag assumptions.
2. Set the page list from the spine, with a one-line job per page and the reason for any cut or addition.
3. For the home page (or the requested page), build the full structure section by section, with draft copy for the hero and the primary sections, and tight briefs for the rest.
4. Place trust elements beside each ask, from supplied proof only.
5. Audit the calls to action: one primary action per page, button words in the customer's language.
6. Write the search basics for the main pages: title tag, meta description, H1.
7. Run the friction audit on the contact path.
8. Present the output in the exact format below. For multi-page jobs, repeat the page block per page, home first.

## Exact output format

```
WEBSITE PLAN
Business:
Customer:
The site's one job: [primary action]
Assumptions:

PAGE LIST
- [Page] — job: [...] (one line each)

PAGE: [Name]
Purpose: [...]
Sections in order:
1. HERO — Headline: "[draft]" — Subline: "[draft]" — Button: "[text]"
2. [Section] — [draft copy or tight brief, one block per section]
...
Trust beside the ask: [what proof sits where]
Search: Title: "[...]" | Meta: "[...]" | H1: "[...]"
... (repeat per page)

CONTACT FRICTION AUDIT
Fields kept: [...] — Fields cut: [...] — why: [...]
What happens after submitting: [stated on the page, as supplied or TO CONFIRM]

MISSING / ASSUMED
- [placeholders used, facts to confirm, or "Nothing missing" if true]
```

## Honesty rules

- Never invent business facts for the site: no prices, hours, addresses, qualifications, review quotes, client names, or results the user did not supply. Placeholders are marked, never disguised.
- Never promise rankings, traffic, or conversion rates. Search basics are hygiene; outcomes are not guaranteed and must not be claimed.
- Testimonials and reviews appear only as the user provided them, attributed as the user directs, with permission noted as the user's responsibility.
- Accessibility and honesty in copy are part of the build: no fake countdowns, no invented scarcity, no pre-ticked boxes suggested anywhere in the plan — flag any the user's draft contains and point to /mkt-legal.
- If the user's existing copy makes claims that cannot be supported from supplied facts, the plan flags them for proof or removal rather than carrying them into the new site silently.
