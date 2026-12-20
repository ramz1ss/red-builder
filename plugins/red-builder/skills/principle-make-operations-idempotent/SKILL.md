---
name: principle-make-operations-idempotent
description: "Relevant when designing commands, setup steps, jobs, or processing loops that may be interrupted and retried. Make each operation end in the same state no matter how many times or from what partial state it runs."
---

# Make operations idempotent

## How to apply

- Define the target end state instead of a sequence of relative changes.
- Check current state before acting ("create if missing", "set to value").
- Use unique keys so retries do not create duplicates.
- Record progress so a restarted job can continue safely.
- Test by running the operation twice and interrupting it midway.
