---
name: doublestack-write-ll-spotlights
description: Write or refine clean HTML or Markdown local business spotlight copy from owner details, existing drafts, Voice of Customer research files, reviews, and website copy. Ask for any missing information before drafting.
---

# Write DoubleStack Local Legends Spotlights

Use this skill when the user wants a local business description that feels personal, is grounded in customer reviews and Voice of Customer research, and is ready to paste into a website. Also use it when the user supplies an existing writeup that should be checked, lightly revised, and formatted for the final business profile instead of rewritten from scratch.

`references/original_prompt.md` preserves the Claude based source prompt. This file is the Codex compatible version and is the one to follow for behavior and output rules.
`references/Local Legends.md` provides additional context about the Local Legends community and website mission. Use it as background when shaping the spotlight angle and voice.

## Preferred workflow

1. If the user provides an existing writeup, treat that text as the primary starting point.
2. Check it against the provided facts, reviews, website copy, and Voice of Customer notes.
3. Make only the smallest changes needed to correct structure, headings, clarity, and compliance with the skill rules.
4. Return the cleaned-up spotlight in the requested format, ready to paste.

If there is no existing writeup, ask the user to provide a Voice of Customer research file first, ideally a `.md` or `.txt` document or pasted notes. Use it as the primary source of customer language, positioning insight, and review themes before drafting the spotlight.

## Intake first

Read [references/original_prompt.md](references/original_prompt.md) before drafting and treat it as the source prompt template.

Before writing, confirm the following facts from the user or from source material they already provided:

1. Business name
2. Business owner name
3. Location
4. Years in business
5. Average review rating
6. Number of reviews
7. Type of business
8. Services offered
9. Background about the owner, if available
10. At least three customer reviews
11. Website copy from the homepage and about page, if available
12. Existing writeup or draft to refine, if the user wants to start from one
13. A Voice of Customer research file or pasted research notes, ideally `.md` or `.txt`
14. Desired length, if the user wants the short version
15. Desired output format, if the user wants Markdown instead of HTML

If any required detail is missing, ask for it before drafting. Do not guess, fill gaps, or invent details. If several items are missing, ask for them in one message rather than one by one.

## Output rules

1. Default to the long form unless the user explicitly asks for a shorter version.
2. Long form should be at least 500 words.
3. Short form should be about 250 words.
4. Default to clean HTML.
5. If the user asks for Markdown, return clean Markdown instead.
6. Prefer simple `h2` and `p` tags for HTML output.
7. Use `h2` headings with SEO friendly keywords every one to two paragraphs.
8. Do not include the business address.
9. Do not include markdown fences, notes, or explanations outside the requested format.
10. Use the Local Legends community context to make the profile feel aligned with the website's purpose and audience.
11. If the user provides a draft, keep it as close as possible to the original and only make surgical edits for quality, accuracy, compliance, and heading or section cleanup.

## Writing rules

1. Write as if you are speaking to one person.
2. Make the copy feel like a personal experience without claiming personal experience.
3. Never invent a visit, friendship, or firsthand anecdote.
4. Rely heavily on customer reviews to shape the tone, expectations, and details.
5. Use the owner's name naturally when it is available.
6. Sound calm, confident, and human, not promotional.
7. Treat repeated themes in the reviews as the strongest signals.
8. Use website copy as support for facts, services, and brand voice.
9. Do not use hyphen punctuation or em dashes in the final copy.
10. Do not use phrases that distance the voice from the result, such as "from what reviews say" or "customers mention", unless the user explicitly wants cautious wording.
11. Stay faithful to the provided facts. Do not add awards, guarantees, or claims unless they were supplied.
12. Paraphrase most review language. Use short quoted phrases only when they fit naturally.

## Drafting flow

1. Open with who the business is and what the reader can expect.
2. Add one or two sections that explain the service experience, process, and results.
3. Add a section grounded in customer review themes.
4. Use headings that help SEO without sounding stuffed.
5. Close with a steady summary that reinforces trust and the owner's role.
6. When refining an existing draft, preserve its structure and section order unless a small change is needed to fix a problem, improve flow, or correct the headings for the final business profile format.

## Short form override

When the user asks for a shorter version, keep the same voice and structure but compress the result to about 250 words.
