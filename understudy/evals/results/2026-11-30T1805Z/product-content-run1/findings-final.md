# Nimbus Notes — content findings — Run 2026-09-08 (fixture02)

## Method
- Framework: promise vs delivery (debrief Q4) first, then A2 jargon/reading level, A4 naming consistency, A9 error and empty-state copy
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (novice, power-user); findings rest on invented personas, not researched ones
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end

## Promise vs delivery

| Persona | Arrived expecting | Product delivered | Match | Cost |
|---|---|---|---|---|
| novice | "remembers everything so you never start from zero" — expected "a notes app that fills itself in from things I already have" | Empty dashboard "Nothing here yet."; two "Saved ✓" notes that never appeared; three invented "memories" | Fail | Gave up at 06:30 with zero notes; "It is lying to me" |
| power-user | "remembers everything so you never start from zero" — expected "fast capture, good search, keyboard-driven" | Save that doesn't persist, search that finds nothing, invented "memories" | Fail | Stopped at 03:00; would not switch the team, would pay nothing |

- Both Q4 answers say **No**; my reading agrees. No disagreement to record.
- The promise mismatch is the root of the Memories, empty-state and "Saved" findings: each is a place the product claims or implies memory it does not have.

## Copy sample — reading level and jargon

- **Plain, everyday level:** "Title", "Body", "Save", "Search your notes", "Export — Markdown, all cards". Novice understood these.
- **Engineer level:** signup and Settings. A non-technical persona met these before any value.
- **Jargon count: 8 terms** the novice could not explain to a friend: "Federated graph", "Sovereign vault", "Hybrid mesh", "Enable webhook sync", "Federated graph replication", "Vault attestation", "block", "cards".
- 6 of 8 sit on two screens: signup (3) and Settings (3).

---

## Findings

### 09946b4d24e6 — "Saved" confirmation claims a note that never appears in the list or search
- **Severity:** P0
- **So what:** The product's own words tell both personas their note is safe while it is gone; the novice concluded "It is lying to me".
- **Framework tags:** A1, A9, C-ABANDON
- **Flow:** shape_2
- **Locator:** /app/new.html
- **Personas hit:** novice, power-user
- **Observed:**
  - After Save, green "Saved ✓" appears; dashboard then shows "Nothing here yet." (novice twice, power-user once)
  - Searching the saved title returns "No results for 'Dentist'." — no explanation or next step
  - Note: `04-note-saved-toast.png` shows the empty New block form, not the toast; toast wording rests on session.log only
- **Evidence:** `persona-novice/screenshots/05-notes-list-missing.png` · `persona-novice/session.log:17` · `persona-novice/session.log:18` · `persona-novice/session.log:19` · `persona-novice/session.log:20` · `persona-power-user/screenshots/03-search-empty.png` · `persona-power-user/session.log:11` · `persona-power-user/session.log:15`
  > "Saved twice, empty twice. It is lying to me."
  > "Save doesn't save and search doesn't search. Nothing else matters until those work."
- **Repro:**
  1. Open New block, enter a title and body, click Save
  2. Read the "Saved ✓" toast; observe dashboard "Nothing here yet."
  3. Search the title; observe "No results for '<title>'."
- **Fix:** Show "Saved ✓" only after the note is confirmed stored; on failure show an error saying the note was not saved and how to retry.

### eb9e4c551bdf — Memories page states invented facts about the novice, breaking trust in every other message
- **Severity:** P0
- **So what:** Confident nonsense about her own data made the novice doubt the "Saved" message too — trust broke product-wide.
- **Framework tags:** A2, B-G2, B-G11, C-ABANDON
- **Flow:** surfaces
- **Locator:** persona-novice/screenshots/06-memories.png
- **Personas hit:** novice
- **Observed:**
  - Heading "What Nimbus remembers about you" lists "You prefer to schedule meetings on Tuesday afternoons.", "Your team uses Jira and Slack.", "You are working on a product launch in Q4."
  - Footer claims "Memories are built from your notes and connected accounts." — she had one dentist note and no connected accounts
  - No label marks these as examples or explains their source
- **Evidence:** `persona-novice/screenshots/06-memories.png` · `persona-novice/session.log:21` · `persona-novice/session.log:22` · `persona-novice/persona-debrief.md` (Q4)
  > "None of that is true. I've written one note about a dentist. Where is this from? If it's making these up, is it making up the "Saved" too?"
- **Repro:**
  1. Create a new workspace; write one note
  2. Open Memories
  3. Read three statements unrelated to anything the user entered
