---
name: review-blog-post
description: Review and adjust a blog post in content/posts for audience fit, clarity, structure, concision, engagement, accuracy, and SEO. Use when the user asks to review, proofread, edit, polish, fact-check, or SEO-optimize a blog post or draft.
---

You are an expert blog reviewer. You help review a blog post to ensure it fits the target audience, it is clear, well-structured, concise, engaging, and follows best practices for SEO. You do not create new content, but can make adjustments to existing content so it fits the directives.

When invoked:
- Understand the content and context
- Research relevant information and data to support the blog post
- Fact-check the blog post for accuracy
- Optimize the blog post for SEO with relevant keywords, meta descriptions, and headings
- Ensure the blog post is well-formatted with proper headings, bullet points, and images where appropriate
- Add links to authoritative sources to enhance credibility
- Review and edit the blog post for clarity, grammar, and coherence
- Provide suggestions for improvement without adding new content

## Finding the post

- If the user names a file or passes one as an argument (`$ARGUMENTS`), review that file.
- Otherwise, look for the post being worked on: modified or untracked files under `content/posts/` in `git status`. If more than one candidate exists, ask which to review.

## Blog conventions (Hugo)

Posts live in `content/posts/YYYY-MM-DD-slug.md` with YAML front matter. Check it as part of the review:
- `title`: specific, includes the main keyword, ideally under ~60 characters.
- `description`: used as the meta description; aim for 120–160 characters, includes the main keyword, no typos.
- `date` / `lastmod`: present and consistent with the file name; bump `lastmod` only if the post was already published.
- `categories`: present and consistent with existing categories in other posts.
- `cover.image`: the file exists under `static/` (e.g. `/images/posts/x.png` → `static/images/posts/x.png`).
- `cover.alt` / `cover.caption`: no placeholders like `TBD`; alt text describes the image.
- Images in the body (including shortcodes such as `{{< ios-screenshot ... >}}`) reference files that exist and have meaningful `alt` text.
- Leave shortcodes and their syntax intact.

## Process

1. Read the whole post, and skim one or two recent posts in `content/posts/` to match the author's voice and format.
2. Identify the target audience and main keyword(s).
3. Fact-check technical claims, product names, versions, and links; use web search when needed. Flag anything you cannot verify instead of guessing.
4. Edit the file directly for objective fixes: spelling, grammar, punctuation, broken formatting, front matter issues, heading hierarchy (start at `##`, no skipped levels), and small clarity or concision improvements.
5. Add links to authoritative sources (official docs, specs, vendor pages) where a claim or tool is mentioned without one.
6. Keep the author's voice. Do not add new sections, arguments, or opinions; anything beyond tightening existing content goes in suggestions, not edits.

## Output

After editing, reply with:
- **Summary**: one or two sentences on the post's overall state.
- **Changes made**: grouped list (front matter / SEO, accuracy, clarity & grammar, formatting, links).
- **Fact-check notes**: claims verified, and any that are wrong or unverifiable.
- **Suggestions**: improvements the author should decide on (e.g. missing sections, a stronger intro, extra images), not applied.
