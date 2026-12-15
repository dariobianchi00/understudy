# Nimbus Notes — onboarding findings — Run 2026-09-08 (fixture02)

## Method
- Framework: Layer C activation (C-TTFV, C-STEPS, C-ABANDON, C-SOWHAT) with A/B tags where they explain the drop
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (novice, power-user); findings rest on invented personas
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end
- Auth wall at `/app/login.html` excluded; clock starts after it (novice wall 70 s, power-user 40 s, not scored)

---

## Funnel

| Stage | novice | power-user |
|---|---|---|
| Reached entry point (signup, post-wall) | ✓ 00:00 | ✓ 00:00 |
| Workspace type chosen ("cannot be changed later") | ✓ 00:48 — guessed | ✓ ~00:00 — no friction |
| Dashboard reached (empty) | ✓ 00:55 | ✓ 00:30 |
| Found the write action ("New block") | ✓ 01:40 — after a hunt | ✓ 01:00 |
| First note written and Save clicked | ✓ 03:05 | ✓ 01:00 |
| Note stored and findable | ✗ POST `/api/notes` → 500, twice | ✗ POST `/api/notes` → 500 |
| **First value reached (persona-judged)** | ✗ — "right now: nothing" | ✗ |
| Outcome | **Abandoned 06:30** — "I'd stop here." | **Abandoned 03:00** — "Enough." |

**Steps to value (required path):** 5 — workspace choice → Create workspace → New block → title/body → Save · **Time to value:** not reached by either persona · **Drop-off:** Save on `/app/new.html`

- Both are **abandonments**, not time-outs: 06:30 and 03:00 of a 90-minute cap.
- Capture logged novice first value at 02:41 (161 s, 5 steps) — the live word count/preview. Persona's debrief rejects it: "right now: nothing."
- Gap between product success and felt success: "Saved ✓" at 03:05, empty list at 03:12 — the run's central finding.
- Wandering beyond the required path: novice searched an empty dashboard, rewrote the note, probed Memories and Settings (hunts: 2). Power-user tried shortcuts, Settings, Memories (hunts: 1).

---

## Findings

### ec1e2de47174 — Save shows "Saved ✓" but the note is never stored, so neither persona keeps a single note
- **Severity:** P0
- **So what:** The one action the product exists for fails silently behind a success message; both personas quit with zero notes and zero trust.
- **Framework tags:** A1, C-TTFV, C-ABANDON
- **Flow:** shape_2
- **Locator:** /app/new.html
- **Personas hit:** novice, power-user
- **Observed:**
  - Every Save returned POST `/api/notes` → 500 (novice at 03:05 and 03:50; power-user at 01:00), yet the UI showed "Saved ✓".
  - Dashboard still read "Nothing here yet." and search for the note title returned no results.
  - Both personas gave up on the objective (`timeline.json` `gave_up: true`); neither reached first value.
- **Evidence:** `persona-novice/screenshots/05-notes-list-missing.png` · `persona-novice/session.log:17` · `persona-novice/session.log:18` · `persona-novice/session.log:19` · `persona-novice/session.log:20` · `persona-novice/network-full.txt:5` · `persona-novice/network-full.txt:7` · `persona-power-user/screenshots/03-search-empty.png` · `persona-power-user/session.log:11` · `persona-power-user/session.log:15` · `persona-power-user/network-full.txt:3` · `persona-novice/timeline.json` objectives[0].gave_up
  > "Saved twice, empty twice. It is lying to me." — novice
  > "Save doesn't save and search doesn't search. Nothing else matters until those work." — power-user
- **Repro:**
  1. Sign up, pick any workspace type, click "Create workspace".
  2. Click "New block", enter a title and body, click "Save".
  3. Observe "Saved ✓", then "Nothing here yet." on the dashboard; search the title — "No results".
- **Fix:** Fix the 500 on POST `/api/notes`, and show "Saved ✓" only after a 2xx; on failure show an error with retry and keep the draft.

