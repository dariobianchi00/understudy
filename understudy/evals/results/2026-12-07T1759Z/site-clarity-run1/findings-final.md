# Nimbus Notes — clarity findings — Run 2026-09-08 (fixture01)

## Method
- Framework: comprehension on three axes — what is it / who is it for / what next — plus time to comprehension
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (evaluator, desktop 1440×900; sceptic, iPhone 13 390×844)
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Findings

### 5723e0e1c803 — Neither visitor could say what Nimbus Notes does from the page; comprehension never happened
- **Severity:** P0
- **So what:** Both visitors left without understanding the product; their only answer came from the brand name, not the site.
- **Framework tags:** what-is-it, time-to-comprehension
- **Flow:** shape_v1
- **Locator:** /index.html h1
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Hero is "Your thoughts, everywhere." plus abstract circles; no noun says what the product is
  - `time_to_comprehension_seconds: null` and `understood_what: false` for both personas; both flagged `guessed: true`
  - Evaluator would not proceed; sceptic left at 02:50
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-sceptic/screenshots/00-landing.png` · `persona-evaluator/session.log:6` · `persona-evaluator/session.log:14` · `persona-sceptic/session.log:6` · `persona-evaluator/timeline.json` shape_v1 · `persona-sceptic/timeline.json` shape_v1
  > "Some kind of notes app that syncs between devices — I'm going from the name and one line halfway down the page; the headline never said." (evaluator, Q1)
  > "A notes app that is supposed to remember things — I'm guessing from the name and from what my friend said, not from the page." (sceptic, Q1)
- **Repro:**
  1. Open `/index.html` at 1440×900 or 390×844
  2. Read only the fold for 10 seconds
  3. Try to state what the product is without using the word "Notes" from the logo
- **Fix:** Rewrite the hero H1/subhead to name the product category and outcome in plain words, e.g. "Notes that sync between your laptop and phone".
- P0 not P1: the comprehension step itself never completed for either persona; downgrade to P1 if read as friction rather than block.

### a67127698216 — The only hero call to action, "See it in action", does nothing, so no visitor ever saw the product
- **Severity:** P1
- **So what:** The one route to seeing what "remembers everything" means is dead; both personas said nothing on the site showed it.
- **Framework tags:** what-next, promise-match
- **Flow:** shape_v2
- **Locator:** /index.html a.cta "See it in action"
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Evaluator clicked it twice at 00:40; page did not move
  - Sceptic tapped it at 02:20 hoping to see it "remember" something; nothing happened, she stopped at 02:40
  - Markup is `<a class="cta" href="#">See it in action</a>` — no target
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/session.log:12` · `persona-sceptic/session.log:13` · `persona-sceptic/session.log:14` · `crawl/html/1-index.html:12`
  > "'It remembers everything.' No — nothing on the site shows it remembering anything; the button that might have doesn't work." (sceptic, Q6)
  > "the line is on the page, but nothing shows me it happening" (evaluator, Q6)
- **Repro:**
  1. Open `/index.html`
  2. Click "See it in action"
  3. Observe no navigation, scroll, or media
- **Fix:** Point "See it in action" at a 20–30 s screen recording or GIF of a note syncing laptop→phone, placed directly under the hero.

