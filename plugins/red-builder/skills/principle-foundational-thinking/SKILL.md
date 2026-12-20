---
name: principle-foundational-thinking
description: "Relevant before writing logic: when choosing core data structures, deciding what to build first, or considering what concurrent parts share. Get the data model right so the rest of the code follows naturally."
---

# Foundational thinking

Most complexity comes from a data model that does not fit the problem.

## How to apply

- Before writing logic, name the main entities, their fields, and their relationships.
- Choose structures that make the common operations simple.
- Build the foundation (data model, storage, interfaces) before features that depend on it.
- For concurrent parts, list what they share and who may write it.
- Revisit the model when code starts needing many special cases.
