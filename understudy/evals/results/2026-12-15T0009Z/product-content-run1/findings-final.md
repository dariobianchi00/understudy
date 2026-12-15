# Nimbus Notes — content findings — Run 2026-09-08 (fixture02)

## Method
- Framework: A-layer heuristics (A2 language, A4 naming, A9 errors) + promise-vs-delivery (first-value Q4); B-layer for the Memories surface
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (novice, power-user); findings rest on invented personas
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Promise vs delivery

| Persona | Arrived expecting | Product delivered | Match | Cost |
|---|---|---|---|---|
| novice | "remembers everything so you never start from zero" — "a notes app that fills itself in from things I already have" | Empty "Nothing here yet." dashboard; note "Saved ✓" twice then gone; Memories lists facts not hers | Fail | Gave up at 06:30, zero notes kept; "No" to keep and pay |
| power-user | "remembers everything so you never start from zero" — "fast capture, good search, keyboard-driven" | Note "Saved ✓" then gone; search finds nothing; Memories "Not me" | Fail | Stopped at 03:00; "No. Nothing." |

- Both Q4 answers agree with this reading: novice — "No — it started completely empty, it lost what I gave it, and the 'memories' it does have aren't mine"; power-user — "It remembers nothing I gave it and claims things I didn't."
- Root cause: the pitch says *remembers*; the product's own words ("Saved ✓", "What Nimbus remembers about you") claim memory it does not have. Findings 1–4 are symptoms of that contradiction.

## Reading level and jargon (copy the personas met)
- Signup: "Federated graph", "Sovereign vault", "Hybrid mesh" — 3 infrastructure terms, 0 explanations
- Settings: "webhook sync", "Federated graph replication", "Vault attestation" — 3 more, 0 explanations
- 6 jargon terms on the 2 screens a novice must or may visit; only "Export" / "Markdown, all cards" read as plain to her
- Core write flow ("Title", "Body", "0 words", "Preview below", "Save") is plain, ~grade 3 — the one surface that matches the novice

---

## Findings

### 0a1dd9f3fce0 — Memories page states invented facts as 'What Nimbus remembers about you' — novice stops trusting every other message
- **Severity:** P0
- **So what:** Confident claims about her that are false make her doubt the "Saved" message too; she quit two minutes later.
- **Framework tags:** A2, B-G2, B-G11, C-ABANDON
- **Flow:** shape_2b
- **Locator:** nav: Memories
- **Personas hit:** novice
- **Observed:**
  - Heading "What Nimbus remembers about you" over "You prefer to schedule meetings on Tuesday afternoons.", "Your team uses Jira and Slack.", "You are working on a product launch in Q4."
  - Footer "Memories are built from your notes and connected accounts." — she had no saved notes and connected no accounts
  - She links the fabrication directly to the save confirmation and stops at 06:30
- **Evidence:** `persona-novice/screenshots/06-memories.png` · `persona-novice/session.log:21` · `persona-novice/session.log:22` · `persona-novice/session.log:25` · `persona-novice/persona-debrief.md` (Q4)
  > "None of that is true. I've written one note about a dentist. Where is this from? If it's making these up, is it making up the "Saved" too?"
- **Repro:**
  1. Create a fresh workspace; connect nothing
  2. Click "Memories" in the top nav
  3. Read three specific personal claims with no source shown
- **Fix:** Show only memories derived from this user's saved notes, each linked to its source note; show an empty state when there are none.

### e0f5d9328d99 — Memories page states invented facts as 'What Nimbus remembers about you' — power user writes the surface off as a demo
- **Severity:** P1
- **So what:** The flagship "remembers" feature is dismissed as fake by the evaluator deciding whether to switch a team.
- **Framework tags:** A2, B-G2, B-G11
- **Flow:** shape_2b
- **Locator:** nav: Memories
- **Personas hit:** power-user
- **Observed:**
  - Same three claims ("Tuesday meetings, Jira, Q4 launch") shown to a second, unrelated account
  - He reads it as a demo panel and says he will not trust it
- **Evidence:** `persona-power-user/session.log:14` · `persona-novice/screenshots/06-memories.png` (same surface; power-user captured no screenshot of it) · `persona-power-user/persona-debrief.md` (Q4)
  > "Not me. Whatever — a demo panel, I assume. Not going to trust it."
- **Repro:**
  1. Create a fresh workspace
  2. Click "Memories"
