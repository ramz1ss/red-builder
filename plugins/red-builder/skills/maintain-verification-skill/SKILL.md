---
name: maintain-verification-skill
description: "Check a project's verification skill and its feature map against the code as it stands today, spot checks that are stale, missing, or too weak, and suggest corrections that have been confirmed by running them. Use for /maintain-verification-skill or to audit a verify skill."
---

# Maintain a verification skill

## Steps

1. Read the verification skill and its feature map.
2. Compare with the code: list features added, removed, or changed since the skill was last updated (use version history).
3. Run every check in the skill against a local copy.
4. Classify problems:
   - Check fails because the skill is outdated.
   - Check fails because the app is broken.
   - Feature has no check.
   - Check passes without really testing anything.
5. Draft corrections, and run them to confirm they behave as intended.
6. Present the corrections together for review. Do not hide real app bugs by loosening checks.
