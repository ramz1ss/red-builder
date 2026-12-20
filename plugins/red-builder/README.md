# Red Builder

Red Builder is a plugin of skills for coding agents. It helps them understand a request, plan before writing, build carefully, check that the result really works, and improve websites for speed, search, accessibility, and design.

It also follows a clear approval rule: local, reversible work can go ahead, but publishing, posting, sending, deploying to a live site, pushing to a shared repository, and marketplace submissions wait for the user's approval.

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

## Playbooks

Playbooks live in `skills/red-builder-mode/playbooks/`:

- `authoring-a-skill`
- `bug-fix`
- `draft-for-approval`
- `evaluation`
- `feature`
- `investigation`
- `multi-phase`
- `pause-safely`
- `performance`
- `prototype`
- `pull-request-watch`
- `refactoring`
- `rollback`
- `runtime-forensics`
- `score-climb`
- `session-pickup`
- `shipping`
- `stacked-changes`
- `trace-forensics`
- `visual-parity`
- `website-improvement`
- `worktree-cleanup`

## Skills

### Starting and guiding the work

- `red-builder-mode`: Main entry point of Red Builder. Reads the request, restates the goal, picks the matching step-by-step playbook, and calls the supporting skills while keeping every publishing or sending step behind the user's approval. Use for /red-builder-mode or when the user asks to work in the Red Builder way.
- `red-builder-help`: Guide to Red Builder: setup, the /red-builder-mode entry point, and which skill, playbook, or principle fits a task. Use for /red-builder-help or when the user asks what Red Builder can do.
- `setup-red-builder`: Configure Red Builder's preferences: how much review and parallel work to use, default effort for each kind of task, and the user's approval rules. Writes a local settings file for review. Use for /setup-red-builder or to change Red Builder defaults.
- `automate-me`: Turn the way a user works into a personal working-mode skill: collect their stated preferences and repeated corrections, draft the skill, and show it for approval. Use for 'automate me' or 'make a mode that works like I do'.
- `figure-it-out`: Write a custom, reviewable plan when no built-in playbook fits, such as a large migration or a task with several connected parts. Match the depth of the plan to the risk, test assumptions early, and record decisions. Use for /figure-it-out or unfamiliar large tasks.

### Understanding code and context

- `how`: Explain how a piece of code or a system works: its parts, the path a request or action takes at runtime, and where new code belongs. Use for 'how does X work', walkthroughs before a change, or 'where should this go'.
- `why`: Explain why code or a system was built a certain way, using evidence such as commit history, comments, issues, docs, and past decisions. Use for 'why is it like this', design rationale, regressions, or postmortems.
- `teach`: Help a person truly understand a piece of work by combining an explanation of how it operates with the reasons behind its design. Use for 'teach me this', requests to really understand something, or explaining a change or subsystem.
- `recall`: Gather what happened recently on a topic from earlier conversations, the current state of files or systems, and shared notes, then give a compact brief of where things stand. Use for 'recall my work on X', 'where did I leave off', or before continuing paused work.
- `ketchup`: Summarize, in everyday language, everything that has happened in this conversation since the user last wrote, and list each decision or action that is waiting on the user with enough detail for them to decide right away. Use for /ketchup.
- `ketchup-video`: Produce the same catch-up as ketchup, delivered as a short captioned video made of simple slides, followed by a written list of the decisions waiting on the user. Use for /ketchup-video.

### Explaining and clarifying

- `bro`: Restate the previous message in plain, everyday language with no jargon. Use for 'bro', 'in plain words', or when a message was too technical.
- `in-your-own-words`: Restate what you understand the user's goal and problem to be, so they can confirm or correct it. Use for /in-your-own-words or before starting work whose goal could be read in more than one way.
- `reframe`: Give the user's description of what they are building more precise terms, borrowing established vocabulary from fields that solved similar problems, then rewrite the description with those terms. Use for /reframe or vague product descriptions.
- `sharpen`: Make a task deeper rather than larger: find the real problem behind the request, remove unrelated scope, and rewrite the task as a clear prompt. Use for /sharpen or when a request is broad or fuzzy.

### Design and review

