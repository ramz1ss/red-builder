# Runtime forensics

Goal: diagnose a failure that happens while the system runs.

1. Reproduce the failure in a local or test environment.
2. Add temporary logging, debugging, or inspection to observe the relevant state.
3. Narrow down by checking state at each step.
4. Find the origin of the wrong behavior.
5. Remove temporary instrumentation afterward.
6. Report the cause and evidence. Do not instrument live production systems without approval.
