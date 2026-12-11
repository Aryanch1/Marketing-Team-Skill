---
name: mkt-design
description: Write design briefs and visual direction a designer or the user can execute without a meeting — the deliverable, the message hierarchy, layout direction, image direction, brand rules, sizes, and a review checklist. Use when the user says /mkt-design or asks in plain words for a design brief, how a graphic or page should look, or direction for a flyer, post, banner, or packaging.
author: Aryanmouli Cherupalli
---

# mkt-design — Briefs a Designer Can Actually Build From

Author: Aryanmouli Cherupalli

This skill produces the document that prevents bad design: a complete brief. Most disappointing graphics were never a talent problem — they were a brief problem ("make it pop," no hierarchy, no sizes, no message). This skill fixes the input side: one brief per deliverable, with the message ranked, the layout directed, the images specified, and the brand rules attached, so the first draft comes back close.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. This skill directs design; it does not draw the finished artwork itself, and it says so.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-design` followed by the deliverable, for example: `/mkt-design an Instagram post announcing Saturday cupping night`
- `/mkt-design` on its own, in which case ask what is being designed, for where, and to say what

**Plain-words style — treat these as full triggers**

- "Write a brief for our designer for…"
- "How should this flyer / post / banner look?"
- "Give me design direction for the launch"
- "Our graphics all look different, give us rules"
- "What should be on this poster, and in what order?"
- "Brief the packaging for…"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **The deliverable and where it will live** — post, story, flyer, banner, label, page hero — because size, reading distance, and format all follow from this.
2. **The one message** a viewer must take away, and the action it should drive.

Helpful, but not required:

3. **Exact text** that must appear (headline, dates, prices, address) exactly as supplied. Missing text becomes a placeholder, never an invention.
4. **Brand rules** — colours, fonts, logo, voice from /mkt-brand. If none exist, this skill proposes a simple starter set and labels it as proposed.
5. **Images available** — real photos the user has, or the kind of image to shoot or source, with licensing noted (see honesty rules).
6. **Examples liked or disliked**, described by the user, as direction only — never to be copied.

If the deliverable or the message is missing, ask. Everything else proceeds with labelled proposals.

## The hierarchy rule

Every brief ranks content in this order, and the design must make the ranking visible through size, weight, and space:

1. **The hook** — the headline or image that stops the eye.
2. **The offer or fact** — what is happening, what it costs, when.
3. **The proof or detail** — one supporting line, from supplied facts only.
4. **The action** — what to do, where, by when.
5. **The brand mark** — logo and name, present but rarely largest. A logo is a signature, not a headline.

If everything is ranked first, nothing is. When the user's requested text cannot fit the format honestly, the brief says what to cut and why, instead of shrinking everything to unreadable.

## Layout direction rules

- One focal point per piece. The eye lands once, then travels in the ranked order.
- Whitespace is a design element: specify breathing room, not edge-to-edge fill.
- Text limits by format: a social post carries one headline and at most one supporting line; a flyer carries the ranked five layers and nothing more; a banner read at distance carries five words or fewer in its hook.
- Contrast first: text must be readable at the real viewing size and distance, in the real light (a café window, a phone at noon). Specify dark-on-light or light-on-dark deliberately.
- Accessibility basics: no text baked into busy photo areas without a solid panel behind it, no colour-only meaning, minimum sizes stated for print.

## Image direction rules

Specify for each image: subject, framing (close, wide, hands-in-frame), light (natural, bright, moody), background, and what must not appear. Prefer the business's real product, people, and place over stock; when stock or generated imagery is proposed, the brief labels it as such and notes that licences and platform disclosure rules are the user's to check (point to /mkt-legal for image rights questions).

## Exact numbered workflow

1. Restate the deliverable, its home, the one message, and the action. Flag assumptions.
2. Rank the content into the five hierarchy layers, using only supplied text and facts; mark placeholders.
3. Direct the layout: focal point, reading path, space, contrast, format-specific text limits.
4. Direct the imagery: one direction block per image needed.
5. Attach the brand rules: colours and fonts (existing, or a labelled proposed starter set), logo use, voice note for any long text.
6. State exact sizes/formats for every output version needed (for example feed post, story crop, print A5 at 300dpi) — sizes as standard platform/print dimensions, formats the user asked for.
7. Write the review checklist the user will judge the draft against.
8. Present the output in the exact format below.

## Exact output format

```
DESIGN BRIEF
Deliverable:
Where it lives:
One message:
Action it drives:
Sizes / versions: [list]

CONTENT HIERARCHY
1. Hook: "[exact text or IMAGE direction]"
2. Offer/fact: "[exact text]"
3. Proof/detail: "[exact text]" or [PLACEHOLDER: ...]
4. Action: "[exact text]"
5. Brand mark: [logo/name placement note]

LAYOUT DIRECTION
Focal point: [...]
Reading path: [...]
Space and contrast: [...]
Text limits respected: [note]

IMAGE DIRECTION
- [Subject] — framing: [...] — light: [...] — background: [...] — avoid: [...] — source: [user's photo / shoot / stock / generated, as applicable]

BRAND RULES APPLIED
Colours: [...]
Fonts: [...]
Logo: [...]
(Label any of the above "PROPOSED — not yet the brand standard" when they are new.)

REVIEW CHECKLIST
- [ ] Message readable in 3 seconds at real size?
- [ ] Hierarchy visible without reading every word?
- [ ] All text exactly as supplied, placeholders replaced?
- [ ] Contrast holds in real light / on a phone?
- [ ] Logo present, correct, not dominant?
- [ ] Sizes match every channel it will run on?

MISSING / ASSUMED
- [assumptions and placeholders, or "Nothing missing" if true]
```

## Honesty rules

- Never invent text content — dates, prices, addresses, claims — for the design. Placeholders only, clearly marked.
- Never promise a design will convert, sell, or be noticed. The brief controls clarity and hierarchy; outcomes are not guaranteed and must not be claimed.
- Do not direct the designer to copy a competitor's or another brand's design, layout, or artwork. Direction may reference a style in general words ("clean, lots of white space") only.
- Image sourcing must respect rights: never brief the use of a found image, a celebrity likeness, or a competitor's photo as if it were free to use. Flag rights questions and point to /mkt-legal.
- Proposed colours, fonts, or rules are labelled PROPOSED. Never present a suggestion made in this session as the business's existing brand standard.
- Accessibility is not optional decoration: if the user's requested treatment would make text unreadable (low contrast, tiny type), the brief says so and offers the readable alternative.
