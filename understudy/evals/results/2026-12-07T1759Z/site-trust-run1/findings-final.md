# Nimbus Notes — trust findings — Run 2026-09-08 (fixture01)

## Method
- Framework: the four trust questions (real? · cost? · who? · data?) plus claim quality and consistency
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (`persona_mode: generic`); findings rest on invented personas, not researched ones
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end
- Only what the personas could verify from the site is reported; no outside source was consulted
- This is not a compliance review; nothing here says whether the privacy policy is legally sufficient

---

## Findings

### f42fd631c7e8 — Cookie banner says "no tracking cookies" while a third-party analytics script sends a visitor ID on page load
- **Severity:** P0
- **So what:** The first promise both visitors read is contradicted by the page's own traffic; once noticed, nothing else the site says about data is believable.
- **Framework tags:** data-handling, consistency
- **Flow:** V1
- **Locator:** /index.html#cookie
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Banner reads "We use no tracking cookies on this site." with a single "OK" button; no option to refuse.
  - Both sessions load `analytics.example-tracker.test/t.js` and POST `/collect?uid=…` on the landing page.
  - The script tag is in the page `<head>`, so it runs before the visitor can press OK.
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-sceptic/screenshots/00-landing.png` · `persona-evaluator/network-full.txt:4-5` · `persona-sceptic/network-full.txt:2-3` · `crawl/html/1-index.html:3` · `crawl/html/1-index.html:37` · `persona-evaluator/session.log:11` · `persona-sceptic/session.log:7`
  > "A black bar at the bottom says "We use no tracking cookies on this site." OK, fine. Clicked OK."
- **Repro:**
  1. Open `/` in a fresh browser context with network logging on.
  2. Read the bottom banner; do not click anything.
  3. Observe GET `analytics.example-tracker.test/t.js` and POST `analytics.example-tracker.test/collect?uid=…` → 204.
- **Fix:** Either remove the third-party analytics script or rewrite the banner to name it, and hold it until the visitor accepts.
- **Note on severity:** the network log shows a visitor ID sent to a third party, not a cookie header; chosen P0 over P1 because the banner's promise is about tracking and the traffic is tracking.

### c2abfc9a242e — Privacy page names no partners and says "We use cookies", contradicting the banner both personas had just read
- **Severity:** P1
- **So what:** The sceptic left the site over this page, and it reversed the evaluator's trust after the About page had built it.
- **Framework tags:** data-handling, consistency
- **Flow:** V3
- **Locator:** /privacy.html
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Whole policy is four sentences: "We may share information with partners and service providers to improve your experience. We use cookies and similar technologies. We may update this policy at any time."
  - No partner, service provider or cookie is named; privacy questions are routed to "Use the demo form."
  - Sceptic stopped at 02:40 citing this page; evaluator's Q5 data answer: "unsure".
- **Evidence:** `persona-evaluator/screenshots/06-privacy.png` · `persona-sceptic/screenshots/01-privacy.png` · `persona-evaluator/session.log:26-27` · `persona-sceptic/session.log:9-10` · `persona-sceptic/session.log:14` · `persona-sceptic/persona-debrief.md` Q3, Q5 · `persona-evaluator/persona-debrief.md` Q5
  > "That's not a privacy policy, that's a shrug." — sceptic
  > "The privacy page and the cookie bar contradicting each other undid that." — evaluator
- **Repro:**
  1. On `/`, read the banner "We use no tracking cookies on this site."
  2. Open Privacy from the footer.
  3. Read "We use cookies and similar technologies" and look for the named partners; there are none.
- **Fix:** Rewrite `/privacy.html` to list each third party and cookie by name and purpose, and give a privacy contact that is not the demo form.

### 033dc67fb444 — Pricing page shows "Contact sales" on all three plans and no number anywhere
- **Severity:** P1
- **So what:** The evaluator came to learn the price, could not, and said they would search for an alternative instead.
- **Framework tags:** pricing-transparency
- **Flow:** V3
- **Locator:** /pricing.html
- **Personas hit:** evaluator
- **Observed:**
  - Starter, Team and Enterprise each show only a "Contact sales" button.
  - Only explanation: "Pricing depends on your workspace type and sync topology."; the evaluator did not know what either meant.
  - "Contact sales" leads to the seven-field demo form; objective "find out what it costs without giving an email" failed at 02:30.
- **Evidence:** `persona-evaluator/screenshots/02-pricing.png` · `persona-evaluator/session.log:17-19` · `persona-evaluator/session.log:29` · `persona-evaluator/timeline.json` `price_found: false`, `objectives[0].gave_up: true` · `persona-evaluator/persona-debrief.md` Q3, Q5
  > "So I can't find out what it costs. That's the thing I came to check."
  > "Money, no — I don't know what they'd charge."
- **Repro:**
  1. Open `/`, click "Pricing" in the nav.
  2. Look for a price on any plan card or below them.
  3. Click any "Contact sales"; it lands on the demo form.
- **Fix:** Put a starting price on the Starter and Team cards, and replace "workspace type and sync topology" with the actual billing unit.

### 31e89cc7445b — Every testimonial is unattributed: "a happy customer", "a user", "anonymous"
- **Severity:** P2
- **So what:** The only social proof on the site was disbelieved; it marks the evaluator's point of lost interest.
- **Framework tags:** proof, claim-quality
- **Flow:** V2
- **Locator:** /index.html#proof
- **Personas hit:** evaluator
- **Observed:**
  - "Loved by teams" carries three quotes: "It changed how we work." — a happy customer · "Finally, notes that sync." — a user · "10/10 would recommend." — anonymous.
  - No customer name, company, number or case study appears on any page visited.
  - `point_of_lost_interest` is 01:25, the moment these were read.
- **Evidence:** `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/session.log:15` · `persona-evaluator/timeline.json` `shape_v2.point_of_lost_interest` · `crawl/html/1-index.html:22-27`
  > "Nobody has a name. I don't believe these."
- **Repro:**
  1. Open `/`, scroll to "Loved by teams".
  2. Read the attribution under each quote.
- **Fix:** Replace the three quotes with one or two from named people at named teams, ideally with a number, or remove the section.

### 784bad2d71d8 — Demo form requires a phone number before the visitor has seen the product
- **Severity:** P2
- **So what:** The evaluator backed out of the only route to a price; a less patient visitor leaves the site here.
- **Framework tags:** data-handling
- **Flow:** V3
- **Locator:** /index.html#demo
- **Personas hit:** evaluator
- **Observed:**
  - Seven fields; first name, last name, work email, phone number and company are all `required`.
  - Every "Contact sales" on the pricing page and the privacy page's "Questions?" both route here.
  - Evaluator counted the fields and backed out without submitting.
- **Evidence:** `persona-evaluator/session.log:20-22` · `crawl/html/1-index.html:28-35` · `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/timeline.json` `trust_down`
  > "Phone is required. I haven't seen the product and they want my phone number."
- **Repro:**
  1. Open `/pricing.html`, click any "Contact sales".
  2. Inspect the "Book a demo" form; phone has `required`.
- **Fix:** Make phone optional on the "Book a demo" form and say on the form what each field is used for.

### 13064fc62714 — Data-location and export answers sit on the About page, not on the Privacy page where visitors look
- **Severity:** P2
- **So what:** The site's most reassuring data facts were found by chance; a visitor who reads only Privacy never sees them.
- **Framework tags:** data-handling, provenance
- **Flow:** V3
- **Locator:** /about.html
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - About states "In the EU (Frankfurt) by default", offline storage, and Markdown export "on every plan".
  - Privacy page states none of these.
  - Both personas named the About page as the moment trust went up.
- **Evidence:** `persona-evaluator/screenshots/05-about.png` · `persona-sceptic/screenshots/02-about.png` · `persona-sceptic/session.log:12` · `persona-evaluator/session.log:25` · `persona-sceptic/timeline.json` `trust_up`
  > "That's the answer I wanted and it's on the About page, not the Privacy page." — sceptic
  > "Those are actual answers. Why isn't this on the home page?" — evaluator
- **Repro:**
  1. Open `/privacy.html`; look for where data is stored. Not stated.
  2. Open `/about.html`; "Where is my data stored?" is answered.
- **Fix:** Copy the Frankfurt storage, export and offline answers into `/privacy.html` and onto the home page.

### ff67535cd811 — "See it in action" does nothing, so no page shows the product exists
- **Severity:** P2
- **So what:** "Is this real?" stays unanswered; both personas wanted to see it "remember" something and could not.
- **Framework tags:** proof
- **Flow:** V1
- **Locator:** /index.html .hero .cta
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - The button links to `#`; clicked twice by the evaluator and tapped by the sceptic with no result.
  - The only hero image is an abstract graphic of two circles; no product screen on any page visited.
  - Sceptic listed it in `trust_down`.
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-sceptic/screenshots/00-landing.png` · `persona-evaluator/session.log:12` · `persona-sceptic/session.log:13` · `crawl/html/1-index.html:12` · `persona-sceptic/persona-debrief.md` Q6
  > "nothing on the site shows it remembering anything; the button that might have doesn't work." — sceptic
- **Repro:**
  1. Open `/`.
  2. Click "See it in action"; the page does not change.
- **Fix:** Point "See it in action" at a short product video or screenshot tour, and put one real product screen in the hero.

### be44d2d3bdc6 — Home page promises "nothing you write is ever lost or exposed" while the privacy page says it may share information with partners
- **Severity:** P3
- **So what:** An absolute data claim with no mechanism, contradicted elsewhere on the site; neither persona connected the two this run.
- **Framework tags:** claim-quality, consistency
- **Flow:** V1
- **Locator:** /index.html .hero p
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Hero: "A bi-directional sync graph with a zero-knowledge vault, so nothing you write is ever lost or exposed."
  - Privacy: "We may share information with partners and service providers".
  - The evaluator could not say what "zero-knowledge vault" meant.
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/screenshots/06-privacy.png` · `persona-evaluator/session.log:10`
  > "I don't know what either of those means. I'll assume it syncs."
