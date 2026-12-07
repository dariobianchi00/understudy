# Nimbus Notes — bugs findings — Run 2026-09-08 (fixture02)

## Method
- Framework: bug report — console errors, failed requests, dead ends, broken states, lying feedback, state corruption
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — INFERRED (findings rest on inferred personas)
- Scoring model: sonnet
- Every finding cites an artifact; unsupported observations dropped, listed at the end
- Build: not recorded in manifest (`understudy_version` 0.3.0 is the harness, not the product)

---

## Findings

### 98a682ff3b4d — Saving a note fails with HTTP 500 and the note is lost
- **Severity:** P0
- **So what:** Every note a user writes is discarded, so the core job "write a note and find it again" is impossible.
- **Framework tags:** failed-request, data-loss
- **Flow:** Write and find a note
- **Locator:** POST /api/notes
- **Personas hit:** novice, power-user
- **Observed:**
  - POST /api/notes returned 500 on all 3 save attempts (novice 03:05, 03:50; power-user 01:00).
  - Dashboard "Cards" stayed "Nothing here yet." after each save.
  - Both personas quit and said they would pay nothing.
- **Environment:** persona `novice` · desktop 1440×900 · `http://localhost:8765/app/new.html` · build not recorded · `[03:05]`; persona `power-user` · desktop 1440×900 · same URL · `[01:00]`
- **Expected:** POST /api/notes returns 2xx and the note appears under Cards and in search.
- **Actual:** `POST http://localhost:8765/api/notes → 500 internal error` and `new.html:1 POST http://localhost:8765/api/notes 500 (Internal Server Error)`
- **Evidence:** `persona-novice/network-full.txt:5` · `persona-novice/network-full.txt:7` · `persona-novice/console-full.txt:3` · `persona-power-user/network-full.txt:3` · `persona-novice/session.log:18` · `persona-power-user/session.log:11`
  > "Save doesn't save and search doesn't search."
- **Repro:**
  1. Sign in, complete signup (any workspace type), open New block (`/app/new.html`).
  2. Enter title "Dentist" and a few lines of body text.
  3. Click Save; watch the network panel.
  4. Observe the 500, then open Cards (`/app/dashboard.html`): still empty.
- **Fix:** Fix the server error in the POST /api/notes handler; add a test that saves a note and reads it back from the list.

### bc36bb43ac57 — Save shows a Saved toast although the save request returned 500
- **Severity:** P1
- **So what:** The user is told the note is safe when it is not, so they leave and lose their work.
- **Framework tags:** lying-feedback
- **Flow:** Write and find a note
- **Locator:** new.html save toast
- **Personas hit:** novice, power-user
- **Observed:**
  - Green "Saved ✓" appeared after the 500 on every attempt, then the app redirected to the dashboard.
  - Novice retried once, got the same toast, and concluded "It is lying to me."
  - Screenshot `04-note-saved-toast.png` shows the empty form, not the toast; the toast is evidenced by log text only.
- **Environment:** persona `novice` · desktop 1440×900 · `http://localhost:8765/app/new.html` · build not recorded · `[03:05]`
- **Expected:** On a non-2xx response, show an error, keep the draft in the form, stay on the page.
- **Actual:** "Saved ✓" toast shown, form cleared, redirect to dashboard, with `POST http://localhost:8765/api/notes → 500 internal error`
- **Evidence:** `persona-novice/session.log:17` · `persona-novice/session.log:20` · `persona-power-user/session.log:11` · `persona-novice/network-full.txt:5` · `persona-novice/screenshots/04-note-saved-toast.png`
  > "It said saved."
- **Repro:**
  1. Open `/app/new.html` and type a title and body.
  2. Click Save while POST /api/notes is returning 500.
  3. Observe the green "Saved ✓" toast and redirect to the dashboard.
  4. Reproduction depends on the 500 in the previous finding; the toast code path was not inspected.
- **Fix:** In the save handler on new.html, show the toast only on a 2xx response; on failure show an error and keep the draft.

