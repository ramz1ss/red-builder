---
name: principle-outcome-oriented-execution
description: "Use it during planned rewrites and migrations that have clear phases. Steer every phase toward the target design, and skip temporary compatibility code whose only purpose is to keep in-between states tidy."
---

# Outcome-oriented execution

## How to apply

- Write down the target design before starting.
- Plan phases so each one moves toward that target.
- Accept that intermediate states may be incomplete, as long as they stay local and are not released.
- Avoid throwaway adapters written only for an intermediate state.
- Before anything is released, make sure the released state works (`principle-sequence-verifiable-units`).
