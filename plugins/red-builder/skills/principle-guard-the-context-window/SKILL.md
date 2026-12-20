---
name: principle-guard-the-context-window
description: "Relevant when working context grows: large outputs, long files, repeated reads, or many parallel helpers. Send bulky work to helpers and keep only summaries in the main thread."
---

# Guard the context window

A crowded context makes later reasoning worse and costs more usage.

## How to apply

- Read only the parts of files you need; search instead of listing everything.
- Filter and summarize large outputs before bringing them in.
- Give bulky exploration to a helper and ask it for a short report.
- Do not reread the same file unless it changed.
- Keep key facts (goal, decisions, constraints) visible in short notes.
