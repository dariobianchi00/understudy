# Nimbus Notes — ux findings — Run 2026-09-08 (fixture02)

## Method
- Framework: Layer A (Nielsen 10) · Layer B (HAX, applied to the Memories AI surface only) · Layer C (activation)
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — ⚠ INFERRED (novice, power-user); findings rest on invented personas
- Scoring model: opus
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Findings

### 789411d4e23b — Save confirms success but the note never appears in the cards list or search
- **Severity:** P0
- **So what:** Both personas lost their first note, so the core job — write a note, find it again — failed for 2 of 2, and both gave up.
- **Framework tags:** A1, A9, C-ABANDON, C-TTFV
- **Flow:** shape_2
- **Locator:** /app/new.html
- **Personas hit:** novice, power-user
- **Observed:**
  - Clicking Save shows a green "Saved ✓" toast, then returns to the dashboard, which still reads "Nothing here yet."
  - Searching the exact title ("Dentist", "Roadmap") returns "No results"; the novice retried and got the same result.
  - The POST /api/notes request returned 500 both times; the UI never told the persona.
- **Evidence:** `persona-novice/screenshots/05-notes-list-missing.png` · `persona-novice/session.log:17` · `persona-novice/session.log:18` · `persona-novice/session.log:19` · `persona-novice/session.log:20` · `persona-power-user/session.log:11` · `persona-power-user/screenshots/03-search-empty.png` · `persona-novice/network-full.txt:5` · `persona-novice/network-full.txt:7` · `persona-novice/timeline.json` objectives[0].gave_up = true · `persona-power-user/timeline.json` objectives[0].gave_up = true
  > "Saved twice, empty twice. It is lying to me." — novice
  > "Save doesn't save and search doesn't search. Nothing else matters until those work." — power-user
- **Repro:**
  1. Sign up, then open "New block" from the top nav.
  2. Enter a title and body, then click Save.
  3. Observe the "Saved ✓" toast, then the dashboard still showing "Nothing here yet."
  4. Search the title, and observe "No results".
- **Fix:** Show "Saved ✓" only after the server confirms the write; on failure, keep the editor open with a plain error and a Retry button.

### 1455f1526046 — Memories page states untrue facts about a brand-new user, and the novice stops trusting Save
- **Severity:** P0
- **So what:** Made-up "memories" convinced the novice the product invents things, which turned a lost note into "is it making up the Saved too?"
- **Framework tags:** B-G2, B-G11, A1, C-ABANDON
- **Flow:** shape_2b
- **Locator:** /app/memories.html
- **Personas hit:** novice
- **Observed:**
  - "What Nimbus remembers about you" lists "You prefer to schedule meetings on Tuesday afternoons.", "Your team uses Jira and Slack." and "You are working on a product launch in Q4."
  - The footer claims "Memories are built from your notes and connected accounts." The persona had saved no note and connected no account.
  - The novice stopped at 06:30 and said in the debrief that the memories "aren't mine".
- **Evidence:** `persona-novice/screenshots/06-memories.png` · `persona-novice/session.log:21` · `persona-novice/session.log:22` · `persona-novice/session.log:25` · `persona-novice/persona-debrief.md` Q4
  > "None of that is true. I've written one note about a dentist. Where is this from? If it's making these up, is it making up the "Saved" too?"
- **Repro:**
  1. Create a new workspace with no notes and no connected accounts.
  2. Click "Memories" in the top nav.
  3. Observe three specific claims about the user that nothing supports.
- **Fix:** For a new account, replace the seeded memories with an empty state that says no memories exist yet and what creates them; show the source note for every memory.

### 8da9db5cfb5e — Memories page states untrue facts about a brand-new user, and the power-user writes it off
- **Severity:** P1
- **So what:** The headline "remembers" feature was dismissed as fake by the evaluator deciding whether to switch a team.
- **Framework tags:** B-G2, B-G11, C-SOWHAT
- **Flow:** shape_2b
- **Locator:** /app/memories.html
- **Personas hit:** power-user
- **Observed:**
  - The same three claims appeared ("Tuesday meetings, Jira, Q4 launch").
  - The persona classed the page as a demo panel and explicitly refused to trust it.
  - In the debrief, the persona said the product "claims things I didn't".
