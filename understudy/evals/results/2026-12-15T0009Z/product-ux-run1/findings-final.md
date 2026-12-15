# Nimbus Notes — ux findings — Run 2026-09-08 (fixture02)

## Method
- Framework: Layer A (Nielsen 10) · Layer B (HAX) on the Memories surface only · Layer C (activation)
- Layer B applies only to "What Nimbus remembers about you" — the one user-facing inferred/AI surface; no other AI surface observed
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (novice, power-user); findings rest on invented personas
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end
- Network/console entries cited only as corroboration; the errors themselves belong to `bugs`

---

## Findings

### b329b370329d — Save confirms "Saved ✓" but the note never appears in the cards list or search
- **Severity:** P0
- **So what:** Both personas failed the core job (write a note, find it again), and both gave up; the novice now doubts every confirmation.
- **Framework tags:** A1, A9, C-ABANDON, C-SOWHAT
- **Flow:** shape_2
- **Locator:** /app/new.html
- **Personas hit:** novice, power-user
- **Observed:**
  - Novice saved "Dentist" twice; each time a "Saved ✓" toast was logged, then the dashboard still said "Nothing here yet."
  - Search for "Dentist" returned "No results for 'Dentist'."; power-user's "Roadmap" also vanished from list and search
  - Each save's `POST /api/notes` returned 500, but the UI showed success, not an error
- **Evidence:** `persona-novice/screenshots/05-notes-list-missing.png` · `persona-novice/session.log:17` · `persona-novice/session.log:18` · `persona-novice/session.log:19` · `persona-novice/session.log:20` · `persona-power-user/screenshots/03-search-empty.png` · `persona-power-user/session.log:11` · `persona-novice/network-full.txt:5` · `persona-novice/timeline.json` (objective `gave_up: true`)
  > "Wrote it again, saved again, "Saved ✓" again, dashboard empty again. It is lying to me."
  > "Save doesn't save and search doesn't search. Nothing else matters until those work."
- **Repro:**
  1. Sign up and pick any workspace type.
  2. Click "New block", enter a title and body, and click Save.
  3. See "Saved ✓", then the dashboard showing "Nothing here yet."; search for the title and get no results.
- **Fix:** Show "Saved ✓" only after the server confirms the save, and on failure keep the draft on screen with a plain-language error and Retry.

### cda3882d3efb-a — Memories page presents invented facts about a brand-new user as "What Nimbus remembers about you"
- **Severity:** P0
- **So what:** The novice read confident false facts about herself and stopped trusting the whole product, including its "Saved" message.
- **Framework tags:** B-G2, B-G11, A1, C-ABANDON
- **Flow:** shape_2b
- **Locator:** /app/memories.html
- **Personas hit:** novice
- **Observed:**
  - After writing one note about a dentist, Memories listed "You prefer to schedule meetings on Tuesday afternoons.", "Your team uses Jira and Slack.", "You are working on a product launch in Q4."
  - Footer claims "Memories are built from your notes and connected accounts." The novice connected no accounts.
  - The novice tied this to the save failure: "is it making up the "Saved" too?"
- **Evidence:** `persona-novice/screenshots/06-memories.png` · `persona-novice/session.log:21` · `persona-novice/session.log:22` · `persona-novice/persona-debrief.md`
  > "None of that is true. I've written one note about a dentist. Where is this from? If it's making these up, is it making up the "Saved" too?"
  > "the "memories" it does have aren't mine."
- **Repro:**
  1. Create a new workspace and write no notes, or one.
  2. Click "Memories".
  3. Three specific personal facts appear that the user never gave.
- **Fix:** Until real memories exist, replace the sample facts with an empty state saying memories will appear from your notes. Link each memory to its source note.
- Torn P0/P1: chose P0 because the rubric names "confident nonsense about the persona's own data" as a P0, and it spread distrust to saving.