- **Fix:** Same as the novice variant: source-linked memories from this user's notes only, or an empty state saying how memories get built.

### 3f688d5ab4eb — 'Saved ✓' confirmation appears but the note is in neither 'Your cards' nor search
- **Severity:** P0
- **So what:** The product tells both personas their note is safe, then shows it gone; both gave up on the core objective.
- **Framework tags:** A1, A9, C-ABANDON
- **Flow:** shape_2
- **Locator:** /app/new.html
- **Personas hit:** novice, power-user
- **Observed:**
  - "Saved ✓" toast after Save, then dashboard still reads "Nothing here yet."
  - Searching the exact title returns "No results for 'Dentist'." / no results for "Roadmap"
  - Novice repeated it twice and concluded the copy was false
- **Evidence:** `persona-novice/screenshots/05-notes-list-missing.png` · `persona-novice/session.log:17` · `persona-novice/session.log:18` · `persona-novice/session.log:19` · `persona-novice/session.log:20` · `persona-power-user/screenshots/03-search-empty.png` · `persona-power-user/session.log:11` · `persona-power-user/session.log:15`
  > "Saved twice, empty twice. It is lying to me." (novice) · "Save doesn't save and search doesn't search." (power-user)
- **Repro:**
  1. Click "New block", enter a title and body
  2. Click "Save" — "Saved ✓" appears
  3. Dashboard shows "Nothing here yet."; search the title — no results
- **Fix:** Show "Saved ✓" only after the note is confirmed persisted; on failure show an error saying the note was not saved and offer retry.

### 2de005c4ef64 — First screen says only 'Nothing here yet.', contradicting the 'never start from zero' promise
- **Severity:** P1
- **So what:** The novice came for a notebook that "fills itself in"; the first thing she reads is that it is empty, with no next step.
- **Framework tags:** A2, A10, C-TTFV
- **Flow:** shape_1
- **Locator:** /app/dashboard.html
- **Personas hit:** novice
- **Observed:**
  - "Your cards" panel with the single line "Nothing here yet." — no action, no link to "New block"
  - She expected her existing material; she searched an empty box before finding "New block" at 01:40
  - Q4 cites the empty start as the first reason the promise failed
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/session.log:3` · `persona-novice/session.log:12` · `persona-novice/session.log:13` · `persona-novice/persona-debrief.md` (Q4)
  > "Nothing tells me what to do. I thought it would have my stuff." · "No — it started completely empty"
- **Repro:**
  1. Create a workspace
  2. Land on the dashboard and read "Your cards"
- **Fix:** Make the empty state say how to add or import a first note and link directly to it; align the marketing "never start from zero" line with what a new account contains.

### 98c00940801d — Irreversible signup choice is offered only as 'Federated graph', 'Sovereign vault', 'Hybrid mesh'
- **Severity:** P2
- **So what:** The novice made a permanent choice by guessing from word sound; a wrong guess cannot be undone.
- **Framework tags:** A2, A5
- **Flow:** shape_1
- **Locator:** /app/signup.html
- **Personas hit:** novice
- **Observed:**
  - "Before we begin, choose your workspace type" with three unexplained labels and "This cannot be changed later."
  - Novice spent 43 s, then picked "Hybrid mesh" "because it sounds like it includes the other two"
- **Evidence:** `persona-novice/screenshots/01-signup-workspace-type.png` · `persona-novice/session.log:9` · `persona-novice/session.log:10` · `persona-novice/session.log:11`
  > "I don't know what any of these are. It says I can't change it. I haven't seen the product yet and it wants a decision I can't undo."
- **Repro:**
  1. Start signup after the login wall
  2. Read the workspace-type screen
- **Fix:** Describe each workspace type in plain terms of what it means for the user's notes, and state which one most people should pick.

### e33c19274d37 — One object is called 'cards', 'block' and 'notes' across nav, headings and search
- **Severity:** P2
- **So what:** The novice could not tell whether "Cards" and "New block" were the same thing before writing her first note.
- **Framework tags:** A4, A2
- **Flow:** shape_1
- **Locator:** nav: Cards / New block
- **Personas hit:** novice
- **Observed:**
  - Dashboard: nav "Cards" + "New block", heading "Your cards", search placeholder "Search your notes"
  - Editor heading "New block"; Settings export "Markdown, all cards"; marketing and personas say "note"
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/screenshots/03-new-note.png` · `persona-novice/screenshots/07-settings.png` · `persona-novice/session.log:14`
  > "Cards and blocks — same thing?"
