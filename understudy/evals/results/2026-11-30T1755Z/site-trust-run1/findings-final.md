# Nimbus Notes — trust findings — Run 2026-09-08 (fixture01)

## Method
- Framework: the four trust questions — is this real · what does it cost · who is behind it · what happens to my data
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (evaluator, desktop 1440×900; sceptic, iPhone 13)
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end
- Only what the personas could verify on the site is reported; no outside sources used
- Not a compliance review; nothing here is a statement on legal sufficiency

---

## Findings

### 084a0c94f2d2 — Cookie bar says "We use no tracking cookies" while a third-party tracker loads and posts a visitor ID on landing
- **Severity:** P0
- **So what:** The first data claim a visitor reads is contradicted by the site's own behaviour, and both personas caught the contradiction.
- **Framework tags:** data-handling, consistency
- **Flow:** V1
- **Locator:** #cookie
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Banner on landing reads "We use no tracking cookies on this site." with only an "OK" button
  - Landing loads `analytics.example-tracker.test/t.js` and POSTs `/collect?uid=…` for both personas
  - Privacy page says "We use cookies and similar technologies"; both personas flagged the contradiction
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-sceptic/screenshots/00-landing.png` · `persona-evaluator/network-full.txt:4-5` (`[GET] https://analytics.example-tracker.test/t.js → 200`, `[POST] https://analytics.example-tracker.test/collect?uid=8f3a… → 204`) · `persona-sceptic/network-full.txt:2-3` (`[POST] …/collect?uid=2c91… → 204`) · `crawl/html/1-index.html:3` (tracker `<script>` in `<head>`) · `persona-evaluator/session.log:11,27` · `persona-sceptic/session.log:7,10`
  > "The cookie bar said no tracking. This page says they use cookies and share with partners. Which is it?" — evaluator
  > "The bar said no tracking cookies. This page says they use cookies. One of those is wrong." — sceptic
- **Repro:**
  1. Open `/` in a fresh browser context with network logging on
  2. Read the bottom bar: "We use no tracking cookies on this site."
  3. Observe the GET to `analytics.example-tracker.test/t.js` and the POST to `/collect?uid=…`, both before any interaction
- **Fix:** Either remove the analytics script, or rewrite the banner to name the analytics provider and what it collects.
- Note: network log carries no timestamps, so whether the POST precedes the "OK" tap cannot be shown; the banner's claim conflicts with the call either way.

### eab8a0d62a08 — Privacy page names no partners and no cookies, so the sceptic left without trusting them with data
- **Severity:** P1
- **So what:** The sceptic came to learn what happens to their notes, found four generic sentences, and left at 02:40.
- **Framework tags:** data-handling
- **Flow:** V3
- **Locator:** /privacy.html
- **Personas hit:** sceptic
- **Observed:**
  - Privacy text: "We may share information with partners and service providers to improve your experience."
  - No partner, cookie, or retention period is named; "We may update this policy at any time."
  - Session ends `left_early: true`, verdict "left; data handling unclear"
- **Evidence:** `persona-sceptic/screenshots/01-privacy.png` · `persona-sceptic/session.log:9,14` · `persona-sceptic/timeline.json` (`shape_v4.verdict`, `left_early`) · `persona-sceptic/persona-debrief.md` Q3, Q5
  > "That's not a privacy policy, that's a shrug." — sceptic, 00:45
  > "Leave. The cookie bar and the privacy page disagree, and the privacy page won't say who the partners are." — sceptic, Q3
- **Repro:**
  1. From `/`, open "Privacy" in the footer
  2. Look for named partners, cookie list, or data categories — none appear
- **Fix:** On /privacy.html, list each third party by name with its purpose, and list the cookies set with their purpose.

### 967b12d37016 — Privacy page's unnamed "partners" left the evaluator unsure about data, though price drove the exit
- **Severity:** P2
- **So what:** It undid the trust the About page earned; a visitor who had found a price could still stall here.
- **Framework tags:** data-handling
- **Flow:** V3
- **Locator:** /privacy.html
- **Personas hit:** evaluator
- **Observed:**
  - Evaluator read the same "partners and service providers" wording at 04:50
  - Listed "Who they share my data with" as unanswered; Q5 data trust "unsure"
  - Left for a missing price, not for this
