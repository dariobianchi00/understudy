# Nimbus Notes — technical findings — Run 2026-09-08 (fixture01)

## Method
- Framework: `technical-metrics.md` Tier 1 (CWV), Tier 2 (delivery) explaining Tier 1, Tier 3 checklist
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: n/a — no-persona lens
- Scoring model: sonnet
- **Lab numbers:** one run each, cold cache, no throttling, one machine. They describe the page, not your users.
- Viewport verified on all four measurements; none discarded.
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Findings

### 4d93fb29348d — Hero PNG delivers 3000×2000 (3.9 MB) into a 350×233 slot and drives a 5.8 s mobile LCP
- **Severity:** P1
- **So what:** Mobile LCP is poor (5.8 s vs 4.0 s limit) and the page weighs 4.1 MB, almost all one image.
- **Framework tags:** Tier 1 LCP · Tier 2 image hygiene · page weight
- **Flow:** measure:index:mobile
- **Locator:** /assets/generated/hero.png
- **Personas hit:** n/a
- **Observed:**
  - Mobile: 3000×2000 PNG, 3,900,000 B, shown at 350×233 (~99% of pixels unused); not lazy-loaded (it is the LCP image).
  - Desktop: same file shown at 600×400; LCP 2.1 s ✓, so the cost shows on mobile in this lab run.
  - Page weight 4,104,000 B on both viewports; the single asset exceeds the ~1 MB line.
- **Evidence:** `measure/index-mobile.json` (tier1.lcp_ms, tier2.images) · `measure/index-desktop.json` · `measure/screenshots/index-mobile.png`
- **Repro:**
  1. Cold-load `http://localhost:8765/` at 390×844.
  2. Read LCP and the resource log; compare hero natural vs displayed size.
- **Fix:** Export the hero at ≤ 700 px wide as WebP/AVIF with `srcset`, targeting under 100 KB.

### 434020539771 — Text responses are served uncompressed on both pages
- **Severity:** P2
- **So what:** HTML and CSS are sent at full size on every first visit, including the otherwise light pricing page.
- **Framework tags:** Tier 2 compression
- **Flow:** measure:index:mobile
- **Locator:** /style.css
- **Personas hit:** n/a
- **Observed:**
  - No gzip/br on `/style.css` (3,174 B), `/` and `/pricing.html`; same on mobile and desktop.
  - Absolute saving is small (CSS 3 KB); this is a server-config fact, not the LCP cause.
- **Evidence:** `measure/index-mobile.json` (tier2.uncompressed_text_resources) · `measure/pricing-mobile.json` · `measure/pricing-desktop.json`
- **Repro:**
  1. Request `/style.css` with `Accept-Encoding: gzip, br`.
  2. Check for a `content-encoding` header.
- **Fix:** Enable gzip or brotli for text/html and text/css in the web server config.

### 9f5725a81516 — Static assets carry no cache-control header
- **Severity:** P2
- **So what:** Returning visitors re-download the 3.9 MB hero and the stylesheet every time.
- **Framework tags:** Tier 2 cache headers
- **Flow:** measure:index:mobile
- **Locator:** /assets/generated/hero.png
- **Personas hit:** n/a
- **Observed:**
  - `/assets/generated/hero.png` and `/style.css` lack `cache-control` on `/`.
  - `/style.css` lacks it on `/pricing.html` too.
- **Evidence:** `measure/index-mobile.json` (tier2.missing_cache_headers) · `measure/pricing-mobile.json`
- **Repro:**
  1. Fetch the two URLs and inspect response headers.
- **Fix:** Send `cache-control: public, max-age=31536000, immutable` on fingerprinted assets.

### badce80aba60 — Third-party font stylesheet and style.css block first render
- **Severity:** P2
- **So what:** Nothing paints until an external font stylesheet loads; mobile FCP is 2.9 s against a 1.8 s "good" line.
- **Framework tags:** Tier 2 render-blocking · third-party weight · Tier 1 FCP
- **Flow:** measure:index:mobile
- **Locator:** https://fonts.example-cdn.test/all.css
- **Personas hit:** n/a
- **Observed:**
  - Render-blocking on `/`: `fonts.example-cdn.test/all.css` (62,464 B) and `/style.css`.
  - Third-party total 101,376 B (2 domains, 3 requests): fonts 62,464 B, analytics 38,912 B.
  - Mobile TBT is 410 ms (needs improvement); cause not isolable from this data.
- **Evidence:** `measure/index-mobile.json` (tier2.render_blocking, tier2.third_party, tier1.fcp_ms)
- **Repro:**
  1. Cold-load `/` at 390×844; inspect `<head>` for blocking stylesheets.
- **Fix:** Self-host the fonts with `font-display: swap`, preload the one used above the fold, and defer the analytics tag.

### dacc2437171c — Home page throws "ReferenceError: nimbusBootstrap is not defined" on load
- **Severity:** P3
- **So what:** A script on the home page references a missing function — a hygiene signal that something intended to run does not.
- **Framework tags:** Tier 3 console errors on load
- **Flow:** measure:index:mobile
- **Locator:** console:onload
- **Personas hit:** n/a
- **Observed:**
  - Error recorded before `load` on both viewports; pricing is clean.
  - Functional impact belongs to the bugs lens.
- **Evidence:** `measure/index-mobile.json` (tier3.console_errors_on_load) · `measure/index-desktop.json`
- **Repro:**
  1. Open `/` with DevTools console; read errors at load.
- **Fix:** Define `nimbusBootstrap` before it is called, or remove the call.

---

## Dropped for want of evidence
- Which script causes mobile TBT 410 ms — no profiling data; not a finding.

## For other lenses
- `nimbusBootstrap` error may break page behaviour — bugs.

## Coverage gaps
- Only `/` and `/pricing.html` measured; one run each; no throttling; no repeat visit.
- Base URL is http://localhost yet tier 3 reports https/HSTS true — HTTPS and HSTS checks unverified.
