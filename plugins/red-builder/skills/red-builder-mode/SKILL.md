---
name: red-builder-mode
description: "Main entry point of Red Builder. Reads the request, restates the goal, picks the matching step-by-step playbook, and calls the supporting skills while keeping every publishing or sending step behind the user's approval. Use for /red-builder-mode or when the user asks to work in the Red Builder way."
---

# Red Builder mode

Red Builder is a way of working: understand the request first, plan the shape of the solution before writing it, make the smallest change that fully solves the problem, and show proof that the result works.

## Starting a task

1. Read the whole request and any files it mentions. If the request continues earlier work, open `recall` to recover where things stopped.
2. Restate the goal in one or two sentences, including what "done" looks like. If the goal is unclear in a way that changes the work, ask one focused question. Otherwise continue.
3. Decide how large the task is:
   - Tiny (a one-line fix, a question): do it directly, then check it.
   - Normal: choose a playbook below and follow it.
   - Large or unusual: use `figure-it-out` to write a custom plan first.
4. Name the data the task works with before writing logic (see `principle-foundational-thinking`).

## Choosing a playbook

| The request is about | Playbook |
|---|---|
| Understanding a problem, an error, or unfamiliar code | `playbooks/investigation.md` |
| Something broken that should work | `playbooks/bug-fix.md` |
| Adding new behavior | `playbooks/feature.md` |
| Improving structure without changing behavior | `playbooks/refactoring.md` |
| Something too slow or too heavy | `playbooks/performance.md` |
| Trying an idea quickly to learn | `playbooks/prototype.md` |
| Preparing a change to go out | `playbooks/shipping.md` |
| A website: audit, SEO, launch, speed, content | `playbooks/website-improvement.md` |
| A live site change that went wrong | `playbooks/rollback.md` |
| Returning to paused work | `playbooks/session-pickup.md` |
| Building a skill or plugin | `playbooks/authoring-a-skill.md` |
| Several parts that span many steps | `playbooks/multi-phase.md` |
| Watching a pull request until it is ready | `playbooks/pull-request-watch.md` |
| A slowdown or failure recorded in a trace or profile | `playbooks/trace-forensics.md` |
| A failure that only happens while running | `playbooks/runtime-forensics.md` |
| Matching an existing look exactly | `playbooks/visual-parity.md` |
| Making a measured score climb step by step | `playbooks/score-climb.md` |
| Comparing models or prompts on a fixed set of cases | `playbooks/evaluation.md` |
| Stopping long work without losing it | `playbooks/pause-safely.md` |
| Cleaning up old working copies | `playbooks/worktree-cleanup.md` |
| A stack of dependent changes to land in order | `playbooks/stacked-changes.md` |
| Writing a post, proposal, or client message | `playbooks/draft-for-approval.md` |
| None of these fit | `figure-it-out` |

If two playbooks fit, pick the one that matches the user's stated outcome, and mention the choice in one line.

## While working

- Design across module or function boundaries with `architect`.
- Split independent pieces across helpers with `swarm`; compare competing solutions with `arena`.
- Question a contested design with `interrogate`.
- Before a change lands, check what else it could affect with `blast-radius`.
- Keep prose plain with `unslop`; write docs with `technical-writing`.
- Keep usage modest with `usage-saver`, especially for parallel work.
- Keep long work reviewable with `show-me-your-work`.

## Approval boundary

Follow `principle-respect-approval` and `approval-first`. Local, reversible work such as reading, editing a local copy, running tests, and building previews can go ahead. Publishing, posting, sending messages, deploying to a live site, pushing to a shared repository, deleting shared data, and marketplace submissions wait until the user approves that exact action.

## Finishing

1. Prove the result against the real thing: run it, open the page, read the output (`principle-prove-it-works`).
2. Report what changed, how it was checked, what is still open, and any action waiting for approval.
3. Name the principles that actually shaped a decision, and only those you read during the task.
