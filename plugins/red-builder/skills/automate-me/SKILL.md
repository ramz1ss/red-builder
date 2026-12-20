---
name: automate-me
description: "Turn the way a user works into a personal working-mode skill: collect their stated preferences and repeated corrections, draft the skill, and show it for approval. Use for 'automate me' or 'make a mode that works like I do'."
---

# Automate me

Build a personal mode skill that captures how this user likes work to be done.

## Steps

1. Gather evidence:
   - Preferences the user stated directly.
   - Corrections they made more than once.
   - Formats they liked or rejected (reports, images, tables, language).
   - Approval and publishing rules they set.
2. Group the evidence into: how to start, how to communicate, what to check, what needs approval, and what never to do.
3. Draft a skill named after the user or their chosen name, with frontmatter `name` and `description`, short rules, and examples taken from their own requests.
4. Remove anything you only guessed. Mark uncertain items as questions.
5. Show the draft. Save or install it only after the user approves.

## Quality checks

- Every rule traces back to something the user said or did.
- Rules are specific enough to change behavior.
- No private details beyond what the skill needs.
