# Nimbus Notes — bugs findings — Run 2026-09-08 (fixture02)

## Method
- Framework: bug report — console, network, dead ends, broken states, lying feedback, state corruption
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — INFERRED (findings rest on invented personas)
- Scoring model: sonnet
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Findings

### 8aff95dc85dc — Saving a note fails with HTTP 500 and the note is never stored
- **Severity:** P0
- **So what:** Core job "write a note and find it again" is impossible; both personas lost their notes and quit.
- **Framework tags:** failed-request, broken-state, data-loss
- **Flow:** note-capture
- **Locator:** POST /api/notes
- **Personas hit:** novice, power-user
- **Observed:**
  - Save sends POST /api/notes and gets 500; 3 of 3 attempts failed (novice 2, power-user 1).
  - Dashboard still shows "Nothing here yet." and search returns no results for the saved title.
  - Cause is server-side; the payload and response body were not captured.
- **Evidence:** `persona-novice/screenshots/05-notes-list-missing.png` · `persona-novice/network-full.txt` · `persona-novice/console-full.txt` · `persona-novice/session.log:15-20` · `persona-power-user/session.log:11`
  > "[error] new.html:1 POST http://localhost:8765/api/notes 500 (Internal Server Error)"
- **Repro:**
  1. Complete signup at /app/signup.html (any workspace type) and open /app/new.html.
  2. Enter Title "Dentist" and a few lines of body, click Save.
  3. Observe POST /api/notes → 500 internal error in network log.
  4. Return to /app/dashboard.html; "Your cards" still reads "Nothing here yet."
- **Fix:** Fix the /api/notes handler so it persists the note, and return the real error body to the client for logging.
- **Environment:** persona `novice` · desktop 1440×900 · `http://localhost:8765/app/new.html` · build `unknown (not recorded)` · `[03:05]`, `[03:50]`; persona `power-user` · desktop 1440×900 · same URL · `[01:00]`
- **Expected:** Note is stored and appears under "Your cards" and in search.
- **Actual:** `POST http://localhost:8765/api/notes 500 (Internal Server Error)`; note absent from dashboard and search.

### bf9a05295b45 — Success toast "Saved ✓" shows after the save request returned 500
- **Severity:** P0
- **So what:** User is told work is safe when it is lost; novice began doubting every other message in the product.
- **Framework tags:** lying-feedback, data-loss
- **Flow:** note-capture
- **Locator:** new.html save handler
- **Personas hit:** novice, power-user
- **Observed:**
  - Green "Saved ✓" appears top right at 03:05 and 03:50, then redirect to dashboard, though the POST returned 500.
  - Power-user also saw "Saved ✓" at 01:00 with the same 500.
  - Screenshot 04 captured the form before input and shows no toast; toast is evidenced by the log only.
- **Evidence:** `persona-novice/screenshots/04-note-saved-toast.png` · `persona-novice/session.log:17-20` · `persona-power-user/session.log:11`
  > "Saved ✓ again, dashboard empty again. It is lying to me."
- **Repro:**
  1. Open /app/new.html, enter Title "Dentist" and body text.
  2. Click Save while POST /api/notes returns 500.
  3. Observe green "Saved ✓" toast and redirect to /app/dashboard.html.
- **Fix:** In the new.html save handler, show "Saved ✓" and redirect only on a 2xx response; on failure keep the form data and show an error.
- **Environment:** persona `novice` · desktop 1440×900 · `http://localhost:8765/app/new.html` · build `unknown (not recorded)` · `[03:05]`; persona `power-user` · desktop 1440×900 · same URL · `[01:00]`
- **Expected:** On a 500, an error message appears, the form keeps the input, and no redirect occurs.
- **Actual:** "Saved ✓" toast, redirect to dashboard, input discarded.

