# Contributing to Red Builder

Thanks for helping improve Red Builder. Contributions, corrections, and clear bug reports are welcome.

## How to contribute

1. Fork the repository and create a branch for your change.
2. Keep each change focused: one skill, playbook, agent, or document fix at a time.
3. If you add or edit a skill, keep it in its own folder under `plugins/red-builder/skills/` with a `SKILL.md` that has `name` and `description` in its frontmatter.
4. Update the skill list in [`plugins/red-builder/README.md`](plugins/red-builder/README.md) and the root [README](README.md) if you add, rename, or remove a skill.
5. Run the validation check and make sure it passes:

   ```bash
   node scripts/validate-template.mjs
   ```

6. Open a pull request that describes what changed, why, and how you checked it.

## Guidelines

- Write instructions in clear, plain English that an agent can follow step by step.
- Keep the approval-first rule: skills must not publish, post, send, deploy, push, or submit anything without the user's approval.
- Keep defensive skills defensive. Do not add instructions that help attack, break into, or misuse systems.
- Use synthetic or sanitized examples. Never include tokens, credentials, private URLs, or personal data.
- Say what you actually tested. Do not describe a skill as tested in an app unless it was.
