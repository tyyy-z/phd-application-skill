---
name: phd-application
description: Use when the user wants to find, shortlist, or compare PhD programs, research labs or professors for graduate school applications, or tailor a CV, personal statement (PS/SoP), or cover letter to specific programs — e.g. they give a research direction, a target region (USA/Europe/UK/Asia), or a school range like "US top 30".
---

# PhD Application Assistant

Two-phase workflow: **Phase 1** researches programs and produces an HTML report; the user then picks programs from it; **Phase 2** tailors application materials only for the picked programs. Never generate materials for programs the user has not selected — if the user says "generate for all", confirm once before proceeding.

All web research runs in **English** (search queries, source reading), and all generated materials (report, CV, PS, cover letter) are in **English** — regardless of what language the user speaks. Converse with the user in their language.

## Step 0 — Load the profile (always first)

Read `~/.claude/phd-profile/`:

| File | Content |
|---|---|
| `background.md` | Structured background — the single source of truth for fit analysis and materials |
| `cv/` | User's existing CV (.docx/.pdf) — content source AND layout template |
| `ps/` | Existing PS/SoP drafts (optional) |
| `preferences.md` | Format/language preferences (optional) |

- Profile exists → read it, confirm nothing major changed, proceed. Do NOT re-interview.
- Profile missing or `background.md` absent → run the interview in [references/profile-interview.md](references/profile-interview.md) before anything else. Never proceed on a guessed or partial background, and never fabricate experience the user didn't state.

## Phase 1 — Program research → HTML report

Triggered when the user gives some combination of: research direction, region, school range.

1. **Pin down the three inputs.** If the school range is a ranking phrase ("top 30"), ask once which ranking to use (overall US News/QS vs. subject ranking) unless the user already said. If the research direction is broad, ask one narrowing question; otherwise don't interrogate — the profile already answers most background questions.
2. **Research in English** with web search/fetch: enumerate candidate schools in range → find matching PhD programs, labs, and professors (programs may live in several departments — check MSE/CS/ECE/Physics/etc. as the direction demands) → verify program page, admissions page, deadline, funding from official sources.
3. **Filter and rank.** Score fit against `background.md`. Include **at most 20 programs per batch**, ordered strongest match → ok match. A program with no meaningful match to the user's direction/background is dropped entirely — it never fills a slot, and a batch may legitimately contain fewer than 20. Do not pad with weak matches; say how many real matches were found.
4. **Write the report** exactly per [references/report-template.md](references/report-template.md) to `applications/program-report-YYYY-MM-DD.html` (relative to the working directory). Anything unverifiable is labeled `Unverified` in place — never silently dropped, never guessed.
5. **Stop.** Present the report and ask the user which programs to prepare materials for.

## Phase 2 — Tailored materials (per selected program)

Triggered when the user names programs (from the report, or directly — if a named program was never researched, research just that program first, then proceed).

For each selected program, follow [references/materials-guide.md](references/materials-guide.md) and produce in `applications/<School>/`:

- `CV.docx` — user's own CV reordered/emphasized for this program; layout copied from their CV template if one exists in the profile
- `PS.docx` — tailored to this school's prompt/length rules, naming specific professors/labs and concrete research connections
- `CoverLetter.docx` — addressed to the target professor or admissions committee

## Quick reference

| Rule | Value |
|---|---|
| Profile location | `~/.claude/phd-profile/` |
| Batch size | ≤ 20 programs, ranked high → ok, non-matches dropped |
| Report output | `applications/program-report-YYYY-MM-DD.html` |
| Materials output | `applications/<School>/CV.docx, PS.docx, CoverLetter.docx` |
| Materials format | .docx (use the docx skill); user's template layout wins if present |
| Research/materials language | English always |
| Unverifiable info | Label `Unverified`, keep the item |
| Phase 2 trigger | Only after the user names programs |

## Common mistakes

- **Re-interviewing a returning user.** The profile exists so you don't have to ask; read it.
- **Storing background in the project directory.** It goes in `~/.claude/phd-profile/` so every future session and every project can reuse it.
- **Inventing a tiering scheme** (strong/medium/watch-list) instead of the single ranked list the report defines.
- **Filling the batch to 20** with weak matches. Fewer honest entries beat a padded list.
- **Fabricating specifics** — paper titles, "currently recruiting" claims, funding numbers. No source = say "not found publicly".
- **Generating materials for every program in the report** without the user picking first.
