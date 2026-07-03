# HTML Report Spec — Phase 1 output

One self-contained HTML file: inline CSS in a `<style>` block, no external resources (no CDN fonts/JS), opens offline, printable, shareable. Save to `applications/program-report-YYYY-MM-DD.html`. Everything in English.

## Page structure (in order)

1. **Header** — title ("PhD Program Report — <direction>"), generation date, the three inputs (direction / region / school range + which ranking was used), applicant name.
2. **Summary strip** — how many programs were evaluated vs. included (e.g. "27 schools screened → 14 programs matched"), one sentence on the strongest cluster of matches.
3. **Table of contents** — anchor links to every program card, in rank order, each with its fit score.
4. **Program cards** — one per program, in rank order (strongest → ok). Max 20. No tier groupings.
5. **Verification checklist** — a list of every item marked `Unverified` in the cards, so the user can re-check them before applying. Omit the section only if nothing was unverified.

## Program card — required fields

Every card contains all of these, in this order. A field with no reliable source says `Not found publicly` or carries an `Unverified` tag — it is never invented and never silently omitted.

| Field | Content |
|---|---|
| Rank + fit score | `#3 · ★★★★☆` plus a one-line reason for the score |
| School / department / program name | Official program title; note the degree-granting department |
| Program intro | 1–2 short paragraphs: structure, degree path, what makes it distinct |
| Research focus | What the relevant labs are actually doing now — concrete topics, not slogans; 2–4 key labs/professors with their current themes |
| Fit analysis | Explicit mapping: which parts of the applicant's background connect to which labs/topics, citing real profile items |
| Links | Program page, admissions page, each named lab page, each named professor page — all as `<a>` tags |
| Logistics | Application deadline, degree/test requirements, funding overview |

## Style

- Clean academic look: system font stack, generous whitespace, one accent color, cards separated by borders or subtle background — readable when printed in grayscale.
- Fit score rendered as stars (★★★★☆) plus rank number; the ordering of cards IS the ranking.
- `Unverified` renders as a small visually distinct badge next to the specific claim it applies to (not a whole-card banner).
- Dead official link → link the department's top page instead and mark `Unverified`.
