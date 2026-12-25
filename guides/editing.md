# Pages, links and shared layout

- Use `content/index.md` for Home and `content/<slug>/index.md` for `/<slug>/`. Give each page one plain `# Title` line and separate Markdown blocks with blank lines.
- To add a project, create `content/projects/<slug>/index.md`. Add a list item to `content/projects/index.md` and optionally feature it on Home. Follow the existing pattern of a linked title followed by a short description.
- Use root-relative links such as `/projects/` and `/chip.svg`. The generator adds the production prefix. Preserve existing URLs and keep approved contact details on the Contact page.
- Edit shared navigation, the document head and footer in `template.html`. Preserve `{{ Title }}` and `{{ Content }}`.
- Put styles in `static/index.css` and images in `static/`. Link to assets from the site root, omitting `static/` from the URL.
