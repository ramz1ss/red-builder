---
name: principle-test-behavior-not-implementation
description: "Use it whenever a test is written, changed, or kept. Check outcomes that callers or users can see, so the test breaks when that behavior breaks and still passes when only internal details change."
---

# Test behavior, not implementation

## How to apply

- Write tests from the point of view of the caller or user: inputs, outputs, visible effects.
- Avoid asserting on private functions, internal call order, or incidental structure.
- Mock only outside systems such as networks or clocks, not the code under test.
- When refactoring, behavior tests should keep passing; if they fail, check whether behavior really changed.
