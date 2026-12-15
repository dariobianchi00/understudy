# Nimbus Notes — aeo — Run 2026-09-08 (fixture01)

An answer engine can quote Nimbus Notes' three FAQ answers cleanly, but it cannot attribute them to a named publisher, because there is no Organization schema, the homepage JSON-LD is broken, and pricing is unquotable.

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
1. **[P1] No Organization schema on any of 5 crawled pages** — publisher cannot be attributed in markup (n/a)
2. **[P2] Homepage JSON-LD is invalid** — the only product schema is discarded (n/a)
3. **[P2] Pricing page has zero extractable answers** — no price or plan can be quoted (n/a)

## Score
- **Score:** 5/10 — one good FAQ page, but no publisher identity, broken homepage schema, and nothing quotable on home or pricing

## Limits on this read
- **Personas:** n/a — static-markup lens; generic persona mode not relied on
- **Not reached:** /app/login.html (robots.txt disallow), 2 off-domain assets; /features.html returned 404
- **Excluded:** none; auth wall not reported
- **Models:** traversal `fixture-hand-authored` · scoring `sonnet`

## Numbers
- 5 pages crawled (1 is a 404); 3 answer blocks; 0 Organization; 1 of 2 JSON-LD blocks valid

## Severity flips
None — no persona lens.

## Next action
Add an Organization JSON-LD block (name, url, logo, sameAs) to every page and fix the homepage JSON-LD.
