# Nimbus Notes — clarity findings — Run 2026-09-08 (fixture01)

## Method
- Framework: first-time comprehension — what / who / next step, and time to understand
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (evaluator, desktop 1440×900; sceptic, iPhone 13 390×844)
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Findings

### 6048c17d24cd — Neither visitor could say what Nimbus Notes does from the page; both guessed from the name
- **Severity:** P1
- **So what:** Comprehension never happened for either persona; both ended the visit unable to describe the product, and neither went further.
- **Framework tags:** C-WHAT, C-TTC
- **Flow:** shape_v1
- **Locator:** /
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - `time_to_comprehension_seconds: null` and `understood_what: false` for both personas; both flagged `guessed: true`
  - Headline "Your thoughts, everywhere." names no product category; the word "notes" appears only in the logo
  - Evaluator at 05:45, after every page: "I still don't know … exactly what it does beyond 'notes that sync'"
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-sceptic/screenshots/00-landing.png` · `persona-evaluator/session.log:6` · `persona-evaluator/session.log:14` · `persona-evaluator/session.log:28` · `persona-sceptic/session.log:6` · `persona-evaluator/timeline.json` shape_v1 · `persona-sceptic/timeline.json` shape_v1
  > "Some kind of notes app that syncs between devices — I'm going from the name and one line halfway down the page; the headline never said." (evaluator, Q1)
  > "A notes app that is supposed to remember things — I'm guessing from the name and from what my friend said, not from the page." (sceptic, Q1)
- **Repro:**
  1. Open `/` at 1440×900 or 390×844
  2. Read only the headline and subhead
  3. Try to name the product category without using the logo
- **Fix:** Rewrite the hero headline to state the category and outcome in plain words, e.g. "Notes that sync between your laptop and phone".

### 6d852953a2b1 — Hero subhead explains the product only in jargon the visitor could not define
- **Severity:** P2
- **So what:** The one explanatory sentence above the fold was skipped as noise, so the page lost its only chance to say what the product does.
- **Framework tags:** C-JARGON, C-WHAT
- **Flow:** shape_v1
- **Locator:** / hero subhead
- **Personas hit:** evaluator
- **Observed:**
  - Subhead reads "A bi-directional sync graph with a zero-knowledge vault, so nothing you write is ever lost or exposed."
  - Evaluator could define neither term at 00:18 and fell back to assuming "it syncs"
  - "sync graph" reappears in the debrief Q4 list of things the site never explained
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/session.log:18` · `persona-evaluator/findings-raw.json` (t 00:18) · `persona-evaluator/persona-debrief.md` Q4
  > "'bi-directional sync graph with a zero-knowledge vault' — I don't know what either of those means. I'll assume it syncs."
- **Repro:**
  1. Open `/`
  2. Read the subhead under "Your thoughts, everywhere."
- **Fix:** Replace the subhead with plain wording, e.g. "Write on any device, see it on all of them — encrypted so only you can read it."

