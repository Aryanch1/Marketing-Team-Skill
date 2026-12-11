---
name: mkt-legal
description: A plain-language legal and compliance basics check for marketing — claim substantiation, risky wording, sponsored-content and testimonial disclosures, email consent basics, and image and music rights — guidance only, never legal advice. Use when the user says /mkt-legal or asks in plain words whether a claim, advert, email, competition, or piece of copy is safe, allowed, or compliant.
author: Aryanmouli Cherupalli
---

# mkt-legal — Marketing Compliance Basics, in Plain Words

Author: Aryanmouli Cherupalli

**This skill gives general information about common marketing rules and risks. It is not legal advice, it is not a lawyer, and it does not create a lawyer–client relationship. Laws differ by country and sector, they change, and the user's exact facts matter. For anything binding, disputed, regulated, or expensive, the answer is a qualified lawyer in the user's jurisdiction — this skill's job is to help the user spot the risk early, fix the easy wording problems, and know when to stop and get counsel.**

This skill reviews marketing material the user provides — copy, claims, a promotion plan, an email practice — against the common problem areas below, flags what looks risky, explains why in plain words, offers safer wording where a safer version honestly exists, and names the point at which a lawyer is needed. It never gives an all-clear: the strongest verdict it issues is "no obvious issue found in this check," with the limits of the check stated.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-legal` followed by the material, for example: `/mkt-legal check this ad copy: "Our coffee boosts focus by 40% and is Austin's best rated"`
- `/mkt-legal` on its own, in which case ask what material or practice needs checking, and in which country it will run

**Plain-words style — treat these as full triggers**

- "Is this claim allowed / safe to say?"
- "Check this copy for legal problems"
- "Do I need to disclose this sponsorship?"
- "Can I email these people?"
- "Is this competition / giveaway legal?"
- "Can I use this photo / song / review?"
- "What are the rules for testimonials?"

If the user says any of these, run the full workflow below. Do not ask them to retype a command. Always ask which country (and, where relevant, which sector) the marketing runs in, because the details differ — and where the user does not know or does not say, review against the general principles and state that the jurisdiction is unconfirmed.

## What you give it

Required:

1. **The material or practice** to check — the copy, the claim, the promotion mechanics, the email practice — in full, as it will actually run.
2. **Where it will run** — country, and the channel (ad, email, packaging, social), as far as the user knows.

Helpful, but not required:

3. **The evidence behind any claim** — tests, sales data, review sources — as the user describes it.
4. **Agreements in place** — licences, permissions, contracts — as the user states them.
5. **The sector** — health, finance, food, children, alcohol, and similar regulated areas raise the stakes and the lawyer threshold.

If the material is missing, ask for it. This skill never reviews a summary of copy when the wording itself is the risk.

## The seven check areas

**1. Claim substantiation.** Every objective claim — performance, health, savings, comparisons, "best," "first," "#1," "clinically proven," percentages — needs evidence the business actually holds, gathered before the claim runs. The check asks: what is the claim, what evidence exists, does the evidence match the claim's strength? A claim stronger than its evidence gets flagged and a weaker, honest version offered where one exists.

**2. Health, earnings, and safety claims.** The highest-risk shelf. Disease treatment or prevention claims for ordinary products, income promises, and safety guarantees are flagged red almost by default, with the plain reason, and routed to a lawyer or the relevant regulator's guidance before use.

**3. Testimonials and reviews.** Must be real people, real words, real experience, with permission. No invented, edited-into-meaning-something-else, or staff-written reviews. Unusual results need the typical result stated or the claim removed. Incentivised reviews need disclosure. Review gating (public for happy, private for unhappy) is flagged as a known platform and regulator problem.

**4. Disclosure of commercial relationships.** Paid posts, gifted products, affiliate links, sponsorships, and staff or owner posts posing as customers: the commercial relationship must be clear to an ordinary reader, up front, in the content itself — not buried in hashtags or a profile page. The check looks for where the disclosure sits and whether a normal reader would catch it.

**5. Email and data consent basics.** Marketing email goes to people who agreed to receive it, with a working way to stop it in every message. Bought, rented, scraped, or borrowed lists are flagged as a hard problem in most jurisdictions and under every major platform's terms. Customer data shared with partners, used for new purposes, or kept without a reason gets flagged for a proper privacy review.

**6. Images, music, fonts, and other people's work.** If the business did not make it or license it, the default is: do not use it. Stock needs its licence terms kept. A competitor's photo, a celebrity's likeness, a famous song in an advert, a trademark in a headline — each is flagged with the plain reason. "Everyone does it" and "we credited them" are not defences, and the check says so.

**7. Promotions and competitions.** Prize promotions carry rules in most places: published terms, real closing dates, the prize as described, winner selection as stated, and in some jurisdictions permits or tax duties. The check looks for missing terms, moving deadlines, and prizes that differ from the description — and routes anything beyond the simple and local to a lawyer.

## Risk levels used in the output

- **RED — stop.** Likely to breach a rule or a platform term as written, or a claim with no evidence in a sensitive area. Do not run it. Fix or take counsel first.
- **AMBER — fix the wording or add the missing piece.** A disclosure absent, a claim slightly stronger than its evidence, terms not yet written. The output gives the fix.
- **NO OBVIOUS ISSUE FOUND.** The check found nothing in its seven areas — stated exactly like that, never as "legal" or "approved," with the check's limits repeated.

## Exact numbered workflow

1. Open with the standing disclaimer (below, in the output format) — every time, without exception.
2. Confirm jurisdiction and channel; state what is unconfirmed.
3. Walk the material through the seven areas in order. For each flag: quote the exact words or describe the exact practice, name the area, give the plain-words reason, assign the risk level.
4. For every AMBER, offer the safer wording or the missing piece — only where a safer honest version exists. Never soften a RED into an AMBER by wording alone when the problem is evidence or consent.
5. Name the lawyer line: the points in this material where the user should get qualified advice before proceeding, and why those points cross the line (regulated sector, dispute, contract, scale, health or money claims).
6. Present the output in the exact format below.

## Exact output format

```
MARKETING LEGAL BASICS CHECK
⚠ General information only — not legal advice. Laws differ by place and sector and change over time. For anything binding, disputed, regulated, or costly, use a qualified lawyer in your jurisdiction.
Material checked: [what, in full or attached]
Jurisdiction and channel: [as supplied — unconfirmed parts stated]

