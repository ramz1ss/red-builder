---
name: principle-type-system-discipline
description: "Use it when designing types, reviewing signatures, or writing in any statically typed language. Make invalid states impossible to represent, give distinct meanings distinct types, convert outside data at the edges, handle every variant, and derive types from the authoritative schema."
---

# Type system discipline

## How to apply

- Represent states so invalid combinations cannot be built, for example with unions of named states.
- Give different meanings different types, such as branded IDs for user IDs and order IDs.
- Convert and validate outside data once at the boundary.
- Handle every variant and make missing cases a compile error.
- Derive types from the source of truth, such as a schema or API definition, instead of duplicating them.
- Avoid loose types that switch off checking.
