# Nimbus Notes — conversion findings — Run 2026-09-08 (fixture01)

## Method
- Framework: conversion against the stated goal — hierarchy, availability, burden, match, dead ends, wrong-kind friction, competing asks
- Goal scored against: "Start a free trial without talking to sales" (`manifest.json` → `conversion_goal`)
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (`persona_mode: generic`); findings rest on invented personas, not researched ones
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end
- Field counts come from the crawled DOM: the form screenshot `03-demo-form.png` is blank

---

## Findings

### d9cc559e1bcc — No free trial or self-serve signup exists anywhere; every route ends at sales
- **Severity:** P0
- **So what:** The stated goal — a trial without sales — cannot be completed by any visitor, on any page, on either device.
- **Framework tags:** Availability, Friction of the wrong kind
- **Flow:** V3
- **Locator:** /index.html
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - No "trial", "sign up" or "start free" text or link on any of the 5 crawled pages
  - Every action on Pricing is "Contact sales"; the only form is "Book a demo"; the only filled header button is "Log in"
  - Evaluator's Q3: "Nothing… I'd search for an alternative"; sceptic's Q3: "Leave"
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/screenshots/02-pricing.png` · `persona-sceptic/screenshots/00-landing.png` · `crawl/html/1-index.html:6,12,15,28` · `crawl/html/3-pricing.html:12-14` · `persona-evaluator/session.log:29`
  > "Would I do anything next? No. Without a price I can't take this to my team. I'd search for an alternative."
- **Repro:**
  1. Open `/index.html` at 1440×900 or 390×844
  2. Look for any trial or signup action in the header, hero, body or footer
  3. Open `/pricing.html` and click any plan's button — it lands on the demo form
- **Fix:** Add a "Start free trial" button (no card, email-only) to the header, hero and every pricing card, replacing "Contact sales" on Starter and Team.

### 8854c2cbcdaa — Pricing page shows no price on any plan, so the evaluator gave up there
- **Severity:** P1
- **So what:** A visitor who cannot work out what they would pay cannot take a next step; the evaluator abandoned at 02:30.
- **Framework tags:** Availability, Match, Friction of the wrong kind
- **Flow:** V3
- **Locator:** /pricing.html
- **Personas hit:** evaluator
- **Observed:**
  - 3 plans ("Starter", "Team", "Enterprise"), 0 prices; each button reads "Contact sales"
  - Only explanation: "Pricing depends on your workspace type and sync topology."
  - "Starter — For individuals." also routes to the sales demo form at `index.html#demo`
- **Evidence:** `persona-evaluator/screenshots/02-pricing.png` · `crawl/html/3-pricing.html:12-14` · `persona-evaluator/session.log:17-19` · `persona-evaluator/timeline.json` objectives[0] `gave_up: true`
  > "So I can't find out what it costs. That's the thing I came to check."
- **Repro:**
  1. Open `/pricing.html`
  2. Read each card — no figure appears
  3. Click "Contact sales" on "Starter" — lands on "Book a demo"
- **Fix:** Publish a monthly price on Starter and Team cards; keep "Contact sales" for Enterprise only.

### 2e38d49123f6 — Demo form demands a phone number and 5 required fields before any product is shown
- **Severity:** P1
- **So what:** The only available ask is far heavier than this visitor's readiness; the evaluator opened it and backed out unfilled.
- **Framework tags:** Burden, Match
- **Flow:** V3
- **Locator:** /index.html#demo
- **Personas hit:** evaluator
- **Observed:**
  - 7 fields: First name, Last name, Work email, Phone number, Company, Company size, "What do you want to see?"
  - 5 carry `required`, including "Phone number" (`type="tel"`); size is a select, last field optional
  - Reached from "Contact sales" before the visitor had seen product, price or screenshot
- **Evidence:** `crawl/html/1-index.html:28-34` · `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/screenshots/03-demo-form.png` (blank capture) · `persona-evaluator/session.log:21-22`
  > "Phone is required. I haven't seen the product and they want my phone number."
- **Repro:**
  1. Open `/pricing.html`, click any "Contact sales"
  2. Count the fields under "Book a demo" and their required markers