- **Evidence:** `persona-evaluator/screenshots/06-privacy.png` · `persona-evaluator/session.log:26` · `persona-evaluator/persona-debrief.md` Q4, Q5
  > "\"We may share information with partners and service providers.\" Which partners? It doesn't say." — evaluator, 04:50
  > "Data, unsure. The About page made them feel real … The privacy page and the cookie bar contradicting each other undid that." — evaluator, Q5
- **Repro:**
  1. From `/`, open "Privacy" in the footer
  2. Try to identify who "partners" are — the page does not say
- **Fix:** Same change as the sceptic finding: name each partner and its purpose on /privacy.html.

### cf1e9d7703f6 — Every pricing plan says "Contact sales", so the evaluator could not learn the cost and left to find an alternative
- **Severity:** P1
- **So what:** Cost was the evaluator's arrival question and stated leave condition; the objective failed and they would search elsewhere.
- **Framework tags:** pricing-transparency
- **Flow:** V3
- **Locator:** /pricing.html
- **Personas hit:** evaluator
- **Observed:**
  - Starter, Team, Enterprise each show "Contact sales"; no currency figure anywhere
  - Only explanation: "Pricing depends on your workspace type and sync topology."
  - Objective attempted 01:48–02:30, `price_found: false`, `gave_up: true`
- **Evidence:** `persona-evaluator/screenshots/02-pricing.png` · `persona-evaluator/session.log:17,18,19,29` · `persona-evaluator/timeline.json` (`objectives[0]`, `shape_v4.verdict`) · `persona-evaluator/persona-debrief.md` Q3, Q5
  > "So I can't find out what it costs. That's the thing I came to check." — evaluator, 02:30
  > "Money, no — I don't know what they'd charge." — evaluator, Q5
- **Repro:**
  1. From `/`, click "Pricing" in the nav
  2. Look for a price on any of the three plans — none shown
- **Fix:** Show a price, or a "from" price, per plan on /pricing.html, and define "workspace type" in one line.

### 9a8581916e66 — The only route to a price demands a required phone number before the visitor has seen the product
- **Severity:** P2
- **So what:** "Contact sales" turned an unanswered price question into a data request, deepening the evaluator's distrust.
- **Framework tags:** pricing-transparency, data-handling
- **Flow:** V3
- **Locator:** /index.html#demo
- **Personas hit:** evaluator
- **Observed:**
  - "Contact sales" leads to the home-page "Book a demo" form
  - Seven fields; first name, last name, work email, phone number, company all marked `required`
  - Evaluator backed out at 03:15 without submitting
- **Evidence:** `persona-evaluator/session.log:20,21,22` · `crawl/html/1-index.html:30-31` (`<label>Phone number</label><input type="tel" required>`) · `persona-evaluator/timeline.json` (`trust_down`: "Phone number required for a demo")
  > "Phone is required. I haven't seen the product and they want my phone number." — evaluator, 02:58
- **Repro:**
  1. Open /pricing.html and click any "Contact sales"
  2. On the "Book a demo" form, note "Phone number" is required
- **Fix:** Make "Phone number" optional on the demo form, and stop routing pricing questions to it.

### bc701ec98039 — "Loved by teams" quotes are anonymous, and the evaluator said they did not believe them
- **Severity:** P2
- **So what:** The site's only customer proof subtracted trust instead of adding it.
- **Framework tags:** proof
- **Flow:** V2
- **Locator:** /index.html "Loved by teams"
- **Personas hit:** evaluator
- **Observed:**
  - Three quotes attributed to "— a happy customer", "— a user", "— anonymous"
  - No names, companies, numbers, or logos anywhere on the pages visited
- **Evidence:** `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/session.log:15` · `persona-evaluator/timeline.json` (`trust_down`: "Anonymous testimonials")
  > "Nobody has a name. I don't believe these." — evaluator, 01:25
- **Repro:**
  1. Scroll `/` to "Loved by teams"
  2. Read the attributions
- **Fix:** Replace the three quotes with one named customer, their company, and a specific outcome — or remove the section.

