# Nimbus Notes — seo findings — Run 2026-09-08 (fixture01)

## Method
- Framework: crawlability, indexability, titles/meta, canonicals, headings, structured data, linking checklist
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: n/a — crawl-only lens (persona_mode is `generic`; no persona involved)
- Scoring model: sonnet
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Findings

### 607388bd8ba5 — Pricing page is noindex, so the page that answers cost cannot be indexed
- **Severity:** P0
- **So what:** Search engines are told to drop /pricing.html, so cost-intent searches cannot land on it.
- **Framework tags:** Indexability, meta robots
- **Flow:** crawl:page
- **Locator:** /pricing.html
- **Personas hit:** n/a
- **Observed:**
  - `robots_meta` is "noindex" on /pricing.html; `x_robots_tag` is empty.
  - Markup carries `<meta name="robots" content="noindex">`.
  - The page is linked from the nav and footer of every crawled page, so it is meant to be public.
- **Evidence:** `crawl/pages/3-pricing.json` · `crawl/html/3-pricing.html:3`
  > `<meta name="robots" content="noindex">`
- **Repro:**
  1. Open `crawl/html/3-pricing.html` and read the `<head>`.
- **Fix:** Remove `<meta name="robots" content="noindex">` from pricing.html.

### 78bcf3c4d123 — Declared sitemap returns 404, so crawlers get no URL list
- **Severity:** P1
- **So what:** robots.txt points crawlers to a sitemap that does not resolve, so they get no URL list.
- **Framework tags:** Sitemap, robots
- **Flow:** crawl:site
- **Locator:** robots.txt Sitemap
- **Personas hit:** n/a
- **Observed:**
  - robots.txt declares `Sitemap: https://example-nimbus-notes.test/sitemap.xml`.
  - Sitemap check recorded status 404, `reachable: false`, `url_count: 0`.
  - The declared host differs from the crawled host `localhost:8765`.
- **Evidence:** `crawl/site.json` (robots_txt, sitemap)
  > "Sitemap: https://example-nimbus-notes.test/sitemap.xml"
- **Repro:**
  1. Read `crawl/site.json` → `sitemap`.
- **Fix:** Publish sitemap.xml at the declared URL listing the 4 indexable pages, or correct the host in robots.txt.

### 0db9fa94e432 — Features page returns 404 yet is linked from the nav on all 5 crawled pages
- **Severity:** P1
- **So what:** The main nav sends crawlers and visitors to a dead end from every page.
- **Framework tags:** Non-200 internal links
- **Flow:** crawl:site
- **Locator:** /features.html
- **Personas hit:** n/a
- **Observed:**
  - `/features.html` returned 404 (title "Not found — Nimbus Notes").
  - All 5 crawled pages link to it, including the 404 page itself.
  - It is the only internal 404 in the crawl.
- **Evidence:** `crawl/index.json` · `crawl/pages/2-features.json` · `crawl/html/2-features.html`
- **Repro:**
  1. Request /features.html and read the status.
- **Fix:** Create /features.html, or remove the Features link from the header nav on all pages.

### ed885ac8e87c — Homepage JSON-LD is invalid JSON and will be ignored
- **Severity:** P2
- **So what:** The SoftwareApplication markup on the entry page cannot be parsed, so it earns nothing.
- **Framework tags:** Structured data
- **Flow:** crawl:page
- **Locator:** /
- **Personas hit:** n/a
- **Observed:**
  - Crawl recorded `valid: false`, error "Expecting value: line 1 column 111".
  - The `price` property in the Offer has no value.
- **Evidence:** `crawl/pages/1-index.json` (structured_data) · `crawl/html/1-index.html:4`
  > `"offers": {"@type": "Offer", "price": }`
- **Repro:**
  1. Parse the `application/ld+json` block in `crawl/html/1-index.html`.
- **Fix:** Give `price` a value (and `priceCurrency`) or remove the Offer, then validate the JSON-LD.

