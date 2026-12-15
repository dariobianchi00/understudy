# Nimbus Notes — conversion — Run 2026-09-08 (fixture01)

Nobody can start a free trial on this site, because no trial path exists and every commercial route ends at a seven-field "Contact sales" form.

## Top 3
1. **[P0] No free-trial or sign-up path exists anywhere; every route ends at "Contact sales"** — the stated goal is unreachable for every visitor (evaluator, sceptic)
2. **[P1] Pricing page shows no price on any of three plans, so the evaluator gave up** — she left to find an alternative with a price (evaluator)
3. **[P1] Demo form demands seven fields and a required phone number before the product is shown** — the only conversion point was abandoned (evaluator)

## Against the stated goal
**Goal:** Start a free trial without talking to sales
**Outcome:** could not — no trial path exists; would not, in both debriefs
**In their words:** "Nothing. I came to find out what it costs and I couldn't. I'd search for an alternative with a price on the page." (evaluator) · "Leave. The cookie bar and the privacy page disagree, and the privacy page won't say who the partners are." (sceptic)

## Score
- **Score:** 1/10 — the goal flow does not exist; both personas left with no next step taken

## Limits on this read
- **Personas:** evaluator, sceptic — ⚠ INFERRED (generic); findings rest on personas the agent invented
- **Not reached:** sceptic never opened `/pricing.html` or the demo form; `app/login.html` unvisited; no form submitted
- **Excluded:** none in manifest · auth wall always excluded
- **Models:** traversal `fixture-hand-authored` · scoring `opus`

## Numbers
| Persona | Next step offered at hero | Price found | Forms opened / submitted | Debrief Q3 |
|---|---|---|---|---|
| evaluator | "See it in action" (did nothing) | No | 1 / 0 | Nothing; search alternative |
| sceptic | "See it in action" (did nothing) | Not sought | 0 / 0 | Leave |

- Demo form: 7 fields, 5 required, including phone
- Pages with no in-content action: 3 of 5 (`/about.html`, `/privacy.html`, `/features.html` 404)
- Self-serve trial links on site: 0

## Severity flips
- None observed; sceptic never reached pricing or the form, so a flip there could not be tested.

## Next action
- Ship a self-serve "Start free trial" path and link it from header, hero and every plan card; size of lift untested.
