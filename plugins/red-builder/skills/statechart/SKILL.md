---
name: statechart
description: "Check a formal model or proof and draw it as a diagram: for a TLA+ model, run TLC and show the shortest path to any bug; for a Lean proof, show its structure, gaps, and assumptions. Use for /statechart."
---

# Statechart

## Steps

1. Identify the input: a TLA+ specification, a Lean file, or another state model.
2. Run the checker:
   - TLA+: run TLC with the configured invariants and properties.
   - Lean: build the file and collect errors, unsolved goals, and axioms used.
3. If a TLA+ check fails, take the counterexample trace and draw the states and transitions as a Mermaid diagram, marking the step where the property breaks.
4. If TLA+ passes, draw the reachable states or the main transitions to show what was covered.
5. For Lean, draw the theorem dependencies as a Mermaid graph, marking proved lemmas, gaps (`sorry`), and custom axioms.
6. Explain the diagram in plain language: what was checked, what was found, and what is not covered.
