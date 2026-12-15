# Nimbus Notes — seo findings — Run 2026-12-15 (fixture01)

## Method
- Framework: SEO crawl checklist — crawlability, sitemap, titles/meta, canonicals, headings, structured data, links
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: n/a — crawl lens; `persona_mode` generic
- Scoring model: sonnet
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Findings

### a3c960c6d83c — Pricing page carries meta robots noindex and is invisible to search
- **Severity:** P0
- **So what:** The pricing page, which should rank, is removed from the index, so it cannot be found by search.
- **Framework tags:** crawlability, indexability
- **Flow:** crawl:site
- **Locator:** /pricing.html
- **Personas hit:** n/a
- **Observed:**
  - `robots_meta` is `noindex` on `/pricing.html`, status 200.
  - No `X-Robots-Tag` recorded; robots.txt does not disallow the page.
  - It is linked from all 5 crawled pages.
- **Evidence:** `crawl/pages/3-pricing.json` · `crawl/html/3-pricing.html:3`
  > `<meta name="robots" content="noindex">`
- **Repro:**
  1. Open `crawl/html/3-pricing.html` and read the head.
- **Fix:** Delete `<meta name="robots" content="noindex">` from the head of `/pricing.html`.

### 97b4892428f2 — Every page links to /features.html, which returns 404
- **Severity:** P1
- **So what:** A main nav link is dead on all 5 pages, wasting crawl paths and sending visitors to "404".
- **Framework tags:** crawlability, internal linking
- **Flow:** crawl:site
- **Locator:** /features.html
- **Personas hit:** n/a
- **Observed:**
  - `/features.html` status 404, title "Not found — Nimbus Notes".
  - Listed in `internal_links` of all 5 pages.
  - Crawl was not capped (5 of 15), so the page is missing, not unreached.
- **Evidence:** `crawl/index.json` · `crawl/pages/2-features.json`
- **Repro:**
  1. Request `/features.html` from any page's nav.
- **Fix:** Publish the features page at `/features.html`, or remove or repoint the nav link on every page.

### bd2986504610 — Declared sitemap returns 404, so crawlers get no URL list
- **Severity:** P2
- **So what:** Crawlers get no URL list, and robots.txt names a host (`example-nimbus-notes.test`) different from the crawled site.
- **Framework tags:** sitemap
- **Flow:** crawl:site
- **Locator:** robots.txt#Sitemap
- **Personas hit:** n/a
- **Observed:**
  - robots.txt declares `https://example-nimbus-notes.test/sitemap.xml`.
  - Sitemap status 404, `url_count` 0, `reachable` false.
- **Evidence:** `crawl/site.json` (sitemap, robots_txt)
  > "Sitemap: https://example-nimbus-notes.test/sitemap.xml"
- **Repro:**
  1. Fetch the declared sitemap URL.
- **Fix:** Publish `sitemap.xml` on the live host listing the 200 pages, and correct the robots.txt Sitemap line.

### 683d24244ff1 — Homepage JSON-LD is invalid JSON and will be ignored
- **Severity:** P2
- **So what:** Search engines drop the SoftwareApplication data, losing any rich-result eligibility.
- **Framework tags:** structured data
- **Flow:** crawl:site
- **Locator:** /#application/ld+json
- **Personas hit:** n/a
- **Observed:**
  - `valid: false`, error "Expecting value: line 1 column 111".
  - `"price": }` has no value inside the Offer.
- **Evidence:** `crawl/pages/1-index.json` · `crawl/html/1-index.html:3`
  > `"offers": {"@type": "Offer", "price": }`
- **Repro:**
  1. Parse the ld+json block in `1-index.html`.
- **Fix:** Give `price` a value (plus `priceCurrency`), or remove the Offer, and revalidate the block.

### 62e7b769bd16 — About and privacy pages share the generic title Nimbus Notes
- **Severity:** P2
- **So what:** Duplicate 12-character titles tell search engines the two pages are the same and say nothing about content.
- **Framework tags:** titles
- **Flow:** crawl:site
- **Locator:** /about.html
- **Personas hit:** n/a
- **Observed:**
  - `/about.html` and `/privacy.html` titles are both "Nimbus Notes" (12 chars, under 30).
  - `/pricing.html` title is 22 chars, also under 30.
  - `/pricing.html` and `/privacy.html` have no meta description.
- **Evidence:** `crawl/pages/4-about.json` · `crawl/pages/5-privacy.json` · `crawl/pages/3-pricing.json`
- **Repro:**
  1. Compare `title` across the page records.
- **Fix:** Give each page a distinct title, e.g. "About — Nimbus Notes", and add meta descriptions to pricing and privacy.

### 78e4a29f2353 — Pricing has two h1s and privacy has none
- **Severity:** P2
- **So what:** Unclear primary heading on 2 of 4 live pages weakens how crawlers read page topic.
- **Framework tags:** headings
- **Flow:** crawl:site
- **Locator:** /pricing.html
- **Personas hit:** n/a
- **Observed:**
  - `/pricing.html` h1: "Pricing", "Plans for every team"; `heading_order_valid` false.
  - `/privacy.html` has no h1, only h2 "Privacy"; `heading_order_valid` false.
- **Evidence:** `crawl/pages/3-pricing.json` · `crawl/pages/5-privacy.json` · `crawl/html/3-pricing.html:9`
- **Repro:**
  1. Read the `h1` arrays in the page records.
- **Fix:** Keep one h1 on pricing, demote the other to h2, and change privacy's "Privacy" h2 to an h1.

### c73e5dbbcf16 — No canonical link on any crawled page
- **Severity:** P3
- **So what:** No canonical declared, so duplicate URLs such as `/index.html#demo` and `/` rely on crawler guesses.
- **Framework tags:** canonicals
- **Flow:** crawl:site
- **Locator:** /privacy.html
- **Personas hit:** n/a
- **Observed:**
  - `canonical` empty on all 5 records.
  - No off-site canonical, so no P0 case.
- **Evidence:** `crawl/pages/1-index.json` · `crawl/pages/5-privacy.json`
- **Repro:**
  1. Read `canonical` in each page record.
- **Fix:** Add a self-referencing `<link rel="canonical">` to each indexable page.

---

## Dropped for want of evidence
- Missing-alt image on homepage — `alt=""` is present in `1-index.html:13`, so it is decorative, not missing.
- Client-side rendering risk — no evidence content needs JS; headings are in the raw HTML.
- Absence of a features page — crawled and returned 404; reported as a broken link, not as a missing section.

## For other lenses
- Homepage JSON-LD overlap, and FAQPage on `/about.html` is valid — aeo.
- Heavy third-party tracker and font hosts load from off-domain — technical.

## Coverage gaps
- `/app/login.html` disallowed by robots.txt (auth wall, not reported).
- Off-domain assets not crawled.
- Depth and orphan analysis limited to 5 pages.