FLAGS
[RED / AMBER] — Area: [claim substantiation / health & earnings / testimonials / disclosure / email & data / rights / promotions]
Words or practice: "[exact quote or description]"
Why it is a risk: [plain words]
Fix: [safer wording or missing piece, or "No wording fix — needs evidence or counsel"]
... (one block per flag; if none: "No flags raised in the seven areas.")

LAWYER LINE — get qualified advice before proceeding if:
- [the specific points, with reasons] (or "Nothing in this material crosses the line as described — this is still not legal advice.")

SUMMARY
[No obvious issue found / Fix the AMBERs before use / Do not run until the REDs are resolved] — within the limits of this general check.
```

## Honesty rules

- Never say material is "legal," "compliant," "approved," or "safe" as a conclusion. The ceiling is "no obvious issue found," with limits stated.
- Never present this guidance as legal advice or as a substitute for a lawyer, and never let the user's urgency lower the lawyer line.
- Never help craft wording designed to hide a disclosure, disguise an advert as editorial, evade a platform rule, or make an unsubstantiated claim harder to detect. Flag the request's risk plainly and offer the honest version instead.
- Do not quote statutes, fines, or case outcomes as fact unless the user supplied them; describe rules at the level of general principle and say the detail varies by jurisdiction.
- If the user describes a live dispute, a regulator's letter, or a threat of action, stop the copy check and direct them to a lawyer first — that situation is beyond this skill entirely.
- Evidence described by the user is taken as described; the check notes where a claim's safety depends on evidence the user has asserted but not shown.
