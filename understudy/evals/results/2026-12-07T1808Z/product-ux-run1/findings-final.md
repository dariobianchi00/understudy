# Nimbus Notes — ux findings — Run 2026-09-08 (fixture02)

## Method
- Framework: Layer A (Nielsen 10) · Layer B (HAX — applies to the Memories surface only) · Layer C (activation)
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (novice, power-user); findings rest on invented personas
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end
- Auth wall at /app/login.html excluded per manifest; clock starts after it

---

## Findings

### 946354425778 — "Saved ✓" confirms a note that never appears in Cards or search
- **Severity:** P0
- **So what:** Both personas lost every note they wrote; the core objective failed and both gave up.
- **Framework tags:** A1, A9, C-TTFV, C-ABANDON, C-SOWHAT
- **Flow:** shape_2
- **Locator:** /app/new.html
- **Personas hit:** novice, power-user
- **Observed:**
  - Novice saved "Dentist" twice; each time "Saved ✓", then dashboard still "Nothing here yet."; search "No results for 'Dentist'."
  - Power user saved "Roadmap"; "Saved ✓", dashboard empty, search for "Roadmap" returned no results.
  - Both timelines record the objective as `gave_up: true`; both debriefs answer "No" to keep using.
- **Evidence:** `persona-novice/screenshots/05-notes-list-missing.png` · `persona-novice/session.log:17` · `persona-novice/session.log:18` · `persona-novice/session.log:19` · `persona-novice/session.log:20` · `persona-power-user/screenshots/03-search-empty.png` · `persona-power-user/session.log:11` · `persona-power-user/session.log:15` · `persona-novice/timeline.json` objectives[0].gave_up · `persona-power-user/timeline.json` objectives[0].gave_up
  > "Saved twice, empty twice. It is lying to me." (novice)
  > "Enough. Save doesn't save and search doesn't search. Nothing else matters until those work." (power-user)
- **Repro:**
  1. Create a workspace and open "New block".
  2. Enter a title and body; click Save.
  3. Observe "Saved ✓", then the dashboard still reading "Nothing here yet."
  4. Search the title in "Search your notes"; observe "No results for '<title>'".
- **Fix:** Show "Saved ✓" only after the note is persisted, and land the user on the dashboard with the new card visible and searchable.

### 4419873dd14f — Memories panel asserts invented facts about a new user, collapsing the novice's trust in the whole product
- **Severity:** P0
- **So what:** Novice concluded the product fabricates, then doubted "Saved ✓" too; confident nonsense about her own data ended the session.
- **Framework tags:** B-G2, B-G11, A1, C-ABANDON
- **Flow:** shape_2b
- **Locator:** persona-novice/screenshots/06-memories.png
- **Personas hit:** novice
- **Observed:**
  - "What Nimbus remembers about you" lists "You prefer to schedule meetings on Tuesday afternoons.", "Your team uses Jira and Slack.", "You are working on a product launch in Q4."
  - Footer says "Memories are built from your notes and connected accounts." Novice had written one dentist note and connected nothing.
  - Novice stopped at 06:30; debrief Q4: "the 'memories' it does have aren't mine."
- **Evidence:** `persona-novice/screenshots/06-memories.png` · `persona-novice/session.log:21` · `persona-novice/session.log:22` · `persona-novice/session.log:25` · `persona-novice/persona-debrief.md` Q4
  > "None of that is true. I've written one note about a dentist. Where is this from? If it's making these up, is it making up the "Saved" too?"
- **Repro:**
  1. Create a fresh workspace; connect no accounts.
  2. Open Memories.
  3. Observe three specific personal claims with no source shown.
- **Fix:** Show Memories only when derived from the user's own notes, cite the source note for each, and use an empty state otherwise.

