---
name: show-me-your-work
description: "Record decisions made during long or unattended work in a log that someone can review later, one entry per decision with what was chosen, why, the evidence, and the outcome. Kept local unless the user wants it shared. Use for /show-me-your-work or multi-phase work."
---

# Show me your work

## Steps

1. Create a local log file, for example `.red-builder/decision-log.tsv`, with columns: `time`, `decision`, `reason`, `evidence`, `result`.
2. Add a row whenever you make a choice that affects the outcome: picking an approach, skipping a step, changing the plan, or finding a problem.
3. Put evidence in the row: a file path, a command and its output summary, or a link.
4. Update the `result` column when the outcome is known.
5. At the end, summarize the log in the final report: key decisions, surprises, and open questions.

Keep the log local unless the user asks to share or commit it. Do not record secrets in it.
