<div align="center">

<img src="docs/banner.svg" alt="Red Builder: plan carefully, build cleanly, prove it works" width="100%">

[![License: MIT](https://img.shields.io/badge/license-MIT-c8102e)](LICENSE) [![Version 0.1.0](https://img.shields.io/badge/version-0.1.0-c8102e)](CHANGELOG.md) ![Skills](https://img.shields.io/badge/skills-82-1f1f23) ![Playbooks](https://img.shields.io/badge/playbooks-22-1f1f23) ![Agents](https://img.shields.io/badge/helper%20agents-2-1f1f23)

**A plugin of skills for coding agents: understand the request, plan before writing, build carefully, and show proof that the result works.**

[What it does](#what-red-builder-does) · [Usage](#how-to-use-red-builder-mode) · [Skills](#skills) · [Playbooks](#playbooks) · [Repository layout](#repository-layout) · [Validation](#validation) · [Contributing](CONTRIBUTING.md)

</div>

Red Builder helps coding agents build, check, and improve code and websites. It guides an agent to read a request and restate the goal, choose a step-by-step playbook, plan the shape of the solution, make the smallest change that fully solves the problem, and check the result against the real output.

It also covers the work around the code: website speed, SEO, accessibility, bilingual English/Arabic pages, launch checks, client handoffs, proposals, and social posts.

Red Builder follows a clear **approval-first** rule. Local, reversible work can go ahead, but publishing, posting, sending, deploying to a live site, pushing to a shared repository, and marketplace submissions wait for the user's approval.

## What's inside

| Part | Count | Where |
| --- | --- | --- |
| Skills | 82 | [`plugins/red-builder/skills/`](plugins/red-builder/skills) |
| Playbooks | 22 | [`plugins/red-builder/skills/red-builder-mode/playbooks/`](plugins/red-builder/skills/red-builder-mode/playbooks) |
| Helper agents | 2 | [`plugins/red-builder/agents/`](plugins/red-builder/agents) |
| Plugin manifest | 1 | [`plugins/red-builder/.cursor-plugin/plugin.json`](plugins/red-builder/.cursor-plugin/plugin.json) |
| Marketplace manifest | 1 | [`.cursor-plugin/marketplace.json`](.cursor-plugin/marketplace.json) |

## What Red Builder does

| Area | How Red Builder helps |
| --- | --- |
| **Guided work** | `/red-builder-mode` restates the goal, picks a playbook, and calls the supporting skills it needs. |
| **Planning and design** | `architect`, `figure-it-out`, `arena`, and `blast-radius` plan the solution and map what a change affects before code is written. |
| **Review** | `interrogate`, `correct`, `no-comments`, and the `comment-reviewer` agent look for weaknesses and repeated mistakes. |
| **Proof that it works** | `tdd`, verification skills, `statechart`, and `benchmark-checklist` check behavior against real output. |
| **Websites** | `website-audit`, `speed-fix`, `accessibility`, `broken-links`, `security-headers`, `motion-design`, `scroll-motion`, and `bilingual-check`. |
| **Search and content** | `seo-check`, `search-report`, `content-refresh`, and `adsense-readiness`. |
| **Safe publishing** | `approval-first`, `safe-deploy`, `rollback`, and `github-release` prepare drafts and keep publishing behind approval. |
| **Clients and social** | `client-handoff`, `proposal`, and `social-post` produce drafts for the user to review. |
| **Principles** | 24 short principle skills, such as `principle-prove-it-works` and `principle-respect-approval`, that other skills draw on. |

## How to use `/red-builder-mode`

Start a task with `/red-builder-mode` followed by what you want done. For example:

```
/red-builder-mode fix the contact form that does not send on mobile
/red-builder-mode audit example.com and list the SEO problems
/red-builder-mode add a pinned scroll section to the landing page
```

Red Builder mode then:

1. Reads the request and restates the goal.
2. Picks the playbook that matches the task, such as bug fix, feature, investigation, performance, or website improvement.
3. Calls the supporting skills it needs, such as `architect`, `blast-radius`, `seo-check`, or `scroll-motion`.
4. Checks the result against the real output.
5. Reports what changed, how it was checked, and anything waiting for your approval.

Use `/red-builder-help` to find the right skill, and `/setup-red-builder` to set effort, parallel work, and approval preferences.

## Getting the plugin

This repository follows the [Cursor plugin template](https://github.com/cursor/plugin-template) layout: a marketplace manifest at the root and the plugin in `plugins/red-builder`. You can inspect or clone it locally:

```bash
git clone https://github.com/ramz1ss/red-builder.git
cd red-builder
node scripts/validate-template.mjs
```


## Playbooks

Playbooks live in [`skills/red-builder-mode/playbooks/`](plugins/red-builder/skills/red-builder-mode/playbooks):

| | | | |
| --- | --- | --- | --- |
| [`authoring-a-skill`](plugins/red-builder/skills/red-builder-mode/playbooks/authoring-a-skill.md) | [`bug-fix`](plugins/red-builder/skills/red-builder-mode/playbooks/bug-fix.md) | [`draft-for-approval`](plugins/red-builder/skills/red-builder-mode/playbooks/draft-for-approval.md) | [`evaluation`](plugins/red-builder/skills/red-builder-mode/playbooks/evaluation.md) |
| [`feature`](plugins/red-builder/skills/red-builder-mode/playbooks/feature.md) | [`investigation`](plugins/red-builder/skills/red-builder-mode/playbooks/investigation.md) | [`multi-phase`](plugins/red-builder/skills/red-builder-mode/playbooks/multi-phase.md) | [`pause-safely`](plugins/red-builder/skills/red-builder-mode/playbooks/pause-safely.md) |
| [`performance`](plugins/red-builder/skills/red-builder-mode/playbooks/performance.md) | [`prototype`](plugins/red-builder/skills/red-builder-mode/playbooks/prototype.md) | [`pull-request-watch`](plugins/red-builder/skills/red-builder-mode/playbooks/pull-request-watch.md) | [`refactoring`](plugins/red-builder/skills/red-builder-mode/playbooks/refactoring.md) |
| [`rollback`](plugins/red-builder/skills/red-builder-mode/playbooks/rollback.md) | [`runtime-forensics`](plugins/red-builder/skills/red-builder-mode/playbooks/runtime-forensics.md) | [`score-climb`](plugins/red-builder/skills/red-builder-mode/playbooks/score-climb.md) | [`session-pickup`](plugins/red-builder/skills/red-builder-mode/playbooks/session-pickup.md) |
| [`shipping`](plugins/red-builder/skills/red-builder-mode/playbooks/shipping.md) | [`stacked-changes`](plugins/red-builder/skills/red-builder-mode/playbooks/stacked-changes.md) | [`trace-forensics`](plugins/red-builder/skills/red-builder-mode/playbooks/trace-forensics.md) | [`visual-parity`](plugins/red-builder/skills/red-builder-mode/playbooks/visual-parity.md) |
| [`website-improvement`](plugins/red-builder/skills/red-builder-mode/playbooks/website-improvement.md) | [`worktree-cleanup`](plugins/red-builder/skills/red-builder-mode/playbooks/worktree-cleanup.md) |

## Skills

All 82 skills, grouped as in the [plugin README](plugins/red-builder/README.md). Each name links to its `SKILL.md`.

### Starting and guiding the work

| Skill | What it does |
| --- | --- |
| [`red-builder-mode`](plugins/red-builder/skills/red-builder-mode/SKILL.md) | Main entry point of Red Builder. Reads the request, restates the goal, picks the matching step-by-step playbook, and calls the supporting skills while keeping every publishing or sending step behind the user's approval. |
| [`red-builder-help`](plugins/red-builder/skills/red-builder-help/SKILL.md) | Guide to Red Builder: setup, the /red-builder-mode entry point, and which skill, playbook, or principle fits a task. |
| [`setup-red-builder`](plugins/red-builder/skills/setup-red-builder/SKILL.md) | Configure Red Builder's preferences: how much review and parallel work to use, default effort for each kind of task, and the user's approval rules. Writes a local settings file for review. |
| [`automate-me`](plugins/red-builder/skills/automate-me/SKILL.md) | Turn the way a user works into a personal working-mode skill: collect their stated preferences and repeated corrections, draft the skill, and show it for approval. |
| [`figure-it-out`](plugins/red-builder/skills/figure-it-out/SKILL.md) | Write a custom, reviewable plan when no built-in playbook fits, such as a large migration or a task with several connected parts. Match the depth of the plan to the risk, test assumptions early, and record decisions. |

### Understanding code and context

| Skill | What it does |
| --- | --- |
| [`how`](plugins/red-builder/skills/how/SKILL.md) | Explain how a piece of code or a system works: its parts, the path a request or action takes at runtime, and where new code belongs. |
| [`why`](plugins/red-builder/skills/why/SKILL.md) | Explain why code or a system was built a certain way, using evidence such as commit history, comments, issues, docs, and past decisions. |
| [`teach`](plugins/red-builder/skills/teach/SKILL.md) | Help a person truly understand a piece of work by combining an explanation of how it operates with the reasons behind its design. |
| [`recall`](plugins/red-builder/skills/recall/SKILL.md) | Gather what happened recently on a topic from earlier conversations, the current state of files or systems, and shared notes, then give a compact brief of where things stand. |
| [`ketchup`](plugins/red-builder/skills/ketchup/SKILL.md) | Summarize, in everyday language, everything that has happened in this conversation since the user last wrote, and list each decision or action that is waiting on the user with enough detail for them to decide right away. |
| [`ketchup-video`](plugins/red-builder/skills/ketchup-video/SKILL.md) | Produce the same catch-up as ketchup, delivered as a short captioned video made of simple slides, followed by a written list of the decisions waiting on the user. |

### Explaining and clarifying

| Skill | What it does |
| --- | --- |
| [`bro`](plugins/red-builder/skills/bro/SKILL.md) | Restate the previous message in plain, everyday language with no jargon. |
| [`in-your-own-words`](plugins/red-builder/skills/in-your-own-words/SKILL.md) | Restate what you understand the user's goal and problem to be, so they can confirm or correct it. |
| [`reframe`](plugins/red-builder/skills/reframe/SKILL.md) | Give the user's description of what they are building more precise terms, borrowing established vocabulary from fields that solved similar problems, then rewrite the description with those terms. |
| [`sharpen`](plugins/red-builder/skills/sharpen/SKILL.md) | Make a task deeper rather than larger: find the real problem behind the request, remove unrelated scope, and rewrite the task as a clear prompt. |

### Design and review

| Skill | What it does |
| --- | --- |
| [`architect`](plugins/red-builder/skills/architect/SKILL.md) | Plan data types, function signatures, and how modules fit together before any implementation is written, and keep that plan in sync as the code grows. |
| [`arena`](plugins/red-builder/skills/arena/SKILL.md) | Produce several independent attempts at the same task, choose the strongest as the base, and bring in the best ideas from the others. |
| [`swarm`](plugins/red-builder/skills/swarm/SKILL.md) | Split a large job into independent pieces, run them in parallel with several helpers, collect every result, and combine them into one report. |
| [`interrogate`](plugins/red-builder/skills/interrogate/SKILL.md) | Review a change or design critically from several angles to find weaknesses, then keep only the findings that can be shown with a run, a test, or direct evidence. |
| [`blast-radius`](plugins/red-builder/skills/blast-radius/SKILL.md) | Map the parts of a project that depend on a change, including places outside the edited files, and confirm the change is safe by running checks instead of relying on reasoning alone. |
| [`correct`](plugins/red-builder/skills/correct/SKILL.md) | Find mistakes that keep happening in a project and make each one hard to repeat, preferring structural fixes, then types, then lint rules with helpful messages, then tests, and documentation last. |
| [`no-comments`](plugins/red-builder/skills/no-comments/SKILL.md) | Review code comments, remove ones that only repeat the code, fix or rewrite misleading ones, and turn claimed rules into names, types, or checks where possible. |
| [`no-prose`](plugins/red-builder/skills/no-prose/SKILL.md) | Find instructions written for agents that could be enforced by code, and replace them with types, lint rules, tests, or scripts; then trim the remaining text to what is actually needed. |

### Checking that it works

| Skill | What it does |
| --- | --- |
| [`tdd`](plugins/red-builder/skills/tdd/SKILL.md) | Describe the wanted behavior as a test that fails, then write code until it passes, when a quick local test is realistic. |
| [`create-verification-skill`](plugins/red-builder/skills/create-verification-skill/SKILL.md) | Create a project skill that checks an app the way a real user would, by driving its interface, command line, or service endpoints and confirming the results. |
| [`maintain-verification-skill`](plugins/red-builder/skills/maintain-verification-skill/SKILL.md) | Check a project's verification skill and its feature map against the code as it stands today, spot checks that are stale, missing, or too weak, and suggest corrections that have been confirmed by running them. |
| [`create-formal-verification-skill`](plugins/red-builder/skills/create-formal-verification-skill/SKILL.md) | Create a project skill that formally checks the most critical code, such as concurrency, retries, state machines, or parsers, using a model checker or proof tool suited to the language. |
| [`maintain-formal-verification-skill`](plugins/red-builder/skills/maintain-formal-verification-skill/SKILL.md) | Keep a project's formal checks aligned with its code after changes: locate the commits that altered verified code, revise the model, harness, or properties so they reflect the current behavior, run the checker again, and classify every failure as either an outdated model or a real defect. |
| [`statechart`](plugins/red-builder/skills/statechart/SKILL.md) | Check a formal model or proof and draw it as a diagram: for a TLA+ model, run TLC and show the shortest path to any bug; for a Lean proof, show its structure, gaps, and assumptions. |
| [`benchmark-checklist`](plugins/red-builder/skills/benchmark-checklist/SKILL.md) | Check that a performance measurement is trustworthy before reporting or acting on it: what limits it, how it was set up, errors, repeatability, and whether it measured the intended work. Use before reporting a speedup or regression. |

### Writing and learning

| Skill | What it does |
| --- | --- |
| [`unslop`](plugins/red-builder/skills/unslop/SKILL.md) | Remove wording that sounds machine-written from any text: filler, inflated claims, stock phrases, and empty summaries. |
| [`technical-writing`](plugins/red-builder/skills/technical-writing/SKILL.md) | Writing standard for technical documents: pick the right document type, write clear direct sentences, phrase instructions as plain steps, and use simple English that international readers understand. |
| [`typescript-best-practices`](plugins/red-builder/skills/typescript-best-practices/SKILL.md) | Recommended practices for safe and readable TypeScript. Use whenever a .ts or .tsx file is read or changed. |
| [`show-me-your-work`](plugins/red-builder/skills/show-me-your-work/SKILL.md) | Record decisions made during long or unattended work in a log that someone can review later, one entry per decision with what was chosen, why, the evidence, and the outcome. Kept local unless the user wants it shared. |
| [`reflect`](plugins/red-builder/skills/reflect/SKILL.md) | Review the work done in this conversation for lessons that will matter again, and propose a precise edit to an existing skill for each lesson. |
| [`make-bot-ui`](plugins/red-builder/skills/make-bot-ui/SKILL.md) | Build a custom page, dashboard, or set of buttons that wakes a bot through its webhook, keeping the webhook sender key on the server. |

### Website building and design

| Skill | What it does |
| --- | --- |
| [`website-audit`](plugins/red-builder/skills/website-audit/SKILL.md) | Audit a live website's speed, SEO, accessibility, security headers, mobile layout, and path to conversion, then turn the findings into a prioritized plan. |
| [`motion-design`](plugins/red-builder/skills/motion-design/SKILL.md) | Plan and build general website animation: hover and focus states, entrance transitions, micro-interactions, loading states, and page transitions, with reduced-motion support and smooth performance. For scroll-driven effects use scroll-motion. |
| [`scroll-motion`](plugins/red-builder/skills/scroll-motion/SKILL.md) | Build scroll-driven website motion: pinned scroll sections, parallax layers, sideways scrolling sections, self-drawing paths, and animated counters, with reduced-motion support and performance checks. |
| [`bilingual-check`](plugins/red-builder/skills/bilingual-check/SKILL.md) | Check websites that have English and Arabic or other right-to-left languages: translation completeness, right-to-left layout, fonts, links between language versions, and hreflang. |
| [`accessibility`](plugins/red-builder/skills/accessibility/SKILL.md) | Check a website's accessibility: color contrast, image descriptions, form labels, keyboard use, focus visibility, headings, and language attributes, and recommend fixes. |
| [`speed-fix`](plugins/red-builder/skills/speed-fix/SKILL.md) | Find what slows a page down and fix images, scripts, fonts, and layout shifts, then measure again to confirm the improvement. |
| [`image-optimize`](plugins/red-builder/skills/image-optimize/SKILL.md) | Compress images, give them the right sizes and formats, and add useful alt text, without visible quality loss. |
| [`broken-links`](plugins/red-builder/skills/broken-links/SKILL.md) | Find broken links, missing images, and redirect problems across a website, and report them with the pages where they appear. |
| [`launch-check`](plugins/red-builder/skills/launch-check/SKILL.md) | Run a final checklist before a website goes live: links, forms, mobile layout, titles and descriptions, images, analytics, legal pages, and the sitemap. Use before launch or a major release. |
| [`security-headers`](plugins/red-builder/skills/security-headers/SKILL.md) | Defensive check of a website's HTTP security headers and basic hardening settings, with recommended header values. Checks and hardening only. |

### Search, content, and monetization

| Skill | What it does |
| --- | --- |
| [`seo-check`](plugins/red-builder/skills/seo-check/SKILL.md) | Check a site's on-page and technical SEO: titles, meta descriptions, canonical links, sitemaps, robots rules, structured data, hreflang, and whether pages can be indexed. |
| [`search-report`](plugins/red-builder/skills/search-report/SKILL.md) | Turn Google Search Console and Analytics data into a short report on clicks, impressions, click-through rate, positions, top pages and queries, and pages that need work. |
| [`content-refresh`](plugins/red-builder/skills/content-refresh/SKILL.md) | Find thin, outdated, or underperforming pages and improve them with useful, accurate content, better structure, and internal links. |
| [`adsense-readiness`](plugins/red-builder/skills/adsense-readiness/SKILL.md) | Check whether a content website is ready for Google AdSense: original and sufficient content, required policy pages, clear navigation, ads.txt, and policy compliance. Use before applying to AdSense or after a rejection. |

### Publishing safely and approval

| Skill | What it does |
| --- | --- |
| [`safe-deploy`](plugins/red-builder/skills/safe-deploy/SKILL.md) | Publish changes to a live site safely: back up the current live version first, deploy only after approval, verify the live pages afterward, and keep a rollback ready. Use before any live deployment to Cloudflare Pages, Workers, or similar hosts. |
| [`rollback`](plugins/red-builder/skills/rollback/SKILL.md) | Restore the previous working version of a site or app when a change causes a problem, using the recorded previous deployment or a backup, then verify the restored site. |
| [`approval-first`](plugins/red-builder/skills/approval-first/SKILL.md) | Prepare changes, posts, messages, and submissions as drafts, show them to the user, and wait for approval before any publishing, posting, sending, live deployment, or submission. Use whenever work could become public or reach other people. |
| [`usage-saver`](plugins/red-builder/skills/usage-saver/SKILL.md) | Keep AI usage low while still finishing the work well: fewer, wider steps, targeted reads, limited parallel helpers, and no unnecessary reruns. |
| [`github-release`](plugins/red-builder/skills/github-release/SKILL.md) | Prepare a GitHub repository for release: README, license, demo, topics, description, and a clean file set. Publishing or pushing waits for the user's approval. |

### Clients and social

| Skill | What it does |
| --- | --- |
| [`client-handoff`](plugins/red-builder/skills/client-handoff/SKILL.md) | Prepare a clear summary of finished client work, with what was delivered, links, screenshots, access notes without secrets, and next steps. |
| [`proposal`](plugins/red-builder/skills/proposal/SKILL.md) | Draft a client proposal and price estimate for the user's review. Never sends it. |
| [`social-post`](plugins/red-builder/skills/social-post/SKILL.md) | Draft social media posts, threads, or replies for the user's approval. Never posts, schedules, or sends anything automatically. |

### Principles

| Skill | What it does |
| --- | --- |
| [`principle-attack-the-premise`](plugins/red-builder/skills/principle-attack-the-premise/SKILL.md) | Relevant when several fixes built on the same assumption have failed the same check. Write the assumption down and test it directly before trying another fix that relies on it. |
| [`principle-boundary-discipline`](plugins/red-builder/skills/principle-boundary-discipline/SKILL.md) | Relevant when adding validation, error handling, or adapters to outside systems. Check and convert outside data where it enters, and let internal code rely on clean, typed values. |
| [`principle-build-the-lever`](plugins/red-builder/skills/principle-build-the-lever/SKILL.md) | Relevant to repeated or error-prone work: edits, migrations, analyses, and checks. Make a script, codemod, generator, or written procedure that does the work or proves it, instead of doing it by hand. |
| [`principle-encode-lessons-in-structure`](plugins/red-builder/skills/principle-encode-lessons-in-structure/SKILL.md) | Use it when an instruction has to be repeated, or when the same correction comes up again. Turn the rule into a lint, type, check, or script so it no longer depends on someone remembering the text. |
| [`principle-exhaust-the-design-space`](plugins/red-builder/skills/principle-exhaust-the-design-space/SKILL.md) | Relevant when facing a new interface interaction or architecture choice with no existing example in the project. Build two or three different small prototypes and compare them before committing. |
| [`principle-experience-first`](plugins/red-builder/skills/principle-experience-first/SKILL.md) | Relevant when product, user experience, or feature scope choices come up. Favor what makes the product better for its users over what is easier to build, and prefer fewer well-finished features over many rough ones. |
| [`principle-explain-the-number`](plugins/red-builder/skills/principle-explain-the-number/SKILL.md) | Use it before taking a measurement, and before trusting, reporting, or acting on a measured figure such as a speedup, regression, latency, traffic count, or evaluation score. Identify what constrains the figure and confirm it measured the intended thing. |
| [`principle-fix-root-causes`](plugins/red-builder/skills/principle-fix-root-causes/SKILL.md) | Use it while debugging. Follow every symptom back to where the problem first began and repair it at that point. Adding a guard counts as a repair only if the situation it handles is valid in normal use. |
| [`principle-foundational-thinking`](plugins/red-builder/skills/principle-foundational-thinking/SKILL.md) | Relevant before writing logic: when choosing core data structures, deciding what to build first, or considering what concurrent parts share. Get the data model right so the rest of the code follows naturally. |
| [`principle-guard-the-context-window`](plugins/red-builder/skills/principle-guard-the-context-window/SKILL.md) | Relevant when working context grows: large outputs, long files, repeated reads, or many parallel helpers. Send bulky work to helpers and keep only summaries in the main thread. |
| [`principle-laziness-protocol`](plugins/red-builder/skills/principle-laziness-protocol/SKILL.md) | Use it while refactoring, judging how large a change should be, or feeling pulled toward new abstractions, layers, or extra parameters. Favor removing code and the smallest change that fully solves the problem. |
| [`principle-make-operations-idempotent`](plugins/red-builder/skills/principle-make-operations-idempotent/SKILL.md) | Relevant when designing commands, setup steps, jobs, or processing loops that may be interrupted and retried. Make each operation end in the same state no matter how many times or from what partial state it runs. |
| [`principle-migrate-callers-then-delete-legacy-apis`](plugins/red-builder/skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | Relevant when adding a new internal interface while old callers still use the previous one. Move the callers to the new interface and remove the old one in the same round of work, instead of keeping compatibility layers. |
| [`principle-minimize-reader-load`](plugins/red-builder/skills/principle-minimize-reader-load/SKILL.md) | Relevant when reviewing or shaping code that is hard to follow. Count the jumps between a question and its answer, and the state a reader must keep in mind; remove wrappers with one caller and narrow where data can change. |
| [`principle-model-the-domain`](plugins/red-builder/skills/principle-model-the-domain/SKILL.md) | Use it for logic that tracks state, or when code has many branches or repeats the same assumption about a data shape in several files. Represent the real states and rules of the domain directly in data and types. |
| [`principle-outcome-oriented-execution`](plugins/red-builder/skills/principle-outcome-oriented-execution/SKILL.md) | Use it during planned rewrites and migrations that have clear phases. Steer every phase toward the target design, and skip temporary compatibility code whose only purpose is to keep in-between states tidy. |
| [`principle-prove-it-works`](plugins/red-builder/skills/principle-prove-it-works/SKILL.md) | Relevant after finishing a task and before calling it done. Check the real result by running the feature, reading the actual value, or inspecting the output, not by relying on a proxy such as a successful compile or your own expectation. |
| [`principle-redesign-from-first-principles`](plugins/red-builder/skills/principle-redesign-from-first-principles/SKILL.md) | Relevant when adding a new requirement to an existing design. Consider how the design would look if the requirement had been known from the start, and reshape it toward that rather than bolting the requirement on. |
| [`principle-respect-approval`](plugins/red-builder/skills/principle-respect-approval/SKILL.md) | Relevant whenever deciding whether to continue or stop for the user. Go ahead with reversible internal work, and wait for the user's approval before publishing, posting, sending, deploying to live sites, pushing to shared repositories, deleting shared data, or submitting to a marketplace. |
| [`principle-separate-before-serializing-shared-state`](plugins/red-builder/skills/principle-separate-before-serializing-shared-state/SKILL.md) | Use it when parts running at the same time might write to one file, branch, key, or object. First try to remove the sharing by giving each part its own data; rely on locks or a single writer only when a single shared writer is truly required. |
| [`principle-sequence-verifiable-units`](plugins/red-builder/skills/principle-sequence-verifiable-units/SKILL.md) | Use it for work with many steps, such as sweeps, migrations, and runs of similar edits, and when arranging commits and pull requests. Divide the work into small pieces that each finish in a state you can check, check each piece before starting the next, and order delivery so a reviewer can follow the proof. |
| [`principle-subtract-before-you-add`](plugins/red-builder/skills/principle-subtract-before-you-add/SKILL.md) | Use it when planning something new, a refactor, or a rewrite. Clear out unused code, duplicate checks, and leftover references first, then build on the cleaner base. |
| [`principle-test-behavior-not-implementation`](plugins/red-builder/skills/principle-test-behavior-not-implementation/SKILL.md) | Use it whenever a test is written, changed, or kept. Check outcomes that callers or users can see, so the test breaks when that behavior breaks and still passes when only internal details change. |
| [`principle-type-system-discipline`](plugins/red-builder/skills/principle-type-system-discipline/SKILL.md) | Use it when designing types, reviewing signatures, or writing in any statically typed language. Make invalid states impossible to represent, give distinct meanings distinct types, convert outside data at the edges, handle every variant, and derive types from the authoritative schema. |

## Helper agents

| Agent | What it does |
| --- | --- |
| [`red-builder-worker`](plugins/red-builder/agents/red-builder-worker.md) | Carries out one clearly scoped part of a Red Builder task on local copies and returns a short, evidence-based report. |
| [`comment-reviewer`](plugins/red-builder/agents/comment-reviewer.md) | Reviews code comments and suggests which to remove, fix, keep, or replace with names, types, or checks. It does not edit files. |

## Repository layout

```
red-builder/
├── .cursor-plugin/
│   └── marketplace.json        # Marketplace manifest (owner: RAMZISS)
├── plugins/
│   └── red-builder/
│       ├── .cursor-plugin/
│       │   └── plugin.json     # Plugin manifest: name, version, logo, license
│       ├── agents/             # 2 helper agents
│       ├── assets/
│       │   └── logo.png        # Red Builder logo
│       ├── skills/             # 82 skills, including 22 playbooks
│       ├── LICENSE
│       └── README.md           # Full skill list with descriptions
├── scripts/
│   └── validate-template.mjs   # Structure and frontmatter checks
├── .github/                    # Issue templates and pull request template
├── docs/
│   └── banner.svg              # README banner
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── SECURITY.md
```

## Validation

Check the repository structure, manifests, and skill, agent, and playbook frontmatter:

```bash
node scripts/validate-template.mjs
```

A passing run ends with `Validation passed.` Notices about missing `hooks/hooks.json` or `mcp.json` are expected, because Red Builder does not use hooks or MCP servers.

This check confirms the files and metadata are in the expected format. It does not run the skills inside an app.

## Contributing and security

Contributions and clear bug reports are welcome. See [Contributing](CONTRIBUTING.md), [Security](SECURITY.md), [Code of Conduct](CODE_OF_CONDUCT.md), and the [Changelog](CHANGELOG.md).

## License

[MIT](LICENSE) © 2026 RAMZISS.

---

<div align="center">

**Built by RAMZISS** · [@ramz1ss](https://github.com/ramz1ss) · [@ramziss_](https://x.com/ramziss_) · [ramziss.com](https://ramziss.com)

</div>
