---
name: principle-subtract-before-you-add
description: "Use it when planning something new, a refactor, or a rewrite. Clear out unused code, duplicate checks, and leftover references first, then build on the cleaner base."
---

# Subtract before you add

## How to apply

1. Before adding, look for code, files, flags, or checks that are unused or duplicated in the area.
2. Remove them in a separate, checkable step.
3. Confirm nothing broke.
4. Add the new work on the cleaned base.

Removing shared files still follows the approval rules.
