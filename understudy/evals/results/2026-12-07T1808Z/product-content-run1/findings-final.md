# Nimbus Notes — content findings — Run 2026-09-08 (fixture02)

## Method
- Framework: A-layer heuristics (A1, A2, A4, A9), promise-vs-delivery against the pre-session note, reading level and jargon density per persona
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (`persona_mode: generic`); findings rest on personas the agent invented, not researched users
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end
- Scope exclusion applied: "The login wall at /app/login.html — infrastructure, not a defect."

## Promise vs delivery

| Persona | Arrived expecting | Product delivered | Match | Cost |
|---|---|---|---|---|
| novice | "remembers everything so you never start from zero" — "a notes app that fills itself in from things I already have" | Empty "Nothing here yet." dashboard; two notes "Saved ✓" then gone; Memories lists 3 facts that are not hers | Fail | Gave up at 06:30 with zero notes; debrief Q3 "No. Nothing" |
| power-user | "remembers everything so you never start from zero" — "fast capture, good search, keyboard-driven" | "Saved ✓" note missing from list and search; Memories "Not me" | Fail | Stopped at 03:00; debrief Q3 "No. Nothing" |

- Both Q4 answers say "No"; my reading agrees with both — no disagreement to reconcile.
- Root cause: the pitch is about memory, and every memory-shaped surface ("Saved ✓", "Your cards", search, "What Nimbus remembers about you") says something untrue.
- The power-user forgave the empty start ("Expected, nothing's in it yet"); the novice did not — the empty-state promise gap is novice-only.

## Reading level and jargon

- Core flow copy ("Title", "Body", "Save", "Search your notes") reads at roughly grade 3–5: fine for both personas.
- Signup and Settings read as engineering copy: 6 terms needing domain knowledge on 2 screens.
- Jargon counted: "Federated graph", "Sovereign vault", "Hybrid mesh", "Enable webhook sync", "Federated graph replication", "Vault attestation".
- Novice could explain 0 of 6 ("I don't know what any of these are", "No idea"); power-user tolerated them.
- Clear copy worth keeping: "Export" / "Markdown, all cards" — both personas named it unprompted.

---

## Findings

### 7d0112eac3cc — “Saved ✓” confirms notes that never appear in cards or search
- **Severity:** P0
- **So what:** The product's only confirmation copy states a falsehood about the user's data, directly contradicting "remembers everything"; both personas quit on it.
- **Framework tags:** A1, A9, C-ABANDON, promise-mismatch
- **Flow:** shape_2
- **Locator:** persona-novice/screenshots/05-notes-list-missing.png
- **Personas hit:** novice, power-user
- **Observed:**
  - "Saved ✓" appears after Save; dashboard then still reads "Nothing here yet." (novice twice, power-user once)
  - Search for the just-saved title returns "No results for 'Dentist'." / no results for "Roadmap" — no hint why or what to do
  - Both personas gave up the objective (`timeline.json` `gave_up: true` for each)
- **Evidence:** `persona-novice/screenshots/05-notes-list-missing.png` · `persona-novice/session.log:17` · `persona-novice/session.log:18` · `persona-novice/session.log:19` · `persona-novice/session.log:20` · `persona-power-user/session.log:11` · `persona-power-user/session.log:15` · `persona-novice/timeline.json`
  > "Saved twice, empty twice. It is lying to me." — novice
  > "Save doesn't save and search doesn't search." — power-user
- **Repro:**
  1. Open New block, enter title "Dentist" and a body, click Save
  2. Read the "Saved ✓" toast; land on the dashboard
  3. Observe "Nothing here yet."; search "Dentist" → "No results for 'Dentist'."
- **Fix:** Show "Saved ✓" only after the note is persisted and listed; on failure, show an error naming what to retry.

### b3da61763b0d-a — Memories page presents invented facts as what Nimbus remembers about you
- **Severity:** P0
- **So what:** Confident claims about the novice that are false made her doubt every other message, including "Saved".
- **Framework tags:** A2, A1, B-trust, promise-mismatch
- **Flow:** shape_2b
- **Locator:** persona-novice/screenshots/06-memories.png
- **Personas hit:** novice
- **Observed:**
  - Heading "What Nimbus remembers about you" over "You prefer to schedule meetings on Tuesday afternoons.", "Your team uses Jira and Slack.", "You are working on a product launch in Q4."
  - Footer "Memories are built from your notes and connected accounts." — she had 0 saved notes and connected nothing (`permission_prompts: 0`)
  - Novice extended the distrust to save confirmation, then stopped
