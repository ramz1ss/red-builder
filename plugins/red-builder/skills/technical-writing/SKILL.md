---
name: technical-writing
description: "Writing standard for technical documents: pick the right document type, write clear direct sentences, phrase instructions as plain steps, and use simple English that international readers understand. Use for /technical-writing, and whenever you write or review documentation, READMEs, proposals, pull request descriptions, or commit messages."
---

# Technical writing

## 1. Pick the document type

- **Tutorial**: teaches a beginner by leading them through a task.
- **How-to guide**: steps for someone who already knows the basics and has a goal.
- **Reference**: complete, accurate facts to look up.
- **Explanation**: background and reasons.

Do not mix types in one section.

## 2. Sentences

- Put the actor first and use active verbs.
- One idea per sentence.
- Use present tense for how things behave.
- Use the same word for the same thing throughout.

## 3. Instructions

- Start each step with a verb.
- One action per step.
- Put conditions before the action ("If the build fails, open the log.").
- Give the expected result after steps that change state.

## 4. International English

- Avoid idioms, slang, and culture-specific references.
- Prefer short, common words.
- Spell out abbreviations on first use.

## 5. Review

Check accuracy against the real system, test the steps yourself where possible, and run `unslop`.
