# Nimbus Notes — clarity findings — Run 2026-09-08 (fixture01)

## Method
- Framework: clarity lens — what / who / next step, scored against time to comprehension
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (evaluator, desktop 1440×900; sceptic, iPhone 13 390×844)
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Findings

### 88a245fa9177 — Neither visitor could say what Nimbus Notes is; time to comprehension was never reached
- **Severity:** P1
- **So what:** Both visitors left still guessing from the brand name; the page itself never told them what it sells.
- **Framework tags:** C-WHAT, C-TTC
- **Flow:** shape_v1
- **Locator:** /index.html hero headline
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Headline "Your thoughts, everywhere." names no product category, task or outcome.
  - `time_to_comprehension_seconds: null` and `understood_what: false` for both personas.
  - Both Q1 answers say the "notes" guess came from the name, not the page.
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-sceptic/screenshots/00-landing.png` · `persona-evaluator/session.log:6` · `persona-evaluator/session.log:9` · `persona-evaluator/session.log:28` · `persona-sceptic/session.log:6` · `persona-evaluator/timeline.json` shape_v1 · `persona-sceptic/timeline.json` shape_v1
  > "Some kind of notes app that syncs between devices — I'm going from the name and one line halfway down the page; the headline never said." (evaluator, debrief Q1)
  > "A notes app that is supposed to remember things — I'm guessing from the name and from what my friend said, not from the page." (sceptic, debrief Q1)
- **Repro:**
  1. Open the home page at 1440×900 or 390×844.
  2. Read only the fold; try to state what the product does without using the name "Notes".
- **Fix:** Rewrite the hero headline to state the product plainly, e.g. "A notes app that syncs your laptop and phone", and keep the tagline as a subline.

### 79935fd65b7f — Hero subheadline is built on two terms the visitor could not define
- **Severity:** P2
- **So what:** The one sentence meant to explain the product is the sentence the visitor skipped as unreadable.
- **Framework tags:** C-JARGON, C-WHAT
- **Flow:** shape_v1
- **Locator:** /index.html hero subheadline
- **Personas hit:** evaluator
- **Observed:**
  - Subheadline reads "A bi-directional sync graph with a zero-knowledge vault, so nothing you write is ever lost or exposed."
  - Visitor could not define either term and fell back to assuming "it syncs".
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/session.log:10` · `persona-evaluator/findings-raw.json` t=00:18
  > "'bi-directional sync graph', 'zero-knowledge vault' — I don't know what either means."
- **Repro:**
  1. Open the home page.
  2. Read the grey line under the headline.
- **Fix:** Replace the subheadline with plain outcomes, e.g. "Your notes sync between devices and are encrypted so only you can read them."

### 6eb5224e82b4 — Nothing above the fold says who Nimbus Notes is for
- **Severity:** P2
- **So what:** Neither visitor could tell if they were the customer; the only audience cue ("Loved by teams") sits below the fold.
- **Framework tags:** C-WHO
- **Flow:** shape_v1
- **Locator:** /index.html above the fold
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - `understood_who: false` for both personas.
  - Fold names no audience; "Loved by teams" appears only after scrolling.
  - Pricing tiers say "For individuals." and "For growing teams." — the clearest audience statement is off the home page.
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/screenshots/02-pricing.png` · `persona-evaluator/session.log:7` · `persona-sceptic/session.log:6`
  > "I can't tell. The top of the page names nobody. 'Loved by teams' lower down suggests teams. Maybe me, maybe not." (evaluator, debrief Q2)
  > "The page doesn't say. Possibly me." (sceptic, debrief Q2)
- **Repro:**
  1. Open the home page; do not scroll.
  2. Look for any phrase naming the intended user.
- **Fix:** Add an audience line to the hero, e.g. "For individuals and small teams", reusing the wording from the pricing tiers.

### 681085530adf — The only next-step button in the hero does nothing, so the product is never shown
- **Severity:** P2
- **So what:** "See it in action" was both visitors' only route to seeing what "remembers everything" means; it led nowhere.
- **Framework tags:** C-NEXT, C-PROMISE
- **Flow:** shape_v2
- **Locator:** /index.html See it in action button
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Evaluator clicked "See it in action" twice at 00:40; the page did not move.
  - Sceptic tapped it at 02:20 to see the product "remember" something; nothing happened.
  - Both Q6 answers: the promise is never shown happening.
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/session.log:12` · `persona-sceptic/session.log:13` · `persona-sceptic/findings-raw.json` t=02:20
  > "'It remembers everything.' No — nothing on the site shows it remembering anything; the button that might have doesn't work." (sceptic, debrief Q6)
