# Nimbus Notes — onboarding findings — Run 2026-09-08 (fixture02)

> ⚠ **Personas are INFERRED (generic mode).** Findings rest on personas the agent invented, not researched users.

## Method
- Framework: heuristics framework Layer C (C-TTFV, C-STEPS, C-ABANDON, C-SOWHAT), first-value definition, severity rubric
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — INFERRED (novice, power-user; desktop 1440×900)
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end

## Funnel

| Stage | novice | power-user |
|---|---|---|
| Reached entry point (signup, post-wall) | ✓ 00:00 | ✓ 00:00 |
| Workspace type chosen, workspace created | ✓ 00:48 | ✓ <00:30 |
| Empty dashboard reached | ✓ 00:55 | ✓ 00:30 |
| Note composed in "New block" | ✓ 01:55 | ✓ 01:00 |
| Live word count / preview seen (timeline TTFV) | ✓ 02:41 | — not recorded |
| "Saved ✓" shown | ✓ 03:05 (and again 03:50) | ✓ 01:00 |
| Note found in list or search | ✗ 03:12 | ✗ 01:00 |
| **First value reached (note kept and found)** | ✗ | ✗ |
| Outcome | ✗ abandoned 06:30 — "I'd stop here." | ✗ abandoned 03:00 — "Enough." |

**Steps to value:** 5 required (choose type → Create workspace → New block → type → Save) · **Time to value:** not reached by either persona · **Drop-off:** Save → dashboard, the moment the "saved" note is missing

- Both drop-offs are **abandonment, not time-out**: 06:30 and 03:00 of a 90-minute cap.
- Novice's timeline records TTFV 02:41 (`timeline.json` `shape_2.seconds_to_first_value: 161`) for the live preview; she retracted it in debrief: "right now: nothing."
- Required path is short (5 steps, under 3 min); length is not the problem — the last step fails.
- Wandering beyond required path: novice searched an empty dashboard (01:20), saved twice, then probed Memories and Settings; `times_had_to_hunt` 2 (novice), 1 (power-user).

---

## Findings

### ace42d1350dd — Save shows "Saved ✓" while POST /api/notes returns 500, so no note is ever kept
- **Severity:** P0
- **So what:** Nobody reaches first value; both personas abandon at this exact moment and say they would pay nothing.
- **Framework tags:** A1, C-TTFV, C-ABANDON
- **Flow:** shape_2
- **Locator:** /api/notes
- **Personas hit:** novice, power-user
- **Observed:**
  - Each Save returns HTTP 500, yet the UI shows "Saved ✓" and returns to a dashboard reading "Nothing here yet."
  - Search for the note title returns "No results for 'Dentist'" / "'Roadmap'".
  - Novice retried once (03:50); both abandoned within minutes.
- **Evidence:** `persona-novice/network-full.txt:5` · `persona-novice/network-full.txt:7` · `persona-power-user/network-full.txt:3` · `persona-novice/console-full.txt:3` · `persona-novice/screenshots/05-notes-list-missing.png` · `persona-power-user/screenshots/03-search-empty.png` · `persona-novice/session.log:17` · `persona-novice/session.log:18` · `persona-novice/session.log:20` · `persona-power-user/session.log:11` · `persona-power-user/session.log:15`
  > "Saved twice, empty twice. It is lying to me." (novice, 03:50)
  > "Save doesn't save and search doesn't search. Nothing else matters until those work." (power-user, 03:00)
- **Repro:**
  1. Create a workspace, open "New block".
  2. Enter a title and body, click Save.
  3. Observe "Saved ✓" toast and POST /api/notes → 500; dashboard shows "Nothing here yet."; search for the title returns no results.
- **Fix:** Fix the 500 on POST /api/notes, and show "Saved ✓" only after a 2xx, with an error and retry otherwise.

