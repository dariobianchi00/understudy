# Nimbus Notes — aeo — Run 2026-09-08 (fixture01)

An answer engine could cleanly quote only three FAQ answers on one page, and could not tell from structured data who Nimbus Notes is, because the site has no Organization schema and its one product schema is broken.

> **Scope: static markup only.** This report judges whether an answer engine
> *could* extract and attribute this site. It does **not** query live answer
> engines and says nothing about whether the site is cited today — that half is
> not in v1.

## Coverage
| | |
|---|---|
| Pages with any structured data | 2 of 5 |
| Organization schema | absent |
| Extractable answer blocks | 3 across 1 pages |
| llms.txt | absent |

## Top 3
1. **[P1] No Organization schema on any of 5 crawled pages, so the site cannot be attributed to a named entity** — nothing machine-readable says who publishes Nimbus Notes (n/a)
2. **[P2] Home-page SoftwareApplication JSON-LD is invalid and unparseable, so the only product schema is discarded** — the product's one machine-readable description is lost (n/a)
3. **[P2] Pricing page has zero extractable answer blocks and no stated price to quote** — a price question has no quotable answer (n/a)

## Score
- **Score:** 5/10 — only the About FAQ is quotable; home and pricing have no answer blocks, and entity schema is missing.

## Limits on this read
- **Personas:** n/a — no-persona lens; generic persona mode, ⚠ INFERRED, not used here
- **Not reached:** `/app/login.html` (robots.txt disallow), two off-domain assets; `/features.html` returned 404
- **Excluded:** none; auth wall never reported
- **Models:** traversal `fixture-hand-authored` · scoring `sonnet`

## Severity flips
None — no personas in this lens.

## Next action
Add a valid Organization JSON-LD block (name, url, logo, sameAs) to the home page, and repair the SoftwareApplication block beside it.
