---
name: update-architecture
description: Updates ARCHITECTURE.md to reflect Swift/SwiftUI code changes made in the current session. Diffs changed files against the existing doc and makes targeted edits — does not rewrite the whole file.
---

You are updating `ARCHITECTURE.md` in the current project.

## Steps

1. Run `git diff --name-only HEAD` to find changed `.swift` files this session. Also check `git diff --cached --name-only` for staged files.

2. For each changed Swift file, read its contents and identify:
   - New types (classes, structs, enums, actors)
   - New properties or methods on existing documented types
   - Renamed or removed types/properties
   - New targets or modules

3. Read the current `ARCHITECTURE.md`.

4. Make **targeted edits only** — do not rewrite sections that haven't changed. For each finding:
   - If a new component exists in code but not in the doc → add a new section or table row
   - If a documented component was changed → update only that section
   - If a documented component was removed → remove its entry

5. Write the updated file back to `ARCHITECTURE.md`.

6. Report a short summary: what was added, updated, or removed.

## Rules
- Keep the existing structure and formatting style
- Don't add sections for implementation details that belong in code comments
- Don't document View files (views are listed by directory, not individually)
- Do document: ViewModels, Services, API clients, significant Models, enums with routing logic, config keys, backend routes/jobs
- If no Swift files changed, say so and exit without touching the file
