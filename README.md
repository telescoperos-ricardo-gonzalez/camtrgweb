# camtrg.cl

Website for the **Campamento Científico Astronómico TRG**: a [Hugo](https://gohugo.io) static site, deployed to GitHub Pages by GitHub Actions.

## Run locally

Requires Hugo **extended**, version 0.163 or newer (uses `hugo.Data`, `locale` and per-format image quality).

```sh
hugo server        # http://localhost:1313, live reload
hugo --gc --minify # production build into ./public
```

## Yearly update checklist

Almost everything for a new edition lives in `data/`:

1. **`data/edicion.yaml`**: edition number, year, dates, venue, fees, deadlines, contacts, form links. Never put bank details here: the repo is public, and they are emailed to registrants only.
   - Set `inscripciones.abiertas: true` to switch on the "Inscríbete" buttons site-wide, and back to `false` to close.
   - Same for `charlas.abiertas` (talk/workshop proposals).
   - Set `inscritos_csv` to the published-CSV URL of the public tab of the registration sheet (see below).
2. **`data/programa.yaml`**: schedule per day.
3. **`data/alimentacion.yaml`**: menu per day.
4. **`data/apoyos.yaml`**: supporter logos (image files go in `assets/images/apoyos/`).
5. Prose pages in `content/*.md` (welcome text, directions, accommodation…). Search for the old year.
6. Images: put the files in `assets/images/`. The home page poster (`afiche`, empty = hidden) and hero photo (`portada`) are set in `data/edicion.yaml`; the social sharing image is `ogImage` in `hugo.toml`.
7. After the event: create `content/galeria/<año>/index.md` and drop the photos next to it. Hugo resizes them.

## Visual themes

There are two themes, **Noche** (dark night sky) and **Clásico** (the old Wix site's colors, cleaned up). They're set in `hugo.toml`:

```toml
tema = "noche"        # or "clasico"
selectorTema = false  # true = floating switcher and ?tema= preview links
```

The switcher is off, so visitors always get Noche. To test themes locally without changing the file, run `HUGO_PARAMS_SELECTORTEMA=true hugo server` (PowerShell: `$env:HUGO_PARAMS_SELECTORTEMA="true"; hugo server`) and use the switcher or `?tema=clasico`. Details are in [docs/04-visual-identity.md](docs/04-visual-identity.md).

## Registrant list (Google Sheets)

The registration Google Form writes to a Google Sheet. To show the list on `/lista-de-inscritos/`:

1. In the sheet, add a tab (e.g. `publica`) with **only public columns**, built from the responses tab with formulas. For example: `Nombre`, `Alternativa`, `Abono`, `Saldo`.
2. **File → Share → Publish to web** → choose that tab only → format **CSV** → publish.
3. Paste the URL into `inscritos_csv` in `data/edicion.yaml`.

Never publish the raw responses tab, because it holds emails, phone numbers and so on.

## Deploy

Repo: https://github.com/telescoperos-ricardo-gonzalez/camtrgweb. Every push to `main` runs [.github/workflows/hugo.yml](.github/workflows/hugo.yml) and publishes to GitHub Pages.

One-time setup on GitHub:
1. Settings → Pages → **Source: GitHub Actions**.
2. Settings → Pages → **Custom domain**: `www.camtrg.cl` (with the Actions deploy, the domain is set here; a `CNAME` file is not used).
3. Once DNS points to GitHub (see [docs/03-architecture.md](docs/03-architecture.md)), tick **Enforce HTTPS**.

## Layout

```
data/        per-edition content (YAML)
content/     pages (Markdown + shortcodes), galeria/<año>/ photo bundles
layouts/     templates: baseof/home/page, _partials, _shortcodes, galeria/
assets/      css/main.css, images/ (processed by Hugo)
static/      favicon
docs/        research and decisions
recovered/   content scraped from the old Wix site (source material, not served)
```
