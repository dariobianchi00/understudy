# Nimbus Notes — trust — Run 2026-09-08 (fixture01)

Both visitors came to believe Nimbus Notes is a real company, but neither would trust it with money or data, because the price is hidden and the cookie bar's "no tracking" claim is contradicted by the privacy page and by a tracker the landing page loads.

> ⚠ **Personas are INFERRED (generic mode).** Findings rest on personas the agent invented, not researched ones.

## Top 3
1. **[P0] Cookie bar says "We use no tracking cookies" while a third-party tracker loads and posts a visitor ID** — both personas caught the contradiction; it undid the About page's trust (evaluator, sceptic)
2. **[P1] Privacy page names no partners and no cookies** — the sceptic's exact leave condition; they left at 02:40 (sceptic)
3. **[P1] Every pricing plan says "Contact sales"** — cost objective failed at 02:30; evaluator would search for an alternative (evaluator)

## Score
- **Score:** 3/10 — Both visitors believed the company exists, but neither would trust it with money or data: no price, and a "no tracking" claim the site contradicts.

## The four questions
| Question | Answered? | How long | What they concluded |
|---|---|---|---|
| Is this real? | partly | 03:50 eval · 01:30 sceptic | Company real via About; product never shown, anonymous quotes disbelieved |
| What does it cost? | ✗ | gave up 02:30 eval · not asked by sceptic | Every plan "Contact sales"; route to price demands a phone number |
| Who is behind it? | ✓ | 03:50 eval · 01:30 sceptic | Named founder, Bristol address, company number — only on About |
| What happens to my data? | partly | 05:20 eval · 01:50 sceptic | Frankfurt storage stated; partners unnamed; cookie bar contradicts privacy page |

## Objections raised
| Objection | Site's answer | Verdict |
|---|---|---|
| "no price, or a page that is all adjectives" (evaluator) | Three plans, all "Contact sales"; "Pricing depends on your workspace type and sync topology." | ignored |
| "I haven't seen the product and they want my phone number." (evaluator) | Demo form requires phone number | made worse |
| "Nobody has a name. I don't believe these." (evaluator) | "— a happy customer", "— a user", "— anonymous" | made worse |
| "Which partners? It doesn't say." (both) | "We may share information with partners and service providers" | ignored |
| "The cookie bar said no tracking. This page says they use cookies" (both) | Banner "no tracking cookies"; privacy "We use cookies"; tracker POST on landing | made worse |
| "a privacy page that is a link to a generic policy" (sceptic) | Four generic sentences, "We may update this policy at any time." | made worse |
| "who is behind this" (sceptic) | Priya Raman, Bristol, 2023, company number 14482201 | answered |
| "Where is my data stored?" (sceptic) | "In the EU (Frankfurt) by default." — on About, not Privacy | answered |
| "I want to see it 'remember' something." (sceptic) | "See it in action" does nothing | ignored |

## Q5 — would you trust them with your money or your data?
- **Evaluator:** "Money, no … Data, unsure." — About built trust; privacy/cookie contradiction "undid that"
- **Sceptic:** "The About page made them real … The privacy page took it back." — left

## Limits on this read
- **Personas:** evaluator (desktop), sceptic (iPhone 13) — ⚠ INFERRED (generic)
- **Not reached:** sceptic never opened /pricing.html; no terms page; no signup or trial
- **Excluded:** none listed in manifest; auth wall always excluded
- **Models:** traversal `fixture-hand-authored` · scoring `opus`
- **Not a compliance review:** nothing here assesses legal sufficiency of the privacy policy or banner

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| evaluator | not reached (comprehension null) | not reached | Fail | Partial |
| sceptic | not reached (comprehension null) | not reached | Fail | Fail |

- Severity count: P0 1 · P1 2 · P2 5 · P3 1

## Severity flips
- Unnamed privacy "partners": **P1 for the sceptic** (reason they left) · **P2 for the evaluator** (unsure, left over price instead).
- Hidden price: **P1 for the evaluator** · not observed for the sceptic, who never looked.

## Next action
- Make the cookie bar tell the truth about the analytics script, then name partners on /privacy.html and put a price on /pricing.html.
