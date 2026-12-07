# Nimbus Notes — technical — Run 2026-09-08 (fixture01)

The home page is held back by one 3.9 MB hero PNG that pushes mobile LCP to 5.8 s, while the pricing page is fast and light.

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

## Weight
| Page | Viewport | Weight | Requests | Third-party |
|---|---|---|---|---|
| / | mobile | 4.1 MB | 9 | 101 KB / 2 domains |
| / | desktop | 4.1 MB | 9 | 101 KB / 2 domains |
| /pricing.html | mobile | 5.2 KB | 3 | 0 |
| /pricing.html | desktop | 5.2 KB | 3 | 0 |

## Top 3
1. **[P1] Home hero.png is a 3.9 MB, 3000×2000 PNG shown at 350×233** — mobile LCP 5.8 s, 95% of page weight (n/a)
2. **[P2] Render-blocking font CSS and style.css hold mobile FCP at 2.9 s** — nothing paints until a third-party sheet loads (n/a)
3. **[P2] HTML and style.css served uncompressed, no cache headers** — repeat downloads of the 3.9 MB image (n/a)

## Score
- **Score:** 7/10 — pricing page is fast; the home page's single oversized image makes mobile slow, and both personas still reached every page.

## Limits on this read
- **Personas:** n/a — measurement lens; `persona_mode` is generic, so ⚠ INFERRED personas elsewhere
- **Not reached:** features, about and privacy were not measured
- **Excluded:** none; auth wall never reported
- **Models:** traversal `fixture-hand-authored` · scoring `sonnet`
- Each page measured once per viewport; variance unknown.

## Severity flips
- None. Mobile and desktop differ in magnitude on the home page, but the cause is the same.

## Next action
- Replace hero.png with a ≤100 KB responsive AVIF/WebP, then re-measure mobile.