- `architect`: Plan data types, function signatures, and how modules fit together before any implementation is written, and keep that plan in sync as the code grows. Use when asked to design or architect something, or for larger work where writing code first would settle on a poor structure.
- `arena`: Produce several independent attempts at the same task, choose the strongest as the base, and bring in the best ideas from the others. Use for /arena or when one attempt at a hard design, text, or implementation could lock in a weak result.
- `swarm`: Split a large job into independent pieces, run them in parallel with several helpers, collect every result, and combine them into one report. Use for /swarm, broad reviews, coverage across many files or pages, or exploring several options at once.
- `interrogate`: Review a change or design critically from several angles to find weaknesses, then keep only the findings that can be shown with a run, a test, or direct evidence. Use for 'challenge this', 'stress test this', or before an important change ships.
- `blast-radius`: Map the parts of a project that depend on a change, including places outside the edited files, and confirm the change is safe by running checks instead of relying on reasoning alone. Use when asked what a change might break, or when reviewing a small diff that feels risky.
- `correct`: Find mistakes that keep happening in a project and make each one hard to repeat, preferring structural fixes, then types, then lint rules with helpful messages, then tests, and documentation last. Use for /correct or after the user corrects the same kind of mistake again.
- `no-comments`: Review code comments, remove ones that only repeat the code, fix or rewrite misleading ones, and turn claimed rules into names, types, or checks where possible. Use for /no-comments or before a review.
- `no-prose`: Find instructions written for agents that could be enforced by code, and replace them with types, lint rules, tests, or scripts; then trim the remaining text to what is actually needed. Use for /no-prose or when agent instructions keep growing.

### Checking that it works

- `tdd`: Describe the wanted behavior as a test that fails, then write code until it passes, when a quick local test is realistic. Use when the user asks for test-first development, a failing test, or a regression test; also when a bug has an obvious small test.
- `create-verification-skill`: Create a project skill that checks an app the way a real user would, by driving its interface, command line, or service endpoints and confirming the results. Use for /create-verification-skill or when a project has no repeatable way to prove it works.
- `maintain-verification-skill`: Check a project's verification skill and its feature map against the code as it stands today, spot checks that are stale, missing, or too weak, and suggest corrections that have been confirmed by running them. Use for /maintain-verification-skill or to audit a verify skill.
- `create-formal-verification-skill`: Create a project skill that formally checks the most critical code, such as concurrency, retries, state machines, or parsers, using a model checker or proof tool suited to the language. Use for /create-formal-verification-skill, 'model-check this', or when tests are not enough.
- `maintain-formal-verification-skill`: Keep a project's formal checks aligned with its code after changes: locate the commits that altered verified code, revise the model, harness, or properties so they reflect the current behavior, run the checker again, and classify every failure as either an outdated model or a real defect. Use for /maintain-formal-verification-skill.
- `statechart`: Check a formal model or proof and draw it as a diagram: for a TLA+ model, run TLC and show the shortest path to any bug; for a Lean proof, show its structure, gaps, and assumptions. Use for /statechart.
- `benchmark-checklist`: Check that a performance measurement is trustworthy before reporting or acting on it: what limits it, how it was set up, errors, repeatability, and whether it measured the intended work. Use before reporting a speedup or regression.

### Writing and learning

- `unslop`: Remove wording that sounds machine-written from any text: filler, inflated claims, stock phrases, and empty summaries. Use for /unslop or before delivering writing.
- `technical-writing`: Writing standard for technical documents: pick the right document type, write clear direct sentences, phrase instructions as plain steps, and use simple English that international readers understand. Use for /technical-writing, and whenever you write or review documentation, READMEs, proposals, pull request descriptions, or commit messages.
- `typescript-best-practices`: Recommended practices for safe and readable TypeScript. Use whenever a .ts or .tsx file is read or changed.
- `show-me-your-work`: Record decisions made during long or unattended work in a log that someone can review later, one entry per decision with what was chosen, why, the evidence, and the outcome. Kept local unless the user wants it shared. Use for /show-me-your-work or multi-phase work.
- `reflect`: Review the work done in this conversation for lessons that will matter again, and propose a precise edit to an existing skill for each lesson. Use when the user says reflect.
- `make-bot-ui`: Build a custom page, dashboard, or set of buttons that wakes a bot through its webhook, keeping the webhook sender key on the server. Use when the user wants a control panel that triggers a bot.

### Website building and design

