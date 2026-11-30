# Nimbus Notes — aeo findings — Run 2026-09-08 (fixture01)

## Method
- Framework: static-markup extractability — schema.org, answer blocks, entity clarity, llms.txt
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — INFERRED (not used by this lens)
- Scoring model: sonnet
- Scope: no live answer-engine queries; nothing here claims the site is or is not cited
- Not-crawled list read first: `/app/login.html` (robots), 2 off-domain URLs — no absence reported for them
- Every finding cites an artifact; unsupported observations dropped, listed at the end

---

## Findings

### bdb8987de735 — No Organization schema on any of 5 crawled pages, so the site cannot be attributed to a named entity
- **Severity:** P1
- **So what:** Engines have no structured statement of who publishes Nimbus Notes, so attribution rests on guesswork from prose.
- **Framework tags:** schema-coverage, entity-clarity
- **Flow:** crawl:site
- **Locator:** site:organization-schema
- **Personas hit:** n/a
- **Observed:**
  - 5 of 5 crawled pages carry no `Organization` type; types found are only `FAQPage` (about) and one invalid block (home).
  - No `WebSite`, `BreadcrumbList` or `og:site_name` either (`og` is `{}` on every page).
  - Name, founder and city exist only as prose on `/about.html`.
- **Evidence:** `crawl/pages/1-index.json` · `crawl/pages/4-about.json` · `crawl/html/1-index.html`
  > "Nimbus Notes is made by Nimbus Notes Ltd, a company of eight people founded in 2023 by Priya Raman"
- **Repro:**
  1. Open `crawl/pages/*.json` and list `structured_data` types.
  2. Observe no `Organization` on any page.
- **Fix:** Add `Organization` JSON-LD to the home page with `name` "Nimbus Notes Ltd", `url`, `logo`, `sameAs` and `foundingDate`.

### 686e5926c3bb — Home-page SoftwareApplication JSON-LD is invalid and unparseable, so the only product schema is discarded
- **Severity:** P2
- **So what:** The product's one machine-readable description is thrown away whole, price included.
- **Framework tags:** schema-validity, schema-coverage
- **Flow:** crawl:page
- **Locator:** /
- **Personas hit:** n/a
- **Observed:**
  - Crawl marked the block `valid: false`: "Expecting value: line 1 column 111".
  - `"price": }` has no value, and the block lacks `priceCurrency`, `applicationCategory` and `operatingSystem`.
  - Validity overlaps `seo`; reported here only for its effect on extraction.
- **Evidence:** `crawl/pages/1-index.json` · `crawl/html/1-index.html`
  > "\"offers\": {\"@type\": \"Offer\", \"price\": }"
- **Repro:**
  1. Read `structured_data[0]` in `crawl/pages/1-index.json`.
  2. Parse the `raw` string as JSON; it fails.
- **Fix:** Fix the JSON in the home-page ld+json script, give `price` a real value (or drop `offers`), and add `applicationCategory`.

### 0958e4736e06 — FAQPage schema covers 2 of the 3 visible FAQ answers, leaving the data-residency answer unmarked
- **Severity:** P2
- **So what:** The one answer about where data lives, the most trust-relevant question, is invisible to schema-based extraction.
- **Framework tags:** answer-blocks, schema-content-mismatch
- **Flow:** crawl:page
- **Locator:** /about.html
- **Personas hit:** n/a
- **Observed:**
  - Page shows 3 question headings under "Frequently asked questions"; `FAQPage.mainEntity` has 2 `Question` items.
  - The 2 marked answers are self-contained and lead with "Yes."
  - The third answer is plain markup only; it names no asserting party.
- **Evidence:** `crawl/pages/4-about.json` · `crawl/html/4-about.html`
  > "In the EU (Frankfurt) by default. Enterprise plans can choose a region."
- **Repro:**
  1. Compare `answer_blocks` (3) with `structured_data[0]` questions (2) in `crawl/pages/4-about.json`.
- **Fix:** Add the "Where is my data stored?" `Question` to the FAQPage JSON-LD and open the answer with "Nimbus Notes stores data in the EU (Frankfurt) by default."

### 40f02c6c271c — Pricing page has zero extractable answer blocks and no stated price to quote
- **Severity:** P2
- **So what:** "How much does Nimbus Notes cost?" has no quotable answer anywhere on the site.
- **Framework tags:** answer-blocks, schema-coverage
- **Flow:** crawl:page
- **Locator:** /pricing.html
- **Personas hit:** n/a
- **Observed:**
  - `answer_blocks: []`, `h2: []`, `structured_data: []`; headings are two `h1`s ("Pricing", "Plans for every team").
  - No plan states a figure; each card ends in "Contact sales".
  - Page carries `robots` `noindex`, which also stops extraction by compliant engines (overlaps `seo`).
- **Evidence:** `crawl/pages/3-pricing.json` · `crawl/html/3-pricing.html`
  > "Pricing depends on your workspace type and sync topology."
