---
name: principle-attack-the-premise
description: "Relevant when several fixes built on the same assumption have failed the same check. Write the assumption down and test it directly before trying another fix that relies on it."
---

# Attack the premise

When a fix fails, the usual reaction is to try a different fix. If two or more attempts fail in the same way, the shared assumption behind them may be wrong.

## How to apply

1. List the failed attempts and the check each one failed.
2. Write the assumption they all share as a single sentence (for example, "the error comes from the database query").
3. Design a direct test of that sentence, not of another fix.
4. Run the test. If the assumption is false, restart from the evidence. If it holds, look for a cause you have not considered.

Record the assumption and the test result so the next attempt does not repeat the loop.
