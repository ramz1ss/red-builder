---
name: principle-build-the-lever
description: "Relevant to repeated or error-prone work: edits, migrations, analyses, and checks. Make a script, codemod, generator, or written procedure that does the work or proves it, instead of doing it by hand."
---

# Build the lever

A tool that does the work is repeatable, checkable, and reusable. Hand edits are easy to get slightly wrong and hard to review.

## How to apply

1. Notice when a task involves many similar steps or must be repeated later.
2. Write a small script, codemod, query, or checklist that performs or verifies the steps.
3. Run it on a small sample and check the result.
4. Run it on everything, then check the output.
5. Save the tool alongside the work, which lets a reviewer run it again and confirm the result.

For a single tiny change, doing it directly is fine.