### 518b9ccd82ca — Memories page asserts invented facts about a brand-new user, and the novice stops trusting "Saved"
- **Severity:** P0
- **So what:** Confident nonsense about her own data, on day one, made the novice doubt every other claim the product makes.
- **Framework tags:** A1, C-ABANDON, C-SOWHAT
- **Flow:** shape_2b
- **Locator:** /app/memories.html
- **Personas hit:** novice
- **Observed:**
  - "What Nimbus remembers about you" lists "You prefer to schedule meetings on Tuesday afternoons.", "Your team uses Jira and Slack.", "You are working on a product launch in Q4."
  - Footnote claims "Memories are built from your notes and connected accounts."; account has zero notes and no connections.
  - Novice linked it directly to the failed save, then stopped at 06:30.
- **Evidence:** `persona-novice/screenshots/06-memories.png` · `persona-novice/session.log:21` · `persona-novice/session.log:22` · `persona-novice/session.log:25` · `persona-novice/persona-debrief.md`
  > "None of that is true. I've written one note about a dentist. Where is this from? If it's making these up, is it making up the "Saved" too?"
  > "the "memories" it does have aren't mine." (debrief Q4)
- **Repro:**
  1. Create a new workspace; do not save or connect anything.
  2. Click "Memories" in the top nav.
  3. Observe three specific claims about the user.
- **Fix:** Show an honest empty state on /app/memories.html until real notes exist, e.g. "Nimbus will learn from your notes — write your first one."

### 52c8e94e0125 — Signup forces an irreversible "workspace type" choice in unexplained jargon before any value
- **Severity:** P2
- **So what:** The first screen asks a novice to guess at an undoable decision; 43 seconds of hesitation, a less patient user leaves here.
- **Framework tags:** A2, B-G11, C-STEPS, C-ABANDON
- **Flow:** shape_1
- **Locator:** /app/signup.html
- **Personas hit:** novice
- **Observed:**
  - "Before we begin, choose your workspace type": "Federated graph", "Sovereign vault", "Hybrid mesh" — no descriptions, no default.
  - "This cannot be changed later." sits under the options.
  - Novice guessed "Hybrid mesh" at 00:48; power-user picked in seconds ("Fine — I've seen worse.") — non-issue for them.
- **Evidence:** `persona-novice/screenshots/01-signup-workspace-type.png` · `persona-novice/session.log:9` · `persona-novice/session.log:10` · `persona-novice/session.log:11` · `persona-power-user/session.log:8`
  > "I don't know what any of these are. It says I can't change it. I haven't seen the product yet and it wants a decision I can't undo."
- **Repro:**
  1. Clear the login wall; land on /app/signup.html.
  2. Read the three workspace options and the "cannot be changed later" note.
- **Fix:** Default the workspace type silently and move the choice to Settings, or add a one-line plain-English description per option.

### 45c229eea969 — Empty dashboard says only "Nothing here yet." with no first action, contradicting "never start from zero"
- **Severity:** P2
- **So what:** The novice arrived expecting her stuff pre-filled; the blank state gives no next step and breaks the promise that brought her.
- **Framework tags:** B-G1, C-STEPS, C-SOWHAT
- **Flow:** shape_1
- **Locator:** /app/dashboard.html
- **Personas hit:** novice
- **Observed:**
  - "Your cards" shows "Nothing here yet." and a search box; no button or hint to create a note.
  - Novice searched the empty workspace ("meeting") before finding "New block" at 01:40.
  - Debrief Q4: "it started completely empty"; power-user expected empty and was unbothered.
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/session.log:1` · `persona-novice/session.log:12` · `persona-novice/session.log:13` · `persona-novice/persona-debrief.md` · `persona-power-user/session.log:10`
  > "Nothing tells me what to do. I thought it would have my stuff."
- **Repro:**
  1. Create a workspace.
  2. Land on /app/dashboard.html and look for a first action.
- **Fix:** Replace "Nothing here yet." with a primary "Write your first note" button and one line on what Nimbus will remember.

### ed11b41c32d4 — Nav mixes "Cards", "New block" and "notes", so the novice hunts for how to write a note
- **Severity:** P2
- **So what:** Three names for one object cost the novice a hunt on the path to first value.
- **Framework tags:** A4, C-STEPS
- **Flow:** shape_1
- **Locator:** /app/dashboard.html
- **Personas hit:** novice
- **Observed:**
  - Top nav reads "Cards", "New block"; dashboard heading "Your cards"; search placeholder "Search your notes".
  - Novice paused at 01:40 asking whether cards and blocks are the same, then guessed "New block".
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/screenshots/03-new-note.png` · `persona-novice/session.log:14`
  > "Top menu: Cards, New block, Memories, Settings. Cards and blocks — same thing?"
