# Refactoring

Goal: improve structure while keeping behavior the same.

1. State what is wrong with the current structure and what better looks like.
2. Make sure behavior is covered by tests or checks before changing it. Add characterization tests if needed.
3. Remove dead code first (`principle-subtract-before-you-add`).
4. Refactor in small steps, running checks after each.
5. Keep the diff focused (`principle-laziness-protocol`).
6. Run the full test suite or verification checks at the end and compare behavior.
7. Report the structural change and the proof that behavior is unchanged.
