---
name: principle-fix-root-causes
description: "Use it while debugging. Follow every symptom back to where the problem first began and repair it at that point. Adding a guard counts as a repair only if the situation it handles is valid in normal use."
---

# Fix root causes

Hiding a symptom leaves the cause in place, and it usually shows up again somewhere else.

## How to apply

1. Reproduce the symptom.
2. Trace backward: where did the wrong value or state first appear?
3. Ask why it appeared there, and repeat until you reach the origin.
4. Fix the origin.
5. Add a guard only if the handled situation is valid in normal use, such as missing optional input.
6. Confirm the symptom is gone and no new one appeared.
