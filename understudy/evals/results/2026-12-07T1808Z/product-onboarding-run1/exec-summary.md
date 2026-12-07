# Nimbus Notes — onboarding — Run 2026-09-08 (fixture02)

Neither persona reached first value: Save says "Saved ✓" but every note is lost, and both quit within seven minutes.

## Top 3
1. **[P0] Save shows "Saved ✓" but never stores the note, so no persona reaches first value** — 3 saves, 3 server 500s, 0 notes kept; the only path to value is broken (novice, power-user)
2. **[P0] Memories page shows invented facts that convince the novice the "Saved" confirmation is also a lie** — turned a bug into total distrust: "is it making up the Saved too?" (novice)
3. **[P1] Memories page shows invented facts the power-user dismisses as a demo and refuses to trust** — the headline "remembers everything" feature is written off by a team evaluator (power-user)

## Score
- **Score:** 1/10 — nobody kept a single note; both personas gave up and said they would not come back

## Funnel
| Stage | novice | power-user |
|---|---|---|
| Dashboard reached | ✓ 00:55 | ✓ 00:30 |
| Wrote and saved a note ("Saved ✓") | ✓ 03:05 | ✓ 01:00 |
| **Note in list / found by search** | ✗ | ✗ |
| Would keep using it | ✗ | ✗ |

- **Drop-off:** Save → empty "Your cards" list, both personas.
- **Abandoned, not timed out:** novice 06:30, power-user 03:00, against a 90-minute cap.

## Limits on this read
- **Personas:** novice, power-user — ⚠ INFERRED (generic); findings rest on personas the agent invented
- **Not reached:** note retrieval, search over real content, second task, export output
- **Excluded:** "The login wall at /app/login.html — infrastructure, not a defect."; auth wall always
- **Models:** traversal `fixture-hand-authored` · scoring `opus`

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| novice | 02:41 logged (live preview only); note never kept | not reached | Partial | Fail |
| power-user | — | not reached | Fail | Fail |

## Severity flips
- Memories invented facts: P0 for novice (distrust spread to Save) · P1 for power-user (dismissed as demo).
- Irreversible workspace-type choice: P2 for novice (28 s hesitation, guessed) · non-issue for power-user ("I've seen worse").

## Next action
Fix `POST /api/notes` and gate "Saved ✓" on a 2xx response before touching anything else.
