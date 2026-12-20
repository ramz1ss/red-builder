---
name: principle-laziness-protocol
description: "Use it while refactoring, judging how large a change should be, or feeling pulled toward new abstractions, layers, or extra parameters. Favor removing code and the smallest change that fully solves the problem."
---

# Laziness protocol

The best change is often the smallest one that solves the whole problem.

## How to apply

- Ask whether the problem can be solved by removing something.
- Avoid abstractions until there is a second real use.
- Avoid new layers, wrappers, or configuration that only pass things through.
- Keep the diff focused on the task; leave unrelated cleanup for a separate change.
- Small does not mean incomplete: handle the real cases and errors.
