---
name: interrogate
description: "Review a change or design critically from several angles to find weaknesses, then keep only the findings that can be shown with a run, a test, or direct evidence. Use for 'challenge this', 'stress test this', or before an important change ships."
---

# Interrogate

## Steps

1. Gather the change or design and what it is supposed to achieve.
2. Review it from several angles, one at a time or with separate helpers:
   - Correctness: wrong results, missed cases, bad inputs.
   - Failure: errors, timeouts, partial writes, retries.
   - Security and privacy: exposed data, missing checks at boundaries.
   - Maintenance: confusing structure, hidden coupling.
   - User impact: broken flows, accessibility, wording.
3. For each suspected problem, try to prove it: write a small test, run the code, or point to the exact lines.
4. Keep proven problems. List unproven suspicions separately and label them as such.
5. Rank proven problems by impact and suggest a fix for each.
