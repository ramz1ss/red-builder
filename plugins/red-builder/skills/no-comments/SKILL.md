---
name: no-comments
description: "Review code comments, remove ones that only repeat the code, fix or rewrite misleading ones, and turn claimed rules into names, types, or checks where possible. Use for /no-comments or before a review."
---

# No comments

## Steps

1. List the comments in the changed code.
2. Classify each one:
   - Repeats what the code already says: remove it.
   - Explains why, a tradeoff, or a non-obvious constraint: keep it.
   - Out of date or wrong: fix the comment or the code.
   - States a rule the code must follow: consider enforcing it with a name, type, assertion, or test.
   - Marks unfinished work: turn it into a tracked task or finish it.
3. If a comment is needed because the code is unclear, rename or simplify the code first.
4. Make the edits in a local copy and run the tests or build.
5. Show the comment changes as part of the diff for review.

You may hand the review to the `comment-reviewer` helper agent.
