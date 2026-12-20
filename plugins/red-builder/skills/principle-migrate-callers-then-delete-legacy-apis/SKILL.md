---
name: principle-migrate-callers-then-delete-legacy-apis
description: "Relevant when adding a new internal interface while old callers still use the previous one. Move the callers to the new interface and remove the old one in the same round of work, instead of keeping compatibility layers."
---

# Migrate callers, then delete legacy interfaces

Compatibility layers left behind become permanent clutter.

## How to apply

1. Build the new internal interface.
2. Find every caller of the old one.
3. Move each caller to the new interface, checking each.
4. Confirm nothing uses the old interface, including scripts and tests.
5. Delete the old interface and any adapters.

For public interfaces used by outside users, follow the project's deprecation policy and the user's approval instead.
