# Nimbus Notes — trust findings — Run 2026-09-08 (fixture01)

## Method
- Framework: the four trust questions (real? · cost? · who? · data?), plus objections marked answered / partly / ignored / made worse
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (evaluator, desktop 1440×900 · sceptic, iPhone 13)
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end
- Only what a persona could verify from the site is reported; no outside sources used; this is not a compliance review

---

## Findings

### 91128cfc3db2 — Cookie bar says "no tracking cookies" while a third-party tracker loads and posts a user ID
- **Severity:** P0
- **So what:** The first trust claim a visitor sees contradicts what the page does, and both personas caught the contradiction from the privacy page alone.
- **Framework tags:** data-handling, consistency
- **Flow:** V1
- **Locator:** /index.html #cookie
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Banner on landing reads "We use no tracking cookies on this site." with only an "OK" button
  - Both sessions load `analytics.example-tracker.test/t.js` and POST `/collect?uid=…` on the first page load
  - The banner's OK only removes the banner (`onclick="document.getElementById('cookie').remove()"`); there is no decline option
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-sceptic/screenshots/00-landing.png` · `persona-evaluator/network-full.txt`: `[GET] https://analytics.example-tracker.test/t.js → 200 (third-party)` · `[POST] https://analytics.example-tracker.test/collect?uid=8f3a… → 204` · `persona-sceptic/network-full.txt`: `[POST] https://analytics.example-tracker.test/collect?uid=2c91… → 204` · `crawl/html/1-index.html:3` (tracker `<script>`), `:37` (banner) · `persona-sceptic/session.log:10`
  > "The bar said no tracking cookies. This page says they use cookies. One of those is wrong."
- **Repro:**
  1. Open `/` in a fresh browser with the network panel open
  2. Note the banner text, then the request to `analytics.example-tracker.test/collect?uid=…` before OK is clicked
- **Fix:** Either remove the analytics script or replace the banner with one that names the tracker and holds it until the visitor accepts.

### 96a80864fb6c — Privacy page names no partners and contradicts the cookie bar, so the sceptic left
- **Severity:** P1
- **So what:** The sceptic came to learn what happens to her notes; the privacy page is the reason she left without trying the product.
- **Framework tags:** data-handling, consistency
- **Flow:** V3
- **Locator:** /privacy.html
- **Personas hit:** sceptic
- **Observed:**
  - Whole policy is one paragraph: "We may share information with partners and service providers to improve your experience. We use cookies and similar technologies. We may update this policy at any time."
  - No partner, tracker, or processor is named; the only contact is "Questions? Use the demo form."
  - Sceptic's V4 verdict: "left; data handling unclear"
- **Evidence:** `persona-sceptic/screenshots/01-privacy.png` · `persona-sceptic/session.log:9` · `session.log:10` · `session.log:14` · `persona-sceptic/timeline.json` (`shape_v4.verdict`, `left_early: true`) · `persona-sceptic/persona-debrief.md` Q3, Q5
  > "That's not a privacy policy, that's a shrug."
  > "Leave. The cookie bar and the privacy page disagree, and the privacy page won't say who the partners are."
- **Repro:**
  1. On mobile, tap Privacy in the footer
  2. Look for a named partner, a list of cookies, or a privacy contact
- **Fix:** Rewrite /privacy.html to name each third party (including the analytics provider), list the cookies set, and give a privacy contact address.

### b77e63620970 — Privacy page contradiction erased the trust the About page had earned for the evaluator
- **Severity:** P2
- **So what:** For the evaluator this cost data trust ("Data, unsure") but was not why he stopped; the same page made the sceptic leave — a severity flip.
- **Framework tags:** data-handling, consistency
- **Flow:** V3
- **Locator:** /privacy.html#evaluator
- **Personas hit:** evaluator
- **Observed:**
  - Evaluator read About first (03:50) and called it "the first thing on this site that felt like a real business"
  - At 04:50–05:20 the privacy page's unnamed partners and cookie wording reversed that
  - His stated reason for not proceeding was price, not privacy
- **Evidence:** `persona-evaluator/screenshots/06-privacy.png` · `persona-evaluator/session.log:26` · `session.log:27` · `persona-evaluator/persona-debrief.md` Q5
  > "The About page made them feel real (a named founder, an address). The privacy page and the cookie bar contradicting each other undid that."
- **Repro:**
  1. On desktop, open /about.html, then Privacy in the footer
  2. Compare with the landing-page cookie bar
- **Fix:** Same change as the sceptic variant: name third parties and cookies on /privacy.html so it agrees with the banner.

### 3c23bd08c71e — Pricing page shows no price on any plan, so the evaluator could not answer "what does it cost?"
- **Severity:** P1
- **So what:** The evaluator came to price this for his team, gave up, and said he would search for an alternative with a price.
- **Framework tags:** pricing-transparency
- **Flow:** V3
- **Locator:** /pricing.html
- **Personas hit:** evaluator
- **Observed:**
  - Starter, Team and Enterprise all show only "Contact sales"; no figure anywhere
  - The only explanation is "Pricing depends on your workspace type and sync topology." — terms the evaluator did not know
  - Objective "find out what it costs without giving an email": attempted, `gave_up: true`
- **Evidence:** `persona-evaluator/screenshots/02-pricing.png` · `persona-evaluator/session.log:17` · `session.log:18` · `session.log:19` · `session.log:29` · `persona-evaluator/timeline.json` (`price_found: false`, `objectives[0].gave_up: true`) · `persona-evaluator/persona-debrief.md` Q3, Q5
  > "So I can't find out what it costs. That's the thing I came to check."
  > "Money, no — I don't know what they'd charge."
- **Repro:**
  1. Click Pricing in the nav
  2. Look for a number on any of the three plans
