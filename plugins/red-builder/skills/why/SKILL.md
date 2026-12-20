---
name: why
description: "Explain why code or a system was built a certain way, using evidence such as commit history, comments, issues, docs, and past decisions. Use for 'why is it like this', design rationale, regressions, or postmortems."
---

# Why

## Steps

1. State the decision or behavior in question.
2. Collect evidence: version history (`git log`, `git blame`), commit messages, pull request notes, issue discussions, comments, docs, and configuration.
3. Separate what the evidence shows from what you infer.
4. Explain the reason, the alternatives that were likely considered, and the tradeoff that was accepted.
5. If the reason no longer holds, say so and suggest what to check before changing it.

Cite each source next to the claim it supports. If no evidence exists, say the reason is unknown rather than inventing one.