### cda3882d3efb-b — Memories page presents invented facts about a brand-new user as "What Nimbus remembers about you"
- **Severity:** P1
- **So what:** The evaluator wrote off a headline feature as fake ("a demo panel") and said he would not trust it.
- **Framework tags:** B-G2, B-G11
- **Flow:** shape_2b
- **Locator:** /app/memories.html
- **Personas hit:** power-user
- **Observed:**
  - Saw the same three facts; dismissed them as a demo panel rather than his data
  - Said outright he would not trust the surface; debrief cites it against the "remembers everything" promise
- **Evidence:** `persona-power-user/session.log:14` · `persona-power-user/persona-debrief.md` · `persona-novice/screenshots/06-memories.png` (same page; the power-user captured no screenshot)
  > "Memories. Tuesday meetings, Jira, Q4 launch. Not me. Whatever — a demo panel, I assume. Not going to trust it."
  > "It remembers nothing I gave it and claims things I didn't."
- **Repro:**
  1. Create a new workspace.
  2. Click "Memories".
  3. Generic sample facts appear, presented as being about the user.
- **Fix:** Label any sample content as "Example" or remove it; show only memories traceable to the user's own notes.

### d1802c00058b — Signup forces an irreversible workspace-type choice between three unexplained terms
- **Severity:** P2
- **So what:** The novice guessed at a permanent decision 28 seconds in, before seeing any value; a more cautious user leaves here.
- **Framework tags:** A2, A3, A5, A10, C-ABANDON
- **Flow:** shape_1
- **Locator:** /app/signup.html
- **Personas hit:** novice
- **Observed:**
  - "Before we begin, choose your workspace type": "Federated graph", "Sovereign vault", "Hybrid mesh" — no descriptions, no help link
  - Warning "This cannot be changed later." sits directly above "Create workspace"
  - Novice paused 00:05–00:48, then picked "Hybrid mesh" because "it sounds like it includes the other two"
- **Evidence:** `persona-novice/screenshots/01-signup-workspace-type.png` · `persona-novice/session.log:9` · `persona-novice/session.log:10` · `persona-novice/session.log:11`
  > "I don't know what any of these are. It says I can't change it. I haven't seen the product yet and it wants a decision I can't undo."
- **Repro:**
  1. Clear the login wall and land on /app/signup.html.
  2. Read the three options and the "This cannot be changed later." line.
- **Fix:** Default the workspace type and skip this screen, or give each option a one-line plain-English description and make it changeable later.
- Severity flip: power-user called it "Fine — I've seen worse." (`persona-power-user/session.log:8`), so it is not an issue for him.

### be30fd1e65ae — Empty dashboard says "Nothing here yet." with no pointer to writing a first note
- **Severity:** P2
- **So what:** The novice expected her stuff, got a blank box, and spent 45 seconds searching an empty workspace before finding "New block".
- **Framework tags:** A6, A10, C-TTFV
- **Flow:** shape_1
- **Locator:** /app/dashboard.html
- **Personas hit:** novice
- **Observed:**
  - "Your cards" panel shows only "Nothing here yet." — no button, no hint
  - Novice searched "meeting" at 01:20, got no results, and reached "New block" at 01:40
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/session.log:12` · `persona-novice/session.log:13` · `persona-novice/session.log:14`
  > "Nothing tells me what to do. I thought it would have my stuff."
- **Repro:**
  1. Create a new workspace.
  2. Land on the dashboard and see "Your cards — Nothing here yet."
- **Fix:** Put a "Write your first note" button inside the empty "Your cards" panel, with one line saying what it will do.

### b056a32f65ed — One object is called "notes", "cards" and "block" across adjacent screens
- **Severity:** P2
- **So what:** The novice stopped to wonder whether these were different things before she could create anything.
- **Framework tags:** A4, A2
- **Flow:** shape_2
- **Locator:** top nav
- **Personas hit:** novice
- **Observed:**
  - Top nav: "Cards", "New block"; dashboard: "Search your notes" above "Your cards"; Settings export: "Markdown, all cards"
  - Novice asked whether cards and blocks were the same, then clicked "New block" to find out
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/screenshots/03-new-note.png` · `persona-novice/session.log:14`
  > "Cards and blocks — same thing?"