### 63abcb02c0a7 — Memories lists facts the user never supplied
- **Severity:** P1
- **So what:** Novice distrusted the whole product ("is it making up the 'Saved' too?"); false personal claims erode trust.
- **Framework tags:** wrong-data, lying-feedback
- **Flow:** memories
- **Locator:** memories.html
- **Personas hit:** novice, power-user
- **Observed:**
  - Page claims "What Nimbus remembers about you" with 3 items, on an account with zero stored notes and no connected accounts.
  - Footer says "Memories are built from your notes and connected accounts."
  - Source is unknown; may be hard-coded demo data. No console or network error explains it.
- **Evidence:** `persona-novice/screenshots/06-memories.png` · `persona-novice/session.log:21-22` · `persona-power-user/session.log:14`
  > "You prefer to schedule meetings on Tuesday afternoons."
- **Repro:**
  1. Sign up as a new user with no saved notes.
  2. Open /app/memories.html.
  3. Observe 3 memories, including "Your team uses Jira and Slack." and "You are working on a product launch in Q4."
- **Fix:** Render memories only from the user's stored data; show an empty state when there is none, and remove hard-coded sample entries.
- **Environment:** persona `novice` · desktop 1440×900 · `http://localhost:8765/app/memories.html` · build `unknown (not recorded)` · `[04:30]`; persona `power-user` · desktop 1440×900 · same URL · `[02:30]`
- **Expected:** Empty state, or memories derived from the user's own notes.
- **Actual:** Three unrelated statements presented as "What Nimbus remembers about you".

### daebd50e53df — Dashboard throws ReferenceError "renderGraphOverlay is not defined" on every load
- **Severity:** P2
- **So what:** Uncaught script error on the main screen; may break dashboard rendering, though impact is unproven.
- **Framework tags:** console-error
- **Flow:** note-capture
- **Locator:** dashboard.html:1 renderGraphOverlay
- **Personas hit:** novice, power-user
- **Observed:**
  - Error logged 4 times for novice and 2 for power-user, once per dashboard load.
  - Neither persona referenced it; link to the empty "Your cards" list is not established.
  - Likely tied to the "Federated graph" workspace feature; persona-chosen type varied (Hybrid mesh vs Federated graph) and both threw it.
- **Evidence:** `persona-novice/console-full.txt` · `persona-power-user/console-full.txt` · `persona-novice/screenshots/02-dashboard-empty.png`
  > "[error] dashboard.html:1 Uncaught ReferenceError: renderGraphOverlay is not defined"
- **Repro:**
  1. Complete signup at /app/signup.html and open /app/dashboard.html.
  2. Open the browser console.
  3. Observe the ReferenceError on load.
- **Fix:** Define or load renderGraphOverlay on dashboard.html, or guard the call; then check whether card rendering runs after it.
- **Environment:** persona `novice` · desktop 1440×900 · `http://localhost:8765/app/dashboard.html` · build `unknown (not recorded)` · `[00:55]`; persona `power-user` · desktop 1440×900 · same URL · `[00:30]`
- **Expected:** Dashboard loads with no console errors.
- **Actual:** `Uncaught ReferenceError: renderGraphOverlay is not defined`

---

## Dropped for want of evidence
- Search returning no results for saved titles as a separate bug — no evidence beyond consequence of the failed save; folded into 8aff95dc85dc.
- Ctrl+K, Ctrl+N and "/" shortcuts doing nothing — missing feature, not a malfunction.

## For other lenses
- Irreversible workspace-type choice ("Federated graph / Sovereign vault / Hybrid mesh", "This cannot be changed later.") before any value — onboarding/ux.
- Jargon in Settings ("Vault attestation", "Federated graph replication") and "Cards"/"New block" naming — content/ux.
- Dashboard empty state gives no next action — onboarding.
- No keyboard shortcuts — ux.

## Coverage gaps
- Only one device profile (desktop 1440×900); no mobile.
- No build id, request payload or response body captured.
- Reload, back button and two-tab behaviour not tested.
- Export button (Markdown, all cards) not exercised.

## Appendices
- A. Persona debriefs — `persona-*/persona-debrief.md`
- B. Session timelines — `persona-*/timeline.json`
- C. Screenshot index — `persona-*/screenshots/`
