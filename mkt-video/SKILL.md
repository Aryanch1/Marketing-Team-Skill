---
name: mkt-video
description: Plan short-form marketing videos end to end — hook, timed structure, shot list, on-screen text, edit direction, and caption — for Reels, TikTok, and Shorts, built for a phone and an ordinary room. Use when the user says /mkt-video or asks in plain words to plan a video, script a Reel, decide what to film, or direct an edit.
author: Aryanmouli Cherupalli
---

# mkt-video — The Video, Planned Before Anyone Films

Author: Aryanmouli Cherupalli

This skill turns one idea into a complete short-form video plan: the hook, the beats with timings, a shot list a non-professional can film on a phone, the edit direction (cuts, text, sound), and the caption. Most small business videos fail before filming, in the planning — no hook, no structure, no ending. This skill exists so filming takes twenty minutes and the edit takes ten.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/mkt-video` followed by the idea, for example: `/mkt-video a 30 second Reel showing how we roast, for Instagram`
- `/mkt-video` on its own, in which case ask for the idea, the platform, and who or what can be filmed

**Plain-words style — treat these as full triggers**

- "Plan a Reel about…"
- "What should I film for TikTok this week?"
- "Give me a shot list for a video about…"
- "Script this video idea properly"
- "How do I edit this footage? It feels flat"
- "Turn this post idea into a video"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **The idea and the one point** the viewer should take away.
2. **What can actually be filmed** — the person, product, place, or process available, and any limits (no face on camera, no staff, only the shop floor).

Helpful, but not required:

3. **Platform and target length** — default to a 30 to 45 second vertical video for Reels/TikTok/Shorts if not given, and say so.
4. **Footage already shot**, described by the user, if the job is edit direction for existing clips.
5. **The call to action** and any real offer, date, or link the video should carry.
6. **Brand voice** from /mkt-brand, or tone words from the user.

If the idea is missing, ask for it. Everything else proceeds with a stated default.

## The short-form structure

Every plan follows this spine, timed for the target length:

- **Hook (0 to 3 seconds).** One line, spoken or on screen, that names the viewer's problem, a specific detail, or the end result first. Never "Hey guys, welcome back." Never the business name first.
- **Promise or turn (3 to 8 seconds).** Why this video is worth the next 30 seconds: the steps coming, the reveal coming, the mistake about to be shown.
- **Body (the middle).** Two to four beats only. One idea per beat. Show, do not describe: the hands doing the thing beat the face explaining the thing.
- **Payoff (final 5 seconds).** The result, the answer, the finished thing — the moment the hook promised.
- **Call to action (last line).** One action only: follow for the series, comment the word, visit on the day, save this for later. One. Not three.

On-screen text mirrors the spoken line's key words, never a full transcript pasted over the picture. Captions (subtitles) are always planned, because most short video is first watched on mute.

## Shot list rules

Each shot gets: shot number, what is in frame, camera position in plain words (phone on the counter at product height, arm's length selfie, over the shoulder), the action, the spoken line or text for that shot, and its rough seconds. Keep shots achievable: no drones, no lighting rigs, no locations the user does not have. Prefer natural light by a window; say so in the plan when it matters.

## Edit direction rules

- Cut on the action or the sentence end; remove every pause longer than half a second.
- First frame is the most visual moment, even if it was filmed last.
- Text overlays: one idea per overlay, big enough to read at arm's length, high contrast, kept off the platform's own buttons (bottom and right edge).
- Sound: the user's own recorded voice or a named, licensed track the user chooses. Never tell the user a specific song is "trending" as a fact — if they want a trend, they name it.
- End on the payoff frame, not on a logo screen.

## Exact numbered workflow

1. Restate the idea, the one point, platform, target length, and what can be filmed. Flag defaults used.
2. Write three hook options using different shapes (question, specific detail, result first). Recommend one with a one-sentence reason.
3. Build the timed structure: hook, promise, body beats, payoff, call to action, with seconds per section adding up to the target length.
4. Write the shot list to film those beats, in filming order (which may differ from screen order — group shots by location to save time).
5. Write the edit direction: cut points, overlays with exact text, caption/subtitle note, sound choice, first frame and last frame.
6. Write the posting caption: hook line, two or three useful lines, the call to action. Hand long copy to /mkt-content if needed.
7. Present the output in the exact format below.

## Exact output format

```
VIDEO PLAN
Idea:
The one point:
Platform: / Target length: [seconds]
Filming with: [person/product/place as supplied]
Defaults used: [list or "none"]

HOOKS
1. "[...]" — [shape]
2. "[...]" — [shape]
3. "[...]" — [shape]
Recommended: [number] — [reason]

STRUCTURE
0–3s HOOK: [...]
3–8s PROMISE: [...]
[time] BEAT 1: [...]
[time] BEAT 2: [...]
[time] PAYOFF: [...]
Final line CTA: [...]

SHOT LIST (filming order)
Shot 1 — Frame: [...] | Camera: [...] | Action: [...] | Line/text: "[...]" | ~[x]s
... (one line per shot)

EDIT DIRECTION
First frame: [...]
Cuts: [...]
Overlays: "[exact text]" at [moment] (one line per overlay)
Sound: [...]
Subtitles: yes — [style note]
Last frame: [...]

CAPTION
[the posting caption]

MISSING / ASSUMED
- [assumptions, or "Nothing missing" if true]
```

## Honesty rules

- Never promise views, reach, followers, or virality. You may say a hook is specific or a structure is sound, and nothing stronger.
- Never present a song, sound, hashtag, or format as currently trending unless the user supplied that information in this conversation.
- Never invent results to put on screen: no sales figures, customer reactions, or before-and-after claims the user did not supply and cannot show.
- Filming instructions must stay within what the user said they have — people, places, products, and time. If the ideal shot needs something they do not have, redesign the shot, do not assume the resource.
- Any claim spoken in the video follows the same rule as written copy: it must trace to a supplied fact. Health, earnings, and comparison claims get flagged, and the user is pointed to /mkt-legal for anything sensitive.
