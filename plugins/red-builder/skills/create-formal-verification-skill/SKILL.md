---
name: create-formal-verification-skill
description: "Create a project skill that formally checks the most critical code, such as concurrency, retries, state machines, or parsers, using a model checker or proof tool suited to the language. Use for /create-formal-verification-skill, 'model-check this', or when tests are not enough."
---

# Create a formal verification skill

## Steps

1. Find the code where a bug would be most costly and hardest for tests to catch: concurrent updates, retries, state transitions, protocol handling, or parsing.
2. Write the properties that must always hold, in plain language first.
3. Pick a tool that fits:
   - TLA+ with TLC for concurrent or distributed behavior.
   - Alloy for relationships and constraints between data.
   - Lean, Dafny, or a language-specific verifier for code-level proofs.
4. Build a model or specification of the chosen code, small enough to check but faithful to the real logic.
5. Run the checker. If it finds a violation, trace it to the code and decide whether it is a real bug or a modeling error.
6. Write a project skill that records: the code covered, the properties, the tool and commands, how the model maps to the code, and known limits.
7. Report results with the commands used, and show the skill for review.
