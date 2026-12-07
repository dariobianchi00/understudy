# Nimbus Notes — onboarding findings — Run 2026-09-08 (fixture02)

## Method
- Framework: Layer C activation (C-TTFV, C-STEPS, C-ABANDON, C-SOWHAT) with A/B heuristics where they explain a drop-off
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (novice, power-user); findings rest on personas the agent invented
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Funnel

| Stage | novice | power-user |
|---|---|---|
| Reached entry point (auth wall excluded) | ✓ 00:00 | ✓ 00:00 |
| Workspace type chosen ("cannot be changed later") | ✓ 00:48 — after 28 s hesitation | ✓ < 00:30 |
| Dashboard reached ("Nothing here yet.") | ✓ 00:55 | ✓ 00:30 |
| Found the create action ("New block") | ✓ 01:40 — after a wasted search | ✓ ~01:00 |
| Wrote a note (live preview — capture's recorded first value) | ✓ 02:41 | ✓ 01:00 |
| Clicked Save, product said "Saved ✓" | ✓ 03:05 | ✓ 01:00 |
| **Note appears in list / found by search (first value)** | ✗ 03:12 — `POST /api/notes → 500` | ✗ 01:00 — `POST /api/notes → 500` |
| Retried | ✗ 03:50 — second 500 | ✗ 01:30 — tried Ctrl+K / Ctrl+N / `/` |
| Would keep using it (debrief) | ✗ "No." | ✗ "No." |

**Steps to value:** 5 required (workspace type → Create workspace → New block → title/body → Save); value then withheld by the save failure · **Time to value:** not reached for either persona (capture logged 02:41 for the novice's live preview only) · **Drop-off:** Save → empty "Your cards" list, both personas

- Both personas **abandoned**; neither timed out. Novice stopped at 06:30 ("I'd stop here"), power-user at 03:00 ("Enough.") — against a 90-minute cap.
- Gap between declared and felt success: the product said "Saved ✓" three times across two personas; neither persona kept a single note.
- Wandering: novice searched an empty workspace ("meeting") before finding "New block" — `timeline.json` `times_had_to_hunt: 2`.

---

## Findings

### fe04317ee92b — Save shows "Saved ✓" but never stores the note, so no persona reaches first value
- **Severity:** P0
- **So what:** The only path to value fails silently; both personas lost their first note and quit within 7 minutes.
- **Framework tags:** A1, A9, C-TTFV, C-ABANDON
- **Flow:** shape_2
- **Locator:** /api/notes
- **Personas hit:** novice, power-user
- **Observed:**
  - Every `POST /api/notes` returned 500 (novice 03:05 and 03:50; power-user 01:00), yet the UI showed "Saved ✓" each time.
  - "Your cards" stayed at "Nothing here yet."; searching the note's title returned "No results".
  - Both personas gave up on the objective (`timeline.json` `gave_up: true`) and said "No" to continuing.
- **Evidence:** `persona-novice/screenshots/05-notes-list-missing.png` · `persona-novice/session.log:17` · `persona-novice/session.log:18` · `persona-novice/session.log:20` · `persona-novice/network-full.txt:5` · `persona-novice/network-full.txt:7` · `persona-power-user/screenshots/03-search-empty.png` · `persona-power-user/session.log:11` · `persona-power-user/network-full.txt:3` · `persona-power-user/session.log:15`
  > "Went back to New block. Wrote it again, saved again, "Saved ✓" again, dashboard empty again. It is lying to me." (novice)
  > "Enough. Save doesn't save and search doesn't search." (power-user)
- **Repro:**
  1. Complete signup, click "New block".
  2. Enter a title and body, click Save.
  3. Observe "Saved ✓", then the dashboard shows "Nothing here yet."; search the title — no results.
- **Fix:** Make `POST /api/notes` succeed, and show "Saved ✓" only after a 2xx — on failure show an error and keep the draft on screen.

### b226c82e0097 — Memories page shows invented facts that convince the novice the "Saved" confirmation is also a lie
- **Severity:** P0
- **So what:** Fabricated "memories" turned a broken save into a trust collapse; the novice now doubts everything the product says.
- **Framework tags:** A1, B-G11, C-ABANDON
- **Flow:** shape_2b
- **Locator:** /app/memories.html
- **Personas hit:** novice
- **Observed:**
  - "What Nimbus remembers about you" lists "You prefer to schedule meetings on Tuesday afternoons.", "Your team uses Jira and Slack.", "You are working on a product launch in Q4."
  - The novice had connected no accounts and written one note about a dentist; footer claims "Memories are built from your notes and connected accounts."
  - P0 rather than P1: rubric's "confident nonsense about the persona's own data", and the persona tied it directly to distrusting the save.
- **Evidence:** `persona-novice/screenshots/06-memories.png` · `persona-novice/session.log:21` · `persona-novice/session.log:22` · `persona-novice/persona-debrief.md`
  > "None of that is true. I've written one note about a dentist. Where is this from? If it's making these up, is it making up the "Saved" too?"
- **Repro:**
  1. Sign up with a fresh workspace; write no notes or one note.
  2. Click "Memories".
  3. Observe three specific claims about the user that no input supports.
- **Fix:** Show only memories derived from the user's own saved notes; in a new workspace show an empty state explaining memories appear after notes are saved.

### 28a80dbffdd0 — Memories page shows invented facts the power-user dismisses as a demo and refuses to trust
- **Severity:** P1
- **So what:** The headline "remembers everything" feature is written off as fake by the evaluator deciding whether to switch a team.
- **Framework tags:** A1, C-SOWHAT
- **Flow:** shape_2b
- **Locator:** /app/memories.html#power-user
- **Personas hit:** power-user
- **Observed:**
  - Same three invented memories (Tuesday meetings, Jira, Q4 launch).
  - Persona did not escalate it to the save failure; classed it as a demo panel and moved on.
  - Debrief Q4 cites it against the promise: "claims things I didn't."
- **Evidence:** `persona-power-user/session.log:14` · `persona-power-user/persona-debrief.md` · `persona-novice/screenshots/06-memories.png` (same page; power-user capture has no Memories screenshot)
  > "Memories. Tuesday meetings, Jira, Q4 launch. Not me. Whatever — a demo panel, I assume. Not going to trust it."
- **Repro:**
  1. Sign up; click "Memories".
  2. Observe claims unrelated to anything the user entered.
- **Fix:** Label any sample content as "Example" or remove it; show real memories only once built from the user's notes.

### 082b77126d6f — Signup forces an irreversible, unexplained workspace-type choice before the product is visible
- **Severity:** P2
- **So what:** First screen asks a non-technical user to gamble on jargon; a less patient user leaves at 00:20.
- **Framework tags:** A2, B-G11, C-STEPS, C-ABANDON
- **Flow:** shape_1
- **Locator:** /app/signup.html
- **Personas hit:** novice
- **Observed:**
  - "Before we begin, choose your workspace type": "Federated graph", "Sovereign vault", "Hybrid mesh" — no descriptions, no default.
  - "This cannot be changed later." under the options.
  - Novice hesitated 28 s and guessed "Hybrid mesh"; power-user chose instantly ("Fine — I've seen worse") — severity flip.
- **Evidence:** `persona-novice/screenshots/01-signup-workspace-type.png` · `persona-novice/session.log:9` · `persona-novice/session.log:10` · `persona-novice/session.log:11` · `persona-power-user/session.log:8`
  > "I don't know what any of these are. It says I can't change it. I haven't seen the product yet and it wants a decision I can't undo."
- **Repro:**
  1. Clear the auth wall to /app/signup.html.
  2. Observe three unexplained options with "This cannot be changed later."
- **Fix:** Pre-select a recommended workspace type with a one-line description per option, or defer the choice until after the first note.

### 4413794e8ded — Empty dashboard says only "Nothing here yet." and gives no path to the first note
- **Severity:** P2
- **So what:** Contradicts "never start from zero" on arrival and costs the novice 45 s searching an empty workspace.
- **Framework tags:** B-G1, C-TTFV, C-STEPS
- **Flow:** shape_1
- **Locator:** /app/dashboard.html
- **Personas hit:** novice
- **Observed:**
  - "Your cards" panel reads only "Nothing here yet." — no button, no prompt to create.
  - Novice searched "meeting" at 01:20 ("No results for 'meeting'") before trying "New block" at 01:40.
  - Arrived expecting "a notes app that fills itself in from things I already have".
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/session.log:3` · `persona-novice/session.log:12` · `persona-novice/session.log:13`
  > "Dashboard. "Your cards" — "Nothing here yet." Screenshot 02-dashboard-empty.png. Nothing tells me what to do. I thought it would have my stuff."
- **Repro:**
  1. Complete signup.
  2. Observe the dashboard: an empty "Your cards" panel with no call to action.
- **Fix:** Replace "Nothing here yet." with a "Write your first note" button linking to /app/new.html.

### 54be520e8da5 — Three names for one object ("Cards", "New block", "notes") send the novice hunting for the create action
- **Severity:** P2
- **So what:** The novice could not tell which menu item creates a note; adds hunting before the only value path.
- **Framework tags:** A4, C-STEPS
- **Flow:** shape_2
- **Locator:** /app/new.html
- **Personas hit:** novice
- **Observed:**
  - Nav reads "Cards", "New block"; search box reads "Search your notes"; list heading "Your cards".
  - Novice asked whether cards and blocks were the same before clicking "New block".
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/screenshots/03-new-note.png` · `persona-novice/session.log:14`
  > "Top menu: Cards, New block, Memories, Settings. Cards and blocks — same thing? Clicked "New block"."
- **Repro:**
  1. Land on the dashboard.
  2. Compare nav labels "Cards" / "New block" with "Search your notes".
- **Fix:** Use one noun everywhere — rename "New block" to "New note" and "Your cards" to "Your notes".

### 9c0411106f6e — Settings shows "Federated graph replication" on regardless of the "cannot be changed" signup choice
- **Severity:** P2
- **So what:** The irreversible signup step has no visible effect, so the persona cannot tell why it was asked.
- **Framework tags:** A4, B-G11
- **Flow:** shape_2b
- **Locator:** /app/settings.html
- **Personas hit:** power-user
- **Observed:**
  - Power-user picked "Federated graph"; novice picked "Hybrid mesh" — both Settings screens show "Federated graph replication" checked.
  - Power-user asked whether the toggle was the signup choice; nothing links them.
- **Evidence:** `persona-power-user/screenshots/07-settings.png` · `persona-novice/screenshots/07-settings.png` · `persona-power-user/session.log:13` · `persona-novice/session.log:11`
  > ""Federated graph replication" is on by default. I picked that at signup — is this the same thing?"
- **Repro:**
  1. Sign up choosing "Hybrid mesh".
  2. Open Settings; observe "Federated graph replication" checked.
- **Fix:** Show the chosen workspace type read-only in Settings, and either explain how the toggle relates to it or remove the signup step.

### 1f3fba0c01fe — No keyboard shortcut creates or finds a note, breaking the power-user's expected capture path
- **Severity:** P2
- **So what:** The persona who arrived for "fast capture… keyboard-driven" found none of it before quitting.
- **Framework tags:** A7, C-SOWHAT
- **Flow:** shape_2
- **Locator:** /app/dashboard.html#shortcuts
- **Personas hit:** power-user
- **Observed:**
  - Ctrl+K, Ctrl+N and `/` produced no response on the dashboard.
  - Pre-session expectation: "fast capture, good search, keyboard-driven".
- **Evidence:** `persona-power-user/session.log:3` · `persona-power-user/session.log:12` · `persona-power-user/screenshots/02-dashboard.png`
  > "Tried keyboard: Ctrl+K, Ctrl+N, / — nothing. No shortcuts."
- **Repro:**
  1. On the dashboard press Ctrl+K, Ctrl+N, then `/`.
  2. Observe no action.
- **Fix:** Bind `/` to focus "Search your notes" and Ctrl+N to open New block, and list them in a "?" overlay.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- "Saved ✓" toast visibility — `persona-novice/screenshots/04-note-saved-toast.png` shows an empty New block form, not the toast; the toast rests on `session.log:17` only.
- Export to Markdown working — personas saw the button; nobody clicked it, so nothing is known about output.

## For other lenses
- `Uncaught ReferenceError: renderGraphOverlay is not defined` on every dashboard load (`persona-novice/console-full.txt:1`) — bugs.
- Settings jargon "Enable webhook sync", "Vault attestation" with no explanation (`persona-novice/session.log:23`) — content.
- Signup options' radio buttons sit centred, detached from their labels (`01-signup-workspace-type.png`) — ux.

## Coverage gaps
- No persona saved a note successfully, so retrieval, search ranking and the second-task stage were never reachable.
- Export was not exercised.
- Desktop 1440×900 only; no mobile capture.
- Power-user capture has no Memories screenshot.

## Appendices
- A. Persona debriefs — `persona-novice/persona-debrief.md`, `persona-power-user/persona-debrief.md`
- B. Session timelines — `persona-novice/timeline.json`, `persona-power-user/timeline.json`
- C. Screenshot index — novice: 00-start, 00-wall-cleared, 01-signup-workspace-type, 02-dashboard-empty, 03-new-note, 04-note-saved-toast (shows empty form), 05-notes-list-missing, 06-memories, 07-settings · power-user: 00-start, 02-dashboard, 03-search-empty, 07-settings
