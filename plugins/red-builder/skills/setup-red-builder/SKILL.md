---
name: setup-red-builder
description: "Configure Red Builder's preferences: how much review and parallel work to use, default effort for each kind of task, and the user's approval rules. Writes a local settings file for review. Use for /setup-red-builder or to change Red Builder defaults."
---

# Set up Red Builder

## Steps

1. Check whether a settings file already exists at `.red-builder/settings.md` in the project, or at the user's chosen location. If it does, show the current values before changing anything.
2. Ask, or infer from earlier instructions, the preferences below. Keep the questions short and offer defaults.
   - **Effort level**: light, normal, or thorough. Light skips optional parallel reviews.
   - **Parallel work**: allowed or not, and the most helpers to run at once (default 2).
   - **Review depth**: single self-review, or `interrogate` for important changes.
   - **Approval rules**: list the actions that must wait for the user. Default: publishing, posting, sending, live deploys, pushes to shared repositories, deletions of shared data, and marketplace submissions.
   - **Usage budget**: whether to prefer fewer, wider steps.
3. Draft the settings file and show it to the user.
4. Save it only after the user agrees. Do not change global settings of the host app.

## Settings file shape

```
# Red Builder settings
effort: normal
parallel: allowed
max_helpers: 2
review: self
approval_required: publish, post, send, deploy-live, push-shared, delete-shared, marketplace
usage: lean
```
