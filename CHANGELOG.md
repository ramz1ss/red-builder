# Changelog

All notable changes to Red Builder are recorded here. Versions follow the version in [`plugins/red-builder/.cursor-plugin/plugin.json`](plugins/red-builder/.cursor-plugin/plugin.json).

## 0.1.0 — Initial public version

- First public release of the Red Builder plugin in the Cursor plugin template layout.
- 82 skills, grouped from guiding the work and understanding code to website building, SEO, safe publishing, clients, and principles.
- 22 playbooks in `skills/red-builder-mode/playbooks/`, including bug fix, feature, investigation, performance, website improvement, shipping, and rollback.
- 2 helper agents: `red-builder-worker` and `comment-reviewer`.
- Approval-first rule: publishing, posting, sending, live deployments, shared pushes, and marketplace submissions wait for the user's approval.
- Structure validation with `node scripts/validate-template.mjs`.
- MIT license.

The validation check confirms the repository structure and metadata. It does not test the skills inside an app.
