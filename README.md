# DGGS4EDU Website

Public landing page and materials hub for **DGGS4EDU** (*Discrete Global Grid Systems: Open Education Materials and a Living European Research Agenda*), funded as an [AGILE](https://agile-gi.eu/) initiative (January 2027 – July 2028).

<img src="static/images/dggs4edu-lg.jpeg" alt="DGGS4EDU logo" width="300" />

## Requirements

- [Hugo](https://gohugo.io/) extended edition (tested with `v0.151.0+extended`)

No external theme submodule or Node toolchain is required; layouts and stylesheets live directly inside this repository.

## Local preview and build

Run a local development server with live reload:

```bash
hugo server -D
```

Build the static site into `public/`:

```bash
hugo --gc --minify
```

## Updating configuration and content

- **Site configuration (`hugo.toml`)**: Update `baseURL` and `params.repoUrl` to match the final GitHub Pages URL and repository before publishing.
- **Structured tables (`data/`)**:
  - `data/facts.yaml`: status callout and key-value fact table on the home page
  - `data/modules.yaml`: planned and published teaching module table on `/materials/`
  - `data/team.yaml`: organisers and invited keynote speaker table on `/about/`
- **Section pages (`content/`)**: Edit `_index.md` files for prose updates, or add child pages such as `content/workshops/2027-foss4g.md`, `content/materials/module-01.md`, or `content/research-agenda/v0-1.md` to expand the collation hub automatically.

## Deployment

`.github/workflows/hugo.yml` builds and deploys the site to GitHub Pages on pushes to `main`. In the GitHub repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.

## Licence

Unless noted otherwise, website text and educational documentation are intended for open reuse under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
