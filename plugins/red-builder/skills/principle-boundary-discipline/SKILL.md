---
name: principle-boundary-discipline
description: "Relevant when adding validation, error handling, or adapters to outside systems. Check and convert outside data where it enters, and let internal code rely on clean, typed values."
---

# Boundary discipline

Outside data cannot be trusted: user input, files, network responses, environment variables, and configuration.

## How to apply

- Validate and convert outside data at the point where it enters the system.
- Turn it into internal types that carry the guarantees the rest of the code needs.
- Translate outside errors into the system's own error types at the boundary.
- Keep business logic free of parsing and transport details, ideally in functions without side effects.
- Do not repeat the same validation deep inside internal code; if internal data can be invalid, fix the boundary.
