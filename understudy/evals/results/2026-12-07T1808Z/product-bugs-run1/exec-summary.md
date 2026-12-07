# Nimbus Notes — bugs — Run 2026-09-08 (fixture02)

Saving a note fails with a 500 while the app says "Saved ✓", so both personas lost their notes and quit within 7 minutes.

## Top 3
1. **[P0] Saving a note fails with HTTP 500 and the note is lost** — 3 of 3 save attempts failed; no note was ever stored (novice, power-user)
2. **[P1] Save shows a Saved toast although the save request returned 500** — user is told work is safe when it is gone (novice, power-user)
3. **[P1] Memories lists facts about the user that no note or account supports** — false claims about the user erode trust in everything else (novice, power-user)

## Score
- **Score:** 1/10 — neither persona could store a single note, and the app falsely confirmed saves; both said they would pay nothing.

## Limits on this read
- **Personas:** novice, power-user — ⚠ INFERRED (generic)
- **Not reached:** note list, edit, delete, real search, Export, mobile
- **Excluded:** The login wall at /app/login.html — infrastructure, not a defect.
- **Models:** traversal `fixture-hand-authored` · scoring `sonnet`

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| novice | not reached | not reached | Fail | Fail |
| power-user | not reached | not reached | Fail | Fail |

## Severity flips
- None. Both personas hit the same bugs at the same severity.

## Next action
- Fix the POST /api/notes 500, then make the toast depend on the response status.
