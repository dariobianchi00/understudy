# Nimbus Notes — trust — Run 2026-09-08 (fixture01)

Both personas left without trusting Nimbus Notes: the About page convinced them it is a real company, then a hidden price and a cookie bar the network log contradicts took that back.

## Top 3
1. **[P0] Cookie bar says "no tracking cookies" while a third-party tracker loads and posts a user ID** — the first trust claim on the site is contradicted on page load (evaluator, sceptic)
2. **[P1] Privacy page names no partners and contradicts the cookie bar, so the sceptic left** — she came to check data handling and left over it (sceptic)
3. **[P1] Pricing page shows no price on any plan, so the evaluator could not answer "what does it cost?"** — he gave up and would look for an alternative (evaluator)

## Score
- **Score:** 3/10 — both visitors believed the company exists, but neither would trust it with money or data: no price, contradictory privacy claims

## Limits on this read
- **Personas:** evaluator (desktop), sceptic (iPhone 13) — ⚠ INFERRED (generic); findings rest on invented personas
- **Not reached:** sceptic never opened /pricing.html or the testimonials; demo-form screenshot is blank
- **Excluded:** none in manifest · auth wall always
- **Models:** traversal `fixture-hand-authored` · scoring `opus`

## The four questions
| Question | Answered? | How long | What they concluded |
|---|---|---|---|
| Is this real? | partly | 03:50 (evaluator) · 01:30 (sceptic) | Company is real (About page); product never seen, testimonials disbelieved |
| What does it cost? | ✗ | 02:30 (evaluator gave up) · not asked (sceptic) | "Contact sales" on every plan; "Money, no" |
| Who is behind it? | ✓ | 03:50 (evaluator) · 01:30 (sceptic) | Priya Raman, Bristol, company number 14482201 — "a real company" |
| What happens to my data? | ✗ | 05:20 (evaluator) · 02:40 (sceptic left) | Frankfurt storage found on About, but partners unnamed and cookie claims contradict |

## Objections raised
| Objection | Site's answer | Verdict |
|---|---|---|
| "Nobody has a name. I don't believe these." | Quotes from "a happy customer", "a user", "anonymous" | ignored |
| "Every one says 'Contact sales'. No numbers anywhere." | "Pricing depends on your workspace type and sync topology." | made worse |
| "I haven't seen the product and they want my phone number." | Phone field marked required | ignored |
| "Which partners? It doesn't say." | "We may share information with partners and service providers" | ignored |
| "The cookie bar said no tracking. This page says they use cookies and share with partners. Which is it?" | Banner "We use no tracking cookies"; network shows tracker POST | made worse |
| "Where is my data stored?" (sceptic) | "In the EU (Frankfurt) by default." — About FAQ only | answered |
| "I want to see it 'remember' something." | "See it in action" does nothing | ignored |

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| evaluator | not reached (price never found) | not reached | Fail | Partial |
| sceptic | not reached (left at 02:50) | not reached | Fail | Fail |

- Q5 outcome: evaluator "Money, no … Data, unsure" · sceptic "The privacy page took it back"
- Trust up: 2 events each (both About page) · trust down: 4 (evaluator), 3 (sceptic)

## Severity flips
- Privacy page vagueness: **P1 for the sceptic** (made her leave) · **P2 for the evaluator** (dented data trust; price drove his exit)
- Missing price: P1 for the evaluator; sceptic never looked, so no flip could be observed

## Next action
Make the cookie bar match the tracker, name third parties on /privacy.html, and put a number on /pricing.html.