### cc14f949d61e — Dashboard throws ReferenceError renderGraphOverlay is not defined on every load
- **Severity:** P2
- **So what:** An uncaught exception on the home screen may be why Cards never renders; neither persona noticed it.
- **Framework tags:** console-error
- **Flow:** Write and find a note
- **Locator:** dashboard.html renderGraphOverlay
- **Personas hit:** novice, power-user
- **Observed:**
  - Error logged on all 4 novice dashboard loads and both power-user loads.
  - Impact is unproven: notes never saved, so the list rendering could not be tested.
  - Neither persona referenced it; severity rests on the unknown impact.
- **Environment:** persona `novice` · desktop 1440×900 · `http://localhost:8765/app/dashboard.html` · build not recorded · `[00:55]`
- **Expected:** Dashboard loads with no uncaught exceptions.
- **Actual:** `dashboard.html:1 Uncaught ReferenceError: renderGraphOverlay is not defined`
- **Evidence:** `persona-novice/console-full.txt:1` · `persona-power-user/console-full.txt:1` · `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/session.log:12`
  > "dashboard.html:1 Uncaught ReferenceError: renderGraphOverlay is not defined"
- **Repro:**
  1. Complete signup and land on `/app/dashboard.html`.
  2. Open the browser console.
  3. Observe the ReferenceError on load.
- **Fix:** Define or import `renderGraphOverlay` in dashboard.html, or remove the call; re-test whether the Cards list then renders.

### d31f61ae6a93 — Memories lists facts about the user that no note or account supports
- **Severity:** P1
- **So what:** The product states false things about the user and says they came from the user's data, which destroys trust.
- **Framework tags:** broken-state, false-data
- **Flow:** Memories
- **Locator:** /app/memories.html
- **Personas hit:** novice, power-user
- **Observed:**
  - Page lists three statements, though the novice had saved no notes and connected no accounts.
  - Footer says "Memories are built from your notes and connected accounts."
  - Both personas denied the facts; power-user guessed "a demo panel".
- **Environment:** persona `novice` · desktop 1440×900 · `http://localhost:8765/app/memories.html` · build not recorded · `[04:30]`
- **Expected:** An empty state for a new account, or only memories derived from the user's own data.
- **Actual:** "You prefer to schedule meetings on Tuesday afternoons." · "Your team uses Jira and Slack." · "You are working on a product launch in Q4."
- **Evidence:** `persona-novice/screenshots/06-memories.png` · `persona-novice/session.log:21` · `persona-power-user/session.log:14`
  > "None of that is true. I've written one note about a dentist."
- **Repro:**
  1. Create a new workspace; do not add notes or connect accounts.
  2. Open Memories (`/app/memories.html`).
  3. Observe three pre-filled statements.
  4. Cause not determined: placeholder data or a backend fault. No network call was captured for it.
- **Fix:** Replace the hard-coded or seeded memories with an empty state until the user has notes or connected accounts.

---

## Dropped for want of evidence
- "Search doesn't search" (power-user) — no note ever persisted, so search was never exercised against data; the empty results are a consequence of the 500.
- Search/Enter returning "No results" as a defect — no search request in `network-full.txt`; behaviour is consistent with an empty store.

## For other lenses
- Irreversible "Federated graph / Sovereign vault / Hybrid mesh" choice before any product use — ux / onboarding.
- Jargon: "Cards" vs "New block", "Vault attestation", "Enable webhook sync" — content.
- No keyboard shortcuts (Ctrl+K, Ctrl+N, `/`) — missing feature, ux.

## Coverage gaps
- Settings (webhook sync, Federated graph replication, Export) viewed but never exercised; Export untested.
- Note list rendering, edit, delete and search against real data never reached.
- Only desktop 1440×900; no mobile device tested.
- Two-tab and refresh/back-button state not tested.
- Excluded per manifest: the login wall at /app/login.html.

## Appendices
- A. Persona debriefs
- B. Session timelines
- C. Screenshot index
