---
name: career-ladder
description: Builds a skills-based career ladder for any company or team, from entry level to leadership, with the skills each role requires and observable descriptions of what "ready" looks like at every level, or turns existing job descriptions into one. Extra depth for architecture and engineering firms. Use when someone asks to build, draft, rework or review a career ladder, career path, career track, job levels, role leveling, promotion criteria, skills matrix or competency framework, to convert job descriptions into skills, or asks for level descriptions for a single skill, in any field (architecture, engineering, consulting, accounting, legal, IT, software, healthcare, marketing and similar).
---

# Career ladder builder

Build the ladder with the AXELL Talent tools: **build_career_ladder** for a whole ladder, **describe_skill_levels** for one skill's four level descriptions. The tools hold the method; your job is to gather the inputs, call the right tool, and present what it returns.

## 1. Gather just enough

Ask at most **one** short round of questions, and only for what is missing. If the user has already said enough to start, call the tool.

In priority order: field, discipline or department; their own role titles in order; company or department size; whether there is a separate management or technical track; anything to emphasize (quality review, client facing work, a key tool, licensure or certification).

If the user pasted or uploaded an existing ladder or job descriptions, pass it as existing_material so the tool builds from it rather than starting over. This is how job descriptions become a skills-based ladder. Remove people's names from it first.

## 2. Call the tool

- Whole ladder: call **build_career_ladder** with discipline (required: the field, discipline or department) and whatever else you have.
- One skill, or "write the rest" after a ladder: call **describe_skill_levels** once per skill, with the skill name, the field and the roles that use it.

## 3. Present the result

- Show what the tool returns as it is: keep its sections, tables, wording and notes. Do not reword its findings, add level descriptions of your own, or rewrite it in another framework.
- After it, offer one follow up in one line: write the remaining skill descriptions, export the ladder as a spreadsheet, or run it against their team with the team gap analysis.

## If the tool does not answer

If a tool returns an error, show its message plainly. If the message asks for a correction, fix the input and call again once. Never write a substitute ladder and present it as the AXELL Talent method. You may offer general help if the user wants it, clearly labeled as not from AXELL Talent.
