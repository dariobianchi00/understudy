# Nimbus Notes — conversion findings — Run 2026-09-08 (fixture01)

## Method
- Framework: next-step availability, CTA hierarchy, ask burden vs readiness, dead ends — scored against the stated goal "Start a free trial without talking to sales"
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (evaluator, desktop 1440×900; sceptic, iPhone 13)
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end
- Form fields counted from the crawled DOM (`crawl/html/1-index.html:28-34`): the form screenshot `03-demo-form.png` is blank

---

## Findings

### 6bee39a78652 — No self-serve free-trial path exists anywhere on the site
- **Severity:** P0
- **So what:** The stated goal cannot be reached; every route to the product goes through sales, so a self-serve visitor has nowhere to go.
- **Framework tags:** Availability, Friction of the wrong kind, Match
- **Flow:** shape_v3
- **Locator:** site-wide
- **Personas hit:** evaluator
- **Observed:**
  - No "trial", "sign up", "get started" or "free" text on any of the 5 crawled pages; the only filled nav button is "Log in"
  - All 3 pricing CTAs, including Starter "For individuals.", read "Contact sales" and link to `index.html#demo`
  - Evaluator's Q3: "Nothing", and would search for an alternative
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/screenshots/02-pricing.png` · `crawl/html/3-pricing.html:12-14` · `crawl/html/1-index.html:6` · `persona-evaluator/session.log:20` · `persona-evaluator/session.log:29`
  > "Nothing. I came to find out what it costs and I couldn't. I'd search for an alternative with a price on the page."
- **Repro:**
  1. Open `/index.html` logged out; look for any trial or signup action in the header, hero or footer
  2. Open `/pricing.html`; click "Contact sales" on Starter
  3. Arrive at "Book a demo" — the only conversion form on the site
- **Fix:** Add a "Start free trial" primary button to the header, hero and each pricing card, linking to a self-serve signup; keep "Contact sales" on Enterprise only. Size of effect untested.

### 6745582f5edf — Pricing page shows no price on any of its three plans
- **Severity:** P0
- **So what:** The evaluator could not work out what they would pay, so had nothing to take to their team, and gave up at 02:30.
- **Framework tags:** Availability, Friction of the wrong kind
- **Flow:** shape_v3
- **Locator:** /pricing.html
- **Personas hit:** evaluator
- **Observed:**
  - Starter, Team, Enterprise cards carry a description and "Contact sales" — no figure, no unit
  - The only explanation: "Pricing depends on your workspace type and sync topology."
  - `timeline.json` → objective "find out what it costs without giving an email": `price_found: false`, `gave_up: true`
- **Evidence:** `persona-evaluator/screenshots/02-pricing.png` · `persona-evaluator/session.log:17-19` · `persona-evaluator/timeline.json` (shape_v3.price_found, objectives[0].gave_up)
  > "So I can't find out what it costs. That's the thing I came to check."
- **Repro:**
  1. Click "Pricing" in the nav
  2. Read all three cards; no price appears
- **Fix:** Publish a per-seat monthly price on Starter and Team; replace "workspace type and sync topology" with what each tier includes. Rated P0 not P1 because the objective under test failed outright; downgrade if the reader treats price as advisory.

### fe15ea53b625 — Demo form requires phone number and four other fields before any product is shown
- **Severity:** P1
- **So what:** The only form on the site asks for sales-grade details from a visitor who has seen no product, and the evaluator backed out.
- **Framework tags:** Burden, Match
- **Flow:** shape_v3
- **Locator:** /index.html#demo
- **Personas hit:** evaluator
- **Observed:**
  - 7 fields: First name, Last name, Work email, Phone number, Company, Company size, "What do you want to see?"
  - 5 carry `required` (incl. `type="tel"` phone); Company size is a select pre-filled "1-10"; only the last field is optional
  - Submit reads "Request demo"; no required markers visible in the label text
- **Evidence:** `crawl/html/1-index.html:28-34` · `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/session.log:21-22` · `persona-evaluator/timeline.json` (shape_v3.forms_opened 1, forms_submitted 0)
  > "Phone is required. I haven't seen the product and they want my phone number."
- **Repro:**
  1. On `/pricing.html` click any "Contact sales"
  2. Land on "Book a demo"; count fields and `required` attributes
- **Fix:** Cut the demo form to Work email plus optional "What do you want to see?"; drop Phone, or make it optional. Size of effect untested.

### f4f58db14e66 — Newsletter panel outweighs the hero action, and the only filled button is Log in
- **Severity:** P2
- **So what:** The loudest asks on the home page serve existing users and newsletter sign-ups, not the trial the business wants.
- **Framework tags:** Hierarchy, Competing asks
- **Flow:** shape_v2
- **Locator:** /index.html
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Hero action "See it in action" is a small outlined button; a full-width filled purple "Get the Nimbus newsletter" panel sits directly below
  - Header's only filled button is "Log in", for existing users
  - Both personas named the newsletter box as bigger than the hero button, then carried on
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/screenshots/01-scrolled.png` · `persona-sceptic/screenshots/00-landing.png` · `persona-evaluator/session.log:8` · `persona-sceptic/session.log:6`
  > "There's a small outlined "See it in action" button. The newsletter box below it is much bigger and brighter than that button."
