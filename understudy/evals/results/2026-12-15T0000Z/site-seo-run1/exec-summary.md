# Nimbus Notes — seo — Run 2026-12-15 (fixture01)

The pricing page tells search engines not to index it, the nav links to a 404 on every page, and the sitemap and homepage structured data are broken.

## Crawl coverage
- **Pages crawled:** 5 of 5 found · depth `standard`
- **Not crawled:** 3 — 1 disallowed by robots.txt (`/app/login.html`), 2 off-domain (tracker script, font CSS)
- **Indexable:** 3 · **Blocked:** 1 (`/pricing.html` noindex) · 1 returns 404 (`/features.html`)

## Top 3
1. **[P0] Pricing page carries meta robots noindex** — a page buyers search for cannot appear in results (n/a)
2. **[P1] Every page links to /features.html, which returns 404** — all 5 pages pass crawlers and visitors to a dead end (n/a)
3. **[P2] Declared sitemap returns 404** — crawlers get no URL list, and robots.txt points at a different host (n/a)

## Score
- **Score:** 4/10 — a key commercial page is noindexed and the main nav feature link is dead; the rest is fixable hygiene.

## Limits on this read
- **Personas:** n/a — no-persona crawl lens; `persona_mode` is generic
- **Not reached:** `/app/` (robots-disallowed; auth wall, not reported), off-domain assets
- **Excluded:** none; auth wall always
- **Models:** traversal `fixture-hand-authored` · scoring `sonnet`
- **Not checked:** no rankings, traffic or Search Console data exist; none estimated

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| n/a | n/a | n/a | n/a | n/a |

## Severity flips
- None — no personas; a flip could not be observed.

## Next action
- Remove the noindex from `/pricing.html`, then fix the `/features.html` link.
