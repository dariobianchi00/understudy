# Nimbus Notes — technical — Run 2026-09-08 (fixture01)

The home page's 3.9 MB hero PNG makes it poor on mobile (5.8 s lab LCP) while pricing is lean, so one image fix removes most of the problem.

> **Lab measurements.** One machine, one connection, one moment, cold cache.
> These identify what is wrong with the *page* — an oversized image is a fact at
> any sample size. They do **not** describe what your users experience, which
> needs field data this tool cannot reach.

## Core Web Vitals — measured separately, reported separately
| Page | Viewport | LCP | CLS | TBT | FCP | TTFB |
|---|---|---|---|---|---|---|
| http://localhost:8765/ | mobile 390×844 | 5.8 s ✗ poor | 0.04 ✓ | 410 ms ⚠ | 2.9 s ⚠ | 120 ms ✓ |
| http://localhost:8765/ | desktop 1440×900 | 2.1 s ✓ | 0.02 ✓ | 90 ms ✓ | 0.9 s ✓ | 110 ms ✓ |
| http://localhost:8765/pricing.html | mobile 390×844 | 1.4 s ✓ | 0.01 ✓ | 30 ms ✓ | 0.8 s ✓ | 110 ms ✓ |
| http://localhost:8765/pricing.html | desktop 1440×900 | 0.9 s ✓ | 0.01 ✓ | 10 ms ✓ | 0.5 s ✓ | 100 ms ✓ |

- All four measurements: viewport verified, cold cache, no throttling, 1 run each. TBT is a lab proxy, not INP.

## Weight
| Page | Viewport | Weight | Requests | Third-party |
|---|---|---|---|---|
| / | mobile | 4.10 MB | 9 | 99 KB / 2 domains |
| / | desktop | 4.10 MB | 9 | 99 KB / 2 domains |
| /pricing.html | mobile | 5.2 KB | 3 | 0 |
| /pricing.html | desktop | 5.2 KB | 3 | 0 |

## Top 3
1. **[P1] 3.9 MB hero PNG delivered at 3000×2000 and shown at 350×233 drives a 5.8 s mobile LCP** — 95% of page weight is one image (n/a)
2. **[P2] Third-party font stylesheet blocks first paint on the home page** — 62 KB external CSS; mobile FCP 2.9 s (n/a)
3. **[P2] Mobile TBT of 410 ms on the home page is in the needs-improvement band** — page ignored input for 410 ms in the lab (n/a)

## Score
- **Score:** 7/10 — pricing is fast; the home page's one oversized hero image makes it poor on mobile in the lab, with otherwise fixable delivery gaps.

## Limits on this read
- **Personas:** n/a — no-persona lens; manifest persona_mode `generic` (personas ⚠ INFERRED)
- **Not reached:** /features, /about, /privacy not measured; no throttling, field data or repeat visits
- **Excluded:** none; auth wall always
- **Models:** traversal `fixture-hand-authored` · scoring `sonnet`

## Numbers
- Home mobile LCP 5.8 s vs desktop 2.1 s — the desktop figure flatters.
- Single run per page/viewport; no variance observed.

## Severity flips
- None — no personas in this lens; mobile and desktop differ within the same finding (LCP 5.8 s vs 2.1 s).

## Next action
Re-export hero.png as ~700 px-wide WebP/AVIF (<150 KB) with responsive srcset, then re-measure.
