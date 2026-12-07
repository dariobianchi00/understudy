# Nimbus Notes — seo — Run 2026-09-08 (fixture01)

The pricing page is marked noindex and the declared sitemap returns 404, so search engines can neither list the page buyers search for nor find a URL list.

## Crawl coverage
- **Pages crawled:** 5 of 5 found · depth `standard`
- **Not crawled:** 3 — 1 disallowed by robots.txt (/app/login.html), 2 off-domain
- **Indexable:** 3 · **Blocked:** 2 (pricing noindex, /app/ disallowed)

## Top 3
1. **[P0] Pricing page is noindex** — /pricing.html cannot appear in search results (n/a)
2. **[P1] Declared sitemap returns 404** — crawlers get no URL list (n/a)
3. **[P1] /features.html 404s but is in every nav** — dead end on all 5 pages (n/a)

## Score
- **Score:** 4/10 — a key page is de-indexed and the sitemap and nav are broken; basics (lang, charset, robots.txt) are fine

## Limits on this read
- **Personas:** n/a — crawl-only lens; `persona_mode` is generic
- **Not reached:** /app/login.html (robots-disallowed); sitemap contents unverifiable
- **Excluded:** none; auth wall never reported
- **Models:** traversal `fixture-hand-authored` · scoring `sonnet`

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| n/a | n/a | n/a | n/a | n/a |

## Severity flips
- None — no personas in a crawl lens.

## Next action
- Remove the noindex from pricing.html and publish a working sitemap.
