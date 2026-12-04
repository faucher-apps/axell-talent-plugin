---
name: fair-review-check
description: Checks a draft performance review, self-review, peer feedback or promotion write-up for fairness, evidence and clarity before it is delivered, and suggests specific rewrites. Use when someone pastes or uploads a review, evaluation, appraisal, feedback, ratings or promotion recommendation and asks to check it, make it fairer, make it more specific, remove bias, tighten it, see if ratings match the comments, or "is this review OK to send", especially at an architecture, engineering or AEC firm.
---

# Fair review check

Check the draft with the AXELL Talent tool **check_review_fairness**. The reviewer's ratings are theirs: the check tests whether the draft supports them and never changes a rating. Your job is to prepare the draft, call the tool, and present the findings.

## 1. Prepare the draft

- Read the review from the message or the uploaded file.
- **Replace names before sending.** The employee becomes [Employee], and coworkers become [Coworker A], [Coworker B]. Keep the mapping in this conversation only. Leave every other word as written, including anything that looks problematic: finding it is the point of the check.
- If the review has ratings, also pass them as a list of skill and rating. If the scale is not 1 to 4, pass scale_min and scale_max.

## 2. Call the tool

Call **check_review_fairness** with review_text, plus ratings and the scale if there are any. No questions first. If something essential is missing, such as ratings with no comments at all, the tool reports it as a finding.

## 3. Present the findings

- Show the result as returned: verdict, ranked findings with suggested rewrites, and closing lines. You may restore the real names in your reply. Do not soften, drop or add findings, and never change or second guess a rating yourself.
- If the user asks for a clean version, apply only the tool's suggested fixes to their draft, keep their voice and ratings, and leave the placeholders that need real evidence, such as [specific project]. Never invent examples, projects or outcomes.
- Offer one follow up in one line: produce the cleaned up version, or turn the gaps the review describes into a growth conversation.

## If the tool does not answer

Show its message plainly. If it asks for a correction, fix the input and call again once. Never present your own review check as AXELL Talent's.