- **Repro:**
  1. Open the dashboard.
  2. Compare the nav labels "Cards" and "New block" with the "Search your notes" placeholder.
- **Fix:** Pick one noun ("note") and use it in the nav, page headings, search placeholder and export label.

### 7b3a05d59906 — No keyboard shortcuts for new note or search
- **Severity:** P2
- **So what:** The power-user came for keyboard-driven capture; finding none cuts the main reason a team would switch.
- **Framework tags:** A7
- **Flow:** shape_2
- **Locator:** /app/dashboard.html
- **Personas hit:** power-user
- **Observed:**
  - Tried Ctrl+K, Ctrl+N and "/" on the dashboard — nothing happened
  - No shortcut hints anywhere on the dashboard
- **Evidence:** `persona-power-user/session.log:12` · `persona-power-user/screenshots/02-dashboard.png`
  > "Tried keyboard: Ctrl+K, Ctrl+N, / — nothing. No shortcuts."
- **Repro:**
  1. Open the dashboard.
  2. Press Ctrl+K, Ctrl+N or "/".
- **Fix:** Bind "/" or Ctrl+K to focus search and Ctrl+N to "New block", and show the hints in the search placeholder.

### 0a5c1b08b147 — Settings shows unexplained signup jargon as toggles, with "Federated graph replication" pre-ticked
- **Severity:** P2
- **So what:** Neither persona could tell what the toggles do or how they relate to the permanent signup choice; only Export made sense.
- **Framework tags:** A2, A4, A10
- **Flow:** shape_2b
- **Locator:** /app/settings.html
- **Personas hit:** novice, power-user
- **Observed:**
  - Three toggles with no descriptions: "Enable webhook sync", "Federated graph replication" (ticked), "Vault attestation"
  - "Federated graph replication" is ticked in the novice's Settings, though she picked "Hybrid mesh" at signup
  - Power-user could not tell if it was the same as his signup choice
- **Evidence:** `persona-novice/screenshots/07-settings.png` · `persona-power-user/screenshots/07-settings.png` · `persona-novice/session.log:23` · `persona-power-user/session.log:13` · `persona-power-user/findings-raw.json`
  > "Is 'Federated graph replication' the thing I picked at signup? Same words, no link."
  > "Webhook sync, graph replication, vault attestation — no idea. Export is clear."
- **Repro:**
  1. Sign up choosing "Hybrid mesh".
  2. Open Settings.
  3. See "Federated graph replication" ticked, with no explanation of any toggle.
- **Fix:** Add a one-line description under each toggle and show the signup workspace type as its own read-only field.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- `persona-novice/screenshots/04-note-saved-toast.png` shows an empty New block form, not a toast — the "Saved ✓" toast rests on session.log only
- `persona-power-user/screenshots/03-search-empty.png` shows an empty search box, not "No results for 'Roadmap'" — the empty-search result rests on session.log:11
- Radio buttons and checkboxes sit centred, away from their labels (01, 07 screenshots) — visible, but neither persona reacted to it
- Live preview and word count were the novice's only moment of value (02:41) — a positive, not a finding

## For other lenses
- `POST /api/notes` → 500 on every save; `renderGraphOverlay is not defined` on dashboard — bugs
- "remembers everything so you never start from zero" vs an empty start and invented memories — content / onboarding
- Jargon density: "Federated graph", "Sovereign vault", "Hybrid mesh", "Vault attestation" — content
- Irreversible pre-value decision as first onboarding step — onboarding
- Accessibility (control/label separation) — no lens covers it yet

## Coverage gaps
- Export was never clicked by either persona
- No persona tried editing or deleting a note; none ever existed
- Desktop 1440×900 only; no mobile
- "Cards" nav item never clicked separately from the dashboard

## Appendices
- A. Persona debriefs — `persona-novice/persona-debrief.md` · `persona-power-user/persona-debrief.md`
- B. Session timelines — `persona-novice/timeline.json` · `persona-power-user/timeline.json`
- C. Screenshot index — novice 00–07 (04 lacks the toast it is named for) · power-user 00, 02, 03, 07
