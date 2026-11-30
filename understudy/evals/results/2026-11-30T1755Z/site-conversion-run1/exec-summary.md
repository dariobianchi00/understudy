# Nimbus Notes — conversion — Run 2026-09-08 (fixture01)

Nobody can start a free trial on this site, because there is no trial button, no price and no route to the product except a seven-field sales form.

## Top 3
1. **[P0] No self-serve free-trial path exists anywhere on the site** — the stated goal is unreachable; every CTA ends at "Contact sales" (evaluator)
2. **[P0] Pricing page shows no price on any of its three plans** — evaluator gave up at 02:30 and would "search for an alternative" (evaluator)
3. **[P1] Demo form requires phone number and four other fields before any product is shown** — evaluator backed out without submitting (evaluator)

## Against the stated goal
**Goal:** Start a free trial without talking to sales
**Outcome:** could not — no trial path exists; would not either way
**In their words:** "Nothing. I came to find out what it costs and I couldn't. I'd search for an alternative with a price on the page." (evaluator) · "Leave. The cookie bar and the privacy page disagree, and the privacy page won't say who the partners are." (sceptic)

## Score
- **Score:** 2/10 — no visitor can start a trial without sales; the one who tried to buy found no price and left for a competitor

## Limits on this read
- **Personas:** evaluator, sceptic — ⚠ INFERRED (generic); findings rest on personas the agent invented
- **Not reached:** form submission (by design); mobile pricing and demo form (sceptic never went there)
- **Excluded:** none in manifest · auth wall always
- **Models:** traversal `fixture-hand-authored` · scoring `opus`

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| evaluator | not reached | not reached | Fail | Partial |
| sceptic | not reached | not reached | Fail | Fail |

| Persona | Price found | Forms opened / submitted | Trial CTA seen | Q3 outcome |
|---|---|---|---|---|
| evaluator | No | 1 / 0 | None exists | Search for an alternative |
| sceptic | Not sought | 0 / 0 | None exists | Leave |

- Findings: 2 × P0 · 1 × P1 · 2 × P2 · 0 × P3
- Demo form: 7 fields, 5 required, counted from the DOM (screenshot blank)

## Severity flips
- None observed. Sceptic left over trust before reaching pricing or the form, so P0/P1 findings rest on the evaluator alone.

## Next action
- Ship a self-serve "Start free trial" button with published Starter and Team prices; route only Enterprise to sales.