- `website-audit`: Audit a live website's speed, SEO, accessibility, security headers, mobile layout, and path to conversion, then turn the findings into a prioritized plan. Use for 'audit this site' or a general site health review.
- `motion-design`: Plan and build general website animation: hover and focus states, entrance transitions, micro-interactions, loading states, and page transitions, with reduced-motion support and smooth performance. For scroll-driven effects use scroll-motion. Use when a site needs animation.
- `scroll-motion`: Build scroll-driven website motion: pinned scroll sections, parallax layers, sideways scrolling sections, self-drawing paths, and animated counters, with reduced-motion support and performance checks. Use when a landing page, hero, or portfolio needs scroll animation or scrollytelling.
- `bilingual-check`: Check websites that have English and Arabic or other right-to-left languages: translation completeness, right-to-left layout, fonts, links between language versions, and hreflang. Use for bilingual or translated sites.
- `accessibility`: Check a website's accessibility: color contrast, image descriptions, form labels, keyboard use, focus visibility, headings, and language attributes, and recommend fixes. Use for accessibility reviews.
- `speed-fix`: Find what slows a page down and fix images, scripts, fonts, and layout shifts, then measure again to confirm the improvement. Use for slow pages or poor Core Web Vitals.
- `image-optimize`: Compress images, give them the right sizes and formats, and add useful alt text, without visible quality loss. Use for heavy pages or before launch.
- `broken-links`: Find broken links, missing images, and redirect problems across a website, and report them with the pages where they appear. Use for link checks or after content changes.
- `launch-check`: Run a final checklist before a website goes live: links, forms, mobile layout, titles and descriptions, images, analytics, legal pages, and the sitemap. Use before launch or a major release.
- `security-headers`: Defensive check of a website's HTTP security headers and basic hardening settings, with recommended header values. Checks and hardening only. Use for security header reviews.

### Search, content, and monetization

- `seo-check`: Check a site's on-page and technical SEO: titles, meta descriptions, canonical links, sitemaps, robots rules, structured data, hreflang, and whether pages can be indexed. Use for SEO reviews or after SEO changes.
- `search-report`: Turn Google Search Console and Analytics data into a short report on clicks, impressions, click-through rate, positions, top pages and queries, and pages that need work. Use for search performance reports.
- `content-refresh`: Find thin, outdated, or underperforming pages and improve them with useful, accurate content, better structure, and internal links. Use for content updates or pages that lost search traffic.
- `adsense-readiness`: Check whether a content website is ready for Google AdSense: original and sufficient content, required policy pages, clear navigation, ads.txt, and policy compliance. Use before applying to AdSense or after a rejection.

### Publishing safely and approval

- `safe-deploy`: Publish changes to a live site safely: back up the current live version first, deploy only after approval, verify the live pages afterward, and keep a rollback ready. Use before any live deployment to Cloudflare Pages, Workers, or similar hosts.
- `rollback`: Restore the previous working version of a site or app when a change causes a problem, using the recorded previous deployment or a backup, then verify the restored site. Use when a deployment breaks a live site.
- `approval-first`: Prepare changes, posts, messages, and submissions as drafts, show them to the user, and wait for approval before any publishing, posting, sending, live deployment, or submission. Use whenever work could become public or reach other people.
- `usage-saver`: Keep AI usage low while still finishing the work well: fewer, wider steps, targeted reads, limited parallel helpers, and no unnecessary reruns. Use when the user cares about usage or before starting large or parallel work.
- `github-release`: Prepare a GitHub repository for release: README, license, demo, topics, description, and a clean file set. Publishing or pushing waits for the user's approval. Use when readying a project for GitHub or a release.

### Clients and social

- `client-handoff`: Prepare a clear summary of finished client work, with what was delivered, links, screenshots, access notes without secrets, and next steps. Use when handing work to a client.
- `proposal`: Draft a client proposal and price estimate for the user's review. Never sends it. Use when preparing an offer for a client or a freelance marketplace.
- `social-post`: Draft social media posts, threads, or replies for the user's approval. Never posts, schedules, or sends anything automatically. Use when the user wants a post for X or another platform.

### Principles

