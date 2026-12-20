---
name: create-verification-skill
description: "Create a project skill that checks an app the way a real user would, by driving its interface, command line, or service endpoints and confirming the results. Use for /create-verification-skill or when a project has no repeatable way to prove it works."
---

# Create a verification skill

## Steps

1. Learn how the project runs: install, start, build, and test commands, and where it is served locally.
2. List the main features a user cares about, from routes, screens, commands, or docs.
3. For each feature, write a user-level check: the action, the expected visible result, and how to observe it.
4. Choose the driving method that fits: a browser script for web pages, shell commands for a CLI, HTTP requests for an API.
5. Write the skill in the project (for example `.skills/verify-<project>/SKILL.md`) with:
   - How to start and stop the app locally.
   - A feature map: feature, steps, expected result.
   - Commands to run each check.
   - How to capture evidence: output, screenshots.
6. Run the skill end to end once and fix any step that does not work.
7. Show it to the user before committing it anywhere shared.

Checks must run against local or preview copies, never by changing live data.