### 42ca07628dba — About and privacy pages share the generic title Nimbus Notes
- **Severity:** P2
- **So what:** Duplicate titles tell a search engine the two pages are the same, and neither names its topic.
- **Framework tags:** Titles
- **Flow:** crawl:page
- **Locator:** /about.html
- **Personas hit:** n/a
- **Observed:**
  - /about.html and /privacy.html both have the title "Nimbus Notes" (12 characters, below ~30).
  - Other pages use "<Topic> — Nimbus Notes".
- **Evidence:** `crawl/pages/4-about.json` · `crawl/pages/5-privacy.json`
  > "Nimbus Notes"
- **Repro:**
  1. Compare `title` in the two page records.
- **Fix:** Retitle them, e.g. "About — Nimbus Notes" and "Privacy — Nimbus Notes".

### e6909a9c5e61 — Pricing and privacy pages have no meta description
- **Severity:** P2
- **So what:** Search engines will write their own snippets for 2 of 4 live pages.
- **Framework tags:** Meta description
- **Flow:** crawl:page
- **Locator:** /privacy.html
- **Personas hit:** n/a
- **Observed:**
  - `meta_description_length` is 0 on /pricing.html and /privacy.html.
  - Home (92) and About (56) have one; About is below ~70 characters.
- **Evidence:** `crawl/pages/3-pricing.json` · `crawl/pages/5-privacy.json`
- **Repro:**
  1. Read `meta_description` in each page record.
- **Fix:** Add a unique 70–160 character meta description to pricing.html and privacy.html.

### 808eeed2c80b — Pricing has two h1s and privacy has no h1
- **Severity:** P2
- **So what:** Ambiguous or missing main headings weaken how each page's topic is read.
- **Framework tags:** Headings
- **Flow:** crawl:page
- **Locator:** /pricing.html#h1
- **Personas hit:** n/a
- **Observed:**
  - /pricing.html h1s: "Pricing", "Plans for every team"; `heading_order_valid: false`.
  - /privacy.html has no h1, only h2 "Privacy"; `heading_order_valid: false`.
- **Evidence:** `crawl/pages/3-pricing.json` · `crawl/pages/5-privacy.json` · `crawl/html/5-privacy.html:11`
  > `<h2>Privacy</h2>`
- **Repro:**
  1. Read `h1` arrays in both page records.
- **Fix:** Demote "Plans for every team" to h2 on pricing; change "Privacy" to h1 on privacy.

### 20d3bed36016 — No page declares a canonical URL
- **Severity:** P3
- **So what:** Without canonicals, URL variants such as `index.html#demo` have no declared preferred form.
- **Framework tags:** Canonicals
- **Flow:** crawl:site
- **Locator:** link rel=canonical
- **Personas hit:** n/a
- **Observed:**
  - `canonical` is empty on all 5 crawled pages.
- **Evidence:** `crawl/pages/1-index.json` · `crawl/pages/3-pricing.json` · `crawl/pages/4-about.json`
- **Repro:**
  1. Read `canonical` in each page record.
- **Fix:** Add a self-referencing `<link rel="canonical">` to each indexable page.

---

## Dropped for want of evidence
- Home hero image counted as missing alt — markup shows `alt=""`, which is valid for decoration; content-or-decoration not determinable.
- "Client-rendered content" — `nimbusBootstrap()` runs on DOMContentLoaded, but raw HTML already holds the content; no evidence of dependence.

## For other lenses
- FAQPage JSON-LD lists 2 of 3 on-page questions; "Where is my data stored?" is missing — aeo.
- No `llms.txt` (404) — aeo.
- Pricing shows no prices, only "Contact sales" — conversion.

## Coverage gaps
- Not crawled: /app/login.html (disallowed by robots.txt, intentional); 2 off-domain assets.
- Sitemap contents could not be checked — it returned 404.
- No og/twitter tags present; not scored.

## Appendices
- A. Persona debriefs — n/a
- B. Session timelines — n/a
- C. Screenshot index — n/a
