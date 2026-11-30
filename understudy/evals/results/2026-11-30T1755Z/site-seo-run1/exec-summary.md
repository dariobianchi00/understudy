# Nimbus Notes — seo — Run 2026-09-08 (fixture01)

The pricing page is blocked from search by a noindex tag, and a nav link to a 404 features page, a dead sitemap and broken home-page schema compound it.

## Top 3
1. **[P0] Pricing page carries noindex and is excluded from search** — the cost page cannot appear in results (n/a)
2. **[P1] Features page returns 404 while linked from the nav of all 5 pages** — dead end on every page (n/a)
3. **[P2] Declared sitemap returns 404 and names a different host than the crawl** — crawlers get no URL list (n/a)

## Crawl coverage
- **Pages crawled:** 5 of 5 found · depth `standard`
- **Not crawled:** 3 — 1 disallowed (/app/), 2 off-domain
- **Indexable:** 3 of 5 observed (home, about, privacy; 404 page excluded) · **Blocked:** 1 noindex (pricing) + 1 robots-disallowed (login)

## Score
- **Score:** 4/10 — the key commercial page is noindexed and the sitemap and nav are broken, though basics (lang, charset) are sound

## Limits on this read
- **Personas:** n/a — crawl lens, no persona. persona_mode `generic`; findings rest on the crawl alone.
- **Not reached:** /app/login.html (robots-disallowed)
- **Excluded:** none; auth wall never reported
- **Models:** traversal `fixture-hand-authored` · scoring `sonnet`

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| n/a | n/a | not reached | n/a | n/a |

## Severity flips
None — no personas; a flip could not be observed.

## Next action
Remove noindex from pricing.html, then fix the /features.html link and publish the sitemap.
