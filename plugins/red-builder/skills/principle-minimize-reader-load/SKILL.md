---
name: principle-minimize-reader-load
description: "Relevant when reviewing or shaping code that is hard to follow. Count the jumps between a question and its answer, and the state a reader must keep in mind; remove wrappers with one caller and narrow where data can change."
---

# Minimize reader load

## How to apply

- Follow one question through the code, such as "where is this value set?", and count how many places you must open.
- Inline or merge wrappers and helpers that have only one caller and add no meaning.
- Keep mutable variables in the smallest scope possible.
- Prefer direct control flow over indirection through callbacks or registries when the direct form is clear.
- Use names that say what a thing is or does.
