# tollgate-thoughts

Notes on TollGate: what we are building, where each piece stands, and where to start.

Published at https://c03rad0r.github.io/tollgate-thoughts/

## Editing

- `thoughts/*.md` — the notes. Frontmatter carries the title, description and status.
- `site/style.css` — the theme. Dark is the default; the toggle swaps the accents.
- `site/build.py` — the generator. Pandoc turns Markdown into HTML.

## Build locally

```bash
sudo apt install pandoc        # or your package manager
python3 site/build.py
python3 -m http.server -d site/public 8000
```

## Deploy

Push to `main`. The workflow in `.github/workflows/pages.yml` builds `site/public`
and deploys it to GitHub Pages.
