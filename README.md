# cheungsiupaang.github.io

Personal academic website for Zhaopeng Zhang, built with Jekyll and hosted on GitHub Pages.

## Local preview

```bash
bundle install
bundle exec jekyll serve
```

Open <http://localhost:4000>.

## Main content

- `_pages/about.md`: homepage sections
- `_includes/publications-list.html`: publication list shared by the homepage and `/publications/`
- `_publications/`: shared publication styles and previews for other papers
- `CV/zzp-CV.pdf`: downloadable CV

## Project media

| Paper | Page source | Media directory |
| --- | --- | --- |
| T-Mech | `_pages/tmech.md` | `files/safeplanning/` |
| RA-L | `_pages/onlineplanning.md` | `files/onlineplanning/` |
| T-IE | `_pages/maniplanning.md` | `files/maniplanning/` |

Each directory contains the publication card's `preview.gif`, paper figures in
`figures/`, and flight videos and posters in `videos/`. The project pages
link to IEEE Xplore. Keep manuscript and figure PDFs local.

Only compiled CV PDFs are tracked in `CV/`. The LaTeX sources, photo and
build files stay local.

Generated output belongs in `_site/` and is intentionally not tracked.