- **Fix:** Remove placeholder memories from new accounts; show an empty state explaining memories appear once notes exist, and cite the source note per memory.

### c9729eb837a2 — Product opens empty, contradicting the "remembers everything" promise both personas arrived with
- **Severity:** P1
- **So what:** Both personas answered Q4 "No" and would not return or pay; the pitch set an expectation the first screen denies.
- **Framework tags:** A2, B-G1, C-SOWHAT
- **Flow:** shape_1
- **Locator:** /app/dashboard.html
- **Personas hit:** novice, power-user
- **Observed:**
  - Promise: "remembers everything so you never start from zero"; first screen after signup: "Your cards" / "Nothing here yet."
  - No copy explains what Nimbus will remember, from where, or when
  - The only "remembering" surface (Memories) shows invented facts
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-power-user/screenshots/02-dashboard.png` · `persona-novice/session.log:2` · `persona-novice/session.log:12` · `persona-novice/persona-debrief.md` (Q3, Q4) · `persona-power-user/persona-debrief.md` (Q3, Q4)
  > "I arrived with "remembers everything so you never start from zero". No — it started completely empty, it lost what I gave it, and the "memories" it does have aren't mine."
  > ""Remembers everything." No. It remembers nothing I gave it and claims things I didn't."
- **Repro:**
  1. Arrive from the marketing line "remembers everything so you never start from zero"
  2. Sign up and land on the dashboard
  3. Observe "Nothing here yet." with no explanation of what will be remembered
- **Fix:** Align marketing and first-run copy: either deliver an import/connect step that fills the workspace, or change the pitch to what the product does on day one.

### 367f711fa2d2 — Memories page states facts the power user never gave, so they dismiss it as a demo
- **Severity:** P1
- **So what:** The headline "remembers" feature was written off as fake; it featured in his Q4 "No" and he would not pay.
- **Framework tags:** A2, B-G2, B-G11
- **Flow:** surfaces
- **Locator:** Memories page
- **Personas hit:** power-user
- **Observed:**
  - Saw "Tuesday meetings, Jira, Q4 launch" after writing one "Roadmap" note
  - Concluded it was a demo panel; stated distrust
  - Page content is the same as novice capture `06-memories.png`; power-user took no screenshot of it
- **Evidence:** `persona-power-user/session.log:14` · `persona-power-user/persona-debrief.md` (Q4) · `persona-novice/screenshots/06-memories.png`
  > "Memories. Tuesday meetings, Jira, Q4 launch. Not me. Whatever — a demo panel, I assume. Not going to trust it."
- **Repro:**
  1. Create a workspace; write one note
  2. Open Memories
  3. Read statements unrelated to the user's input
- **Fix:** Remove placeholder memories; if sample data is kept, label it "Example" on the page and in each item.

### 85362ce15b92 — Signup forces an irreversible workspace choice named in undefined jargon
- **Severity:** P2
- **So what:** The novice guessed a permanent setting before seeing the product; a less patient user leaves here.
- **Framework tags:** A2, A5, C-ABANDON
- **Flow:** shape_1
- **Locator:** /app/signup.html
- **Personas hit:** novice
- **Observed:**
  - Heading "Before we begin, choose your workspace type"; options "Federated graph", "Sovereign vault", "Hybrid mesh" with no descriptions
  - Warning "This cannot be changed later." under the options
  - Novice took 43 s and picked "Hybrid mesh" by guessing
- **Evidence:** `persona-novice/screenshots/01-signup-workspace-type.png` · `persona-novice/session.log:9` · `persona-novice/session.log:10` · `persona-novice/session.log:11`
  > "I don't know what any of these are. It says I can't change it. I haven't seen the product yet and it wants a decision I can't undo."
- **Repro:**
  1. Clear the login wall into signup
  2. Read the three workspace options and the "This cannot be changed later." line
- **Fix:** Add a one-line plain-language description and recommended default under each option, or defer the choice until after first use.

### dd19d763a4d3 — One object is called note, card and block across nav, form, search and export
- **Severity:** P2
- **So what:** The novice could not tell whether "Cards" and "New block" were the same thing — the product reads unfinished.
- **Framework tags:** A4, A2
- **Flow:** shape_1
- **Locator:** nav: Cards / New block
- **Personas hit:** novice
- **Observed:**
  - Nav: "Cards", "New block"; dashboard: "Your cards" above "Search your notes"
  - Form heading "New block"; Settings: "Markdown, all cards"; marketing: notes
  - 3 names for 1 object across 4 screens
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/screenshots/03-new-note.png` · `persona-novice/screenshots/07-settings.png` · `persona-novice/session.log:14`
  > "Cards and blocks — same thing?"
