# Oscar Tisnado (`otisnado.com`)

Personal homepage built with [bxSites](https://bxsites.io) (BoxLang static site generator) and deployed to GitHub Pages.

## Local Development

Requires [BoxLang](https://boxlang.io) with the `bx-sites` module installed (`install-bx-module bx-sites` or `box install bx-sites`).

```bash
# Serve locally with live reload
bxSites serve

# Build static output into site/
bxSites build

# Lint and audit content
bxSites lint
bxSites audit
```

## Deployment

Pushes to `main` automatically build `src/` with `bxSites build` and deploy `site/` to the `gh-pages` branch via [`.github/workflows/pages.yml`](.github/workflows/pages.yml) for `otisnado.com`.
