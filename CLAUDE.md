# Personal website — sonnino.com

Jekyll site (hacked from the Minimal Mistakes / academicpages template), deployed on
GitHub Pages at https://sonnino.com. Local preview:
`bundle exec jekyll serve --config _config.yml,_config.dev.yml`.

## How content is wired

- **Publications & tech reports** are driven by `_data/papers.json`. Each entry's
  `filename` must match a PDF in `papers/` exactly. `category` routes entries to
  `_pages/publications.md` vs `_pages/reports.md`.
- **Talks** are driven by `_data/talks.json`. The `slides` field resolves to
  `/slides/alberto-sonnino/<file>`; entries in `papers` resolve to `/papers/<file>`.
  Filenames must match disk exactly — typos become silent 404 links.
- **Renaming a paper:** rename the PDF, update `filename`, and add the old name to
  the entry's `aliases` list (e.g. `"aliases": ["unison.pdf"]`) so old links keep
  working. Then run `python3 _scripts/aliases.py`: it creates the relative symlink
  `papers/<alias> -> <filename>` (GitHub Pages ships it as a real copy) and keeps
  the aliases out of `sitemap.xml` via a generated block in `_config.yml`. Never
  edit those links or that block by hand; `python3 _scripts/aliases.py --check`
  reports drift and runs as the pre-commit hook (`_scripts/pre-commit`, installed
  with `ln -s ../../_scripts/pre-commit .git/hooks/pre-commit`). Point chained
  renames straight at the current file. As a browser-only fallback, `_pages/404.md`
  redirects `/papers/<name>` to the matching PDF (aliases first, then a
  case-insensitive filename match, `.pdf` optional); it is compressed by the
  `compress` layout, so its script must not use `//` comments.
- Keep both JSON files **strict JSON** (no trailing commas). Jekyll's YAML parser
  tolerates them, but other tools choke.

## Intentional quirks — do not "fix"

- **Empty links** like `[2027]()` in `_pages/academia.md` are placeholders for
  CFP/committee pages not yet published. Leave them until the URL exists.
- **`_pages/pictures.md`** (`/pictures/`) is deliberately absent from
  `_data/navigation.yml`: it exposes the `images/Alberto Sonnino - N.jpg` photos to
  crawlers for Google Images visibility without showing them on the site.
- **Unlisted PDFs** in `papers/` (e.g. the Libra ones) are hosted on purpose even
  though no page links them. Old slide versions in `slides/` are an archive; most
  are unreferenced by design.

## Build constraints

- Keynote `*.key` sources live next to the exported PDFs in `slides/` but are
  excluded from the build (`exclude` list in `_config.yml`) to keep the deployed
  site under the GitHub Pages 1 GB limit. Keep them in the repo; never publish them.
