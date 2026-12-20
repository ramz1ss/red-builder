---
name: blast-radius
description: "Map the parts of a project that depend on a change, including places outside the edited files, and confirm the change is safe by running checks instead of relying on reasoning alone. Use when asked what a change might break, or when reviewing a small diff that feels risky."
---

# Blast radius

## Steps

1. Read the change and list what it alters: functions, types, data formats, config, routes, styles, or shared files.
2. Search for everything that uses those items: callers, imports, templates, tests, scripts, other pages, and external consumers.
3. For each dependent, judge whether the change could alter its behavior, and how.
4. Prove the key safety claims by running them: tests, builds, type checks, or opening the affected pages.
5. Report: affected areas, what was checked and how, what remains unchecked, and any risk that needs the user's attention before shipping.