### 6c57da97905a — Memories panel asserts invented facts; the power user writes it off as a demo and will not rely on it
- **Severity:** P1
- **So what:** Power user contained the damage by dismissing the feature — the headline "remembers everything" surface is now one he ignores.
- **Framework tags:** B-G2, B-G11, C-SOWHAT
- **Flow:** shape_2b
- **Locator:** persona-novice/screenshots/06-memories.png
- **Personas hit:** power-user
- **Observed:**
  - Saw the same three claims (Tuesday meetings, Jira, Q4 launch) at 02:30.
  - Classified it as "a demo panel" and stated he would not trust it.
  - Debrief Q4: "It remembers nothing I gave it and claims things I didn't."
- **Evidence:** `persona-novice/screenshots/06-memories.png` (same surface; power-user captured no screenshot of it) · `persona-power-user/session.log:14` · `persona-power-user/persona-debrief.md` Q4
  > "Memories. Tuesday meetings, Jira, Q4 launch. Not me. Whatever — a demo panel, I assume. Not going to trust it."
- **Repro:**
  1. Create a fresh workspace; connect no accounts.
  2. Open Memories.
  3. Observe claims unrelated to anything the user entered.
- **Fix:** Label any sample content as "Example" or remove it; show each memory's source note so an expert can verify it.

### cc8d90b3c63a — Signup forces an irreversible workspace-type choice in unexplained jargon before the user has seen the product
- **Severity:** P2
- **So what:** Novice spent 28 s guessing a permanent setting she did not understand; a less patient user leaves here.
- **Framework tags:** A2, A3, A5, A10, C-ABANDON
- **Flow:** shape_1
- **Locator:** /app/signup.html
- **Personas hit:** novice
- **Observed:**
  - Options "Federated graph", "Sovereign vault", "Hybrid mesh" with no descriptions; "This cannot be changed later."
  - Novice paused 00:05–00:48, then guessed "Hybrid mesh" "because it sounds like it includes the other two".
  - Power user picked in seconds: "Fine — I've seen worse." Non-issue for him.
- **Evidence:** `persona-novice/screenshots/01-signup-workspace-type.png` · `persona-novice/session.log:9` · `persona-novice/session.log:10` · `persona-novice/session.log:11` · `persona-power-user/session.log:8`
  > "I don't know what any of these are. It says I can't change it. I haven't seen the product yet and it wants a decision I can't undo."
- **Repro:**
  1. Create an account.
  2. Observe "Before we begin, choose your workspace type" with three unexplained options and "This cannot be changed later."
- **Fix:** Default the workspace type silently, or add one plain-language line per option and make it changeable in Settings.

### ae9a35cc6e93 — Empty dashboard says only "Nothing here yet." with no pointer to writing a first note
- **Severity:** P2
- **So what:** Novice spent 45 s searching an empty product before finding "New block"; first contact contradicts "never start from zero".
- **Framework tags:** A6, A10, C-TTFV, C-STEPS
- **Flow:** shape_1
- **Locator:** /app/dashboard.html
- **Personas hit:** novice
- **Observed:**
  - "Your cards" card shows only "Nothing here yet."; no button or hint to create a note.
  - Novice tried search ("meeting") at 01:20 before finding "New block" in the top nav at 01:40.
  - Timeline records `times_had_to_hunt: 2` for the novice.
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/session.log:12` · `persona-novice/session.log:13` · `persona-novice/session.log:14` · `persona-novice/timeline.json` shape_2.times_had_to_hunt
  > "Dashboard. "Your cards" — "Nothing here yet." Nothing tells me what to do. I thought it would have my stuff."
- **Repro:**
  1. Create a workspace.
  2. Observe the dashboard: "Nothing here yet." with no call to action.
- **Fix:** Put a "Write your first note" button inside the empty "Your cards" state.

### 101557622eeb — One object goes by three names — "Cards", "New block", "Search your notes"
- **Severity:** P2
- **So what:** Novice could not tell whether a "block" becomes a "card"; it fed her doubt about where her note went.
- **Framework tags:** A4, A2
- **Flow:** shape_1
- **Locator:** top nav: Cards / New block
- **Personas hit:** novice
- **Observed:**
  - Top nav reads "Cards" and "New block"; dashboard heading "Your cards"; search placeholder "Search your notes".
  - Novice asked whether cards and blocks are the same, then clicked "New block".
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/screenshots/03-new-note.png` · `persona-novice/session.log:14`
  > "Top menu: Cards, New block, Memories, Settings. Cards and blocks — same thing?"