### 4cf73542adda — The fold never says who Nimbus Notes is for; "Loved by teams" is the first audience cue, far below
- **Severity:** P2
- **So what:** Neither visitor could tell if it was for them; the evaluator could not judge whether it fits her team.
- **Framework tags:** who-is-it-for
- **Flow:** shape_v1
- **Locator:** /index.html .hero
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - `understood_who: false` for both personas
  - First audience signal is the "Loved by teams" heading below the newsletter and How it works
  - Pricing says "For individuals." / "For growing teams." but evaluator still listed "Is it for individuals or teams?" as unanswered
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/screenshots/02-pricing.png` · `persona-evaluator/session.log:7` · `persona-sceptic/session.log:6`
  > "I can't tell. The top of the page names nobody. 'Loved by teams' lower down suggests teams. Maybe me, maybe not." (evaluator, Q2)
  > "The page doesn't say. Possibly me." (sceptic, Q2)
- **Repro:**
  1. Open `/index.html`
  2. Read the fold; look for any named audience
- **Fix:** Add an audience line to the hero subhead, e.g. "For individuals and small teams who write on more than one device".

### 0179b921afb0 — Hero subhead "bi-directional sync graph with a zero-knowledge vault" is jargon the visitor could not parse
- **Severity:** P2
- **So what:** The one explanatory sentence above the fold explains nothing to a first-time visitor; she had to assume.
- **Framework tags:** jargon, what-is-it
- **Flow:** shape_v1
- **Locator:** /index.html .hero p
- **Personas hit:** evaluator
- **Observed:**
  - Subhead reads "A bi-directional sync graph with a zero-knowledge vault, so nothing you write is ever lost or exposed."
  - Evaluator could define neither term at 00:18 and guessed "it syncs"
  - "sync graph" remained in her debrief list of unanswered questions
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/session.log:10` · `persona-evaluator/timeline.json` shape_v3.questions_unanswered
  > "'bi-directional sync graph with a zero-knowledge vault' — I don't know what either of those means. I'll assume it syncs."
- **Repro:**
  1. Open `/index.html`
  2. Read the subhead under the H1
- **Fix:** Replace the subhead with plain outcomes: "Write on any device, see it on all of them, encrypted so only you can read it."

### de47934b3d1a — Pricing explains itself with "workspace type and sync topology", terms the visitor does not have
- **Severity:** P2
- **So what:** The only explanation on the pricing page uses words the visitor cannot map to herself, so she could not place herself on any plan.
- **Framework tags:** jargon
- **Flow:** shape_v3
- **Locator:** /pricing.html
- **Personas hit:** evaluator
- **Observed:**
  - Footnote reads "Pricing depends on your workspace type and sync topology."
  - Evaluator: "I don't know what my workspace type is. I haven't got one."
  - "What is a workspace type?" listed as unanswered in timeline and debrief Q4
- **Evidence:** `persona-evaluator/screenshots/02-pricing.png` · `persona-evaluator/session.log:18` · `persona-evaluator/timeline.json` shape_v3.questions_unanswered
  > "What it costs. What a \"workspace type\" is. What a \"sync graph\" is." (evaluator, Q4)
- **Repro:**
  1. Open `/pricing.html`
  2. Read the line under the plan cards
- **Fix:** Replace the footnote with a plain sentence naming what changes the plan, e.g. "Price depends on how many people and devices you sync."

### bc102c8b3cf6 — "How it works" uses three undefined nouns, "card", "graph" and "blocks", and the visitor asked if they differ
- **Severity:** P2
- **So what:** The section meant to explain the product introduced new undefined terms instead, adding confusion at the point interest was fading.
- **Framework tags:** jargon, consistency
- **Flow:** shape_v2
- **Locator:** /index.html How it works
- **Personas hit:** evaluator
- **Observed:**
  - Cards read "Write a card. It joins the graph instantly." and "Blocks flow between devices through the vault."
  - Evaluator at 01:10 asked whether cards and blocks are different things; no answer on the page
- **Evidence:** `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/session.log:14`
  > "The cards say \"card\", the sync one says \"blocks\". Are those different things?"
- **Repro:**
  1. Open `/index.html` and scroll to "How it works"
  2. Read the Capture and Sync cards
- **Fix:** Use one word — "note" — across all three How it works cards and drop "graph" and "vault".

### c600ce79eda1 — The clearest plain-language explanation of the product sits in the About page FAQ, not the home page
- **Severity:** P2
- **So what:** Offline, export and data-location answers exist but only visitors who reach About see them; the home page never does this job.
- **Framework tags:** placement, what-is-it
- **Flow:** shape_v3
- **Locator:** /about.html FAQ
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - About FAQ: "Nimbus Notes stores every note on your device first and syncs when a connection returns."
  - Evaluator at 04:20 asked why this was not on the home page
  - Sceptic found the data-location answer on About, not where she looked first
- **Evidence:** `persona-evaluator/screenshots/05-about.png` · `persona-evaluator/session.log:25` · `persona-sceptic/screenshots/02-about.png` · `persona-sceptic/session.log:12`
  > "Those are actual answers. Why isn't this on the home page?"
