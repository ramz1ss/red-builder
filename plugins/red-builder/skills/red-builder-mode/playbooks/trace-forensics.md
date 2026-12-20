# Trace forensics

Goal: diagnose from a recorded trace, profile, or log capture.

1. Identify the artifact, when it was captured, and what happened.
2. Treat it as fixed data; do not rerun the system unless needed for confirmation.
3. Find the slowest or failing parts, and the sequence leading to them.
4. Map findings to code with file and line references.
5. Report the cause, evidence from the artifact, and suggested fixes.
