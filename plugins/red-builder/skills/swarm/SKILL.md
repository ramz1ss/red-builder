---
name: swarm
description: "Split a large job into independent pieces, run them in parallel with several helpers, collect every result, and combine them into one report. Use for /swarm, broad reviews, coverage across many files or pages, or exploring several options at once."
---

# Swarm

## Steps

1. Decide whether parallel work is worth the usage (`usage-saver`). If the job is small, do it directly.
2. Split the job into pieces that do not depend on each other, such as one folder, page, or question per helper.
3. Write the same brief for each helper: its piece, what to look for, and the exact format of its answer.
4. Start the helpers, within the configured limit.
5. Wait for all of them. Retry or reassign any that failed, once.
6. Merge: remove duplicates, resolve disagreements by checking the source, and sort by importance.
7. Return one report that covers every piece, and note any piece that was not covered.
