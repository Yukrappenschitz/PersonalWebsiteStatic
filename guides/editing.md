# Pages, links and shared layout

- Use `content/index.md` for Home and `content/<slug>/index.md` for `/<slug>/`. Give each page one plain `# Title` line and separate Markdown blocks with blank lines.
- To add a project, create `content/projects/<slug>/index.md`. Add a list item to `content/projects/index.md` and optionally feature it on Home. Put the diagram from `/images/home/` first, then the linked title, short description and optional GitHub link. The title is the primary action and GitHub is secondary.
- Home Server shares `/images/home/home-server.svg` across both cards and the project heading via CSS. Services run on Proxmox VE. Only backups go off-site. Keep the two cards’ alt text consistent.
- Use root-relative links such as `/projects/` and `/chip.svg`. The generator adds the production prefix. Preserve existing URLs and keep approved contact details on the Contact page.
- Edit shared navigation, the document head and footer in `template.html`. Preserve `{{ Title }}` and `{{ Content }}`.
- Put styles in `static/index.css` and images in `static/`. Link to assets from the site root, omitting `static/` from the URL.
