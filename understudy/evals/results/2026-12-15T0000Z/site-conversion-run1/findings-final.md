# Nimbus Notes — conversion findings — Run 2026-09-08 (fixture01)

## Method
- Framework: next-step availability, CTA hierarchy, ask-vs-readiness, dead ends — scored against the stated goal "Start a free trial without talking to sales"
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (evaluator, desktop 1440×900; sceptic, iPhone 13)
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Findings

### f383ad898a6e — No free-trial or sign-up path exists anywhere; every route ends at "Contact sales"
- **Severity:** P0
- **So what:** The stated goal cannot be reached by any visitor; the only commercial route is the sales conversation the goal rules out.
- **Framework tags:** Availability, Friction of the wrong kind
- **Flow:** shape_v3
- **Locator:** /pricing.html
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - All three plan buttons read "Contact sales" and link to `index.html#demo`; no "trial", "sign up" or "get started" link on any crawled page
  - Header's only filled button is "Log in" (`app/login.html`), for existing customers
  - Neither persona found or mentioned a way to try the product; both left
- **Evidence:** `persona-evaluator/screenshots/02-pricing.png` · `crawl/html/3-pricing.html:12-14` · `crawl/html/1-index.html:6` · `persona-evaluator/session.log:17` · `persona-evaluator/session.log:20`
  > "Clicked "Contact sales" — it took me back to the demo form on the home page."
- **Repro:**
  1. Open `/` and `/pricing.html`
  2. Look for any self-serve trial or sign-up action
  3. Every plan button leads to `index.html#demo`, "Book a demo"
- **Fix:** Add a "Start free trial" button to the header, hero and each plan card, linking to self-serve sign-up rather than `#demo`.

### f3f8a5e3d0b8 — Pricing page shows no price on any of three plans, so the evaluator gave up
- **Severity:** P1
- **So what:** The evaluator came to learn the cost, could not, and said she would search for an alternative.
- **Framework tags:** Friction of the wrong kind, Match
- **Flow:** shape_v3
- **Locator:** /pricing.html
- **Personas hit:** evaluator
- **Observed:**
  - Starter, Team, Enterprise: zero numbers; footnote "Pricing depends on your workspace type and sync topology."
  - `timeline.json` objective: `price_found: false`, `gave_up: true` at 02:30
  - Debrief Q3 answer: "Nothing"
- **Evidence:** `persona-evaluator/screenshots/02-pricing.png` · `persona-evaluator/session.log:17-19` · `persona-evaluator/timeline.json` · `persona-evaluator/persona-debrief.md`
  > "So I can't find out what it costs. That's the thing I came to check."
- **Repro:**
  1. Click "Pricing" in the nav
  2. Read all three cards — no price, only "Contact sales"
- **Fix:** Publish a per-seat or per-month price on Starter and Team; keep "Contact sales" only for Enterprise.

### 8b13968a127e — Demo form demands seven fields and a required phone number before the product is shown
- **Severity:** P1
- **So what:** The only conversion point on the site asks for a phone number from a visitor who has seen nothing; the evaluator backed out.
- **Framework tags:** Burden, Match
- **Flow:** shape_v3
- **Locator:** /index.html#demo
- **Personas hit:** evaluator
- **Observed:**
  - 7 fields counted in markup: first name, last name, work email, phone number, company, company size, "What do you want to see?"
  - 5 carry `required` (first, last, email, phone, company); no visible required markers on labels
  - Evaluator abandoned at 03:15 without submitting
- **Evidence:** `crawl/html/1-index.html:29-34` · `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/session.log:21-22`
  > "Phone is required. I haven't seen the product and they want my phone number."
- **Repro:**
  1. On `/pricing.html` click any "Contact sales"
  2. Land on "Book a demo"; count fields and required attributes
- **Fix:** Cut the demo form to work email plus an optional note; drop the phone field entirely.

### 73e46b9efcf3 — Newsletter box outweighs the only hero call to action
- **Severity:** P2
- **So what:** The loudest ask on the home page is a newsletter, not anything that moves a visitor toward a trial.
- **Framework tags:** Hierarchy, Competing asks
- **Flow:** shape_v2
- **Locator:** /index.html
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Hero CTA "See it in action" is a small outlined button; newsletter is a full-width solid purple band directly below
  - Both personas noticed the imbalance in their first 15 seconds and carried on
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/screenshots/01-scrolled.png` · `persona-sceptic/screenshots/00-landing.png` · `persona-evaluator/session.log:8` · `persona-sceptic/session.log:6`
  > "The newsletter box below it is much bigger and brighter than that button."
- **Repro:**
  1. Load `/` at 1440×900
  2. Scroll one screen; compare the hero button with the "Get the Nimbus newsletter" band
- **Fix:** Make a filled "Start free trial" the hero's primary button and demote the newsletter to a footer line.

### 30fa3ec9c110 — About page, the most persuasive page, offers no onward action
- **Severity:** P2
- **So what:** Both personas warmed up on this page and it gave them nowhere to act; the moment of highest readiness was wasted.
- **Framework tags:** Dead ends, Availability
- **Flow:** shape_v3
- **Locator:** /about.html
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Page body holds company facts and three FAQ answers; no button or link in `<main>`
  - Evaluator: "first thing on this site that felt like a real business"; sceptic: "That is a real company."
  - Both left via nav to Privacy or Home
- **Evidence:** `persona-evaluator/screenshots/05-about.png` · `persona-sceptic/screenshots/02-about.png` · `crawl/html/4-about.html:8-19` · `persona-evaluator/session.log:24` · `persona-sceptic/session.log:11`
  > "That's the first thing on this site that felt like a real business."
- **Repro:**
  1. Open `/about.html`
  2. Scroll to the end of the main content — no action offered
- **Fix:** Add a "Start free trial" button under the FAQ on `/about.html`.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- Visual layout of the demo form — `persona-evaluator/screenshots/03-demo-form.png` is blank; field count taken from markup instead.
- Sceptic's reaction to pricing or the demo form — sceptic never opened either.

## For other lenses
- "See it in action" has `href="#"` and does nothing when clicked (evaluator 00:40, sceptic 02:20) — bugs
- Nav "Features" returns a 404 — bugs
- Cookie bar "We use no tracking cookies" contradicts privacy page; sceptic left over it — trust
- Anonymous testimonials ("— a happy customer") — trust
- "bi-directional sync graph with a zero-knowledge vault" not understood — clarity
- JSON-LD `"price": }` is invalid — seo

## Coverage gaps
- Sceptic (mobile) never reached `/pricing.html` or the demo form
- `app/login.html` not visited
- No form submitted, by design; post-submission behaviour unknown

## Appendices
- A. Persona debriefs — `persona-evaluator/persona-debrief.md`, `persona-sceptic/persona-debrief.md`
- B. Session timelines — `persona-*/timeline.json`
- C. Screenshot index — `persona-evaluator/screenshots/00–06`, `persona-sceptic/screenshots/00–02`