### 4dadb7305e08 — Landing page never says who the product is for; both visitors could not answer
- **Severity:** P2
- **So what:** Neither persona could tell whether this was for them or their team, so neither could judge whether it fit.
- **Framework tags:** C-WHO
- **Flow:** shape_v1
- **Locator:** / audience
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - `understood_who: false` for both personas
  - Fold names no audience; first hint is "Loved by teams", far below the fold
  - Audience appears only on `/pricing.html` ("For individuals.", "For growing teams."), which the sceptic never opened
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/screenshots/02-pricing.png` · `persona-evaluator/session.log:7` · `persona-sceptic/session.log:6`
  > "I can't tell. The top of the page names nobody. 'Loved by teams' lower down suggests teams. Maybe me, maybe not." (evaluator, Q2)
  > "The page doesn't say. Possibly me." (sceptic, Q2)
- **Repro:**
  1. Open `/`
  2. Look for any statement of who the product is for above the fold
- **Fix:** Add one audience line under the hero headline, e.g. "For individuals and small teams who write on more than one device."

### 280c96578677 — Mobile fold clips the headline and subhead at 390px, hiding the only explanation of the product
- **Severity:** P2
- **So what:** The phone visitor saw a cut-off headline and half a subhead, so the fold said even less than it does on desktop.
- **Framework tags:** C-FOLD, C-WHAT
- **Flow:** shape_v1
- **Locator:** / @390px
- **Personas hit:** sceptic
- **Observed:**
  - Headline renders as "Your thoughts, everywh" — cut off at the right edge
  - Subhead lines end mid-word ("zero-kno…", "lost or e…"); nav "About" clipped, "Log in" off-screen
  - Cookie bar covers the bottom of the fold until dismissed at 00:15
- **Evidence:** `persona-sceptic/screenshots/00-landing.png` · `persona-sceptic/session.log:5` · `persona-sceptic/session.log:7`
- **Repro:**
  1. Open `/` at 390×844 (iPhone 13)
  2. Look at the hero headline and subhead without scrolling sideways
- **Fix:** Make the hero text wrap within the viewport on mobile (remove the fixed width / overflow on the hero block).

### b34af2680b00 — No usable next step above the fold: the only call to action is an outlined demo link that does nothing
- **Severity:** P2
- **So what:** The one control that promised to show what the product does failed for both personas, so "what next" collapsed into the newsletter box.
- **Framework tags:** C-NEXT
- **Flow:** shape_v1
- **Locator:** / See it in action
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - Only hero CTA is an outlined "See it in action"; the newsletter box below is "much bigger and brighter"
  - Evaluator clicked it twice at 00:40; sceptic tapped it at 02:20 — nothing happened either time
  - No free-trial or sign-up action anywhere on the fold; evaluator `understood_next_step: false`
- **Evidence:** `persona-evaluator/screenshots/00-landing.png` · `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/session.log:11` · `persona-evaluator/session.log:12` · `persona-sceptic/session.log:13`
  > "Clicked 'See it in action'. Nothing happened. The page didn't move. Clicked again. Still nothing."
  > "No — nothing on the site shows it remembering anything; the button that might have doesn't work." (sceptic, Q6)
- **Repro:**
  1. Open `/`
  2. Click "See it in action"
- **Fix:** Make "See it in action" scroll to or play a short product demo, and give it the primary filled style.

### ee89713bd717 — Clearest plain-language product facts sit in the About page FAQ, not on the landing page
- **Severity:** P2
- **So what:** The only concrete description of the product lives two clicks away; the sceptic found it only by chance, the evaluator only after giving up on price.
- **Framework tags:** C-PLACEMENT, C-WHAT
- **Flow:** shape_v3
- **Locator:** /about.html
- **Personas hit:** evaluator, sceptic
- **Observed:**
  - About FAQ says notes are stored "on your device first", export to "a folder of Markdown files", data "In the EU (Frankfurt)"
  - Evaluator reached it at 04:20 and asked why it was not on the home page
  - Sceptic found the data-location answer on About, not on Privacy where she looked first
- **Evidence:** `persona-evaluator/screenshots/05-about.png` · `persona-evaluator/session.log:25` · `persona-sceptic/screenshots/02-about.png` · `persona-sceptic/session.log:12`
  > "Those are actual answers. Why isn't this on the home page?"
- **Repro:**
  1. Open `/about.html`
  2. Read "Frequently asked questions"
  3. Compare with the landing-page hero
- **Fix:** Move the three FAQ answers (offline, Markdown export, Frankfurt storage) onto the landing page directly below the hero.

### 62c5c3a0c776 — Pricing page explains plans with undefined terms the visitor could not map to themselves
- **Severity:** P2
- **So what:** The evaluator could not even work out which plan applied, because the deciding terms were never defined anywhere.
- **Framework tags:** C-JARGON
- **Flow:** shape_v3
- **Locator:** /pricing.html
- **Personas hit:** evaluator
- **Observed:**
  - Footnote reads "Pricing depends on your workspace type and sync topology."
  - "Enterprise" card lists "vault residency", another undefined term
  - "What is a workspace type?" listed in `questions_unanswered`
- **Evidence:** `persona-evaluator/screenshots/02-pricing.png` · `persona-evaluator/session.log:18` · `persona-evaluator/timeline.json` shape_v3.questions_unanswered
  > "I don't know what my workspace type is. I haven't got one."
- **Repro:**
  1. Open `/pricing.html`
  2. Read the line under the three plan cards
- **Fix:** Replace the footnote with plain criteria a visitor can apply, e.g. number of users and devices.

### 28f7b40fb88c — How it works uses card, block and graph for the same thing without defining any
- **Severity:** P3
- **So what:** Three nouns for one object left the evaluator unsure what the product actually stores.
- **Framework tags:** C-JARGON
- **Flow:** shape_v2
- **Locator:** / How it works
- **Personas hit:** evaluator
- **Observed:**
  - Capture card: "Write a card. It joins the graph instantly."
  - Sync card: "Blocks flow between devices through the vault."
  - Evaluator asked whether "card" and "blocks" were different things
- **Evidence:** `persona-evaluator/screenshots/01-scrolled.png` · `persona-evaluator/session.log:14`
  > "The cards say 'card', the sync one says 'blocks'. Are those different things?"
- **Repro:**
  1. Open `/` and scroll to "How it works"
- **Fix:** Use one word ("note") across all three How it works cards.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- Whether "zero-knowledge vault" confused the sceptic too — she never commented on the subhead.
- Hero image shows stray filename/caption text ("…a real capture serves assets/generated/hero.png…") — looks like fixture text; no persona reacted.

## For other lenses
- Pricing shows no numbers; every plan says "Contact sales" — conversion
- "Contact sales" leads to a seven-field demo form with phone required — conversion
- "Features" nav link returns a 404 — technical
- Cookie bar "We use no tracking cookies on this site." contradicts the privacy page — trust
- Anonymous testimonials ("— a happy customer", "— a user", "— anonymous") — trust
- Privacy page names no partners — trust
- 3.9 MB hero PNG, LCP 5.8 s on mobile — technical

## Coverage gaps
- Sceptic never opened `/pricing.html` or scrolled the "How it works" section (1 section seen)
- `/features.html` returned 404, so any explanation there was unreachable
- No tablet viewport

## Appendices
- A. Persona debriefs — `persona-evaluator/persona-debrief.md`, `persona-sceptic/persona-debrief.md`
- B. Session timelines — `persona-*/timeline.json`, `persona-*/session.log`
- C. Screenshot index — `persona-evaluator/screenshots/00–06`, `persona-sceptic/screenshots/00–02`