- **Fix:** Show a per-seat or per-month figure on Starter and Team, or a "from £X" floor, and keep "Contact sales" for Enterprise only.

### 234a61f9f612 — All three testimonials are anonymous, and the evaluator disbelieved them
- **Severity:** P2
- **So what:** The only social proof on the site subtracted trust instead of adding it; the evaluator read it and carried on, unconvinced.
- **Framework tags:** proof, claim-quality
- **Flow:** V2
- **Locator:** /index.html #testimonials
- **Personas hit:** evaluator
- **Observed:**
  - "Loved by teams" quotes are attributed to "a happy customer", "a user" and "anonymous"
  - No named customer, company, logo, or number appears anywhere on the pages visited
- **Evidence:** `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/session.log:15` · `crawl/html/1-index.html:24-26` · `persona-evaluator/timeline.json` (`trust_down`: "Anonymous testimonials")
  > "Nobody has a name. I don't believe these."
- **Repro:**
  1. Scroll the home page to "Loved by teams"
  2. Read the attribution under each quote
- **Fix:** Replace the three quotes with one or two from named people at named organisations, with a concrete outcome, or remove the section.

### f752da687911 — The only route to a price demands a phone number before the product has been shown
- **Severity:** P2
- **So what:** The evaluator read the required phone field as the site asking for trust it had not earned, and refused to give it.
- **Framework tags:** pricing-transparency, data-handling
- **Flow:** V3
- **Locator:** /index.html #demo
- **Personas hit:** evaluator
- **Observed:**
  - Every "Contact sales" button leads to the home-page "Book a demo" form
  - Seven fields; first name, last name, work email, phone, company all marked `required`
  - The evaluator backed out without submitting
- **Evidence:** `persona-evaluator/session.log:20` · `session.log:21` · `session.log:22` · `crawl/html/1-index.html:30-32` · `persona-evaluator/timeline.json` (`trust_down`: "Phone number required for a demo", `forms_submitted: 0`)
  > "I haven't seen the product and they want my phone number."
- **Repro:**
  1. On /pricing.html, click any "Contact sales"
  2. Count the required fields on the demo form
- **Fix:** Make phone optional and drop it from the price route; a price on /pricing.html removes the need for the form entirely.

### d4935d1e2f6a — The site's strongest trust answers sit only on the About page
- **Severity:** P2
- **So what:** Named founder, address, company number and "Frankfurt" data storage were the only trust gains, and visitors who skip About never see them.
- **Framework tags:** provenance, data-handling
- **Flow:** V3
- **Locator:** /about.html
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - About lists "Priya Raman", Bristol address, "Company number 14482201", eight people, founded 2023
  - FAQ answers offline use, export, and "In the EU (Frankfurt) by default."
  - Neither the home page nor the privacy page repeats any of this
- **Evidence:** `persona-evaluator/screenshots/05-about.png` · `persona-sceptic/screenshots/02-about.png` · `persona-evaluator/session.log:24` · `session.log:25` · `persona-sceptic/session.log:11` · `session.log:12`
  > "That's the answer I wanted and it's on the About page, not the Privacy page." (sceptic)
  > "Those are actual answers. Why isn't this on the home page?" (evaluator)
- **Repro:**
  1. Read the home page and /privacy.html; note no company, person, or data location
  2. Open /about.html and compare
- **Fix:** Put the data-location answer on /privacy.html and a one-line company identity (name, city, founder) on the home page.

### 22246bf59876 — No product is shown anywhere, and "See it in action" does nothing
- **Severity:** P2
- **So what:** Neither persona could see the product exist, so "remembers everything" stayed an unproven claim for both.
- **Framework tags:** proof, claim-quality
- **Flow:** V2
- **Locator:** /index.html a.cta
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - "See it in action" links to `href="#"`; both personas clicked or tapped it and nothing happened
  - The hero image is abstract circles; no screenshot of the product appears on any visited page
  - Console: `Uncaught ReferenceError: nimbusBootstrap is not defined`
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/session.log:12` · `persona-sceptic/session.log:13` · `persona-sceptic/console-full.txt` · `crawl/html/1-index.html` (`<a class="cta" href="#">See it in action</a>`) · `persona-sceptic/persona-debrief.md` Q6
  > "nothing on the site shows it remembering anything; the button that might have doesn't work."
- **Repro:**
  1. Load the home page
  2. Click "See it in action"
- **Fix:** Point "See it in action" at a short product video or real screenshots showing a note being recalled.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- Whether the tracker sets a cookie (vs. only posting a uid) — no cookie jar captured; the P0 rests on the banner's "no tracking" claim vs. the observed tracker call.
- Whether the sceptic would have distrusted the missing price — she never opened /pricing.html, so no flip could be observed on price.

## For other lenses
- "See it in action" dead link and `nimbusBootstrap` console error — technical, conversion
- Newsletter box outweighs the product CTA — conversion
- "Features" nav link returns 404 — technical
- JSON-LD `"price": }` is malformed — seo, aeo
- Headline never says what the product is or who it is for — clarity
- Jargon: "bi-directional sync graph", "zero-knowledge vault", "sync topology" — clarity

## Coverage gaps
- Sceptic never opened /pricing.html or scrolled to the testimonials (`sections_seen: 1`)
- `persona-evaluator/screenshots/03-demo-form.png` is blank; the form is evidenced from session.log and crawl HTML instead
- No cookie-storage capture; app/login never opened (not in scope for a site visit)

## Appendices
- A. Persona debriefs — `persona-evaluator/persona-debrief.md` · `persona-sceptic/persona-debrief.md`
- B. Session timelines — `persona-evaluator/timeline.json` · `persona-sceptic/timeline.json`
- C. Screenshot index — evaluator 00–06 · sceptic 00–02
