# Nimbus Notes — onboarding — Run 2026-09-08 (fixture02)

Neither persona reached first value: Save says "Saved ✓" while the server returns 500, so both abandoned within seven minutes with nothing kept.

## Top 3
1. **[P0] Save shows "Saved ✓" while POST /api/notes returns 500, so no note is ever kept** — 0 of 2 personas reached value; both quit here and would pay nothing (novice, power-user)
2. **[P0] Memories page asserts invented facts about a brand-new user, and the novice stops trusting "Saved"** — fabricated "memories" turned a bug into distrust of the whole product (novice)
3. **[P2] Signup forces an irreversible "workspace type" choice in unexplained jargon before any value** — 43 s of hesitation and a guess on screen one (novice)

## Score
- **Score:** 1/10 — no persona could keep a single note; both abandoned within 7 minutes and said they would pay nothing.

## Limits on this read
- **Personas:** novice, power-user — ⚠ INFERRED (generic)
- **Not reached:** a stored note; retrieval, editing, return visit; Export never clicked
- **Excluded:** "The login wall at /app/login.html — infrastructure, not a defect."
- **Models:** traversal `fixture-hand-authored` · scoring `opus`

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| novice | 02:41 (live preview only, retracted) | not reached | Fail | Fail |
| power-user | — | not reached | Fail | Fail |

- Required steps to value: 5 · Drop-off: dashboard after Save · Abandoned at 06:30 and 03:00 of a 90-min cap
- "Product said saved ≠ value": both saw "Saved ✓"; neither had a note

## Severity flips
- Memories invented facts: P0 for novice (trust broken) · P2 for power-user (dismissed as demo)
- Irreversible workspace-type choice: P2 for novice · non-issue for power-user ("Fine — I've seen worse.")

## Next action
Fix POST /api/notes and gate the "Saved ✓" toast on a 2xx response, then re-run.
