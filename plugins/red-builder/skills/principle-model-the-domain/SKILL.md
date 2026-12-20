---
name: principle-model-the-domain
description: "Use it for logic that tracks state, or when code has many branches or repeats the same assumption about a data shape in several files. Represent the real states and rules of the domain directly in data and types."
---

# Model the domain

## How to apply

- List the real states the thing can be in and the allowed moves between them.
- Represent states explicitly, for example with a union of named states, instead of combinations of booleans.
- Put domain rules in one place rather than repeating checks across files.
- Make invalid combinations impossible to construct where the language allows.
- Name things with the words the business or users use.