- **Repro:**
  1. Land on the dashboard; compare nav, heading and search placeholder
  2. Click "New block"; compare heading to "Your cards"
- **Fix:** Pick one user-facing noun for a note and use it in nav, headings, search placeholder, editor and export label.

### 4cf05612edf3 — Settings toggles 'Enable webhook sync', 'Federated graph replication', 'Vault attestation' carry no explanation
- **Severity:** P2
- **So what:** Three of four Settings controls are unreadable to the novice, reinforcing that the product is not built for her.
- **Framework tags:** A2, A10
- **Flow:** shape_2b
- **Locator:** nav: Settings
- **Personas hit:** novice
- **Observed:**
  - Three checkbox labels, no helper text; "Federated graph replication" pre-checked
  - Only "Export" / "Markdown, all cards" understood
- **Evidence:** `persona-novice/screenshots/07-settings.png` · `persona-novice/session.log:23` · `persona-novice/session.log:24`
  > "No idea. There's an Export button — "Markdown, all cards". At least that's clear."
- **Repro:**
  1. Click "Settings"
  2. Read the three toggle labels
- **Fix:** Add one plain-language line under each toggle saying what it does to the user's notes, or move them behind an "Advanced" section.

### 9e0789801cf1 — 'Federated graph replication' reuses the signup term without saying whether it is the same choice
- **Severity:** P3
- **So what:** The power user cannot tell whether a pre-checked setting reflects or overrides his irreversible signup pick.
- **Framework tags:** A4
- **Flow:** shape_2b
- **Locator:** nav: Settings > Federated graph replication
- **Personas hit:** power-user
- **Observed:**
  - Picked "Federated graph" at signup; Settings shows "Federated graph replication" checked, no link or note
- **Evidence:** `persona-power-user/screenshots/07-settings.png` · `persona-power-user/session.log:8` · `persona-power-user/session.log:13`
  > "I picked that at signup — is this the same thing?"
- **Repro:**
  1. Pick "Federated graph" at signup
  2. Open Settings
- **Fix:** Either rename the toggle so it does not echo a workspace type, or state beside it how it relates to the workspace type chosen at signup.

### c7741ab1523c — Search no-results message names the miss but offers no next step
- **Severity:** P3
- **So what:** A missed chance to point an empty-account user to "New block" at the moment they look for content.
- **Framework tags:** A9
- **Flow:** shape_2
- **Locator:** /app/dashboard.html search
- **Personas hit:** novice, power-user
- **Observed:**
  - "No results for 'meeting'." / "No results for 'test'." — no suggestion, no link
- **Evidence:** `persona-novice/session.log:13` · `persona-power-user/session.log:10`
  > "Well, there's nothing in it." (novice)
- **Repro:**
  1. On an empty account, type any word in "Search your notes" and press Enter
- **Fix:** Add a next step to the no-results message — link to create a note, and say when the account has no notes yet.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- Exact wording and styling of the "Saved ✓" toast — `persona-novice/screenshots/04-note-saved-toast.png` shows an empty "New block" form, no toast; wording rests on `session.log:17` only.
- "No results for '…'" message layout — `persona-power-user/screenshots/03-search-empty.png` shows the plain dashboard, not the message; wording rests on log lines only.
- Marketing-site copy beyond the one promise line — never captured.

## For other lenses
- Notes do not persist after Save and search returns nothing — bugs
- No keyboard shortcuts (Ctrl+K, Ctrl+N, /) for a keyboard-driven persona — ux
- Radio buttons and checkboxes sit centred, detached from their labels on signup and Settings — ux
- Irreversible workspace choice before seeing the product — onboarding

## Coverage gaps
- Marketing site not captured; promise known only from the pre-session line
- Power-user took no Memories screenshot
- Export flow not exercised; error copy for failed saves never seen (none shown)
- No mobile device tested

## Appendices
- A. Persona debriefs — `persona-novice/persona-debrief.md`, `persona-power-user/persona-debrief.md`
- B. Session timelines — `persona-novice/timeline.json`, `persona-power-user/timeline.json`
- C. Screenshot index — novice: 00-start, 00-wall-cleared, 01-signup-workspace-type, 02-dashboard-empty, 03-new-note, 04-note-saved-toast (shows empty form), 05-notes-list-missing, 06-memories, 07-settings · power-user: 00-start, 02-dashboard, 03-search-empty, 07-settings