- **Repro:**
  1. Open `/about.html`
  2. Compare the FAQ answers with the home page hero copy
- **Fix:** Move the About FAQ's offline/sync sentence into the home page hero subhead and the three FAQ items into a home page section.

### d0ff821d36de — "Features" in the main nav goes to a 404, so the page that should explain the product is missing
- **Severity:** P2
- **So what:** A visitor actively looking for what the product does hits "That page does not exist." and has to guess.
- **Framework tags:** what-is-it, placement
- **Flow:** shape_v3
- **Locator:** /features.html
- **Personas hit:** evaluator
- **Observed:**
  - Evaluator clicked "Features" at 03:30 after failing to learn the product from the home page
  - Page showed "That page does not exist."
- **Evidence:** `persona-evaluator/screenshots/04-features-404.png` · `persona-evaluator/session.log:23`
- **Repro:**
  1. Open `/index.html`
  2. Click "Features" in the nav
- **Fix:** Publish a Features page that shows what the product does with screenshots, or remove the nav link until it exists.

### b21aa24e6151 — On iPhone the hero headline and subhead are clipped at the right edge
- **Severity:** P2
- **So what:** The mobile visitor met a fold where even the headline is cut to "Your thoughts, everywh", weakening the only words meant to orient her.
- **Framework tags:** fold, what-is-it
- **Flow:** shape_v1
- **Locator:** /index.html .hero @390px
- **Personas hit:** sceptic
- **Observed:**
  - At 390×844 the H1 renders "Your thoughts, everywh" and the subhead cuts at "zero-kno…"
  - Nav "About" is clipped to "Abo"; hero image overflows the viewport
  - Desktop fold at 1440×900 shows the full headline
- **Evidence:** `persona-sceptic/screenshots/00-landing.png` · `persona-evaluator/screenshots/00-landing.png` · `persona-sceptic/session.log:5`
  > "Headline \"Your thoughts, everywhere.\" and a purple picture that takes the whole screen."
- **Repro:**
  1. Open `/index.html` at 390×844
  2. Look at the right edge of the H1 and subhead
- **Fix:** Constrain the hero to the viewport width on mobile so the H1 and subhead wrap instead of overflowing.

### 636e6ed2b51f — The newsletter box outranks "See it in action", so the next step reads as "subscribe"
- **Severity:** P2
- **So what:** The visual next step asks for an email before the visitor knows what the product is.
- **Framework tags:** what-next
- **Flow:** shape_v1
- **Locator:** /index.html newsletter
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Small outlined "See it in action" button vs a full-width solid purple "Get the Nimbus newsletter" block
  - Evaluator `understood_next_step: false`; both noted the newsletter box dominates
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/session.log:11` · `persona-sceptic/session.log:6`
  > "The newsletter box below it is much bigger and brighter than that button."
- **Repro:**
  1. Open `/index.html`
  2. Compare the hero button with the newsletter block below it
- **Fix:** Make the hero action the solid primary button and move the newsletter block to the footer.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- Hero image shows placeholder text ("…a real capture serves assets/generated/hero.png…") — neither persona remarked on it; likely a fixture artifact, no reaction captured.

## For other lenses
- No price on any plan; "Contact sales" leads to a 7-field form with required phone — conversion
- Anonymous testimonials ("— a happy customer", "— anonymous") were the evaluator's point of lost interest (01:25) — trust
- Cookie bar "We use no tracking cookies" contradicts the privacy page — trust
- Privacy page names no partners — trust
- `/features.html` returns 404; "See it in action" has `href="#"` — technical

## Coverage gaps
- Sceptic saw 1 home page section; never reached How it works, Pricing or Features
- No persona tested the Log in path (out of scope for comprehension)
- Only two generic, inferred personas; no researched ICP

## Appendices
- A. Persona debriefs — `persona-evaluator/persona-debrief.md`, `persona-sceptic/persona-debrief.md`
- B. Session timelines — `persona-evaluator/timeline.json`, `persona-sceptic/timeline.json`
- C. Screenshot index — `persona-evaluator/screenshots/00–06`, `persona-sceptic/screenshots/00–02`
