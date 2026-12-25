# Generator, builds and tests

## Rendering

The generator uses Python 3.13+ and the standard library.

1. `src/main.py` selects the base path and calls `copy_static.py` to replace `docs/` with a fresh copy of `static/`.
2. `src/gencontent.py` walks `content/` recursively, mapping each `.md` file to `.html` under the same relative path in `docs/`.
3. `markdown_blocks.py` splits blocks on blank lines. `inline_markdown.py` parses inline formatting, links and images. The node classes in `textnode.py` and `htmlnode.py` turn the result into HTML.
4. `gencontent.py` fills `{{ Title }}` from the first line starting with `# ` and `{{ Content }}` from the rendered page, including its heading. It then rewrites `href="/` and `src="/` using the base path.

## Owner-run commands

Both scripts run from the repository root and replace `docs/`.

- `bash main.sh` builds for `/` and serves `http://localhost:8888/`. Stop with Ctrl+C and rerun after edits.
- `bash build.sh` builds for `/PersonalWebsiteStatic/`. Run it last before publishing because preview resets the base path.

## Regression checks

For requested generator changes, add focused tests under `src/tests/`. Run `PYTHONPATH=src python3 -m unittest discover -s src/tests` from the root so Python can import the generator modules.

Check that links and assets work under both base paths, including on nested pages. Report any checks that still require the owner's build or preview.
