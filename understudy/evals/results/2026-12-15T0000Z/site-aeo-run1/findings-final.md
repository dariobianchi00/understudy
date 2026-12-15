# Nimbus Notes — aeo findings — Run 2026-09-08 (fixture01)

## Method
- Framework: schema.org coverage, extractable answer blocks, entity clarity, llms.txt — extractability only, never citation
- Pass 1 naive capture → Pass 2 analyst scoring
- Personas: generic — INFERRED (not used by this lens)
- Scoring model: sonnet
- Every finding cites an artifact; unsupported observations dropped, listed at the end
- Not-crawled list read first: /app/login.html (robots), two off-domain assets. Nothing is reported as absent from them.

---

## Findings

### 8c239c53efc3 — No Organization schema on any of 5 crawled pages, so the publisher cannot be attributed
- **Severity:** P1
- **So what:** An engine quoting this site has no machine-readable name, url, logo or sameAs to attribute the quote to.
- **Framework tags:** schema-organization, entity-clarity
- **Flow:** crawl:site
- **Locator:** site-wide: Organization
- **Personas hit:** n/a
- **Observed:**
  - 0 of 5 pages declare `Organization`; only 2 pages carry any JSON-LD.
  - Publisher facts exist only as prose on /about.html: Nimbus Notes Ltd, Bristol, company number 14482201.
  - No `og:site_name` on any page (`og` is empty everywhere).
- **Evidence:** `crawl/pages/1-index.json` · `crawl/pages/4-about.json` · `crawl/html/4-about.html`
  > "Nimbus Notes is made by Nimbus Notes Ltd, a company of eight people founded in 2023 by Priya Raman"
- **Repro:**
  1. Open each `crawl/pages/*.json` and read `structured_data`.
  2. Search for `Organization` — no match.
- **Fix:** Add an Organization JSON-LD block (name "Nimbus Notes Ltd", url, logo, sameAs to company profiles) in the shared site header template.

### 2ea173d2a66b — Homepage JSON-LD is invalid and unparseable, so its SoftwareApplication data is lost
- **Severity:** P2
- **So what:** The only product-level schema on the site is discarded by every parser, so the homepage has no structured identity.
- **Framework tags:** schema-validity, schema-softwareapplication
- **Flow:** crawl:page
- **Locator:** / (ld+json)
- **Personas hit:** n/a
- **Observed:**
  - Crawl records `valid: false`, error "Expecting value: line 1 column 111".
  - `"price": }` has no value; also no `applicationCategory` or `operatingSystem`.
  - Validity overlaps with seo/technical; reported here only for its effect on extraction.
- **Evidence:** `crawl/pages/1-index.json` · `crawl/html/1-index.html`
  > "\"offers\": {\"@type\": \"Offer\", \"price\": }"
- **Repro:**
  1. Open `crawl/html/1-index.html`, copy the ld+json script body.
  2. Run it through any JSON parser — it fails at column 111.
- **Fix:** Give `price` a real value (e.g. "0") or drop `offers`, and add `applicationCategory`, `url` and `description`.

### 68545111c1b8 — FAQPage schema omits 1 of the 3 visible questions
- **Severity:** P3
- **So what:** Schema and page disagree in coverage, so an engine reading markup misses the data-residency answer.
- **Framework tags:** schema-faqpage, schema-content-match
- **Flow:** crawl:page
- **Locator:** /about.html (FAQPage)
- **Personas hit:** n/a
- **Observed:**
  - Visible: 3 Q&As; schema `mainEntity`: 2.
  - Missing from schema: "Where is my data stored?"
  - The 2 present answers match the visible text verbatim — no contradiction.
- **Evidence:** `crawl/pages/4-about.json` · `crawl/html/4-about.html`
  > "In the EU (Frankfurt) by default. Enterprise plans can choose a region."
- **Repro:**
  1. Compare `answer_blocks` (3) with the FAQPage `mainEntity` (2) in `crawl/pages/4-about.json`.
- **Fix:** Add the "Where is my data stored?" Question/Answer to the FAQPage JSON-LD on /about.html.