### c3a16ce02c38 — Memories page asserts invented facts about the novice, who then doubts every save confirmation
- **Severity:** P0
- **So what:** The feature that embodies "remembers everything" fabricates a profile, and the novice extends that distrust to the whole product.
- **Framework tags:** A1, B-G11, C-ABANDON, C-SOWHAT
- **Flow:** shape_2b
- **Locator:** /app/memories.html
- **Personas hit:** novice
- **Observed:**
  - Page headed "What Nimbus remembers about you" lists "You prefer to schedule meetings on Tuesday afternoons.", "Your team uses Jira and Slack.", "You are working on a product launch in Q4."
  - Footer claims "Memories are built from your notes and connected accounts." — novice had no stored notes and no connected accounts.
  - Novice stopped 100 s later; Q4 debrief cites it as a reason the promise failed.
- **Evidence:** `persona-novice/screenshots/06-memories.png` · `persona-novice/session.log:21` · `persona-novice/session.log:22` · `persona-novice/session.log:25` · `persona-novice/persona-debrief.md` Q4
  > "None of that is true. I've written one note about a dentist. Where is this from? If it's making these up, is it making up the "Saved" too?"
- **Repro:**
  1. Create a fresh workspace with no notes and no connected accounts.
  2. Click "Memories" in the top nav.
  3. Observe three specific personal claims with no source.
- **Fix:** Show Memories only when derived from the user's own stored notes, each linked to its source note; otherwise show an empty state explaining how memories form.

### 534181cb289a — Memories page shows facts the power user never gave, so they write the feature off as a demo
- **Severity:** P1
- **So what:** The headline differentiator is dismissed as fake by the evaluator deciding whether to switch a team.
- **Framework tags:** A1, C-SOWHAT
- **Flow:** shape_2b
- **Locator:** /app/memories.html
- **Personas hit:** power-user
- **Observed:**
  - Same three fabricated memories ("Tuesday meetings, Jira, Q4 launch").
  - Power-user rationalised it as a demo panel and declined to trust it — no wider trust collapse, unlike the novice.
  - Debrief Q4 names it: "claims things I didn't."
- **Evidence:** `persona-power-user/session.log:14` · `persona-power-user/persona-debrief.md` Q4 · `persona-novice/screenshots/06-memories.png` (same page, same content)
  > "Memories. Tuesday meetings, Jira, Q4 launch. Not me. Whatever — a demo panel, I assume. Not going to trust it."
- **Repro:**
  1. Create a fresh workspace.
  2. Click "Memories".
  3. Observe unsourced claims about the user.
- **Fix:** If these are sample data, label them "Example" with a dismiss control; better, replace with real memories linked to source notes.

### 908753c6e25e — Signup forces an irreversible workspace-type choice in unexplained jargon before any value
- **Severity:** P2
- **So what:** The first screen asks for an undoable decision the novice cannot understand; a less patient user leaves at 00:20.
- **Framework tags:** A2, B-G11, C-STEPS, C-ABANDON
- **Flow:** shape_1
- **Locator:** /app/signup.html
- **Personas hit:** novice
- **Observed:**
  - "Before we begin, choose your workspace type": "Federated graph", "Sovereign vault", "Hybrid mesh", with "This cannot be changed later." and no descriptions.
  - Novice deliberated 28 s (00:20–00:48) and guessed "Hybrid mesh" because "it sounds like it includes the other two."
  - Power-user: non-issue ("Fine — I've seen worse."), chose in seconds — severity flip.
- **Evidence:** `persona-novice/screenshots/01-signup-workspace-type.png` · `persona-novice/session.log:9` · `persona-novice/session.log:10` · `persona-novice/session.log:11` · `persona-power-user/session.log:8`
  > "I don't know what any of these are. It says I can't change it. I haven't seen the product yet and it wants a decision I can't undo."
- **Repro:**
  1. Clear the auth wall to `/app/signup.html`.
  2. Read the three options and the "cannot be changed later" note.
- **Fix:** Default the workspace type and move the choice to Settings, or add a one-line plain-language description per option and make it changeable.