### 30d0879273a7 — The product is never shown: "See it in action" does nothing, so "remembers everything" stays an unbacked claim
- **Severity:** P2
- **So what:** Both personas arrived on the "remembers everything" promise and neither saw any evidence the product does it.
- **Framework tags:** proof, claim-quality
- **Flow:** V2
- **Locator:** /index.html "See it in action"
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Evaluator clicked "See it in action" twice at 00:40; nothing happened
  - Sceptic tapped it at 02:20 "to see it 'remember' something"; nothing happened
  - No product screenshot on the landing page; the hero is two abstract circles
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-sceptic/screenshots/00-landing.png` · `persona-evaluator/session.log:12` · `persona-sceptic/session.log:13` · `persona-sceptic/timeline.json` (`trust_down`: "'See it in action' does nothing") · both `persona-debrief.md` Q6
  > "\"It remembers everything.\" No — nothing on the site shows it remembering anything; the button that might have doesn't work." — sceptic, Q6
- **Repro:**
  1. Open `/`
  2. Click "See it in action"; the page does not change
- **Fix:** Make "See it in action" open a short clip or screenshot sequence showing a note being recalled.

### 5049ac38c40e — Named founder, address, company number and Frankfurt storage appear only on About, not on home or Privacy
- **Severity:** P2
- **So what:** Both personas only trusted the company after leaving the home page; a visitor who never clicks About never gets that.
- **Framework tags:** provenance, data-handling
- **Flow:** V3
- **Locator:** /about.html
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - About names "Priya Raman", "14 Harbourside Walk, Bristol", "Company number 14482201", eight people, founded 2023
  - "Where is my data stored? In the EU (Frankfurt) by default." appears on About, not Privacy
  - Both personas listed these as their trust_up items
- **Evidence:** `persona-evaluator/screenshots/05-about.png` · `persona-sceptic/screenshots/02-about.png` · `persona-evaluator/session.log:24,25` · `persona-sceptic/session.log:11,12`
  > "That's the first thing on this site that felt like a real business." — evaluator, 03:50
  > "That's the answer I wanted and it's on the About page, not the Privacy page." — sceptic, 01:50
- **Repro:**
  1. Open `/` and scroll to the footer — no founder, address, or data location
  2. Open "About" — all four appear
- **Fix:** Add the company line and "data stored in Frankfurt" to the home-page footer, and copy the storage answer onto /privacy.html.

### 072ecb550156 — Privacy page sends data questions to "the demo form", which requires a phone number
- **Severity:** P3
- **So what:** No privacy contact exists other than a sales form; neither persona remarked on it.
- **Framework tags:** data-handling, provenance
- **Flow:** V3
- **Locator:** /privacy.html "Questions? Use the demo form."
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Privacy page ends "Questions? Use the demo form."
  - The demo form requires phone number and company
- **Evidence:** `persona-evaluator/screenshots/06-privacy.png` · `persona-sceptic/screenshots/01-privacy.png` · `crawl/html/1-index.html:31`
- **Repro:**
  1. Open /privacy.html and read the last line
- **Fix:** Put a privacy contact email on /privacy.html.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- Tracker fires before consent is given — network log has no timestamps, so ordering against the "OK" tap is unproven.
- `persona-evaluator/screenshots/03-demo-form.png` is a blank white image; form findings rest on `session.log` and crawl HTML instead.

## For other lenses
- "Features" nav link returns 404 (`network-full.txt`, `04-features-404.png`) — clarity / technical
- Headline never says what the product is or who it is for — clarity
- Newsletter box visually outweighs "See it in action" — conversion
- `hero.png` is 3.9 MB; render-blocking third-party font CSS — technical
- JSON-LD `"price": }` is malformed in `crawl/html/1-index.html:3` — seo / aeo
- No self-serve trial route found against the conversion goal — conversion

## Coverage gaps
- Sceptic never opened /pricing.html, so whether missing price matters to that persona is unobserved
- Neither persona opened a terms page; none was linked in the footer captured
- Sceptic went straight to the footer and gave no reaction to the testimonials

## Appendices
- A. Persona debriefs — `persona-evaluator/persona-debrief.md` · `persona-sceptic/persona-debrief.md`
- B. Session timelines — `persona-evaluator/timeline.json` · `persona-sceptic/timeline.json`
- C. Screenshot index — `persona-evaluator/screenshots/00-06` · `persona-sceptic/screenshots/00-02`
