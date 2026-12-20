---
name: no-prose
description: "Find instructions written for agents that could be enforced by code, and replace them with types, lint rules, tests, or scripts; then trim the remaining text to what is actually needed. Use for /no-prose or when agent instructions keep growing."
---

# No prose

## Steps

1. Collect instruction text meant for agents: rules files, skill steps, and project notes.
2. Mark each rule as enforceable or not. A rule is enforceable if a tool could check it, such as formatting, naming, forbidden files, required fields, or test commands.
3. For each enforceable rule, propose the code that enforces it: a lint rule, a schema, a test, or a script.
4. For the remaining text, test each paragraph: would an agent behave worse without it? Remove paragraphs that make no difference.
5. Keep judgment rules, approval rules, and context that code cannot express.
6. Show the proposed replacements and removals for approval before changing shared files.