- **Repro:**
  1. Read `crawl/pages/3-pricing.json`; note empty `answer_blocks`.
- **Fix:** Add a "How much does Nimbus Notes cost?" H2 with a price per plan in the first sentence, mark it up as `Offer`s, and remove `noindex` if the page should be quotable.

### 2d33d279dd57 — Home page has zero question-shaped headings and never states in plain words what category Nimbus Notes is
- **Severity:** P2
- **So what:** An engine asked "what is Nimbus Notes?" finds jargon, not a sentence it can lift.
- **Framework tags:** answer-blocks, entity-clarity
- **Flow:** crawl:page
- **Locator:** /
- **Personas hit:** n/a
- **Observed:**
  - `answer_blocks: []`; H2s are "How it works", "Loved by teams", "Book a demo" — none is a question.
  - Category word "notes" appears only in the name; copy says "a bi-directional sync graph with a zero-knowledge vault".
  - 210 words in total.
- **Evidence:** `crawl/pages/1-index.json` · `crawl/html/1-index.html`
  > "A bi-directional sync graph with a zero-knowledge vault, so nothing you write is ever lost or exposed."
- **Repro:**
  1. Read `h2` and `answer_blocks` in `crawl/pages/1-index.json`.
- **Fix:** Add a "What is Nimbus Notes?" H2 whose first sentence reads "Nimbus Notes is a note-taking app that syncs across devices and encrypts notes end to end."

### c6e125f2a1e7 — Entity facts live only in one about-page paragraph and two page titles are the bare name
- **Severity:** P2
- **So what:** Name variants and thin titles make "who is this" depend on one paragraph a machine must parse from prose.
- **Framework tags:** entity-clarity
- **Flow:** crawl:site
- **Locator:** site:entity-name
- **Personas hit:** n/a
- **Observed:**
  - Name appears as "Nimbus Notes", "Nimbus" ("Nimbus remembers everything") and "Nimbus Notes Ltd (fictional)" in the footer.
  - `/about.html` and `/privacy.html` titles are only "Nimbus Notes" (12 chars); no `og:site_name` anywhere.
  - Legal entity, founder, city, company number sit in prose only, with no `sameAs` to any external profile.
- **Evidence:** `crawl/pages/4-about.json` · `crawl/pages/5-privacy.json` · `crawl/html/1-index.html`
  > "© 2026 Nimbus Notes Ltd (fictional)"
- **Repro:**
  1. Compare `title` across `crawl/pages/*.json`.
  2. Search `crawl/html/1-index.html` for "Nimbus remembers".
- **Fix:** Use one product name, tie it to "Nimbus Notes Ltd" in `Organization` schema, set `og:site_name`, and give about/privacy descriptive titles.

### e49d6dbd783c — Testimonials are unattributed, so no claim can be credited to a named source
- **Severity:** P3
- **So what:** Quotes credited to nobody cannot be attributed by an engine, so they are not safe to cite.
- **Framework tags:** attribution, answer-blocks
- **Flow:** crawl:page
- **Locator:** /
- **Personas hit:** n/a
- **Observed:**
  - 3 `blockquote`s under "Loved by teams"; sources are "a happy customer", "a user", "anonymous".
  - No `Review` or `Rating` schema accompanies them.
- **Evidence:** `crawl/html/1-index.html`
  > "10/10 would recommend." — anonymous
- **Repro:**
  1. Read the `#proof` section in `crawl/html/1-index.html`.
- **Fix:** Attribute each quote to a named person and company, or remove the section from the page.

### 8e4d8f38d4d6 — No llms.txt at the site root
- **Severity:** P3
- **So what:** Agents get no short, curated description of the site; the convention is emerging and support is uneven.
- **Framework tags:** llms-txt
- **Flow:** crawl:site
- **Locator:** /llms.txt
- **Personas hit:** n/a
- **Observed:**
  - `llms_txt.present: false`, status 404.
- **Evidence:** `crawl/site.json`
- **Repro:**
  1. Request `/llms.txt`; it returns 404.
- **Fix:** Publish `/llms.txt` with a two-line description of Nimbus Notes and links to `/about.html` and `/pricing.html`.

---

## Dropped for want of evidence
- None.

## For other lenses
- `/features.html` is linked in every nav and returns 404 — seo, technical.
- Sitemap declared at `example-nimbus-notes.test` returns 404; canonicals absent on all 5 pages — seo.
- Pricing page has two `h1`s; the privacy page has no `h1` — seo.
- Demo form asks for phone number and company size before any price — conversion.

## Coverage gaps
- `/app/login.html` not crawled (robots.txt disallow); 2 off-domain assets not crawled.
- No live answer-engine queries; whether the site is cited today is out of scope for v1.

## Appendices
- A. Persona debriefs — not used by this lens
- B. Session timelines — not used by this lens
- C. Screenshot index — not used by this lens