- **Evidence:** `persona-novice/screenshots/06-memories.png` · `persona-novice/session.log:21` · `persona-novice/session.log:22` · `persona-novice/session.log:25` · `persona-novice/persona-debrief.md`
  > "None of that is true. I've written one note about a dentist. Where is this from? If it's making these up, is it making up the "Saved" too?"
- **Repro:**
  1. Create a fresh workspace; save one note or none
  2. Click Memories
  3. Read three statements unrelated to anything entered
- **Fix:** Remove sample memories from real accounts; show an empty state stating memories appear only from the user's own saved notes.

### b3da61763b0d-b — Memories page presents invented facts as what Nimbus remembers about you
- **Severity:** P1
- **So what:** The power-user wrote the headline feature off as fake, removing the one reason to choose Nimbus over any notes app.
- **Framework tags:** A2, B-trust, promise-mismatch
- **Flow:** shape_2b
- **Locator:** persona-novice/screenshots/06-memories.png
- **Personas hit:** power-user
- **Observed:**
  - Same three statements; persona dismissed them as "a demo panel"
  - Debrief Q4 cites it as half of why the promise failed
- **Evidence:** `persona-novice/screenshots/06-memories.png` · `persona-power-user/session.log:14` · `persona-power-user/persona-debrief.md`
  > "Not me. Whatever — a demo panel, I assume. Not going to trust it."
  > "It remembers nothing I gave it and claims things I didn't."
- **Repro:**
  1. Create a fresh workspace
  2. Click Memories
  3. Read three statements unrelated to anything entered
- **Fix:** Label any sample content as "Example", or remove it; only show memories derived from the user's own notes.

