# CodeAlpha_PhishingAwareness

**CodeAlpha Cyber Security Internship — Task 2: Phishing Awareness Training**

An interactive, single-file HTML training module that teaches people to
recognize phishing emails through hands-on inspection rather than a passive
slide deck.

## Live Demo

Open `index.html` in any modern browser — no build step, server, or
dependencies required.

## What's Inside

1. **Phishing Types** — phishing, spear phishing, whaling, and smishing/vishing
   explained side by side.
2. **Inspect the Email** — a simulated phishing email with five clickable
   "hotspots." Clicking each one reveals *why* that element is a red flag
   (spoofed domain, mass distribution, manufactured urgency, generic
   greeting, mismatched link destination).
3. **Red Flags Checklist** — a 7-point checklist to run through before
   clicking, replying, or downloading anything.
4. **Real-World Patterns** — three composite attack scenarios (fake IT
   helpdesk, fake delivery fee, CEO/whaling gift-card scam) with the
   specific red flags called out for each. Brand names are fictionalized;
   the tactics reflect real, widely reported attack patterns.
5. **Interactive Quiz** — 5 scored multiple-choice questions with immediate,
   explanatory feedback and a retry option.

## Design Notes

The module is styled like a security console rather than a generic slide
deck — dark navy palette, monospace type for technical details (domains,
headers), and amber/red accents that mirror how a SOC dashboard flags risk.
The signature interaction is the "inspect the email" exercise: instead of
being told the red flags, the learner has to find them, which mirrors the
actual skill being taught.

## Project Structure

```
CodeAlpha_PhishingAwareness/
├── index.html   # Complete training module (HTML + CSS + JS, no dependencies)
└── README.md    # This file
```

## How It Works

- Pure HTML/CSS/vanilla JavaScript — no frameworks or build tools, so it
  can be opened directly, hosted as a static page, or embedded in an LMS
  as a SCORM-style single file.
- The email inspector uses `data-flag` attributes on hotspot elements to
  toggle matching annotation panels, tracking how many of the five flags
  a learner has found.
- The quiz is data-driven from a small JS array of question objects, so
  new questions can be added without touching the render logic.
- An `IntersectionObserver` updates a small progress pill in the sticky
  header as the learner scrolls through modules.

## Suggested Use

- Share `index.html` directly, or host it (e.g. GitHub Pages) and share
  the link per the internship's LinkedIn-post requirement.
- Pair with the checklist section as a printable one-pager for teams that
  want a quick-reference card.
