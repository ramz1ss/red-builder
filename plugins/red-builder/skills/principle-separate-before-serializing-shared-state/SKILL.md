---
name: principle-separate-before-serializing-shared-state
description: "Use it when parts running at the same time might write to one file, branch, key, or object. First try to remove the sharing by giving each part its own data; rely on locks or a single writer only when a single shared writer is truly required."
---

# Separate before serializing shared state

## How to apply

1. List the shared items and every part that writes to them.
2. Try to give each writer its own copy, file, key, or branch, and merge results afterward.
3. If sharing is unavoidable, use one clear owner that performs all writes, with others sending requests to it.
4. Use locks only when neither option works, and keep locked sections short.
5. Test with concurrent runs.
