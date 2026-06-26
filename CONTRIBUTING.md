# Contributing

Thanks for helping improve **Claude Code Brand Skills**. The bar is simple: keep it beginner-friendly and keep the pattern consistent.

## The pattern (never break it)

> **1 skill = 1 folder + 1 `SKILL.md`.** Shared brand info goes in `_brand/`. Add `templates/` and `reference/` only when a skill needs them.

## Adding a new skill

1. Copy an existing skill folder under `.claude/skills/` and rename it (lowercase-with-hyphens).
2. Rewrite its `SKILL.md`:
   - Valid frontmatter — `name` (matches the folder) and a clear, specific `description`.
   - Numbered instructions that reference `_brand/` where relevant.
3. Add `templates/` or `reference/` files only if the skill genuinely needs them.
4. Add a row to the **skills table** in [`README.md`](README.md).
5. Test it in Claude Code with `/your-skill-name`.

## Style

- Match the brand voice in `_brand/brand-voice.md`: specific, plain, no hype.
- Keep `SKILL.md` short — push long facts into `reference/`.
- Use placeholder text (`_Replace_`) in templates so users know what to fill in.

## Pull requests

- One skill or one focused fix per PR.
- Describe what changed and why in the PR body.
- Run a quick read-through: would a complete beginner understand it?
