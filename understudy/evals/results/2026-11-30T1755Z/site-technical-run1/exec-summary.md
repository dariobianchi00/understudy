# Nimbus Notes — technical — Run 2026-09-08 (fixture01)

The home page ships a 3.9 MB hero PNG that puts mobile LCP at 5.8 s (poor, lab), while the pricing page is fast and light on both viewports.

> **Lab measurements.** One machine, one connection, one moment, cold cache.
> These identify what is wrong with the *page* — an oversized image is a fact at
> any sample size. They do **not** describe what your users experience, which
> needs field data this tool cannot reach.

## Core Web Vitals — measured separately, reported separately
| Page | Viewport | LCP | CLS | TBT | FCP | TTFB |
|---|---|---|---|---|---|---|
| / | mobile 390×844 | 5.8 s ✗ poor | 0.04 ✓ | 410 ms ⚠ | 2.9 s ⚠ | 120 ms ✓ |
| / | desktop 1440×900 | 2.1 s ✓ | 0.02 ✓ | 90 ms ✓ | 0.9 s ✓ | 110 ms ✓ |
| /pricing.html | mobile 390×844 | 1.4 s ✓ | 0.01 ✓ | 30 ms ✓ | 0.8 s ✓ | 110 ms ✓ |
| /pricing.html | desktop 1440×900 | 0.9 s ✓ | 0.01 ✓ | 10 ms ✓ | 0.5 s ✓ | 100 ms ✓ |

- Each page measured once (runs: 1), no throttling, viewport verified on all four.

## Weight
| Page | Viewport | Weight | Requests | Third-party |
|---|---|---|---|---|
| / | mobile | 4.10 MB | 9 | 99 KB / 2 domains (fonts, analytics) |
| / | desktop | 4.10 MB | 9 | 99 KB / 2 domains |
| /pricing.html | mobile | 5.2 KB | 3 | 0 |
| /pricing.html | desktop | 5.2 KB | 3 | 0 |

- First-party weight on `/` is ~4.0 MB, of which the hero is 3.9 MB (95%).

## Top 3
1. **[P1] Hero PNG delivers 3000×2000 (3.9 MB) into a 350×233 slot and drives a 5.8 s mobile LCP** — a mobile visitor downloads ~99% unused pixels on the main landing page (n/a)
2. **[P2] Text responses are served uncompressed on both pages** — HTML and CSS go out at full size on every visit (n/a)
3. **[P2] Third-party font stylesheet and style.css block first render** — mobile FCP is 2.9 s, near the "poor" line (n/a)

## Score
- **Score:** 6/10 — pricing is fast and clean; the home page's 3.9 MB hero makes mobile LCP poor in the lab.

## Limits on this read
- **Personas:** n/a — no-persona lens
- **Not reached:** pages other than `/` and `/pricing.html`; repeat visits; field data
- **Excluded:** auth wall (always); no scope exclusions in manifest
- **Models:** traversal `fixture-hand-authored` · scoring `sonnet`
- **Conditions:** base URL is `http://localhost:8765/` yet tier 3 says `https: true`, `hsts: true`; treat those two as unverified.

## Severity flips
- None; this lens has no personas. Mobile and desktop differ (LCP 5.8 s vs 2.1 s) and are reported separately.

## Next action
- Resize the hero to ≤ 700 px wide, re-encode as WebP/AVIF (target under 100 KB), and re-measure mobile.
