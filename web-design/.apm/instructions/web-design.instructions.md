---
description: Visual design and content rules for web pages (avoid the AI-generated look)
---

# Web design (base)

Kept deliberately short: a benchmark of 1,100 AI-built pages found that plain rules beat
long design files and borrowed style guides, which made every page look the same.

## Let the layout do the explaining
Avoid unnecessary secondary labels and descriptions: no eyebrow text above every section
title, no subtitle restating the title, no caption on what is already obvious.
*Why:* it was the single most effective rule in the benchmark (−32% AI-look signals on
Claude Code); stacked labels are what make a page read as generated.

## Never invent content
Never invent testimonials, logos, user counts, statistics or quotes. Every number on a page
must be true and checkable; if the real number isn't known, leave it out and ask.
*Why:* made-up numbers are both a trust problem and a tell.

## Don't stack the usual patterns
Each of these is fine on its own; a page that combines several reads as AI-made. Use at most
one per page, and only as a deliberate choice:
- a small pill or badge above the hero headline;
- a row of big stats;
- a headline mixing two fonts or styles (e.g. light + bold gradient text);
- gradient, glow or blurred-blob backgrounds, glassmorphism;
- a purple/indigo accent by default;
- dark mode always on, with gray body text;
- a centered hero with two buttons, numbered "how it works" steps, a FAQ accordion,
  emoji in navigation, a colored accent stripe on cards.

*Why:* these are the 14 patterns Design Slop Cop detects; they are the defaults models
fall back to when a brief says nothing about design.

## The project's own identity, not a borrowed one
Derive palette, type and imagery from the project's content (its photos, its subject).
If the project has a `DESIGN.md`, follow it; never copy another product's design file.
*Why:* borrowed design files made every page in the benchmark converge on one look.

## Check before calling a page done
Run Design Slop Cop (pinned to a reviewed commit) against the running page and aim for
the "Low slop" tier:

```bash
npx github:AdrianKrebs/design-slop-cop#e2fab6ce71ac5aef06663205d245a5b7ed96da75 http://localhost:4200/
```

It drives a headless Chromium (Playwright downloads it on first run) and reports which
patterns it found. Report the result; don't hide a flagged pattern without saying so.
*Why:* a deterministic check catches what a model reviewing its own page won't.