- `principle-attack-the-premise`: Relevant when several fixes built on the same assumption have failed the same check. Write the assumption down and test it directly before trying another fix that relies on it.
- `principle-boundary-discipline`: Relevant when adding validation, error handling, or adapters to outside systems. Check and convert outside data where it enters, and let internal code rely on clean, typed values.
- `principle-build-the-lever`: Relevant to repeated or error-prone work: edits, migrations, analyses, and checks. Make a script, codemod, generator, or written procedure that does the work or proves it, instead of doing it by hand.
- `principle-encode-lessons-in-structure`: Use it when an instruction has to be repeated, or when the same correction comes up again. Turn the rule into a lint, type, check, or script so it no longer depends on someone remembering the text.
- `principle-exhaust-the-design-space`: Relevant when facing a new interface interaction or architecture choice with no existing example in the project. Build two or three different small prototypes and compare them before committing.
- `principle-experience-first`: Relevant when product, user experience, or feature scope choices come up. Favor what makes the product better for its users over what is easier to build, and prefer fewer well-finished features over many rough ones.
- `principle-explain-the-number`: Use it before taking a measurement, and before trusting, reporting, or acting on a measured figure such as a speedup, regression, latency, traffic count, or evaluation score. Identify what constrains the figure and confirm it measured the intended thing.
- `principle-fix-root-causes`: Use it while debugging. Follow every symptom back to where the problem first began and repair it at that point. Adding a guard counts as a repair only if the situation it handles is valid in normal use.
- `principle-foundational-thinking`: Relevant before writing logic: when choosing core data structures, deciding what to build first, or considering what concurrent parts share. Get the data model right so the rest of the code follows naturally.
- `principle-guard-the-context-window`: Relevant when working context grows: large outputs, long files, repeated reads, or many parallel helpers. Send bulky work to helpers and keep only summaries in the main thread.
- `principle-laziness-protocol`: Use it while refactoring, judging how large a change should be, or feeling pulled toward new abstractions, layers, or extra parameters. Favor removing code and the smallest change that fully solves the problem.
- `principle-make-operations-idempotent`: Relevant when designing commands, setup steps, jobs, or processing loops that may be interrupted and retried. Make each operation end in the same state no matter how many times or from what partial state it runs.
- `principle-migrate-callers-then-delete-legacy-apis`: Relevant when adding a new internal interface while old callers still use the previous one. Move the callers to the new interface and remove the old one in the same round of work, instead of keeping compatibility layers.
- `principle-minimize-reader-load`: Relevant when reviewing or shaping code that is hard to follow. Count the jumps between a question and its answer, and the state a reader must keep in mind; remove wrappers with one caller and narrow where data can change.
- `principle-model-the-domain`: Use it for logic that tracks state, or when code has many branches or repeats the same assumption about a data shape in several files. Represent the real states and rules of the domain directly in data and types.
- `principle-outcome-oriented-execution`: Use it during planned rewrites and migrations that have clear phases. Steer every phase toward the target design, and skip temporary compatibility code whose only purpose is to keep in-between states tidy.
- `principle-prove-it-works`: Relevant after finishing a task and before calling it done. Check the real result by running the feature, reading the actual value, or inspecting the output, not by relying on a proxy such as a successful compile or your own expectation.
- `principle-redesign-from-first-principles`: Relevant when adding a new requirement to an existing design. Consider how the design would look if the requirement had been known from the start, and reshape it toward that rather than bolting the requirement on.
- `principle-respect-approval`: Relevant whenever deciding whether to continue or stop for the user. Go ahead with reversible internal work, and wait for the user's approval before publishing, posting, sending, deploying to live sites, pushing to shared repositories, deleting shared data, or submitting to a marketplace.
- `principle-separate-before-serializing-shared-state`: Use it when parts running at the same time might write to one file, branch, key, or object. First try to remove the sharing by giving each part its own data; rely on locks or a single writer only when a single shared writer is truly required.
- `principle-sequence-verifiable-units`: Use it for work with many steps, such as sweeps, migrations, and runs of similar edits, and when arranging commits and pull requests. Divide the work into small pieces that each finish in a state you can check, check each piece before starting the next, and order delivery so a reviewer can follow the proof.
- `principle-subtract-before-you-add`: Use it when planning something new, a refactor, or a rewrite. Clear out unused code, duplicate checks, and leftover references first, then build on the cleaner base.
- `principle-test-behavior-not-implementation`: Use it whenever a test is written, changed, or kept. Check outcomes that callers or users can see, so the test breaks when that behavior breaks and still passes when only internal details change.
- `principle-type-system-discipline`: Use it when designing types, reviewing signatures, or writing in any statically typed language. Make invalid states impossible to represent, give distinct meanings distinct types, convert outside data at the edges, handle every variant, and derive types from the authoritative schema.

## Helper agents

- `red-builder-worker`: carries out one scoped part of a task and reports back.
- `comment-reviewer`: reviews code comments and suggests what to remove, fix, or keep.

## License

MIT. See [LICENSE](LICENSE).

Built by RAMZISS
