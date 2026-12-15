# Nimbus Notes — onboarding — Run 2026-09-08 (fixture02)

Neither persona reached first value: Nimbus shows "Saved ✓" for notes the server rejects with a 500, so both quit within seven minutes holding nothing.

## Top 3
1. **[P0] Save shows "Saved ✓" but the note is never stored** — the core action silently fails; both personas abandoned at the Save step (novice, power-user)
2. **[P0] Memories page asserts invented facts about the novice** — fabricated profile made her doubt every "Saved" confirmation (novice)
3. **[P1] Memories page shows facts the power user never gave** — the "remembers everything" differentiator was written off as a demo (power-user)

## Funnel
| Stage | novice | power-user |
|---|---|---|
| Reached entry point | ✓ 00:00 | ✓ 00:00 |
| Workspace type chosen | ✓ 00:48 — guessed | ✓ ~00:00 |
| Dashboard reached | ✓ 00:55 | ✓ 00:30 |
| First note saved | ✗ 03:05 — "Saved ✓", server 500 | ✗ 01:00 — "Saved ✓", server 500 |
| **First value reached** | ✗ | ✗ |
| Outcome | Abandoned 06:30 | Abandoned 03:00 |

- **Steps to value (required):** 5 · **Time to value:** not reached · **Drop-off:** Save on `/app/new.html`
- Both abandoned well inside the 90-minute cap — not time-outs.

## Score
- **Score:** 1/10 — no persona kept a single note; both quit inside seven minutes and said they would pay nothing

## Limits on this read
- **Personas:** novice, power-user — ⚠ INFERRED (generic); findings rest on invented personas
- **Not reached:** second task, return visit, Markdown export, connected accounts
- **Excluded:** "The login wall at /app/login.html — infrastructure, not a defect."
- **Models:** traversal `fixture-hand-authored` · scoring `opus`

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| novice | 02:41 logged (live preview); persona rejected it | not reached | Fail | Fail |
| power-user | — | not reached | Fail | Fail |

## Severity flips
- Memories fabrications: P0 for novice (distrust spread to "Saved") vs P1 for power-user (dismissed as demo).
- Irreversible jargon workspace choice: P2 for novice vs non-issue for power-user.
- Empty dashboard with no next step: P2 for novice vs non-issue for power-user.

## Next action
- Fix POST `/api/notes` and gate "Saved ✓" on a successful response before any other onboarding work.
