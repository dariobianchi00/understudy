# Nimbus Notes — ux — Run 2026-09-08 (fixture02)

Nimbus failed its core job for both personas: it said "Saved ✓" on notes it never kept, showed invented "memories" about the user, and both gave up and would pay nothing.

## Top 3
1. **[P0] Save confirms "Saved ✓" but the note never appears in the cards list or search** — both personas failed the objective and quit (novice, power-user)
2. **[P0] Memories page presents invented facts about a brand-new user** — the novice stopped trusting even the "Saved" message (novice; P1 for power-user)
3. **[P2] Signup forces an irreversible workspace-type choice between three unexplained terms** — 43s of guessing before seeing any value (novice)

## Score
- **Score:** 2/10 — neither persona could save a note and find it again; both quit and said they would pay nothing

## Limits on this read
- **Personas:** novice, power-user — ⚠ INFERRED (generic); findings rest on personas the agent invented
- **Not reached:** Export, note edit/delete, mobile
- **Excluded:** "The login wall at /app/login.html — infrastructure, not a defect."; auth wall always
- **Models:** traversal `fixture-hand-authored` · scoring `opus`
- **Layer B:** applied to the Memories surface only; no other AI surface seen

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| novice | 02:41 (live preview only; note then lost) | at risk | Fail | Fail |
| power-user | not reached | not reached | Fail | Fail |

## Severity flips
- Memories with invented facts: P0 for the novice, who lost trust in the whole product; P1 for the power-user, who dismissed it as "a demo panel"
- Irreversible workspace-type choice: P2 for the novice, who guessed; a non-issue for the power-user ("Fine — I've seen worse.")

## Next action
- Make Save show success only after the server confirms the write; until then nothing else in this report matters.
