# Visual parity

Goal: match an existing look exactly.

1. Capture baseline screenshots of the original at fixed widths and states.
2. Build or change the new version.
3. Capture screenshots with the same widths and states.
4. Compare with an image diff, not only by eye.
5. Fix differences and repeat.
6. Never edit the baseline to get a passing diff. If the baseline itself seems incorrect, ask the user before going on.
7. Report the remaining differences, if any.
