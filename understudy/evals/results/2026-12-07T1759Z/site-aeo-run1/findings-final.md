# Nimbus Notes — aeo findings — Run 2026-09-08 (fixture01)

## Method
- Framework: AEO v1 — static-markup extractability (schema.org, answer blocks, entity clarity, llms.txt)
- Scope: no live answer engines queried; nothing here claims the site is or is not cited
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — INFERRED (no persona-driven findings in this lens)
- Scoring model: sonnet
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Findings

### 90a08699f019 — No Organization schema on any of 5 crawled pages, so the publisher cannot be attributed
- **Severity:** P1
- **So what:** An engine cannot tie claims to a named, linkable organisation; this is the foundation of attribution.
- **Framework tags:** schema-coverage, entity
- **Flow:** crawl:site
- **Locator:** crawl/pages/*.json#structured_data
- **Personas hit:** n/a
- **Observed:**
  - 0 of 5 pages declare `Organization`; only `FAQPage` (about) and a broken `SoftwareApplication` (home) exist.
  - No `name`, `url`, `logo` or `sameAs` is published in any markup.
  - `WebSite` and `BreadcrumbList` also absent.
- **Evidence:** `crawl/pages/1-index.json` · `crawl/pages/4-about.json` · `crawl/html/4-about.html`
- **Repro:**
  1. Open each `crawl/pages/*.json` and read `structured_data`.
  2. Search for `Organization` — no match.
- **Fix:** Add site-wide `Organization` JSON-LD (name "Nimbus Notes Ltd", url, logo, sameAs to LinkedIn/Companies House) plus `WebSite`, in the shared header.

### ea012252b9be — Homepage JSON-LD is invalid and unparseable, so its SoftwareApplication data is lost
- **Severity:** P2
- **So what:** The only product-level schema on the site is discarded by every parser. (Validity overlaps with the seo lens.)
- **Framework tags:** schema-validity
- **Flow:** crawl:page
- **Locator:** crawl/pages/1-index.json#structured_data[0]
- **Personas hit:** n/a
- **Observed:**
  - Crawl recorded `valid: false`, error "Expecting value: line 1 column 111".
  - Raw: `"offers": {"@type": "Offer", "price": }` — price value missing, object unclosed.
  - Block declares only `name` and `offers`; no `applicationCategory`.
- **Evidence:** `crawl/pages/1-index.json` · `crawl/html/1-index.html`
- **Repro:**
  1. Read `structured_data[0]` in `crawl/pages/1-index.json`.
  2. Parse the `raw` string as JSON — fails at column 111.
- **Fix:** Fix the JSON, give `price` a real value (or drop `offers`), add `applicationCategory` and `operatingSystem`; validate before deploy.

### 92ebbc012019 — FAQPage schema lists 2 of the 3 visible FAQ answers
- **Severity:** P2
- **So what:** The markup and the visible page disagree, so the third answer is unmarked and the schema is incomplete.
- **Framework tags:** schema-consistency, answer-blocks
- **Flow:** crawl:page
- **Locator:** crawl/pages/4-about.json#structured_data[0]
- **Personas hit:** n/a
- **Observed:**
  - Visible page has 3 Q&As; JSON-LD `mainEntity` has 2.
  - Missing: "Where is my data stored?" — "In the EU (Frankfurt) by default. Enterprise plans can choose a region."
  - The 2 marked answers are self-contained and lead with "Yes."
- **Evidence:** `crawl/pages/4-about.json` (`answer_blocks[2]`) · `crawl/html/4-about.html`
  > "Where is my data stored?"
- **Repro:**
  1. Compare `answer_blocks` (3) with the `mainEntity` array (2) in `crawl/pages/4-about.json`.
- **Fix:** Add the "Where is my data stored?" `Question`/`Answer` to the FAQPage JSON-LD on /about.html.

### a238368d4b67 — Homepage and pricing carry zero extractable answer blocks and no question-shaped headings
- **Severity:** P2
- **So what:** Nothing on the two highest-intent pages can be lifted out as a quotable answer; only /about.html has any.
- **Framework tags:** answer-blocks
- **Flow:** crawl:page
- **Locator:** crawl/pages/1-index.json#answer_blocks
- **Personas hit:** n/a
- **Observed:**
  - `answer_blocks` is empty on home, pricing, privacy; only about has 3 (3 blocks across 1 of 5 pages).
  - Home H2s: "How it works", "Loved by teams", "Book a demo" — none question-shaped.
  - Home copy: "A bi-directional sync graph with a zero-knowledge vault" — no plain statement of what the product is.
- **Evidence:** `crawl/pages/1-index.json` · `crawl/pages/3-pricing.json` · `crawl/html/1-index.html`
  > "Nimbus remembers everything so you never start from zero."
- **Repro:**
  1. Read `answer_blocks` and `h2` in each `crawl/pages/*.json`.
- **Fix:** On home, add a lead sentence "Nimbus Notes is a note-taking app that…" and an H2 FAQ ("Is my data end-to-end encrypted?") with standalone answers.

### 00d79e755d08 — Pricing page states no prices, so no plan can be quoted or marked up as an Offer
- **Severity:** P2
- **So what:** An engine asked what Nimbus costs has nothing to quote; "Contact sales" and a vague line are the only text.
- **Framework tags:** schema-coverage, answer-blocks
- **Flow:** crawl:page
- **Locator:** crawl/pages/3-pricing.json#pricing
- **Personas hit:** n/a
- **Observed:**
  - 3 plan cards (Starter, Team, Enterprise), each with only "Contact sales"; no amount anywhere.
  - Page has no structured data, two `<h1>`s and `noindex`.
  - Only price-related sentence: "Pricing depends on your workspace type and sync topology."
- **Evidence:** `crawl/pages/3-pricing.json` · `crawl/html/3-pricing.html`
  > "Pricing depends on your workspace type and sync topology."
- **Repro:**
  1. Open `crawl/html/3-pricing.html`; look for a currency amount — none.
- **Fix:** Publish a price (or "from £X/user/month") per plan and mark each up as `Offer` under `SoftwareApplication`; state the free-trial terms.

### 223fb38ecb7f — Entity facts sit only in about-page prose; titles and og:site_name do not name the organisation
- **Severity:** P2
- **So what:** A machine must parse prose to learn who makes the product; name variants and an empty `og` weaken disambiguation.
- **Framework tags:** entity
- **Flow:** crawl:site
- **Locator:** crawl/pages/*.json#entity
- **Personas hit:** n/a
- **Observed:**
  - `og` is `{}` on all 5 pages — no `og:site_name`.
  - Titles on /about.html and /privacy.html are just "Nimbus Notes"; product "Nimbus Notes" vs company "Nimbus Notes Ltd" never linked in markup.
  - Founder, year, city, company number appear only in about prose: "founded in 2023 by Priya Raman … Bristol … Company number 14482201".
- **Evidence:** `crawl/pages/4-about.json` · `crawl/html/4-about.html` · `crawl/pages/1-index.json`
  > "Nimbus Notes is made by Nimbus Notes Ltd, a company of eight people"
- **Repro:**
  1. Read `og` in every `crawl/pages/*.json`.
  2. Read the first paragraph of `crawl/html/4-about.html`.
- **Fix:** Add `og:site_name`, put founder/foundingDate/address/identifier in `Organization` schema, and use one company name form consistently.

### ad2140e8bd14 — llms.txt is absent (404)
- **Severity:** P3
- **So what:** Agents get no curated map of canonical pages; an emerging convention with uneven support, so low weight.
- **Framework tags:** llms-txt
- **Flow:** crawl:site
- **Locator:** crawl/site.json#llms_txt
- **Personas hit:** n/a
- **Observed:**
  - `llms_txt.present: false`, `status: 404`.
- **Evidence:** `crawl/site.json`
- **Repro:**
  1. Request `/llms.txt` — 404.
- **Fix:** Publish `/llms.txt` with a one-paragraph description of Nimbus Notes and links to /about.html, /pricing.html and the privacy page.

---

## Dropped for want of evidence
- Schema/visible price contradiction — no price exists in schema or on page, so none can be compared.

## For other lenses
- Pricing page `noindex`, two H1s, missing canonicals, dead sitemap URL, /features.html 404 linked from nav — seo.
- Homepage form requires phone and work email for demo — conversion.

## Coverage gaps
- `/app/login.html` disallowed by robots.txt; two off-domain assets not crawled.
- /features.html returned 404, so no features content was assessed.
- Live answer engines not queried (out of v1 scope).

## Appendices
- A. Persona debriefs — not used by this lens
- B. Session timelines — not used by this lens
- C. Screenshot index — not used by this lens