- **Repro:**
  1. Load `/index.html` at 1440×900 or 390×844
  2. Compare weight of "See it in action", the newsletter panel and "Log in"
- **Fix:** Make a filled "Start free trial" the hero's primary button, demote the newsletter to a footer line, and restyle "Log in" as a text link.

### 3795836dd97d — About page, where both visitors' trust peaked, offers no onward action
- **Severity:** P2
- **So what:** The one page that won the visitors over leaves them nowhere to act; their next move was away from the site.
- **Framework tags:** Dead ends, Availability
- **Flow:** shape_v3
- **Locator:** /about.html
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Page body holds company facts and 3 FAQs; the only links are the shared nav and footer
  - Evaluator called it "the first thing on this site that felt like a real business"; sceptic: "That is a real company."
  - Neither took a next step from it
- **Evidence:** `persona-evaluator/screenshots/05-about.png` · `persona-sceptic/screenshots/02-about.png` · `crawl/html/4-about.html:6-20` · `persona-evaluator/session.log:24-25` · `persona-sceptic/session.log:11-12`
  > "That's the first thing on this site that felt like a real business."
- **Repro:**
  1. Open `/about.html`
  2. Scroll to the end of the FAQ; no button or link beyond nav and footer
- **Fix:** Add a "Start free trial" button below the FAQ on `/about.html`, and on `/privacy.html`.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- Whether the demo form shows required markers visually — `03-demo-form.png` is blank; only the DOM was available
- Mobile placement of the demo form and pricing CTAs — sceptic never reached either; `measure/screenshots/pricing-mobile.png` not walked by a persona

## For other lenses
- "See it in action" is `href="#"` and does nothing; both personas tapped it (`crawl/html/1-index.html:12`) — bugs
- Nav "Features" returns "That page does not exist." (`persona-evaluator/screenshots/04-features-404.png`) — bugs
- Hero image shows raw placeholder text "a real capture serves assets/generated/hero.png" — bugs / technical
- Hero line "bi-directional sync graph with a zero-knowledge vault" not understood — clarity
- Cookie bar "We use no tracking cookies on this site." vs privacy page cookies and "partners and service providers"; sceptic left over it — trust
- Testimonials attributed "— a happy customer", "— a user", "— anonymous" — trust

## Coverage gaps
- No persona submitted a form (by design); nothing after submission is scored
- `persona-evaluator/screenshots/03-demo-form.png` captured blank
- Sceptic (mobile) never opened Pricing or the demo form; mobile conversion path untested by a persona

## Appendices
- A. Persona debriefs — `persona-evaluator/persona-debrief.md` · `persona-sceptic/persona-debrief.md`
- B. Session timelines — `persona-evaluator/timeline.json` · `persona-sceptic/timeline.json`
- C. Screenshot index — evaluator 00–06 · sceptic 00–02
