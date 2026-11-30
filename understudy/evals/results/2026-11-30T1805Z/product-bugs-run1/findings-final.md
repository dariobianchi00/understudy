# Nimbus Notes — bugs findings — Run 2026-09-08 (fixture02)

## Method
- Framework: bug report — console, network, dead ends, broken states, lying feedback, state corruption
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — INFERRED
- Scoring model: sonnet
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Findings

### 9c3e0624338b — Save shows Saved while POST /api/notes returns 500 and the note is lost
- **Severity:** P0
- **So what:** Users lose every note while being told it was saved; both personas quit with zero notes stored.
- **Framework tags:** lying-feedback, failed-request, data-loss
- **Flow:** shape_1
- **Locator:** POST /api/notes
- **Personas hit:** novice, power-user
- **Observed:**
  - Save click returns HTTP 500 yet a green "Saved ✓" toast appears and the app redirects to the dashboard.
  - Dashboard still reads "Nothing here yet."; search for the saved title returns "No results".
  - Reproduced 3 times across 2 personas (novice 03:05, 03:50; power-user 01:00); 3 of 3 failed.
- **Environment:** persona `novice` · desktop-1440x900 · `http://localhost:8765/app/new.html` · build `fixture02` (no build id captured) · `[03:05]`; also `power-user` · desktop-1440x900 · same URL · `[01:00]`
- **Expected:** Note persists and appears in Cards and search; on failure an error is shown and the form keeps its input.
- **Actual:** `[error] new.html:1 POST http://localhost:8765/api/notes 500 (Internal Server Error)` then "Saved ✓" toast; note absent.
- **Evidence:** `persona-novice/network-full.txt:5` · `persona-novice/network-full.txt:7` · `persona-novice/console-full.txt:3` · `persona-power-user/network-full.txt:3` · `persona-novice/session.log:17` · `persona-novice/session.log:20` · `persona-novice/screenshots/05-notes-list-missing.png` · `persona-power-user/session.log:11`
  > "It said saved."
  - Note: `04-note-saved-toast.png` shows an empty New block form, not the toast; the toast is evidenced by session.log:17 only.
- **Repro:**
  1. Sign up, choose any workspace type, reach the dashboard.
  2. Open "New block"; enter Title "Dentist" and any body text.
  3. Click Save; observe the "Saved ✓" toast and the 500 in the network panel.
  4. On the dashboard, observe "Nothing here yet."; search "Dentist" for "No results".
- **Fix:** Make the /api/notes handler succeed; show the toast only on a 2xx response and keep the form populated on failure.

### 68a67def5d22 — Dashboard throws ReferenceError renderGraphOverlay is not defined on every load
- **Severity:** P2
- **So what:** A script aborts on each dashboard load; it may stop the card list rendering, so it is a suspect for the dead dashboard.
- **Framework tags:** console-error
- **Flow:** shape_1
- **Locator:** dashboard.html
- **Personas hit:** novice, power-user
- **Observed:**
  - Error logged on 4 dashboard loads for novice and 2 for power-user.
  - Dashboard was empty each time, but empty is also explained by the failed save; causal link unproven.
- **Environment:** persona `novice` · desktop-1440x900 · `http://localhost:8765/app/dashboard.html` · build `fixture02` (no build id captured) · `[00:55]`; also `power-user` · desktop-1440x900 · same URL · `[00:30]`
- **Expected:** No uncaught exceptions on load; the graph overlay renders or is not referenced.
- **Actual:** `[error] dashboard.html:1 Uncaught ReferenceError: renderGraphOverlay is not defined`
- **Evidence:** `persona-novice/console-full.txt:1` · `persona-novice/console-full.txt:2` · `persona-power-user/console-full.txt:1` · `persona-novice/session.log:12`
- **Repro:**
  1. Open `/app/dashboard.html` in a fresh workspace.
  2. Open the browser console; the error appears on load.
  3. Cause not isolated; whether it blocks card rendering is untested.
- **Fix:** Define or import renderGraphOverlay in dashboard.html, or remove the call; then retest whether saved cards render.

### 2e35eb253e1e — Memories lists facts the user never provided on a brand-new workspace
- **Severity:** P1
- **So what:** The page asserts false things about the user, so both personas stopped trusting the product, including its "Saved" message.
- **Framework tags:** broken-state, false-data
- **Flow:** shape_1
- **Locator:** /app/memories.html
- **Personas hit:** novice, power-user
- **Observed:**
  - Three memories shown on a workspace with zero stored notes.
  - Footer says "Memories are built from your notes and connected accounts." No notes or accounts existed.
  - Power-user assumed "a demo panel"; novice asked if the "Saved" message was also invented.
- **Environment:** persona `novice` · desktop-1440x900 · `http://localhost:8765/app/memories.html` · build `fixture02` (no build id captured) · `[04:30]`; also `power-user` · desktop-1440x900 · same URL · `[02:30]`
- **Expected:** An empty state on a new workspace, or memories derived from the user's own notes.
- **Actual:** "You prefer to schedule meetings on Tuesday afternoons." "Your team uses Jira and Slack." "You are working on a product launch in Q4."
- **Evidence:** `persona-novice/screenshots/06-memories.png` · `persona-novice/session.log:21` · `persona-power-user/session.log:14`
  > "None of that is true."
- **Repro:**
  1. Create a new workspace and add no notes.
  2. Click "Memories" in the top menu.
  3. Observe the three statements above.
- **Fix:** Render memories from the user's real data only; show an empty state until notes or accounts exist; remove seeded placeholder rows.

---

## Dropped for want of evidence
- Search returning "No results" for saved titles is a bug — none: consistent with the notes never being stored (see the P0).
- Whether renderGraphOverlay blocks card rendering — no DOM or network evidence either way.

## For other lenses
- Irreversible choice "Federated graph / Sovereign vault / Hybrid mesh" asked before any value — ux / onboarding.
- Jargon "Cards" vs "New block"; Settings terms "Vault attestation" — content.
- No keyboard shortcuts (Ctrl+K, Ctrl+N, /) — missing feature, ux.
- Promise "remembers everything" vs empty start — onboarding.

## Coverage gaps
- Edit, delete, reload persistence and two-tab behaviour never tested because no note could be saved.
- Settings toggles and Export not exercised; Export Markdown untested.
- Single viewport desktop-1440x900 only; no mobile.
- Persona power-user never opened the Dashboard console after the save; no timestamps in console log.

## Appendices
- A. Persona debriefs
- B. Session timelines
- C. Screenshot index