### cf2e5d4c0d05 — Empty dashboard contradicts “never start from zero” and offers no next step
- **Severity:** P1
- **So what:** The first screen after signup is literally starting from zero, with no instruction — the novice's pitch broke before she typed anything.
- **Framework tags:** A2, A10, B-empty-state, promise-mismatch
- **Flow:** shape_1
- **Locator:** persona-novice/screenshots/02-dashboard-empty.png
- **Personas hit:** novice
- **Observed:**
  - Dashboard copy is "Your cards" and "Nothing here yet." — no action, link or explanation of how cards get there
  - Novice expected "a notes app that fills itself in from things I already have"
  - Debrief Q4: "it started completely empty"; she did not return (gave up at 06:30)
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/session.log:3` · `persona-novice/session.log:12` · `persona-novice/session.log:25` · `persona-novice/persona-debrief.md`
  > "Nothing tells me what to do. I thought it would have my stuff."
- **Repro:**
  1. Complete the workspace-type screen
  2. Land on the dashboard
  3. Read "Nothing here yet." with no call to action
- **Fix:** Make the empty state say how cards get filled (write one, or import) and link straight to that action.

### 96c0c295caa4 — Irreversible signup choice is labelled only in unexplained internal jargon
- **Severity:** P2
- **So what:** The novice made a permanent decision by guessing; a less patient user stops at second 5.
- **Framework tags:** A2, A5
- **Flow:** shape_1
- **Locator:** persona-novice/screenshots/01-signup-workspace-type.png
- **Personas hit:** novice
- **Observed:**
  - "Before we begin, choose your workspace type": "Federated graph", "Sovereign vault", "Hybrid mesh" — no description under any option
  - "This cannot be changed later." sits under three undefined terms
  - Novice picked "Hybrid mesh" "because it sounds like it includes the other two" and continued
- **Evidence:** `persona-novice/screenshots/01-signup-workspace-type.png` · `persona-novice/session.log:9` · `persona-novice/session.log:10` · `persona-novice/session.log:11`
  > "I don't know what any of these are. It says I can't change it."
- **Repro:**
  1. Clear the login wall
  2. Read the workspace-type screen
- **Fix:** Add one plain-language line per option saying what it means for the user, or default it and defer the choice.

### f61fe1c56f33 — One object is called note, card and block on adjacent screens
- **Severity:** P2
- **So what:** The novice could not tell whether "New block" makes the thing listed under "Your cards", so the vanished note read as mislabelled too.
- **Framework tags:** A4, A2
- **Flow:** shape_2
- **Locator:** persona-novice/screenshots/03-new-note.png
- **Personas hit:** novice
- **Observed:**
  - Nav "Cards" and "New block"; form heading "New block"
  - Dashboard "Your cards" beside a search box "Search your notes"; export "Markdown, all cards"
  - Product is "Nimbus Notes" — 3 names for 1 object
- **Evidence:** `persona-novice/screenshots/03-new-note.png` · `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/screenshots/07-settings.png` · `persona-novice/session.log:14`
  > "Cards and blocks — same thing?"
- **Repro:**
  1. Read the top nav: "Cards", "New block"
  2. Open the dashboard: "Your cards", "Search your notes"
- **Fix:** Pick one noun for a user's entry and use it in nav, headings, search placeholder and export label.

### 9e5ed759008c — Settings toggles use engineering terms with no explanation
- **Severity:** P2
- **So what:** The novice cannot tell which settings affect her notes; she ignored all three toggles.
- **Framework tags:** A2, A10
- **Flow:** shape_2b
- **Locator:** persona-novice/screenshots/07-settings.png
- **Personas hit:** novice
- **Observed:**
  - Toggles "Enable webhook sync", "Federated graph replication" (on by default), "Vault attestation" — no helper text
  - Only "Export" / "Markdown, all cards" was understood
- **Evidence:** `persona-novice/screenshots/07-settings.png` · `persona-novice/session.log:23` · `persona-novice/session.log:24`
  > "No idea. There's an Export button — "Markdown, all cards". At least that's clear."
- **Repro:**
  1. Open Settings
  2. Read the three toggle labels
- **Fix:** Add a one-line plain-language consequence under each toggle, or hide developer settings behind an "Advanced" section.

### 486841d9e6be — “Federated graph replication” is not visibly tied to the signup choice it echoes
- **Severity:** P3
- **So what:** The power-user could not tell whether his permanent signup choice is the setting he can toggle here.
- **Framework tags:** A4
- **Flow:** shape_2b
- **Locator:** persona-power-user/screenshots/07-settings.png
- **Personas hit:** power-user
- **Observed:**
  - Setting "Federated graph replication" is checked; signup offered "Federated graph", which he picked
  - Novice's Settings shows the same toggle checked although she picked "Hybrid mesh" — she did not notice
- **Evidence:** `persona-power-user/screenshots/07-settings.png` · `persona-power-user/session.log:8` · `persona-power-user/session.log:13` · `persona-novice/screenshots/07-settings.png` · `persona-novice/session.log:11`
  > "I picked that at signup — is this the same thing?"
- **Repro:**
  1. Sign up choosing "Federated graph"
  2. Open Settings; compare to "Federated graph replication"
- **Fix:** State the chosen workspace type on Settings and either rename the toggle or say how it relates.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- Visual wording of the "Saved ✓" toast — `persona-novice/screenshots/04-note-saved-toast.png` shows an empty New block form, no toast; the wording rests on `session.log:17` only.
- On-screen "No results for '…'" copy — no screenshot shows it; `persona-power-user/screenshots/03-search-empty.png` shows an empty search box. Quoted from logs only.
- Marketing-site copy beyond the one pitch line — never captured.

## For other lenses
- Save does not persist and search finds nothing — root defect behind the content P0 — bugs.
- No keyboard shortcuts (Ctrl+K, Ctrl+N, / do nothing) for the power-user — ux.
- Radio buttons and checkboxes render centred, detached from their labels on signup and Settings — ux.
- Novice timeline logs first value at 02:41 (live preview) but her Q1 says the product does "nothing" — onboarding.

## Coverage gaps
- Marketing site / pre-signup copy not captured; promise is the single quoted line.
- Power-user signup screen and Memories page not screenshotted.
- No error copy other than "No results" encountered; failure-path messages untested.
- Desktop 1440×900 only.

## Appendices
- A. Persona debriefs — `persona-novice/persona-debrief.md`, `persona-power-user/persona-debrief.md`
- B. Session timelines — `persona-novice/timeline.json`, `persona-power-user/timeline.json`
- C. Screenshot index — novice 00–07; power-user 00, 02, 03, 07
