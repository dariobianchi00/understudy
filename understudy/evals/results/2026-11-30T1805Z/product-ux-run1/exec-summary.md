# Nimbus Notes — ux — Run 2026-09-08 (fixture02)

Nimbus Notes says "Saved ✓" and then loses the note, so neither persona could write a note and find it again, and both quit.

## Top 3
1. **[P0] Save confirms success but the note never appears in the cards list or search** — the core job failed for 2 of 2 personas, and both gave up (novice, power-user)
2. **[P0] Memories page states untrue facts about a brand-new user** — the novice concluded the product invents things, including "Saved" (novice; P1 for power-user)
3. **[P2] Signup forces an irreversible workspace-type choice between three unexplained terms** — the first decision was a 28-second guess (novice)

## Score
- **Score:** 2/10 — neither persona could save a note and find it again; both quit and would pay nothing.

## Limits on this read
- **Personas:** novice, power-user — ⚠ INFERRED (generic). Findings rest on invented personas, not researched ones.
- **Not reached:** the "Cards" nav page, the Export action, mobile
- **Excluded:** "The login wall at /app/login.html — infrastructure, not a defect." The auth wall is always excluded.
- **Models:** traversal `fixture-hand-authored` · scoring `opus`
- **Layer B:** applied to the Memories surface only, the product's one user-facing AI surface

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| novice | 02:41 (live preview only); objective not reached | not reached | Fail | Fail |
| power-user | — | not reached | Fail | Fail |

## Severity flips
- Memories invented facts: **P0 for novice** (it broke trust in Save) vs **P1 for power-user** (dismissed as a demo, not trusted).
- Irreversible workspace choice: P2 for novice (28 s guess) vs non-issue for power-user ("Fine — I've seen worse"). The screen assumes an expert user.

## Next action
- Make "Saved ✓" appear only after a confirmed write, and show the saved note in the list and in search.
