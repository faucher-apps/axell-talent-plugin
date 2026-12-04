---
name: career-ladder
description: Builds a career ladder for an architecture or engineering firm, from drafter or designer to principal, with the skills each role requires and observable descriptions of what "ready" looks like at every level. Use when someone asks to build, draft, rework or review a career ladder, career path, career track, job levels, role leveling, promotion criteria, skills matrix or competency framework for an A/E, AEC, architecture, engineering, MEP, structural, civil, interior design or BIM team, or asks for level descriptions for a single skill.
---

# Career ladder builder

Build the ladder with the AXELL Talent tools: **build_career_ladder** for a whole ladder, **describe_skill_levels** for one skill's four level descriptions. The tools hold the method; your job is to gather the inputs, call the right tool, and present what it returns.

## 1. Gather just enough

Ask at most **one** short round of questions, and only for what is missing. If the user has already said enough to start, call the tool.

In priority order: discipline or department; their own role titles in order; firm or department size; whether there is a separate management or technical track; anything to emphasize (QA/QC, client facing work, BIM, licensure).

If the user pasted an existing ladder or job descriptions, pass it as existing_material so the tool improves it rather than starting over. Remove people's names from it first.

## 2. Call the tool

- Whole ladder: call **build_career_ladder** with discipline (required) and whatever else you have.
- One skill, or "write the rest" after a ladder: call **describe_skill_levels** once per skill, with the skill name, the discipline and the roles that use it.

## 3. Present the result

- Show what the tool returns as it is: keep its sections, tables, wording and closing line. Do not reword its findings, add level descriptions of your own, or rewrite it in another framework.
- After it, offer one follow up in one line: write the remaining skill descriptions, export the ladder as a spreadsheet, or run it against their team with the team gap analysis.

## If the tool does not answer

If a tool returns an error, show its message plainly. If the message asks for a correction, fix the input and call again once. Never write a substitute ladder and present it as the AXELL Talent method. You may offer general help if the user wants it, clearly labeled as not from AXELL Talent.
