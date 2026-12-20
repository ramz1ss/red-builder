# Bug fix

1. Reproduce the bug and record the exact steps, inputs, and wrong result.
2. Trace the cause back to its origin (`principle-fix-root-causes`).
3. If a cheap test exists, write a failing test first (`tdd`).
4. Fix the cause with the smallest complete change.
5. Confirm the bug is gone by repeating the original steps, and run related tests.
6. Check what else the fix could affect (`blast-radius`).
7. If two fixes sharing an assumption fail, use `principle-attack-the-premise`.
8. Report the cause, the fix, and the proof.
