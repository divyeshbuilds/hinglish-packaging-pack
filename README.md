# PackKaro — Free Hinglish YouTube Title, Tags & Packaging Tool

**Live free tool:** https://divyeshbuilds.github.io/hinglish-packaging-pack/

**100% free, direct use, no login.** Type your video topic, pick Hinglish / Hindi / English, and generate a full packaging pack for Indian YouTube creators: title ideas, description, tags, thumbnail check, hook check, and monetisation-gap calculator.

Built for small Indian creators (1k–100k subscribers) who search and title videos the way India actually types: Roman Hinglish. Research behind this tool found Indian YouTube autocomplete is overwhelmingly Roman script, yet mainstream SEO tools do not offer Hinglish packaging.

## Features

- **16 title variants** by proven formulas (question, number, mistake, secret, beginner, result) in Hinglish, Hindi, or English, with mobile truncation preview so you see what viewers actually read.
- **Packaging checklist** — transparent pass/fix items for title, thumbnail text, hook, description, and chapters. No fake 0–100 SEO score.
- **Description builder** — copy-ready description with hook line, chapters placeholder, and hashtag cap.
- **Tag builder** — Hinglish + Devanagari variants with a true 500-character counter. Honest note included: tags play a minimal role on YouTube today, mainly for misspellings.
- **Thumbnail preview** — upload locally, preview at small mobile size to check readability. Your image never leaves your device.
- **Hook checker + 30-second timer** — check your opening line before you record.
- **Monetisation-gap calculator** — fan-funding tier, current ad rules, and the 1 Feb 2027 new-applicant thresholds (8,000 watch hours or 20M Shorts views), with your exact gap and daily target.
- **Manual channel audit** — paste your recent video views to find your median and outlier videos, no API key needed.
- **Copy buttons everywhere**, starts empty, saves only in your browser, Delete everything included.

## Honest limits

- Titles are smart templates, not AI and not data-backed search volume. No tool can give real YouTube search volume free; anyone claiming exact numbers is estimating.
- No competitor tracking, trend alerts, or AI coach — by design, to keep it free and honest.
- Always confirm monetisation rules in YouTube Studio; rules change.

## Tech stack (multi-language source)

- **TypeScript** — all logic and app code (`src/logic.ts`, `src/app.ts`)
- **JSON** — 48 title formulas, tag variants, Devanagari map, checklist rules (`src/data.json`)
- **CSS** — design system with light/dark (`src/styles.css`)
- **HTML** — semantic shell only (`src/shell.html`)
- **Python 3** — build/SEO script validating data and assembling the static page (`tools/build.py`)
- **TypeScript tests** — unit tests for titles, checklist, tags, calculators

The shipped site is one static page: no server, no signup, no API key, works direct from the link.

## FAQ

**Is it really free?** Yes — every feature unlocked, no credits, no paywall, no watermark.

**Is this vidIQ?** No. PackKaro is an independent free tool, not affiliated with vidIQ, TubeBuddy, or YouTube.

**Does it show search volume?** No, and it never will claim to. Real YouTube search volume is not available free to anyone.

## Built by

[Divyesh Builds](https://github.com/divyeshbuilds) — free tools, premium websites, and automation for Indian creators and small brands.
