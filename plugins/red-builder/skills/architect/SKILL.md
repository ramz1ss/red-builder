---
name: architect
description: "Plan data types, function signatures, and how modules fit together before any implementation is written, and keep that plan in sync as the code grows. Use when asked to design or architect something, or for larger work where writing code first would settle on a poor structure."
---

# Architect

## Steps

1. Write down what the code must do, and the inputs and outputs.
2. Define the core data shapes first: types, records, states, and who owns each piece of data.
3. Sketch the module layout: which file or module holds which responsibility, and how they call each other.
4. Write the public function signatures, including error cases, without bodies.
5. Walk through two or three real use cases against the sketch, including one failure case. Fix the sketch where a use case does not fit.
6. Show the sketch to the user if the design involves a real choice between approaches.
7. Implement against the sketch. When implementation shows the sketch was wrong, update the sketch and say what changed.

Keep the design as small as the problem allows (`principle-laziness-protocol`).