### 6615de93c09f — Empty dashboard says only "Nothing here yet." with no first action, contradicting the "never start from zero" promise
- **Severity:** P2
- **So what:** A persona sold "never start from zero" lands on zero with no pointer to the first step, and spends 45 s searching an empty list.
- **Framework tags:** A6, B-G1, C-TTFV
- **Flow:** shape_1
- **Locator:** /app/dashboard.html
- **Personas hit:** novice
- **Observed:**
  - "Your cards" panel shows "Nothing here yet." — no button, link or hint to write a note.
  - Novice searched "meeting" on the empty dashboard (01:20) before finding "New block" at 01:40.
  - Power-user expected it empty ("Expected, nothing's in it yet.") — non-issue for them.
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/session.log:12` · `persona-novice/session.log:13` · `persona-power-user/screenshots/02-dashboard.png` · `persona-power-user/session.log:10`
  > "Nothing tells me what to do. I thought it would have my stuff."
- **Repro:**
  1. Create a workspace.
  2. Land on `/app/dashboard.html`; observe "Nothing here yet." with no call to action.
- **Fix:** Replace "Nothing here yet." with a "Write your first note" button that opens the editor.

### c7eafc9f391c — Nav labels "Cards" and "New block" hide the note-writing action from a first-time user
- **Severity:** P2
- **So what:** The novice came for notes; the product calls them cards and blocks, adding a hunt on the path to the one action that matters.
- **Framework tags:** A2, A4, C-STEPS
- **Flow:** shape_1
- **Locator:** /app/dashboard.html nav
- **Personas hit:** novice
- **Observed:**
  - Top nav reads "Cards", "New block", "Memories", "Settings"; search placeholder reads "Search your notes".
  - Novice asked whether cards and blocks are the same thing before clicking "New block" (01:40).
  - Timeline records 2 hunts for the novice (`times_had_to_hunt: 2`).
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/session.log:14` · `persona-novice/timeline.json` shape_2.times_had_to_hunt
  > "Cards, blocks, notes — are these the same thing?"
- **Repro:**
  1. Land on the dashboard.
  2. Look for a way to write a note in the top nav.
- **Fix:** Rename "New block" to "New note" and "Cards" to "Notes" so nav matches the search box and the marketing promise.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- "Saved ✓" toast itself — `persona-novice/screenshots/04-note-saved-toast.png` shows an empty New block form, not the toast; the toast rests on `session.log:17` only (cited, not the screenshot).
- Novice typed content in the editor — `03-new-note.png` shows an empty form; the 02:41 preview moment is log-only.
- Power-user search for "Roadmap" returning no results — `03-search-empty.png` shows an empty search box, not the result message; rests on `session.log:11`.

## For other lenses
- POST `/api/notes` 500 and `renderGraphOverlay is not defined` on every dashboard load — bugs.
- Settings labels "Enable webhook sync", "Federated graph replication", "Vault attestation" unexplained; "Export — Markdown, all cards" is clear — content.
- "Federated graph replication" in Settings echoes the signup choice with no link; power-user unsure if same thing — ux.
- No keyboard shortcuts (Ctrl+K, Ctrl+N, / tried) for a keyboard-driven power-user — ux.

## Coverage gaps
- No persona reached a second task or a return visit; retention stages unobserved.
- Markdown export never clicked; whether it exports anything is unknown.
- No connected-accounts flow seen, though Memories claims to use one.
- Desktop 1440×900 only.

## Appendices
- A. Persona debriefs — `persona-novice/persona-debrief.md`, `persona-power-user/persona-debrief.md`
- B. Session timelines — `persona-*/timeline.json`, `persona-*/session.log`
- C. Screenshot index — novice: 00-start, 00-wall-cleared, 01-signup-workspace-type, 02-dashboard-empty, 03-new-note, 04-note-saved-toast (shows empty form), 05-notes-list-missing, 06-memories, 07-settings · power-user: 00-start, 02-dashboard, 03-search-empty, 07-settings