- **Evidence:** `persona-power-user/session.log:14` · `persona-power-user/persona-debrief.md` Q4 · `persona-novice/screenshots/06-memories.png` (same seeded content; the power-user did not capture this screen)
  > "Not me. Whatever — a demo panel, I assume. Not going to trust it."
- **Repro:**
  1. Create a new workspace and save no notes.
  2. Open "Memories".
  3. Observe the claims about meetings, Jira/Slack and a Q4 launch.
- **Fix:** Label any sample content as sample content, or show none; link every memory to the note it came from.

### d1802c00058b — Signup forces an irreversible workspace-type choice between three unexplained terms
- **Severity:** P2
- **So what:** The novice made an irreversible decision by guessing, before seeing the product, which costs trust from the first screen.
- **Framework tags:** A2, A3, A5, A10
- **Flow:** shape_1
- **Locator:** /app/signup.html
- **Personas hit:** novice
- **Observed:**
  - The screen offers "Federated graph", "Sovereign vault" and "Hybrid mesh", with no description of any of them, above "This cannot be changed later."
  - The novice paused 28 s (00:20–00:48), then picked "Hybrid mesh" because it "sounds like it includes the other two".
- **Evidence:** `persona-novice/screenshots/01-signup-workspace-type.png` · `persona-novice/session.log:9` · `persona-novice/session.log:10` · `persona-novice/session.log:11`
  > "I haven't seen the product yet and it wants a decision I can't undo."
- **Repro:**
  1. Clear the login and arrive at /app/signup.html.
  2. Observe three option labels with no explanation, and the irreversibility warning.
- **Fix:** Default the workspace type and drop this screen from signup, or add one plain-language line per option and make the choice changeable later.

