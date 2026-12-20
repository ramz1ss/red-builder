---
name: correct
description: "Find mistakes that keep happening in a project and make each one hard to repeat, preferring structural fixes, then types, then lint rules with helpful messages, then tests, and documentation last. Use for /correct or after the user corrects the same kind of mistake again."
---

# Correct

## Steps

1. Collect repeated mistakes from the user's corrections, review comments, and recent bugs.
2. Group them by root cause.
3. For each group, choose the strongest prevention that fits, in this order:
   1. Change the structure so the mistake cannot be made.
   2. Change the types so the mistake does not compile.
   3. Add a lint or check whose message says how to fix it.
   4. Add a test that fails when the mistake returns.
   5. Write a note or instruction, only if nothing above works.
4. Prove each prevention: reintroduce the old mistake in a scratch copy and confirm the check catches it.
5. Show the proposed changes for approval before adding them to shared files.