- **Repro:**
  1. Open the home page.
  2. Click or tap "See it in action".
- **Fix:** Point "See it in action" at a short product video or screenshot sequence showing a note syncing and being recalled.

### 5832879d867f — The newsletter box outweighs the hero button, blurring what the page wants the visitor to do
- **Severity:** P2
- **So what:** The most prominent action on the page asks for an email before the visitor knows what the product is.
- **Framework tags:** C-NEXT
- **Flow:** shape_v1
- **Locator:** /index.html newsletter block
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Hero action is a small outlined "See it in action" button.
  - Directly below, a full-width solid purple "Get the Nimbus newsletter" block dominates.
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/session.log:8` · `persona-sceptic/session.log:6`
  > "There's a small outlined 'See it in action' button. The newsletter box below it is much bigger and brighter than that button." (evaluator)
- **Repro:**
  1. Open the home page at 1440×900.
  2. Compare the hero button with the newsletter block below it.
- **Fix:** Make the hero's primary action a solid button and move the newsletter block to the footer.

### f1d0c6fe05ce — The clearest description of the product is in the About page FAQ, not on the home page
- **Severity:** P2
- **So what:** Plain answers (works offline, exports to Markdown, data in Frankfurt) exist but only visitors who reach /about see them.
- **Framework tags:** C-PLACEMENT, C-WHAT
- **Flow:** shape_v3
- **Locator:** /about.html FAQ
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - About FAQ: "Nimbus Notes stores every note on your device first and syncs when a connection returns."
  - "Settings → Export produces a folder of Markdown files at any time, on every plan."
  - Evaluator asked why this was not on the home page.
- **Evidence:** `persona-evaluator/screenshots/05-about.png` · `persona-sceptic/screenshots/02-about.png` · `persona-evaluator/session.log:25` · `persona-sceptic/session.log:12`
  > "Those are actual answers. Why isn't this on the home page?" (evaluator)
- **Repro:**
  1. Open the home page and note what it says the product does.
  2. Open /about.html and read the FAQ.
- **Fix:** Move the three About FAQ answers onto the home page in place of the "How it works" cards.

### 1f635e8ee637 — The Features link in the nav returns a 404, removing the page meant to explain the product
- **Severity:** P2
- **So what:** The visitor's obvious route to "what does it do" ends in a raw error page.
- **Framework tags:** C-PLACEMENT, C-WHAT
- **Flow:** shape_v3
- **Locator:** /features.html
- **Personas hit:** evaluator
- **Observed:**
  - Clicking "Features" at 03:30 shows "Error response", "Error code: 404", "File not found."
- **Evidence:** `persona-evaluator/screenshots/04-features-404.png` · `persona-evaluator/session.log:23` · `persona-evaluator/findings-raw.json` t=03:30
  > "Features in the nav goes to a 404."
- **Repro:**
  1. Open any page.
  2. Click "Features" in the top nav.
- **Fix:** Publish a Features page that says in plain words what Nimbus Notes does, or remove the nav link until it exists.

### 7dfea85f333a — Pricing is explained in terms the visitor could not parse: workspace type and sync topology
- **Severity:** P2
- **So what:** The visitor could not work out which plan applied to them, because the deciding terms are undefined.
- **Framework tags:** C-JARGON
- **Flow:** shape_v3
- **Locator:** /pricing.html footnote
- **Personas hit:** evaluator
- **Observed:**
  - Footnote: "Pricing depends on your workspace type and sync topology."
  - Neither term appears or is defined anywhere else the visitor saw.
- **Evidence:** `persona-evaluator/screenshots/02-pricing.png` · `persona-evaluator/session.log:18`
  > "I don't know what my workspace type is. I haven't got one."
- **Repro:**
  1. Open /pricing.html.
  2. Read the line beneath the three plan cards.
- **Fix:** Replace the footnote with the plain factor that changes price, e.g. "Price depends on how many people use it."

### 65d2e1c260b9 — How it works calls the same thing a card, a block and part of a graph
- **Severity:** P2
- **So what:** Three nouns for one note left the visitor unsure what the basic unit of the product is.
- **Framework tags:** C-JARGON, C-CONSISTENCY
- **Flow:** shape_v2
- **Locator:** /index.html How it works
- **Personas hit:** evaluator
- **Observed:**
  - "Write a card. It joins the graph instantly."
  - "Blocks flow between devices through the vault."
- **Evidence:** `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/session.log:14`
  > "The cards say 'card', the sync one says 'blocks'. Are those different things?"
- **Repro:**
  1. Scroll the home page to "How it works".
  2. Compare the Capture and Sync cards.
- **Fix:** Use "note" everywhere in "How it works" and drop "card", "block", "graph" and "vault".

### e745fd6b3082 — On a 390px phone the hero headline and subheadline are cut off at the right edge
- **Severity:** P2
- **So what:** On mobile the already-vague fold loses words mid-sentence, so even the tagline cannot be read whole.
- **Framework tags:** C-FOLD, C-WHAT
- **Flow:** shape_v1
- **Locator:** /index.html hero at 390px
- **Personas hit:** sceptic
- **Observed:**
  - Headline renders as "Your thoughts, everywh", clipped at the viewport edge.
  - Subheadline lines end "zero-kno" and "lost or e"; nav "About" is cut to "Abo".
  - Hero graphic fills most of the remaining fold.
- **Evidence:** `persona-sceptic/screenshots/00-landing.png` · `persona-sceptic/session.log:5`
  > "Headline 'Your thoughts, everywhere.' and a purple picture that takes the whole screen."
- **Repro:**
  1. Open the home page at 390×844.
  2. Look at the right edge of the headline, subheadline and nav.
- **Fix:** Let the hero headline, subheadline and nav wrap within the viewport at 390px.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- Hero graphic on desktop shows leftover file-path text ("…a real capture serves assets/generated/hero.png") — looks like a fixture placeholder; no persona reacted to it.
- Whether a visitor reading the About FAQ first would understand faster — no persona took that route first.

## For other lenses
- Every plan says "Contact sales"; no price anywhere; evaluator gave up on the cost objective — conversion.
- "Contact sales" leads to a seven-field demo form with required phone number — conversion.
- Testimonials attributed to "a happy customer", "a user", "anonymous"; evaluator's interest died here at 01:25 — trust.
- Cookie bar "We use no tracking cookies" contradicts privacy page; partners unnamed — trust.
- "See it in action" dead click; /features.html 404; console "ReferenceError: nimbusBootstrap is not defined" — technical.
- 3.9 MB hero PNG; mobile LCP 5800 ms — technical.

## Coverage gaps
- Sceptic never opened /pricing.html or the demo form.
- No persona saw /features.html content (404).
- No tablet viewport tested.

## Appendices
- A. Persona debriefs — `persona-evaluator/persona-debrief.md`, `persona-sceptic/persona-debrief.md`
- B. Session timelines — `persona-evaluator/timeline.json`, `persona-sceptic/timeline.json`
- C. Screenshot index — evaluator 00–06, sceptic 00–02