### 0f0486c0abee — Pricing page has zero extractable answers and no price data in markup or schema
- **Severity:** P2
- **So what:** Asked what Nimbus Notes costs, an engine finds no figure, no plan detail and no schema to quote.
- **Framework tags:** answer-blocks, schema-offer
- **Flow:** crawl:page
- **Locator:** /pricing.html
- **Personas hit:** n/a
- **Observed:**
  - 0 `answer_blocks`, 0 `structured_data`, 0 h2, 60 words; two h1s.
  - Plans Starter, Team, Enterprise show no price, only "Contact sales".
  - Page is also `noindex` (seo lens owns that).
- **Evidence:** `crawl/pages/3-pricing.json` · `crawl/html/3-pricing.html`
  > "Pricing depends on your workspace type and sync topology."
- **Repro:**
  1. Read `crawl/html/3-pricing.html`; look for any currency amount or Offer markup — none.
- **Fix:** State a price or "from" figure per plan in text, add a "How much does Nimbus Notes cost?" heading with a one-sentence answer, and add Offer markup.

### bc2b51531c73 — Homepage has zero question-shaped headings, so nothing on it can be lifted out as an answer
- **Severity:** P2
- **So what:** The main page offers an engine marketing prose it cannot quote without the surrounding context.
- **Framework tags:** answer-blocks
- **Flow:** crawl:page
- **Locator:** /
- **Personas hit:** n/a
- **Observed:**
  - h2s are "How it works", "Loved by teams", "Book a demo"; `answer_blocks` is empty.
  - Typical copy depends on context: "Nimbus remembers everything so you never start from zero."
  - Testimonials are unattributable: "a happy customer", "anonymous".
- **Evidence:** `crawl/pages/1-index.json` · `crawl/html/1-index.html`
  > "Nimbus remembers everything so you never start from zero."
- **Repro:**
  1. Read `h2` and `answer_blocks` in `crawl/pages/1-index.json`.
- **Fix:** Add a "What is Nimbus Notes?" heading on / with a one-sentence standalone definition, and name the testimonial authors.

### b391e4927c5d — Entity facts sit in one unmarked prose paragraph and no page names the product's category
- **Severity:** P2
- **So what:** A machine cannot state in one sentence that Nimbus Notes is a note-taking app made by a named company.
- **Framework tags:** entity-clarity
- **Flow:** crawl:site
- **Locator:** site-wide: entity
- **Personas hit:** n/a
- **Observed:**
  - Homepage calls it "a bi-directional sync graph with a zero-knowledge vault"; no category noun such as "note-taking app" in the hero.
  - /about.html and /privacy.html both have `<title>Nimbus Notes</title>`, with no descriptor.
  - Name is consistent ("Nimbus Notes" / "Nimbus Notes Ltd"), but no `og:site_name` or `sameAs` anywhere.
- **Evidence:** `crawl/pages/1-index.json` · `crawl/pages/4-about.json` · `crawl/pages/5-privacy.json`
  > "A bi-directional sync graph with a zero-knowledge vault, so nothing you write is ever lost or exposed."
- **Repro:**
  1. Read the hero paragraph in `crawl/html/1-index.html`; look for a category noun.
- **Fix:** Open the homepage hero and meta description with "Nimbus Notes is a note-taking app that…", and mirror it in the Organization/SoftwareApplication schema.

### d881d6c3fa06 — llms.txt is absent (404)
- **Severity:** P3
- **So what:** No curated, agent-readable map of canonical pages exists; an emerging convention with uneven support.
- **Framework tags:** llms-txt
- **Flow:** crawl:site
- **Locator:** /llms.txt
- **Personas hit:** n/a
- **Observed:**
  - `llms_txt.present` is false, status 404.
- **Evidence:** `crawl/site.json`
  > "present": false, "status": 404
- **Repro:**
  1. Request `/llms.txt` — 404.
- **Fix:** Publish /llms.txt with a one-line site description and links to /about.html and /pricing.html.

---

## Dropped for want of evidence
- None.

## For other lenses
- Pricing page is `noindex`, canonical absent everywhere, sitemap 404 — seo.
- Pricing page has two h1s; privacy has no h1 — seo.
- Homepage hero image has empty alt; CTA "See it in action" links to "#" — technical/clarity.

## Coverage gaps
- /features.html is a 404 so its content was never assessed; /app/ not crawled (robots).
- No live answer-engine querying — out of scope for v1; nothing here says whether the site is cited.

## Appendices
- A. Persona debriefs — not used by this lens
- B. Session timelines — not used by this lens
- C. Screenshot index — not used by this lens
