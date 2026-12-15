# Nimbus Notes — technical findings — Run 2026-09-08 (fixture01)

## Method
- Framework: Core Web Vitals (Tier 1), delivery (Tier 2), hygiene (Tier 3) per technical-metrics.md
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — INFERRED (no persona in this lens)
- Scoring model: sonnet
- Every finding cites an artifact; unsupported observations dropped, listed at the end
- ⚑ Lab numbers: one machine, cold cache, no throttling, 1 run each. Not what users experience.
- Pages measured: `/` and `/pricing.html`, mobile 390×844 and desktop 1440×900, all viewport_verified.

---

## Findings

### 86c7f63a1269 — 3.9 MB hero PNG delivered at 3000×2000 and shown at 350×233 drives a 5.8 s mobile LCP
- **Severity:** P1
- **So what:** One image is 95% of a 4.1 MB page and puts mobile LCP in "poor" (> 4.0 s).
- **Framework tags:** Tier 1 LCP, Tier 2 image hygiene, page weight
- **Flow:** measure:index:mobile
- **Locator:** http://localhost:8765/assets/generated/hero.png
- **Personas hit:** n/a
- **Observed:**
  - hero.png: PNG, 3,900,000 bytes, 3000×2000 delivered; displayed 350×233 mobile, 600×400 desktop; not lazy.
  - Mobile LCP 5.8 s (poor); desktop LCP 2.1 s (good) — same bytes, so mobile is the real number.
  - Page weight 4,104,000 bytes; the image delivers far more pixels than either display size needs.
- **Evidence:** `measure/index-mobile.json` · `measure/index-desktop.json` · `measure/screenshots/index-mobile.png`
- **Repro:**
  1. Load http://localhost:8765/ at 390×844, cold cache.
  2. Read LCP and the largest asset from the resource log.
- **Fix:** Re-export hero.png as WebP/AVIF at ≤ 700 px wide with a `srcset`, targeting under 150 KB.

### 434020539771 — Text responses served uncompressed on both pages
- **Severity:** P2
- **So what:** HTML and CSS travel at full size on every visit; small here, a free win on slower networks.
- **Framework tags:** Tier 2 compression
- **Flow:** measure:index:mobile
- **Locator:** http://localhost:8765/style.css
- **Personas hit:** n/a
- **Observed:**
  - `/` and `/style.css` listed in uncompressed_text_resources (mobile and desktop).
  - `/pricing.html` and `/style.css` likewise uncompressed on pricing (3,174 B stylesheet).
- **Evidence:** `measure/index-mobile.json` · `measure/pricing-mobile.json`
- **Repro:**
  1. Request `/style.css` and `/`; inspect `content-encoding`.
- **Fix:** Enable gzip or brotli on the server for text/html, text/css and JS.

### ff99a4a93c28 — Static assets have no cache headers, including the 3.9 MB hero
- **Severity:** P2
- **So what:** Returning visitors may re-download 3.9 MB each time, as nothing tells the browser to keep it.
- **Framework tags:** Tier 2 cache headers
- **Flow:** measure:index:mobile
- **Locator:** http://localhost:8765/assets/generated/hero.png#cache
- **Personas hit:** n/a
- **Observed:**
  - missing_cache_headers: `/style.css` and `/assets/generated/hero.png` on home; `/style.css` on pricing.
  - Cold-cache only measured; repeat-visit cost was not measured.
- **Evidence:** `measure/index-mobile.json` · `measure/pricing-desktop.json`
- **Repro:**
  1. Request each static asset; inspect `cache-control`.
- **Fix:** Send `cache-control: public, max-age=31536000, immutable` on fingerprinted assets.

### 82d4c1e8a45a — Third-party font stylesheet blocks first paint on the home page
- **Severity:** P2
- **So what:** Rendering waits on a cross-origin 62 KB stylesheet; mobile FCP is 2.9 s.
- **Framework tags:** Tier 2 render-blocking, third-party weight
- **Flow:** measure:index:mobile
- **Locator:** https://fonts.example-cdn.test/all.css
- **Personas hit:** n/a
- **Observed:**
  - render_blocking: fonts.example-cdn.test/all.css (62,464 B) and /style.css.
  - Third-party total 101,376 B over 2 domains: fonts 62,464 B, analytics.example-tracker.test/t.js 38,912 B.
  - First-party ≈ 4.0 MB (mostly the hero); third-party ≈ 2.5% of weight, reported separately.
- **Evidence:** `measure/index-mobile.json` · `measure/screenshots/index-mobile.png`
- **Repro:**
  1. Load `/` at 390×844; list render-blocking requests in `<head>`.
- **Fix:** Self-host a subset of the fonts, or add `preconnect` and `font-display: swap`; load `t.js` with `async`.

### 1f758009e51b — Mobile TBT of 410 ms on the home page is in the needs-improvement band
- **Severity:** P2
- **So what:** The page ignored input for 410 ms in the lab; the cause was not profiled.
- **Framework tags:** Tier 1 TBT (lab proxy, not INP)
- **Flow:** measure:index:mobile
- **Locator:** measure/index-mobile.json#tier1.tbt_ms
- **Personas hit:** n/a
- **Observed:**
  - Mobile TBT 410 ms (200–600 ms band); desktop 90 ms.
  - Pricing: 30 ms mobile — the home page alone is affected.
- **Evidence:** `measure/index-mobile.json` · `measure/index-desktop.json`
- **Repro:**
  1. Load `/` at 390×844 and sum long-task excess over 50 ms between FCP and load.
- **Fix:** Defer the tracker and any boot script; profile long tasks to name the cause, then re-measure.

### 299d1b744c02 — Home page throws a ReferenceError for nimbusBootstrap on load
- **Severity:** P3
- **So what:** A load-time script error signals broken or missing bootstrap code; its effect is not measured here.
- **Framework tags:** Tier 3 console errors on load
- **Flow:** measure:index:mobile
- **Locator:** nimbusBootstrap
- **Personas hit:** n/a
- **Observed:**
  - "ReferenceError: nimbusBootstrap is not defined" on `/`, both viewports.
  - Pricing: no load errors.
- **Evidence:** `measure/index-mobile.json` · `measure/index-desktop.json`
  > "ReferenceError: nimbusBootstrap is not defined"
- **Repro:**
  1. Open `/` with the console open; read errors before `load`.
- **Fix:** Define or remove the `nimbusBootstrap` call in the home page script.

---

## Dropped for want of evidence
- None.

## For other lenses
- Persona saw a 404 on a features page (`persona-evaluator/screenshots/04-features-404.png`) — bugs lens.

## Coverage gaps
- /features, /about, /privacy not measured; no throttling, repeat visit, or field data.
- Base URL is http://localhost:8765/; HTTPS/HSTS flags were recorded as true but not independently verified.

## Appendices
- A. Persona debriefs
- B. Session timelines
- C. Screenshot index
