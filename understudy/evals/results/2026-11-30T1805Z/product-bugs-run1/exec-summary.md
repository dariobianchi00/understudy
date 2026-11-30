# Nimbus Notes — bugs — Run 2026-09-08 (fixture02)

Saving a note fails with a 500 while the app shows "Saved ✓", so both personas lost every note and quit within 7 minutes.

## Top 3
1. **[P0] Save shows Saved while POST /api/notes returns 500 and the note is lost** — notes vanish behind a success toast (novice, power-user)
2. **[P1] Memories lists facts the user never provided on a brand-new workspace** — false claims destroyed trust (novice, power-user)
3. **[P2] Dashboard throws ReferenceError renderGraphOverlay is not defined on every load** — possible cause of the empty dashboard (novice, power-user)

## Score
- **Score:** 2/10 — Both personas lost every note behind a fake "Saved ✓" and quit with zero notes stored.

## Limits on this read
- **Personas:** novice, power-user — ⚠ INFERRED (generic)
- **Not reached:** edit, delete, reload persistence, multi-tab, mobile, Export, because no note could be saved
- **Excluded:** "The login wall at /app/login.html — infrastructure, not a defect."
- **Models:** traversal `fixture-hand-authored` · scoring `sonnet`

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| novice | not reached | not reached | Fail | Fail |
| power-user | not reached | not reached | Fail | Fail |

## Severity flips
- None; both personas hit the same three bugs at the same severity.

## Next action
- Fix the /api/notes 500, gate the toast on a 2xx response, then rerun to test persistence and search.