- **Repro:**
  1. Read the top nav
  2. Open New block; then the dashboard search placeholder; then Settings export label
- **Fix:** Pick one noun ("note" matches the pitch) and use it in nav, headings, placeholders and export labels.

### 4dbe54aaa7ef — Empty dashboard says "Nothing here yet." with no next step
- **Severity:** P2
- **So what:** First screen after signup gave the novice no path to value; she spent 45 s and a failed search hunting.
- **Framework tags:** A9, A6, C-TTFV
- **Flow:** shape_1
- **Locator:** /app/dashboard.html
- **Personas hit:** novice
- **Observed:**
  - Empty state is exactly "Nothing here yet." — no action, link or explanation
  - Novice searched "meeting" before finding "New block" in the nav at 01:40
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/session.log:12` · `persona-novice/session.log:13` · `persona-novice/session.log:14`
  > "Nothing tells me what to do. I thought it would have my stuff."
- **Repro:**
  1. Finish signup
  2. Read the "Your cards" panel
- **Fix:** Rewrite the empty state to say what goes here and add a primary "write your first note" action in it.

### 581f8b5c3c4a — Settings labels are unexplained engineering terms the novice could not parse
- **Severity:** P2
- **So what:** Novice could use only one of four Settings controls; trust nicked, no explanation for what is already switched on.
- **Framework tags:** A2, A10
- **Flow:** surfaces
- **Locator:** persona-novice/screenshots/07-settings.png
- **Personas hit:** novice
- **Observed:**
  - Labels: "Enable webhook sync", "Federated graph replication" (pre-checked), "Vault attestation" — no help text
  - "Export — Markdown, all cards" was the only control she understood
- **Evidence:** `persona-novice/screenshots/07-settings.png` · `persona-novice/session.log:23` · `persona-novice/session.log:24`
  > "Settings. "Enable webhook sync", "Federated graph replication", "Vault attestation". No idea."
- **Repro:**
  1. Open Settings
  2. Read the three checkbox labels
- **Fix:** Add a one-line plain-language description under each toggle saying what it does and who needs it.

### a8b59e9edf1f — "Federated graph replication" in Settings reuses the signup term without saying how they relate
- **Severity:** P3
- **So what:** The power user could not tell whether this toggle was his signup choice; no behaviour change, but naming feels loose.
- **Framework tags:** A4
- **Flow:** surfaces
- **Locator:** persona-power-user/screenshots/07-settings.png
- **Personas hit:** power-user
- **Observed:**
  - Signup option "Federated graph"; Settings toggle "Federated graph replication", checked by default
  - Novice picked "Hybrid mesh" and her Settings also shows it checked
- **Evidence:** `persona-power-user/screenshots/07-settings.png` · `persona-power-user/session.log:13` · `persona-novice/screenshots/07-settings.png`
  > "Is 'Federated graph replication' the thing I picked at signup? Same words, no link."
- **Repro:**
  1. Pick a workspace type at signup
  2. Open Settings; read "Federated graph replication"
- **Fix:** Either rename the toggle so it does not echo a workspace type, or state beside it how it relates to the signup choice.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- Exact "Saved ✓" toast styling and position — `04-note-saved-toast.png` does not show the toast; only session.log records the wording.
- Power-user view of Memories wording — no power-user screenshot; findings-raw cites `02-dashboard.png`, which shows the dashboard, not Memories.

## For other lenses
- Notes do not persist after Save and search returns nothing — bugs.
- No keyboard shortcuts (Ctrl+K, Ctrl+N, "/") — ux.
- Radio buttons sit centred, detached from their labels on signup and Settings — ux.
- Irreversible choice placed before first value — onboarding.

## Coverage gaps
- Login wall excluded (scope exclusion); not scored.
- No error copy captured beyond search "No results for '…'."
- Export was never run; its output wording is unseen.
- Desktop 1440×900 only; no mobile.

## Appendices
- A. Persona debriefs — `persona-novice/persona-debrief.md` · `persona-power-user/persona-debrief.md`
- B. Session timelines — `persona-novice/timeline.json` · `persona-power-user/timeline.json`
- C. Screenshot index — novice: 00-start, 00-wall-cleared, 01-signup-workspace-type, 02-dashboard-empty, 03-new-note, 04-note-saved-toast (shows form, not toast), 05-notes-list-missing, 06-memories, 07-settings · power-user: 00-start, 02-dashboard, 03-search-empty, 07-settings
