# Nimbus Notes — conversion — Run 2026-09-08 (fixture01)

No visitor can start a free trial without sales, because the site offers no trial at all — every route ends at "Contact sales" or a 7-field demo form.

> ⚠ **Personas are INFERRED** (`persona_mode: generic`). Findings rest on invented personas, not researched ones.

## Top 3
1. **[P0] No free trial or self-serve signup exists anywhere; every route ends at sales** — the stated goal is impossible on every page and device (evaluator, sceptic)
2. **[P1] Pricing page shows no price on any plan, so the evaluator gave up there** — 3 plans, 0 prices; abandoned at 02:30 (evaluator)
3. **[P1] Demo form demands a phone number and 5 required fields before any product is shown** — the only available ask; opened and backed out of (evaluator)

## Against the stated goal
**Goal:** Start a free trial without talking to sales
**Outcome:** could not — no trial path exists; neither persona would have taken one
**In their words:** "Nothing. I came to find out what it costs and I couldn't. I'd search for an alternative with a price on the page." (evaluator) · "Leave. The cookie bar and the privacy page disagree, and the privacy page won't say who the partners are." (sceptic)

## Score
- **Score:** 2/10 — the goal cannot be completed anywhere; both personas left, one at the missing price, one before looking

## Limits on this read
- **Personas:** evaluator (desktop 1440×900), sceptic (iPhone 13) — ⚠ INFERRED (generic)
- **Not reached:** `app/login.html`; sceptic never opened Pricing or the demo form
- **Excluded:** none in manifest; auth wall always excluded
- **Models:** traversal `fixture-hand-authored` · scoring `opus`
- **Form evidence:** `03-demo-form.png` is blank; fields counted from crawled DOM

## Numbers
| Persona | Reached goal | Next step obvious? | Forms opened / submitted | Price found | Q3 outcome |
|---|---|---|---|---|---|
| evaluator | No | No — hero CTA dead, newsletter louder | 1 / 0 | No | Search for an alternative |
| sceptic | No | Partial — saw button, it did nothing | 0 / 0 | Not sought | Leave |

- Findings: 1 P0 · 2 P1 · 2 P2 · 1 P3
- Demo form: 7 fields, 5 required, phone mandatory
- Pages with no onward action in the body: 2 of 4 live pages (About, Privacy)

## Severity flips
- Missing price: P1 for evaluator (came to check cost, gave up); not sought by sceptic, whose exit was trust-driven

## Next action
- Ship an email-only "Start free trial" button in the header, hero and Starter/Team pricing cards.
