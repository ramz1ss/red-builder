---
name: tdd
description: "Describe the wanted behavior as a test that fails, then write code until it passes, when a quick local test is realistic. Use when the user asks for test-first development, a failing test, or a regression test; also when a bug has an obvious small test."
---

# TDD

## When to use

Use it when the user asks, or when the bug or feature has a small, fast test target. Skip it when testing would need heavy setup, external services, or unclear expected behavior; use `create-verification-skill` instead.

## Steps

1. Describe the expected behavior from the user's point of view.
2. Write a test that checks that behavior.
3. Run it and confirm it fails for the expected reason.
4. Make the smallest change that makes the test pass.
5. Run the test again, then run the surrounding tests.
6. Clean up the change without altering behavior, and run the tests once more.

Tests should check observable behavior (`principle-test-behavior-not-implementation`).
