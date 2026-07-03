# 🎓 phd-application — a Claude Code skill

**Tell Claude your research direction, a target region, and a school range. Get back a ranked, link-rich HTML report of matching PhD programs — then tailored CV, personal statement, and cover letters for the ones you pick.**

A two-phase graduate-application assistant for [Claude Code](https://claude.com/claude-code). It researches programs in English from official sources, scores each one against *your* background, and drops non-matches instead of padding a list. Works for anyone — your personal data lives in a local profile folder, never in the skill.

---

## Preview

Phase 1 produces a self-contained, offline, shareable HTML report. Each program is a ranked card with a program intro, what the labs are actually working on, an explicit fit analysis against your background, all the relevant links, and honest `Unverified` flags for anything that needs re-checking.

![Sample report output](assets/preview.png)

> *Sample output with a fictional applicant and placeholder institutions. Your real report is built from your own profile.*

---

## What it does

| Phase | You do | The skill does |
|---|---|---|
| **Setup (once)** | Drop in your CV / PS (any format) or answer a short interview | Builds a reusable profile at `~/.claude/phd-profile/` |
| **Phase 1 — Research** | Give a direction, region, and school range | Researches programs, scores fit vs. your background, and writes a ranked HTML report (≤ 20 programs, strongest → ok match, non-matches dropped) |
| **Phase 2 — Materials** | Name the programs you want to apply to | Tailors `CV.docx`, `PS.docx`, `CoverLetter.docx` per program — reusing your own template layout, never fabricating facts |

## Install

Copy the `phd-application/` folder into your Claude Code skills directory:

```
~/.claude/skills/phd-application/
```

Then start a new Claude Code session. Ask something like *"help me find PhD programs"* and the skill triggers, or invoke it directly.

## How to use

1. **First run** — the skill notices you have no profile and offers to build one. Share your CV/PS (it reads PDF/DOCX) or answer a few questions. This creates `~/.claude/phd-profile/` and is a one-time step.
2. **Phase 1** — say your three inputs, e.g. *"AI4Science for materials, USA + Europe, US top 30"*. You get `applications/program-report-YYYY-MM-DD.html`.
3. **Pick** — open the report, choose the programs worth applying to.
4. **Phase 2** — *"prepare materials for MIT and ETH"*. You get a folder of tailored `.docx` files per school.

## The profile folder

Everything personal lives here — the skill itself is generic and publishable:

```
~/.claude/phd-profile/
├── background.md      # structured background — drives fit analysis & materials
├── preferences.md     # format/language preferences (optional)
├── cv/                # your CV (source of content AND layout template)
├── ps/                # personal-statement drafts (optional)
└── cover-letters/     # cover-letter templates / references (optional)
```

## Design principles

- **English research, English materials** — regardless of your conversation language.
- **Fit over prestige** — ranking reflects match to your profile, not raw rankings.
- **Honesty** — unverifiable info is labeled `Unverified`, never invented; weak matches are dropped, not padded to hit a number.
- **Your data stays local** — nothing personal is baked into the skill.

## Layout

```
phd-application/
├── SKILL.md                        # main workflow
├── README.md
├── assets/
│   ├── preview.png                 # README preview
│   └── sample-report.html          # sanitized example output
└── references/
    ├── profile-interview.md        # first-run background collection
    ├── report-template.md          # HTML report spec
    └── materials-guide.md          # CV/PS/cover-letter tailoring rules
```

## License

MIT — see [LICENSE](LICENSE). Contributions welcome.
