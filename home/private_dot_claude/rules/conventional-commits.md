---
description: Use conventional commit format for all git commits
globs:
---

When committing changes, Claude must use the Conventional Commits format:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

Types:
- `feat` — new feature or functionality
- `fix` — bug fix
- `refactor` — code restructuring without behavior change
- `chore` — maintenance, dependencies, configs, tooling
- `docs` — documentation changes
- `style` — formatting, whitespace, missing semicolons (not CSS)
- `test` — adding or updating tests
- `ci` — CI/CD pipeline changes
- `perf` — performance improvements

Rules:
- Type and description are required, scope and body are optional
- Description is lowercase, imperative mood, no period at end
- Use scope when the change targets a specific area (e.g., `fix(git): ...`)
- Body explains "why", not "what" — keep it to 1-2 sentences
- Breaking changes get a `!` after the type: `feat!: remove legacy auth`
- AI attribution footer uses `Assisted-by:`, not `Co-Authored-By:`
