---
name: principle-sequence-verifiable-units
description: "Use it for work with many steps, such as sweeps, migrations, and runs of similar edits, and when arranging commits and pull requests. Divide the work into small pieces that each finish in a state you can check, check each piece before starting the next, and order delivery so a reviewer can follow the proof."
---

# Sequence verifiable units

## How to apply

- Split the work into units that each leave the project in a working, checkable state.
- After each unit, run its check before moving on.
- Keep each commit or pull request to one unit or a clear group, with a message that says what it does.
- Order units so that groundwork comes before what depends on it.
- If a unit fails its check, fix it before continuing.
