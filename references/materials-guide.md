# Materials Guide — Phase 2 tailoring rules

Run per selected program. Output three .docx files (use the docx skill) into `applications/<School>/`: `CV.docx`, `PS.docx`, `CoverLetter.docx`. All content in English. Before writing, check the program's actual application requirements (prompt questions, page/word limits, "statement of purpose" vs "personal statement" distinction) from its admissions page — the report card usually has the link.

## Shared rules

- **Truth constraint:** every claim traces to `background.md` or the user's CV. Tailoring = reordering, emphasis, and framing — never new facts, inflated titles, or invented results.
- **Template precedence:** if `~/.claude/phd-profile/cv/` contains a .docx, reuse its layout (fonts, headings, margins) and edit content in place. PDF-only template → mirror its visual structure in a fresh .docx. No template → clean single-column academic layout, 10.5–11pt serif or system font, name header, no photo (US norm; follow regional norms elsewhere).
- **Specificity test:** if a paragraph would survive swapping in another university's name, it is not tailored yet. Every PS and cover letter must name real professors/labs from the report and real topics they work on.
- Draft in markdown for user review when the user wants iteration; the deliverable is always the .docx.

## CV.docx

- Same person, same facts — reordered for this program: put the most relevant experience/skills/projects first and expand their bullets; compress (don't delete) unrelated ones.
- Mirror the program's vocabulary where honest (e.g. a materials program: lead with materials-adjacent work; an ML program: lead with model-building work).
- 1–2 pages unless the target explicitly allows academic-length CVs.

## PS.docx (personal statement / statement of purpose)

- Follow the school's prompt and word limit exactly; if the school splits PS vs SoP into two documents, produce both and name the files accordingly.
- Skeleton: research motivation (concrete origin, not childhood clichés) → evidence of ability (2–3 deepest experiences with results) → why THIS program (specific professors, labs, ongoing directions, and what the applicant would bring to them) → goals after PhD.
- Name 2–3 professors max, with a substantive sentence each on the connection — not a name-drop list.

## CoverLetter.docx

- One page. Addressed to the target professor if the user is cold-emailing/contacting a PI; to the admissions committee if the program asks for a letter in the packet.
- Structure: who the applicant is (1 short para) → why this lab/program specifically (the strongest 1–2 fit points from the report card) → what they're asking for (consideration, a conversation) → availability of CV/PS attached.
- Professor letters: reference one recent piece of the lab's work concretely; get the professor's title and name spelling from their page.

## After generating

Tell the user what was emphasized/de-emphasized and why, per document, in one short list — so they can veto framing choices before submitting anywhere.
