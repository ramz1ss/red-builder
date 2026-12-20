---
name: maintain-formal-verification-skill
description: "Keep a project's formal checks aligned with its code after changes: locate the commits that altered verified code, revise the model, harness, or properties so they reflect the current behavior, run the checker again, and classify every failure as either an outdated model or a real defect. Use for /maintain-formal-verification-skill."
---

# Maintain formal verification

## Steps

1. Read the project's formal verification skill to learn what is covered and how it maps to code.
2. Use version history to find changes to the covered code since the model was last updated.
3. For each change, decide whether it affects a modeled behavior or property.
4. Update the model, harness, or properties so they describe the code as it is now.
5. Rerun the checker.
6. For each failure, decide:
   - The model is out of date: fix the model.
   - The property changed on purpose: confirm with the user.
   - The code has a bug: report it with the counterexample or failing step.
7. Record what changed in the skill and report the results.
