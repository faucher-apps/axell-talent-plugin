---
name: team-gap-analysis
description: Analyzes a team's skills to show who is ready for their next role, who is stuck and on what, and where key skills such as quality review or coordination rest on too few people. Works for any field, with built-in ladders for architecture and engineering teams. Use when someone shares or describes a team roster, skills matrix, skills assessment, review ratings or spreadsheet and asks who is ready for promotion, where the skill gaps are, what to train on, succession risk, bench strength, single points of failure, or why quality review is bottlenecked.
---

# Team gap analysis

Run the analysis with the AXELL Talent tool **analyze_team_gaps**. It computes readiness with plain arithmetic, no AI judging anyone. Your job is to turn the user's data into the tool's input, protect their people's names, and present the result.

## 1. Read the data

Accept whatever the user has: a pasted table, an uploaded CSV or Excel file, or a plain description. Work out the structure yourself. If a file cannot be read or its columns cannot be matched to people, roles and skills, say in one line what you could and could not read and ask them to paste the table.

You need, per person: current role and a rating for each skill. Helpful: target role, who rated (self or supervisor), license or certification status (for example AXP in progress, EIT, CPA candidate).

## 2. Protect names before anything leaves the conversation

Replace every person's name with initials or a placeholder (P1, P2) before calling the tool, and keep the mapping in this conversation only. Never send salary, health, family, demographic or other sensitive details; leave them out entirely.

## 3. Build the input

- **Ratings** go in as 1 Aware, 2 Functional, 3 Responsible, 4 Accountable, or those names. Convert any other scale and tell the user the mapping in one line (for example 1 to 5 mapped as 1 Aware, 2 Functional, 3 and 4 Responsible, 5 Accountable). If the mapping is genuinely ambiguous, ask once. Blank stays blank: it means not yet assessed.
- **The ladder**: if the user has role requirements (or a ladder was built earlier in this conversation), send it as ladder, with roles lowest first and one requirement per role for each skill (0 for not required). Otherwise, for an architecture, engineering, design technology or interiors team, send discipline (architecture, engineering, design_technology or interiors) and the tool uses its default A/E ladder and says so. For any other field with no ladder, offer to build one first with **build_career_ladder** from their roles (and job descriptions, if they have them), then send its skills matrix as ladder.
- Use the same skill and role names in ratings as in the ladder.

## 4. Present the result

- Show the report as returned. You may put the real names back in place of the placeholders in your reply, since that happens only in this conversation. Do not change statuses, counts or findings, and keep its notes (including that it was computed without AI).
- If the tool lists roles or skills it could not match, map them to the closest ladder entry, tell the user how, and run it again once.
- Offer one follow up in one line: prep a growth conversation for the person who is closest, export the readiness table as a spreadsheet, or build the team's own ladder.

## If the tool does not answer

Show its message plainly. If it asks for a correction, fix the input and call again once. Never produce your own readiness verdicts and present them as AXELL Talent's analysis.
