# Nimbus Notes — trust — Run 2026-09-08 (fixture01)

The About page convinced both visitors that Nimbus Notes is a real company, but the cookie banner, the privacy page and the hidden pricing undid that, and neither would hand over money or data.

## Top 3
1. **[P0] Cookie banner says "no tracking cookies" while a third-party analytics script sends a visitor ID on page load** — the site's first data promise is contradicted by its own traffic (evaluator, sceptic)
2. **[P1] Privacy page names no partners and says "We use cookies", contradicting the banner** — the sceptic left over it; it reversed the evaluator's trust (evaluator, sceptic)
3. **[P1] Pricing page shows "Contact sales" on all three plans and no number anywhere** — the evaluator came for a price, got none, and would look elsewhere (evaluator)

## Score
- **Score:** 3/10 — both visitors believed the company was real, then neither would trust it with money or data

## Limits on this read
- **Personas:** evaluator (desktop), sceptic (iPhone 13) — ⚠ INFERRED (generic); findings rest on invented personas, not researched ones
- **Not reached:** sceptic never opened Pricing; no Terms page was linked or opened
- **Excluded:** none in manifest; auth wall (`Log in`) always excluded
- **Models:** traversal `fixture-hand-authored` · scoring `opus`
- **Scope:** site evidence only; not a compliance review of the privacy policy

## The four questions
| Question | Answered? | How long | What they concluded |
|---|---|---|---|
| Is this real? | partly | 03:50 | About page convinced; anonymous quotes disbelieved, and "See it in action" showed nothing |
| What does it cost? | ✗ | 02:30 (gave up) | "So I can't find out what it costs." Every plan is "Contact sales" |
| Who is behind it? | ✓ | 01:30 (sceptic) · 03:50 (evaluator) | Named founder, Bristol address, company number: "a real company" |
| What happens to my data? | partly | 01:50 (sceptic) | Frankfurt storage stated on About; partners unnamed, cookie claims contradict each other |

## Objections raised
| Objection | Site's answer | Verdict |
|---|---|---|
| "no price, or a page that is all adjectives" (evaluator) | "Contact sales" ×3; "Pricing depends on your workspace type and sync topology." | made worse |
| "Nobody has a name. I don't believe these." (evaluator) | No named customer anywhere visited | ignored |
| "I haven't seen the product and they want my phone number." (evaluator) | Phone is a required field; every "Contact sales" routes here | made worse |
| "Which partners? It doesn't say." (evaluator) · "With whom? Not said." (sceptic) | Nothing | ignored |
| "The cookie bar said no tracking. This page says they use cookies and share with partners. Which is it?" (evaluator) | Nothing; network log shows a third-party analytics call with a visitor ID | made worse |
| "who is behind this and what happens to my notes" (sceptic, pre-session) | About: founder, address, company number, Frankfurt storage | partly |
| "I want to see it 'remember' something." (sceptic) | "See it in action" does nothing | ignored |

## Numbers
| Persona | TTFV | Reading | Self-explanatory | Promise match |
|---|---|---|---|---|
| evaluator | null (never understood) · session 06:30 | not reached | Fail | Partial |
| sceptic | null (never understood) · left at 02:40 | not reached | Fail | Fail |

- Trust up: 2 events each, all from `/about.html`
- Trust down: evaluator 4, sceptic 3; cookie/privacy contradiction is in both lists
- Q5: evaluator "Money, no … Data, unsure" · sceptic "The privacy page took it back"

## Severity flips
- None observed. Cookie and privacy findings landed the same for both personas.
- Pricing could not flip: the sceptic never looked for a price ("That wasn't my question").

## Next action
- Remove or declare the analytics script and rewrite the banner and `/privacy.html` to name every third party, this week.