- **Repro:**
  1. Open /app/dashboard.html.
  2. Compare nav labels, the "Your cards" heading and the "Search your notes" placeholder.
- **Fix:** Pick one noun ("note") and use it in the nav ("New note", "Notes"), heading and search placeholder.

### fda16d614782 — Memories page reads as a demo panel to the power user, who ignores it
- **Severity:** P2
- **So what:** Shrugged off, but the panel undercuts "remembers everything" for an evaluator deciding whether to switch a team.
- **Framework tags:** A1, C-SOWHAT
- **Flow:** shape_2b
- **Locator:** /app/memories.html
- **Personas hit:** power-user
- **Observed:**
  - Same three invented memories (Tuesday meetings, Jira, Q4 launch) shown to a fresh account.
  - Power-user dismissed it as a demo and moved on; drop-off was driven by save, not this.
- **Evidence:** `persona-power-user/session.log:14` · `persona-power-user/persona-debrief.md` · `persona-novice/screenshots/06-memories.png`
  > "Memories. Tuesday meetings, Jira, Q4 launch. Not me. Whatever — a demo panel, I assume. Not going to trust it."
- **Repro:**
  1. Create a new workspace as an experienced user.
  2. Open "Memories".
- **Fix:** Label any sample memories as "Example" or remove them, so evaluators judge the real feature.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- "Saved ✓" toast — `persona-novice/screenshots/04-note-saved-toast.png` shows an empty New block form, no toast; toast rests on `session.log:17` only.
- Typed note and live preview — `persona-novice/screenshots/03-new-note.png` shows an empty form, "0 words"; the preview moment rests on `session.log:16` only.
- "No results for '…'" messages — no screenshot shows them; `persona-power-user/screenshots/03-search-empty.png` shows an empty search box. Log-only.

## For other lenses
- `renderGraphOverlay is not defined` on every dashboard load (`console-full.txt:1`) — bugs
- No keyboard shortcuts (Ctrl+K, Ctrl+N, /) for a keyboard-driven evaluator (`persona-power-user/session.log:12`) — ux
- Settings jargon: "Enable webhook sync", "Federated graph replication", "Vault attestation"; replication not linked to signup choice (`persona-novice/screenshots/07-settings.png`) — content
- Settings checkbox labels sit below, not beside, their checkboxes (`07-settings.png`, `01-signup-workspace-type.png`) — ux

## Coverage gaps
- No persona ever saw a stored note, so retrieval, editing and return visits are untested.
- Export ("Markdown, all cards") seen but never clicked.
- Desktop only; no mobile device ran.
- No screenshot captures the false "Saved ✓" toast itself.

## Appendices
- A. Persona debriefs — `persona-novice/persona-debrief.md` · `persona-power-user/persona-debrief.md`
- B. Session timelines — `persona-novice/timeline.json` · `persona-power-user/timeline.json`
- C. Screenshot index — novice: 00-start, 00-wall-cleared, 01-signup-workspace-type, 02-dashboard-empty, 03-new-note, 04-note-saved-toast, 05-notes-list-missing, 06-memories, 07-settings · power-user: 00-start, 02-dashboard, 03-search-empty, 07-settings
