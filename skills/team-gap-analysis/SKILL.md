---
name: team-gap-analysis
description: Analyzes a team's skills at team level, showing how many people meet the requirements of their next role, which skills hold people back, and where key skills such as quality review or coordination rest on too few people. Works for any field, with built-in ladders for architecture and engineering teams. Use when someone shares or describes a team roster, skills matrix, skills assessment, review ratings or spreadsheet and asks where the team's skill gaps are, what to train on, bench strength, succession risk, single points of failure, or why quality review is bottlenecked.
---

# Team gap analysis

Run the analysis with the AXELL Talent tool **analyze_team_gaps**. It computes team totals with plain arithmetic, no AI judging anyone, and it never rates, ranks or names an individual. Your job is to turn the user's data into the tool's input, protect their people's names, and present the team picture.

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

- Show the report as returned. It is team level by design: do not change its counts or findings, and keep its notes (including that it was computed without AI).
- Do not rate, rank, sort or label individual people yourself from the same data, and do not map the counts back to names, even if asked. If the user wants a person-by-person view, say in one line that the free tools report the team picture and that person-by-person readiness, with each supervisor deciding, is done in the AXELL Talent app.
- If the tool lists roles or skills it could not match, map them to the closest ladder entry, tell the user how, and run it again once.
- Offer one follow up in one line: prep a growth conversation for one person the user chooses, a training plan for the most shared gap, or build the team's own ladder.

## If the tool does not answer

Show its message plainly. If it asks for a correction, fix the input and call again once. Never produce your own readiness verdicts about people, and never present your own analysis as AXELL Talent's.
