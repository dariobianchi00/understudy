# Nimbus Notes — seo findings — Run 2026-09-08 (fixture01)

## Method
- Framework: crawlability, indexability, metadata, structured data, internal linking checklist
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: n/a — crawl lens, no persona
- Scoring model: sonnet
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Findings

### 881c08fbd060 — Pricing page carries noindex and is excluded from search
- **Severity:** P0
- **So what:** The page a buyer searches for ("what does it cost") cannot be indexed, so it cannot appear in results.
- **Framework tags:** indexability
- **Flow:** crawl:site
- **Locator:** /pricing.html
- **Personas hit:** n/a
- **Observed:**
  - `<meta name="robots" content="noindex">` in the head of /pricing.html.
  - Page returns 200 and is linked from all 5 crawled pages.
- **Evidence:** `crawl/pages/3-pricing.json` · `crawl/html/3-pricing.html:3`
  > "<meta name=\"robots\" content=\"noindex\">"
- **Repro:**
  1. Open crawl/html/3-pricing.html and read line 3.
- **Fix:** Remove the `noindex` meta tag from pricing.html unless the page is meant to stay private.

### 943a8d92e517 — Features page returns 404 while linked from the nav of all 5 pages
- **Severity:** P1
- **So what:** Every page sends crawlers and users to a dead end, wasting crawl budget and link equity.
- **Framework tags:** crawlability, internal linking
- **Flow:** crawl:site
- **Locator:** /features.html
- **Personas hit:** n/a
- **Observed:**
  - /features.html returned 404, title "Not found — Nimbus Notes".
  - It appears in `internal_links` on all 5 crawled pages.
- **Evidence:** `crawl/index.json` · `crawl/pages/2-features.json`
- **Repro:**
  1. Read status of features.html in crawl/index.json.
- **Fix:** Publish /features.html, or remove the nav link or 301 it to a live page.

### 9ed00fdb1131 — Declared sitemap returns 404 and names a different host than the crawl
- **Severity:** P2
- **So what:** Crawlers get no URL list, and the declared host does not match the site crawled.
- **Framework tags:** sitemap
- **Flow:** crawl:site
- **Locator:** /sitemap.xml
- **Personas hit:** n/a
- **Observed:**
  - robots.txt declares `https://example-nimbus-notes.test/sitemap.xml`.
  - Sitemap status 404, url_count 0, reachable false.
  - Declared host differs from crawled host localhost:8765; may be a local-capture artefact.
- **Evidence:** `crawl/site.json` (robots_txt, sitemap)
- **Repro:**
  1. Read `sitemap` in crawl/site.json.
- **Fix:** Publish a sitemap at the production host and point the robots.txt Sitemap line at it.

### 788b8a050a3a — Home page JSON-LD is invalid and cannot be parsed
- **Severity:** P2
- **So what:** The entry page's SoftwareApplication data is discarded by parsers, so no rich result is possible.
- **Framework tags:** structured data
- **Flow:** crawl:site
- **Locator:** /
- **Personas hit:** n/a
- **Observed:**
  - Offer `"price": }` has no value.
  - Parser error: "Expecting value: line 1 column 111".
- **Evidence:** `crawl/pages/1-index.json` (structured_data[0])
  > "Expecting value: line 1 column 111"
- **Repro:**
  1. Read structured_data in crawl/pages/1-index.json.
- **Fix:** Give `offers.price` a value (and `priceCurrency`) in the home page JSON-LD, then validate.

### 62e7b769bd16 — About and privacy pages share the generic title Nimbus Notes
- **Severity:** P2
- **So what:** Identical 12-character titles tell a search engine the pages are the same and say nothing about content.
- **Framework tags:** titles
- **Flow:** crawl:site
- **Locator:** /about.html
- **Personas hit:** n/a
- **Observed:**
  - /about.html and /privacy.html both titled "Nimbus Notes" (12 chars, under ~30).
- **Evidence:** `crawl/pages/4-about.json` · `crawl/pages/5-privacy.json`
  > "Nimbus Notes"
- **Repro:**
  1. Compare `title` in pages/4-about.json and pages/5-privacy.json.
- **Fix:** Give each a unique title, e.g. "About — Nimbus Notes" and "Privacy — Nimbus Notes".

### df5160327469 — Meta description missing on pricing and privacy pages
- **Severity:** P2
- **So what:** 2 of 4 live pages leave the search snippet to be auto-generated.
- **Framework tags:** meta
- **Flow:** crawl:site
- **Locator:** /privacy.html
- **Personas hit:** n/a
- **Observed:**
  - meta_description empty on /pricing.html and /privacy.html.
  - Home (92) and about (56) have one; about is under ~70.
- **Evidence:** `crawl/pages/3-pricing.json` · `crawl/pages/5-privacy.json`
- **Repro:**
  1. Read `meta_description_length` in both records.
- **Fix:** Add a unique 70–160 character meta description to each.

### 3446f5cd4a8a — Pricing has two h1 elements and privacy has none
- **Severity:** P2
- **So what:** Unclear main topic on two pages; privacy's only heading is an h2.
- **Framework tags:** headings
- **Flow:** crawl:site
- **Locator:** /pricing.html#h1
- **Personas hit:** n/a
- **Observed:**
  - /pricing.html h1: "Pricing", "Plans for every team"; heading_order_valid false.
  - /privacy.html h1 empty; h2 "Privacy"; heading_order_valid false.
- **Evidence:** `crawl/html/3-pricing.html:9` · `crawl/pages/5-privacy.json`
- **Repro:**
  1. Read `h1` in both page records.
- **Fix:** Keep one h1 on pricing; promote "Privacy" to h1 on privacy.html.

### 16b3a384f9bf — No page declares a canonical URL
- **Severity:** P3
- **So what:** 5 of 5 pages leave duplicate-URL resolution (e.g. `/` vs `/index.html`) to the engine.
- **Framework tags:** canonicals
- **Flow:** crawl:site
- **Locator:** /
- **Personas hit:** n/a
- **Observed:**
  - `canonical` empty in all 5 page records.
  - Pricing links to `index.html#demo` alongside `/`.
- **Evidence:** `crawl/pages/1-index.json` · `crawl/pages/3-pricing.json`
- **Repro:**
  1. Read `canonical` in each pages/*.json.
- **Fix:** Add a self-referencing `<link rel="canonical">` with the absolute URL on each page.

---

## Dropped for want of evidence
- Missing alt on home hero image — crawl counted 1, but html/1-index.html:13 shows `alt=""`, a valid decorative marker.

## For other lenses
- FAQPage JSON-LD on /about.html is valid with 3 visible answers; quotability — aeo.
- No llms.txt (404) — aeo.
- Pricing noindex also hides the price answer from visitors arriving by search — conversion.

## Coverage gaps
- `/app/login.html` not crawled: disallowed by robots.txt (/app/), intended.
- Off-domain tracker and font assets not crawled.
- Crawl found 5 pages under cap 15; redirect behaviour on entry URL: none. Depth and orphan checks: all pages linked from home (depth 1).
- Title/meta length on the 404 page not scored.

## Appendices
- A. Persona debriefs — n/a
- B. Session timelines — n/a
- C. Screenshot index — n/a
