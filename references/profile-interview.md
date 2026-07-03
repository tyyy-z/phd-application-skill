# Profile Interview — first-run setup

Goal: create `~/.claude/phd-profile/background.md` (plus `cv/`, `ps/` if the user has files). Run this only when the profile is missing or the user asks to rebuild it.

## Fastest path first

Ask the user to drop in what they already have before asking questions:

> "Do you have a CV, resume, or PS draft (any format)? Share the file or paste the text — I'll build your profile from it and only ask about what's missing."

If they provide a CV/PS: extract everything you can (use the pdf/docx skills to read the files), copy the originals into `~/.claude/phd-profile/cv/` and `~/.claude/phd-profile/ps/`, then ask ONLY about the gaps. If they provide nothing, interview from scratch — a few questions per message, not a giant form.

## Required fields for background.md

Interview until every section below can be filled honestly. Leave a section empty with `(none)` rather than inventing content.

```markdown
# Applicant Profile
_Last updated: YYYY-MM-DD_

## Education
Degree, school, major, GPA (if shared), graduation year — most recent first.

## Experience
Jobs, research positions, internships. For each: role, org, dates, what they
actually did, quantified results where possible.

## Skills
Technical skills, tools, languages (programming + human).

## Publications & Projects
Papers, patents, open-source, significant course/side projects. Exact titles
only if the user provided them.

## Research Interests
What they want to work on in the PhD, in their own words — plus adjacent areas
they'd accept.

## Motivation & Goals
Why a PhD, career goal after (academia/industry/startup), any long-term arc.

## Constraints
Regions, funding needs, timeline / target intake term, visa considerations,
anything that filters schools.
```

## Rules

- Convert relative dates ("two years ago") to absolute before saving.
- Read back a short summary of the drafted profile and get the user's confirmation before writing the file — this profile drives every later fit analysis and document.
- The profile belongs to the user, not the project: always `~/.claude/phd-profile/`, never the working directory.
- If `preferences.md` topics come up naturally (citation style, preferred CV layout, name format), save them there; don't interrogate for them.
