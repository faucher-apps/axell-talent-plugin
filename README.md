# AXELL Talent

Skills-first talent development tools from [AXELL Talent](https://axell.app), for any skills-based or knowledge-based company, in any professional field: consulting, accounting, law, IT, healthcare, architecture and engineering, and more. Free to use, and no AXELL Talent account needed.

Most firms run their work with rigor and grow their people on instinct. These tools bring the same structure to development: clear roles, observable skill levels, and evidence instead of impressions.

## What you can do

| Ask Claude something like | What you get |
|---|---|
| "Turn these five job descriptions into a skills-based ladder." or "Build a career ladder for our consulting team, Analyst to Partner." | Roles in order, a skills matrix with the level each role requires, full level descriptions for the key skills, readiness signals, and notes for leadership. |
| "Write the four levels for client communication." | Observable Aware, Functional, Responsible and Accountable descriptions for one skill, or improvements to the ones you have. |
| "Here's my team's skills spreadsheet. Where are our gaps before promotion season?" | The team picture: how many people meet their next role, the skills holding people back, and where key skills like quality review rest on too few people. |
| "Prep my 1:1 with a Senior Analyst who wants to be a Manager." | A one-page plan: the two or three gaps that matter, what to say, and development moves for the next 90 days. |
| "Check this review before I send it." | Findings ranked Must fix, Should fix and Worth a look, with suggested rewrites, and whether each rating is backed by evidence. |

The tools work together: build a ladder, run your team against it, then prep the conversations it points to.

## The four levels

Every tool uses AXELL Talent's proficiency scale. A level is defined by what the person owns, not how long they have been doing it.

- **Aware:** knows what this is and can follow direction on it.
- **Functional:** handles straightforward work on their own; it still gets checked.
- **Responsible:** owns the work, reviews it, and guides others on it.
- **Accountable:** answers for results the whole team produces; decides, mentors and sets the standard.

## Principles

- **Supervisors decide.** The tools organize evidence and suggest wording. They never assign ratings or make promotion, pay or performance decisions.
- **No AI grades your people.** The team gap analysis is plain arithmetic on the ratings you provide, and it reports team totals only: it never rates, ranks or names an individual. Person-by-person readiness, with each supervisor deciding, is done in the [AXELL Talent app](https://axell.app).
- **Speaks your field.** The tools write in your company's own roles and vocabulary, and treat licenses and certifications as role requirements, never as skill levels. Some fields get built-in starting ladders and licensure guidance, such as architecture and engineering.

## What this plugin sends, and where

This plugin includes four skills and one connection to AXELL Talent's server. Every request Claude makes through it goes to:

`https://rtohmtetumwgbwxernpx.supabase.co/functions/v1/axell-ae-tools`

- **What is sent:** only what the tool needs for your request. For a ladder, the field or department, role titles and any material you paste, such as job descriptions. For a team analysis, roles and skill ratings, with names replaced by initials or placeholders before anything leaves your conversation. For a growth conversation, the roles and what you describe, without the person's name. For a review check, the draft with names replaced by placeholders.
- **How it is processed:** the team gap analysis is computed on AXELL Talent's server with no AI. The other four tools send your request to an AI model (Google Gemini) through the Lovable AI Gateway to write the result. The providers use it only to return the response.
- **What is kept:** nothing you send is stored or logged. The server keeps usage counts (which tool ran, and a hashed network address for rate limits) and AI token usage for billing.
- **Limits:** the tools are free, with hourly and daily limits to keep them that way.

Details are in AXELL Talent's [privacy policy](https://axell.app/privacy-policy/), section 3.3.

License, certification and continuing education details are general guidance. Always confirm current requirements with your state board or certifying body. Nothing here is legal or HR advice.

## About AXELL Talent

AXELL Talent is a skills-first development engine for skills-based and knowledge-based companies. It maps your real roles and skills from entry level to leadership, gathers skill-specific feedback from the people each person actually works with, connects every validated gap to targeted development, and shows team readiness over time. Supervisors validate every skill; AI gathers the evidence.

Learn more at [axell.app](https://axell.app).

---

Occupation codes referenced by these tools come from the O\*NET database by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA), used under CC BY 4.0. O\*NET is a trademark of USDOL/ETA. AXELL Talent has adapted and extended this information; USDOL/ETA has not approved, endorsed or tested these modifications.