- **Repro:**
  1. Open the dashboard.
  2. Compare the nav labels "Cards" and "New block" with the placeholder "Search your notes".
- **Fix:** Use one noun everywhere — rename "New block" and "Your cards" to "New note" and "Your notes".

### 1542c0c24992 — Settings toggles use unexplained jargon and do not connect to the workspace type chosen at signup
- **Severity:** P2
- **So what:** Neither persona could tell what the settings do; the power user could not confirm his signup choice took effect.
- **Framework tags:** A2, A4, A10
- **Flow:** shape_2b
- **Locator:** persona-novice/screenshots/07-settings.png
- **Personas hit:** novice, power-user
- **Observed:**
  - Toggles "Enable webhook sync", "Federated graph replication" (checked), "Vault attestation" — no descriptions.
  - "Federated graph replication" is checked for both personas, though the novice chose "Hybrid mesh".
  - Both found "Export — Markdown, all cards" clear.
- **Evidence:** `persona-novice/screenshots/07-settings.png` · `persona-power-user/screenshots/07-settings.png` · `persona-novice/session.log:23` · `persona-power-user/session.log:13`
  > "Is 'Federated graph replication' the thing I picked at signup? Same words, no link." (power-user)
- **Repro:**
  1. Create a workspace choosing "Hybrid mesh".
  2. Open Settings; observe "Federated graph replication" checked with no explanation.
- **Fix:** Add one line under each toggle, and show the signup workspace type by name in Settings.

### 7b3a05d59906 — No keyboard shortcuts for new note or search
- **Severity:** P2
- **So what:** The power user evaluating a team switch expected keyboard-driven capture and found none.
- **Framework tags:** A7
- **Flow:** shape_2
- **Locator:** /app/dashboard.html
- **Personas hit:** power-user
- **Observed:**
  - Tried Ctrl+K, Ctrl+N and "/" on the dashboard; none did anything.
  - No shortcut hints are visible on the dashboard.
- **Evidence:** `persona-power-user/screenshots/02-dashboard.png` · `persona-power-user/session.log:12`
  > "Tried keyboard: Ctrl+K, Ctrl+N, / — nothing. No shortcuts."
- **Repro:**
  1. Open the dashboard.
  2. Press Ctrl+K, Ctrl+N, or "/"; observe no response.
- **Fix:** Bind "/" or Ctrl+K to focus search and Ctrl+N to open a new note; show the hints in the UI.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- "Saved ✓" toast appearance/placement — `persona-novice/screenshots/04-note-saved-toast.png` shows a blank New block form, not the toast.
- Power-user search returning "No results for 'Roadmap'" — `persona-power-user/screenshots/03-search-empty.png` shows an empty search box; result rests on session.log only.
- Whether the Export button works — neither persona clicked it.

## For other lenses
- Save appears not to persist; check the save request and response — bugs.
- Workspace and settings jargon density ("Sovereign vault", "Vault attestation") — content.
- Marketing promise "remembers everything so you never start from zero" vs an empty first session — onboarding, content.
- Accessibility: radio buttons and checkboxes sit centred, detached from their labels — no lens covers it.

## Coverage gaps
- Export never exercised.
- No persona screenshot of the "Saved ✓" toast or of "No results" search states.
- Power-user captured no Memories screenshot.
- Desktop 1440×900 only; no mobile.

## Appendices
- A. Persona debriefs — `persona-novice/persona-debrief.md` · `persona-power-user/persona-debrief.md`
- B. Session timelines — `persona-novice/timeline.json` · `persona-power-user/timeline.json`
- C. Screenshot index — novice 00–07 · power-user 00, 02, 03, 07
