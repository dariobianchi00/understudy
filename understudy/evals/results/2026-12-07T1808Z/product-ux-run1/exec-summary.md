# Nimbus Notes — ux — Run 2026-09-08 (fixture02)

Nimbus Notes fails its one job: both personas wrote a note, were told "Saved ✓", never saw it again, and left saying they would not use it.

## Top 3
1. **[P0] "Saved ✓" confirms a note that never appears in Cards or search** — every note lost; objective failed and both gave up (novice, power-user)
2. **[P0] Memories panel asserts invented facts about a new user, collapsing the novice's trust in the whole product** — she began doubting "Saved ✓" too (novice)
3. **[P1] Memories panel asserts invented facts; the power user writes it off as a demo and will not rely on it** — the headline feature is now ignored (power-user)

## Score
- **Score:** 2/10 — neither persona could keep a note, and both rejected the product in debrief

## Limits on this read
- **Personas:** novice, power-user — ⚠ INFERRED (generic); findings rest on invented personas
- **Not reached:** Export; any successful save; mobile
- **Excluded:** "The login wall at /app/login.html — infrastructure, not a defect."
- **Models:** traversal `fixture-hand-authored` · scoring `opus`
- **Layer B:** applied to Memories only — the one AI-style surface

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| novice | 02:41 (live preview only; note never kept) | at risk | Fail | Fail |
| power-user | — | not reached | Fail | Fail |

- Findings: P0 ×2 · P1 ×1 · P2 ×5 · P3 ×0

## Severity flips
- Memories invented facts: P0 for novice (distrust spread to Save) · P1 for power user (dismissed as "a demo panel").
- Irreversible workspace-type choice: P2 for novice (28 s guessing) · non-issue for power user ("I've seen worse").

## Next action
Make Save persist and show the new card on the dashboard and in search before any other work.
