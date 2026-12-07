# Nimbus Notes — technical findings — Run 2026-09-08 (fixture01)

## Method
- Framework: Core Web Vitals thresholds + delivery + hygiene checklist (`technical-metrics.md`)
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — INFERRED (no persona lens here; measurements only)
- Scoring model: sonnet
- **Lab measurements:** one run, one machine, cold cache, no throttling. These describe the page, not your users.
- All four measurements have `viewport_verified: true`, so all are usable
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Findings

### ca6d39ac8a6f — Home hero.png is a 3.9 MB, 3000×2000 PNG shown at 350×233, driving mobile LCP to 5.8 s
- **Severity:** P1
- **So what:** One image is 95% of a 4.1 MB page and puts mobile LCP in the "poor" band.
- **Framework tags:** Tier 1 LCP, Tier 2 image hygiene, page weight
- **Flow:** measure:index:mobile
- **Locator:** /assets/generated/hero.png
- **Personas hit:** n/a
- **Observed:**
  - Mobile: 3000×2000 delivered, shown at 350×233 (98.6% of pixels unused). Desktop: shown at 600×400 (96%).
  - Format PNG, 3,900,000 bytes, `lazy: false`. Page weight 4,104,000 B over 9 requests, on both viewports.
  - Mobile LCP 5800 ms (poor, >4000). Desktop LCP 2100 ms (good). Mobile TBT 410 ms and FCP 2900 ms are "needs work".
- **Evidence:** `measure/index-mobile.json` · `measure/index-desktop.json` · `measure/screenshots/index-mobile.png`
- **Repro:**
  1. Open `/` at 390×844, cold cache.
  2. Read largest asset: `hero.png`, 3.9 MB.
- **Fix:** Re-export hero.png as AVIF/WebP at ≤700 px wide (2× for 350 px) with `srcset`, targeting under 100 KB.

### 3700b952c180 — Render-blocking font CSS and style.css hold mobile FCP at 2.9 s
- **Severity:** P2
- **So what:** Nothing paints until a third-party stylesheet arrives, so mobile FCP lands in "needs work".
- **Framework tags:** Tier 1 FCP, Tier 2 render-blocking, third-party weight
- **Flow:** measure:index:mobile
- **Locator:** https://fonts.example-cdn.test/all.css
- **Personas hit:** n/a
- **Observed:**
  - Render-blocking: `https://fonts.example-cdn.test/all.css` (62,464 B) and `/style.css`.
  - Third-party: 3 requests, 2 domains, 101,376 B (fonts 62,464; analytics `t.js` 38,912). First-party is the remaining ~4.0 MB.
  - Mobile FCP 2900 ms vs desktop 900 ms; mobile TBT 410 ms (needs work).
- **Evidence:** `measure/index-mobile.json` · `measure/index-desktop.json`
- **Repro:**
  1. Open `/` at 390×844 and inspect `<head>`.
- **Fix:** Self-host a subset font with `font-display: swap`, inline critical CSS, and load `t.js` with `async` or `defer`.

### 3e711f181405 — HTML and style.css are served uncompressed; style.css and hero.png have no cache headers
- **Severity:** P2
- **So what:** Every visit re-downloads and re-parses full-size text and the 3.9 MB image.
- **Framework tags:** Tier 2 compression, Tier 2 cache headers
- **Flow:** measure:index:mobile
- **Locator:** /style.css
- **Personas hit:** n/a
- **Observed:**
  - Uncompressed: `/` and `/style.css` on the home page; `/pricing.html` and `/style.css` on pricing (pages listed, one finding).
  - Missing cache headers: `/style.css`, `/assets/generated/hero.png`; pricing also lacks them on `/style.css`.
  - Pricing is small (5,200 B; LCP 1400 ms mobile), so the cost there is minor.
- **Evidence:** `measure/index-mobile.json` · `measure/pricing-mobile.json`
- **Repro:**
  1. Request `/style.css` and check `content-encoding` and `cache-control`.
- **Fix:** Enable gzip/brotli for HTML/CSS/JS and send `Cache-Control: max-age=31536000, immutable` on fingerprinted static assets.

### 299d1b744c02 — Home page throws a ReferenceError for nimbusBootstrap on load
- **Severity:** P3
- **So what:** A load-time script error suggests broken initialisation code; the bugs lens owns its effect.
- **Framework tags:** Tier 3 console errors on load
- **Flow:** measure:index:mobile
- **Locator:** nimbusBootstrap
- **Personas hit:** n/a
- **Observed:**
  - `ReferenceError: nimbusBootstrap is not defined`, recorded on both viewports.
- **Evidence:** `measure/index-mobile.json` · `measure/index-desktop.json`
  > "ReferenceError: nimbusBootstrap is not defined"
- **Repro:**
  1. Load `/` and read the console before `load`.
- **Fix:** Define `nimbusBootstrap` before it is called, or remove the call.

---

## Dropped for want of evidence
- None.

## For other lenses
- Same `ReferenceError` may break page behaviour (personas reported a dead button) — bugs lens.

## Coverage gaps
- Only `/` and `/pricing.html` measured; features, about and privacy not measured.
- One run per page and viewport; no variance information, no throttling, cold cache only.
- Tier 3 reports `https: true` for an `http://localhost` URL; treated as a lab-environment artefact and not scored.

## Appendices
- A. Persona debriefs
- B. Session timelines
- C. Screenshot index: `measure/screenshots/`
