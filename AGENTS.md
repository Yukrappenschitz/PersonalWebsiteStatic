# PersonalWebsiteStatic

This portfolio uses a custom Python static site generator with its own Markdown-to-HTML parser. Read only the guides relevant to the task.

## Working agreements

- Never expose sensitive or unapproved personal information.
- You may stage and commit task-related changes locally. **Never push.** Only the owner pushes to remotes.
- Keep changes clear. Preserve existing behavior, style, educational comments and unrelated work.
- Avoid unnecessary files and remove temporary files created during the task.
- Discuss new dependencies and major architectural changes first.
- Explain what changed, why and how to reproduce it. For significant changes, summarize checks and documentation updates needed.

## Commit messages

Start with a category and number, then a short summary (e.g. `C.1 Update the contact page`). Check Git history and number each category independently from 1.

- `A` — Architecture, parser, generator, build tooling and repository structure.
- `B` — Documentation, guides and project instructions.
- `C` — Website pages, content, templates, styles and assets.

## Website editing

Edit `content/`, `template.html` and `static/` as requested. Verify parser support before using new Markdown syntax. Never hand-edit `docs/`.

[Pages, links and shared layout](guides/editing.md)

## Design and verification

Keep pages dark, readable, responsive and accessible. Check affected links and layouts across pages.

[Design and verification guide](guides/design-and-verification.md)

## Generator and builds

Change the generator only on explicit request. Leave previews, builds and deployment to the owner.

[Generator, builds and tests](guides/generator.md)