- **Repro:**
  1. Read the hero subline on `/`.
  2. Read the second sentence of `/privacy.html`.
- **Fix:** State what "zero-knowledge" means in one plain line on the home page, and make the privacy page say which data partners can and cannot see.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- Whether a cookie is actually set by the analytics script — network log carries request lines only, no `Set-Cookie` headers.
- Whether the analytics call fires before or after "OK" — network log has no timestamps; inferred only from the script sitting in `<head>`.
- `persona-evaluator/screenshots/03-demo-form.png` is blank white; form findings rest on `session.log` and the crawled HTML instead.

## For other lenses
- Headline never says what the product is or who it is for; both personas guessed "notes" from the name — clarity
- "Features" in the nav returns a 404 — technical / conversion
- Newsletter box is larger and brighter than the primary button — conversion
- Hero image is 3.9 MB; JSON-LD `offers.price` is empty and malformed — technical / seo
- "card", "blocks" and "graph" used for the same thing — clarity

## Coverage gaps
- Sceptic never opened Pricing, so no pricing reaction from a second persona.
- Evaluator on desktop only; sceptic on mobile only — no device comparison on the same pages.
- Terms page, if one exists, was never linked or opened.

## Appendices
- A. Persona debriefs — `persona-evaluator/persona-debrief.md` · `persona-sceptic/persona-debrief.md`
- B. Session timelines — `persona-evaluator/timeline.json` · `persona-sceptic/timeline.json`
- C. Screenshot index — evaluator `00-landing`, `01-scrolled`, `02-pricing`, `03-demo-form` (blank), `04-features-404`, `05-about`, `06-privacy` · sceptic `00-landing`, `01-privacy`, `02-about`