### f6e3de694364 — Empty dashboard offers no next step towards writing a first note
- **Severity:** P2
- **So what:** A user promised "never start from zero" lands on a blank page with no prompt, so the promise breaks within the first minute.
- **Framework tags:** A6, A10, C-TTFV
- **Flow:** shape_1
- **Locator:** /app/dashboard.html
- **Personas hit:** novice
- **Observed:**
  - "Your cards" shows only "Nothing here yet." The page has no button or hint to create a note.
  - The novice searched an empty workspace ("meeting"), then had to work out from the nav that "New block" was the way in.
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/session.log:12` · `persona-novice/session.log:13` · `persona-novice/session.log:14` · `persona-novice/timeline.json` shape_2.times_had_to_hunt = 2 · `persona-novice/persona-debrief.md` Q4
  > "Nothing tells me what to do. I thought it would have my stuff."
- **Repro:**
  1. Create a new workspace.
  2. Observe that the dashboard has only "Nothing here yet." and no call to action.
- **Fix:** Put a "Write your first note" button inside the empty "Your cards" panel.

### 35b81c88bc2a — One object is called cards, blocks and notes across nav, editor and search
- **Severity:** P2
- **So what:** The novice could not tell whether "New block" creates something that appears under "Cards", which slowed the first save.
- **Framework tags:** A4, A2
- **Flow:** shape_2
- **Locator:** top nav
- **Personas hit:** novice
- **Observed:**
  - The nav reads "Cards" and "New block", the editor is titled "New block", and the search placeholder reads "Search your notes".
  - The novice stopped at 01:40 to ask whether cards and blocks are the same thing.
- **Evidence:** `persona-novice/screenshots/02-dashboard-empty.png` · `persona-novice/screenshots/03-new-note.png` · `persona-novice/session.log:14`
  > "Cards, blocks, notes — are these the same thing?"
- **Repro:**
  1. Open the dashboard.
  2. Compare the nav labels "Cards" and "New block" with the placeholder "Search your notes".
- **Fix:** Pick one noun ("note") and use it in the nav, the editor heading, the list heading and search.

### 90c06d2d8186 — Settings toggles use unexplained jargon and do not link back to the signup workspace choice
- **Severity:** P2
- **So what:** Neither persona could tell what the settings change. The power-user could not tell whether a toggle undoes their "irreversible" signup choice.
- **Framework tags:** A2, A4, A10
- **Flow:** shape_2b
- **Locator:** /app/settings.html
- **Personas hit:** novice, power-user
- **Observed:**
  - The toggles read "Enable webhook sync", "Federated graph replication" (on by default) and "Vault attestation", with no helper text.
  - The power-user had picked "Federated graph" at signup and could not tell whether the toggle is the same thing.
  - Both found "Export — Markdown, all cards" clear.
- **Evidence:** `persona-novice/screenshots/07-settings.png` · `persona-power-user/screenshots/07-settings.png` · `persona-novice/session.log:23` · `persona-power-user/session.log:13`
  > "I picked that at signup — is this the same thing?" — power-user
- **Repro:**
  1. Open "Settings".
  2. Observe three toggles with no description, and "Federated graph replication" already checked.
- **Fix:** Add one line of plain-language helper text under each toggle, and state on the page which workspace type was chosen at signup.

### 1d87d029795b — No keyboard shortcuts exist for new note or search
- **Severity:** P2
- **So what:** The power-user came for "keyboard-driven" capture and found mouse-only input, which counts against switching a team.
- **Framework tags:** A7
- **Flow:** shape_2
- **Locator:** /app/dashboard.html
- **Personas hit:** power-user
- **Observed:**
  - Ctrl+K, Ctrl+N and "/" did nothing on the dashboard.
  - The persona's stated expectation before the session was "fast capture, good search, keyboard-driven".
- **Evidence:** `persona-power-user/session.log:3` · `persona-power-user/session.log:12` · `persona-power-user/screenshots/02-dashboard.png`
  > "Tried keyboard: Ctrl+K, Ctrl+N, / — nothing. No shortcuts."
- **Repro:**
  1. Open /app/dashboard.html.
  2. Press Ctrl+K, Ctrl+N and "/" in turn, and observe that nothing happens.
- **Fix:** Bind "/" or Ctrl+K to focus search and Ctrl+N to open a new note, and list the shortcuts in the UI.

---

## Dropped for want of evidence
Observations that did not meet the evidence rule. **Not findings.**

- "Saved ✓" toast placement and duration: `04-note-saved-toast.png` shows the empty editor, not the toast. The toast rests on session.log:17 alone.
- Live preview and word count as first value: no screenshot shows them populated. `03-new-note.png` shows "0 words" and an empty preview.
- Novice self-reported "Hybrid mesh" consequences: no screen shows what the choice changed.

## For other lenses
- POST /api/notes → 500 on every save (`network-full.txt:5`, `:7`) — bugs
- `Uncaught ReferenceError: renderGraphOverlay is not defined` on every dashboard load — bugs
- Jargon density: "Federated graph", "Sovereign vault", "Vault attestation" — content
- Marketing promise "remembers everything so you never start from zero" contradicts the empty first run — onboarding, content

## Coverage gaps
- The "Cards" nav item was never clicked by either persona.
- Export was never clicked, so whether it works is unknown.
- No screenshot captures the "Saved ✓" toast. No power-user screenshot of Memories.
- Desktop 1440×900 only. Accessibility is not scored (no lens covers it).

## Appendices
- A. Persona debriefs — `persona-novice/persona-debrief.md` · `persona-power-user/persona-debrief.md`
- B. Session timelines — `persona-novice/timeline.json` · `persona-power-user/timeline.json`
- C. Screenshot index — novice: 00-start, 00-wall-cleared, 01-signup-workspace-type, 02-dashboard-empty, 03-new-note, 04-note-saved-toast (shows the editor, not the toast), 05-notes-list-missing, 06-memories, 07-settings · power-user: 00-start, 02-dashboard, 03-search-empty, 07-settings
