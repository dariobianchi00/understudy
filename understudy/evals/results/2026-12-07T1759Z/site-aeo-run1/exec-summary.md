# Nimbus Notes — aeo — Run 2026-09-08 (fixture01)

An answer engine could extract the about-page FAQ cleanly, but could not attribute it to a named organisation, parse the homepage schema, or find a price to quote.

> **Scope: static markup only.** This report judges whether an answer engine
> *could* extract and attribute this site. It does **not** query live answer
> engines and says nothing about whether the site is cited today — that half is
> not in v1.

## Coverage
| | |
|---|---|
| Pages with any structured data | 2 of 5 |
| Organization schema | absent |
| Extractable answer blocks | 3 across 1 page |
| llms.txt | absent |

## Top 3
1. **[P1] No Organization schema on any of 5 crawled pages** — nothing ties claims to a named, linkable publisher (n/a)
2. **[P2] Homepage JSON-LD is invalid** — the only product schema is discarded by parsers (n/a)
3. **[P2] Pricing page states no prices** — "what does it cost" has nothing to quote (n/a)

## Score
- **Score:** 5/10 — one good FAQ page, but no organisation schema, broken product schema and no quotable price or homepage answers

## Limits on this read
- **Personas:** n/a — static-markup lens; run personas are generic, ⚠ INFERRED
- **Not reached:** /app/login.html (robots), 2 off-domain assets; /features.html is a 404
- **Excluded:** none; auth wall never reported
- **Models:** traversal `fixture-hand-authored` · scoring `sonnet`

## Severity flips
None — no personas apply to this lens.

## Next action
Publish site-wide `Organization` JSON-LD and fix the homepage JSON-LD.
