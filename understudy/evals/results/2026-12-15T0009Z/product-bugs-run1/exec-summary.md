# Nimbus Notes — bugs — Run 2026-09-08 (fixture02)

Saving a note returns HTTP 500 while the UI says "Saved ✓", so every note is silently lost and both personas quit.

## Top 3
1. **[P0] Saving a note fails with HTTP 500 and the note is never stored** — core job impossible; 3 of 3 saves lost (novice, power-user)
2. **[P0] Success toast "Saved ✓" shows after the save request returned 500** — user told work is safe when it is gone (novice, power-user)
3. **[P1] Memories lists facts the user never supplied** — false personal claims destroyed trust (novice, power-user)

## Score
- **Score:** 1/10 — neither persona could keep a single note, and the app told them it had; both would not return or pay

## Limits on this read
- **Personas:** novice, power-user — ⚠ INFERRED (generic)
- **Not reached:** Export, note edit/delete, reload/back/two-tab behaviour, mobile
- **Excluded:** "The login wall at /app/login.html — infrastructure, not a defect."
- **Models:** traversal `fixture-hand-authored` · scoring `sonnet`

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| novice | n/a | not reached | Fail | Fail |
| power-user | n/a | not reached | Fail | Fail |

## Severity flips
- None; both personas hit the same bugs at the same severity.

## Next action
- Fix the /api/notes 500 and gate the "Saved ✓" toast on a 2xx response.
