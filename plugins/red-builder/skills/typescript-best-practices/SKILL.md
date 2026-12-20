---
name: typescript-best-practices
description: "Recommended practices for safe and readable TypeScript. Use whenever a .ts or .tsx file is read or changed."
---

# TypeScript best practices

- Turn on `strict` mode, including `noUncheckedIndexedAccess` where possible.
- Avoid `any`. Use `unknown` for outside data and narrow it with checks or a schema validator.
- Model choices with discriminated unions instead of several optional flags.
- Use `readonly` for data that should not change.
- Let TypeScript infer local types; write types on exported function signatures.
- Handle every variant in a `switch` and use a `never` check so new variants cause a compile error.
- Prefer `async`/`await` and handle rejected promises.
- Avoid non-null assertions (`!`) unless the reason is proven nearby.
- Keep modules small, with clear exports and no circular imports.
- In React, type props explicitly, keep components pure, and list effect dependencies correctly.
- Run the type checker and linter after edits.
