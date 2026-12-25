# PersonalWebsiteStatic

This portfolio uses a custom Python static site generator with its own Markdown-to-HTML parser. Keep details in `guides/` and read only relevant guides.

## Working agreements

- Never expose sensitive or unapproved personal information.
- You may stage and commit task-related changes locally. Follow the [commit guide](guides/commit-messages.md). **Never push.**
- Keep changes clear. Preserve existing behavior, style, educational comments and unrelated work.
- Avoid unnecessary files and remove temporary files created during the task.
- Discuss new dependencies and major architectural changes first.
- Explain what changed, why and how to reproduce it. For significant changes, summarize checks and documentation updates needed.

## Website editing

Edit `content/`, `template.html` and `static/` as requested. Verify parser support before using new Markdown syntax. Never hand-edit `docs/`.

[Pages, links and shared layout](guides/editing.md)

## Design and verification

Keep pages dark, readable, responsive and accessible. Check affected links and layouts across pages.

[Design and verification guide](guides/design-and-verification.md)

## Generator and builds

Change the generator only on explicit request. Leave previews, builds and deployment to the owner.

[Generator, builds and tests](guides/generator.md)