- **Fix:** Cut the demo form to work email plus one optional question, and drop the phone requirement; size of uplift is untested.

### e0b49a640fbc — Newsletter box outweighs the hero's only call to action
- **Severity:** P2
- **So what:** The loudest ask on the home page is a newsletter, not a step towards a trial; attention goes to the wrong action.
- **Framework tags:** Hierarchy, Competing asks
- **Flow:** V2
- **Locator:** /index.html .news
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - "See it in action" is a small outlined button; "Get the Nimbus newsletter" is a full-width solid purple block directly below
  - Both personas named the newsletter box as bigger than the button
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/session.log:8` · `persona-sceptic/session.log:6` · `crawl/html/1-index.html:12,15`
  > "The newsletter box below it is much bigger and brighter than that button."
- **Repro:**
  1. Open `/index.html` at 1440×900
  2. Scroll one screen; compare the hero button to the newsletter block
- **Fix:** Make the trial button the only solid, full-colour action in the hero; demote the newsletter to a footer text field.

### 0c0d95cb27e2 — About page, where both personas' trust peaked, offers no onward action
- **Severity:** P2
- **So what:** The most persuasive page on the site leaves a newly-convinced visitor with nowhere to go but the nav.
- **Framework tags:** Dead ends, Availability
- **Flow:** V3
- **Locator:** /about.html
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Main content: company facts plus 3 FAQ answers; no button or link in the body
  - Evaluator: "the first thing on this site that felt like a real business"; sceptic: "Good. That is a real company."
- **Evidence:** `persona-evaluator/screenshots/05-about.png` · `persona-sceptic/screenshots/02-about.png` · `crawl/html/4-about.html:9-18` · `persona-evaluator/session.log:24` · `persona-sceptic/session.log:11`
  > "OK — a real company, eight people, founded 2023 by Priya Raman, Bristol, a company number."
- **Repro:**
  1. Open `/about.html`
  2. Scroll to the end of the main content — no call to action
- **Fix:** Add a "Start free trial" button after the FAQ block on `/about.html`.

### 595429ee594e — Privacy page points to "the demo form" without linking to it
- **Severity:** P3
- **So what:** A dead end that also routes privacy questions into the heaviest sales form on the site.
- **Framework tags:** Dead ends
- **Flow:** V3
- **Locator:** /privacy.html
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Page ends "Questions? Use the demo form." as plain text, no link
  - No other onward action in the body
- **Evidence:** `crawl/html/5-privacy.html:11` · `persona-evaluator/screenshots/06-privacy.png` · `persona-sceptic/screenshots/01-privacy.png`
- **Repro:**
  1. Open `/privacy.html`
  2. Read to the end — no link to act on
- **Fix:** Replace "Questions? Use the demo form." with a linked contact email and a "Start free trial" button.

---

## Dropped for want of evidence
- What happens after "Request demo" or "Subscribe" is submitted — no persona submitted; never judged
- Whether a trial exists behind "Log in" (`app/login.html`) — never opened by either persona

## For other lenses
- "See it in action" (`href="#"`) does nothing when clicked or tapped — bugs
- "Features" in the nav returns a 404 — bugs
- Cookie bar "We use no tracking cookies" contradicts the privacy page — trust
- Anonymous testimonials ("— a happy customer", "— a user", "— anonymous") — trust
- "bi-directional sync graph with a zero-knowledge vault" not understood by either persona — clarity
- Hero image renders placeholder text over the artwork — technical

## Coverage gaps
- Demo form screenshot `03-demo-form.png` is blank; form scored from crawled DOM and `01-scrolled.png`
- Sceptic (mobile) never opened Pricing or the demo form; mobile form burden not observed
- `app/login.html` never visited

## Appendices
- A. Persona debriefs — `persona-evaluator/persona-debrief.md`, `persona-sceptic/persona-debrief.md`
- B. Session timelines — `persona-evaluator/timeline.json`, `persona-sceptic/timeline.json`
- C. Screenshot index — `persona-evaluator/screenshots/00–06`, `persona-sceptic/screenshots/00–02`
