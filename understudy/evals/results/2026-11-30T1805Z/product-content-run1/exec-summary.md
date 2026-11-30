# Nimbus Notes — content — Run 2026-09-08 (fixture02)

Nimbus promises it "remembers everything", then tells both personas "Saved ✓" for notes it lost and lists "memories" they never gave, so neither believed its words or would return.

## Top 3
1. **[P0] "Saved" confirmation claims a note that never appears in the list or search** — the product's own words told users their work was safe; novice: "It is lying to me" (novice, power-user)
2. **[P0] Memories page states invented facts about the novice, breaking trust in every other message** — "Tuesday afternoons", "Jira and Slack", "Q4" made her doubt "Saved" too (novice; P1 for power-user)
3. **[P1] Product opens empty, contradicting the "remembers everything" promise both personas arrived with** — both answered Q4 "No"; root cause of the Memories and empty-state findings (novice, power-user)

## Score
- **Score:** 2/10 — the copy promises memory, confirms saves that did not happen and invents facts; both personas stopped trusting it and quit

## Limits on this read
- **Personas:** novice, power-user — ⚠ INFERRED (generic); findings rest on invented personas, not researched users
- **Not reached:** Export output, Cards page, any error copy beyond search "No results"
- **Excluded:** "The login wall at /app/login.html — infrastructure, not a defect." Auth wall always excluded.
- **Models:** traversal `fixture-hand-authored` · scoring `opus`

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| novice | 02:41 (live preview only; note then lost) | at risk | Fail | Fail |
| power-user | not reached | not reached | Partial | Fail |

- Jargon: 8 unexplained terms; 6 on two screens (signup, Settings)
- Same object, 3 names: note, card, block

## Severity flips
- Invented Memories: P0 novice (trust broke product-wide) · P1 power-user (dismissed as "a demo panel")
- Signup workspace jargon: P2 novice (guessed an irreversible choice) · non-issue power-user ("Fine — I've seen worse")
- Settings terms: P2 novice (jargon, "No idea") · P3 power-user (only asked if it matched signup)

## Next action
- Remove placeholder memories and gate "Saved ✓" on a confirmed save, then rewrite first-run copy to match the "remembers everything" pitch or change the pitch.
