---
name: benchmark-checklist
description: "Check that a performance measurement is trustworthy before reporting or acting on it: what limits it, how it was set up, errors, repeatability, and whether it measured the intended work. Use before reporting a speedup or regression."
---

# Benchmark checklist

Answer each question before quoting a number:

1. **What is measured?** Name the exact operation, input size, and environment.
2. **What limits it?** CPU, memory, disk, network, a rate limit, or a lock. If the limit is not the code you changed, the number says little about that code.
3. **Did the work happen?** Confirm the operation produced correct results, and was not skipped, cached, or short-circuited.
4. **Warm-up and caches:** were warm-up runs discarded, and are caches in the same state for both versions?
5. **Setup parity:** same machine, load, versions, data, and settings for before and after.
6. **Repeats:** run several times and report the median and spread, not one run.
7. **Errors:** were failed or timed-out runs counted or dropped, and why?
8. **Relevance:** does the measured case match real usage?

Report the number with these conditions, or say which ones could not be confirmed. See `principle-explain-the-number`.
