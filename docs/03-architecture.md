# Architecture: static site on GitHub Pages

Status: **implemented, not yet deployed** (2026-11-22)

## Requirements (from the organizers)

- Very low traffic. The site advertises one annual event of about 100 attendees.
- Main uses: (1) announce the event and practical info, (2) show the schedule, (3) registration plus the registrant/payment list, (4) a photo gallery afterwards.
- Gets updated once a year, mostly text, dates, fees and the program.
- Must be free or near free, and must not depend on one person's login.

## Decision

A **static site on GitHub Pages**, built with **Hugo** (extended, ≥ 0.163) and deployed by GitHub Actions on every push to `main`. The workflow mirrors the sibling `lilas-solutions.github.io` project. Differences: the Hugo version is pinned to match local, there's no theme submodule (custom layouts, nothing external to break), and the timezone is America/Santiago.

Why Hugo (decided 2026-11-22, Astro also considered):
- A single binary with no `node_modules`. That matters for a site touched once a year.
- The maintainer already knows Hugo.
- Data files, Markdown and built-in image processing cover every need. The only JS is ~40 lines on the registrant list page.

## Content model (implemented)

```
data/
  edicion.yaml        # edition number, dates, venue, open/closed flags, form URLs,
                      # fees (alternatives I–IV), deadlines, contacts, bank, inscritos_csv
  programa.yaml       # day → [{hora, titulo, expositor, lugar, tipo}]
  alimentacion.yaml   # day → meals → items
  apoyos.yaml         # supporter name + logo file (+ optional web)
content/
  *.md                # one page each; prose + shortcodes that render the data
  galeria/<año>/      # page bundle: index.md + photos
layouts/
  baseof.html, home.html, page.html, 404.html
  galeria/section.html, galeria/page.html
  _partials/          # header, footer, page-hero, clp (peso formatting), boton-inscripcion
  _shortcodes/        # aranceles, datos-banco, programa, menu-alimentacion, apoyos,
                      # organizadores, inscritos, estado-inscripcion, postula-charla, ...
assets/css/main.css, assets/images/
```

`inscripciones.abiertas` in `edicion.yaml` toggles every "Inscríbete" button site-wide. Today that's hand-edited text on 6+ Wix pages.

URLs keep the old Wix slugs (`/donde-y-como-llegar/`, `/inscripcion/`, `/lista-de-inscritos/`, ...). Old pages that were removed redirect via Hugo aliases: `/general-3/` → `/galeria/`, `/desarrolloprograma/` → `/programa/`, `/coming-soon-01/` → `/`.

## Dynamic parts (no backend)

| Need | Solution |
|---|---|
| Registration | Google Form (as today), linked from the site |
| Registrant list + payment status | The Form's linked Google Sheet. A "public" tab shows only name + payment status, published to the web as CSV, and the page fetches and renders it client-side. Alternative: a plain iframe of the published sheet. **Never publish the raw responses tab.** |
| Talk/workshop proposals | Google Form (as today) |
| Contact | `mailto:` links (simplest), or a free form service later if needed |
| Schedule | `programa.yaml` (static, rebuilt on edit). Alternatively a published Sheet if organizers prefer editing there. |

## Hosting & domain

- **Repo ownership:** [telescoperos-ricardo-gonzalez/camtrgweb](https://github.com/telescoperos-ricardo-gonzalez/camtrgweb), a public repo in an organization owned by the group (Pages is free for public repos). Keep 2+ board members as org owners so access is never lost again.
- **Custom domain:** `www.camtrg.cl` as primary, with the apex redirecting. GitHub Pages needs:
  - apex `camtrg.cl`: A records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
  - `www`: CNAME → `telescoperos-ricardo-gonzalez.github.io`
  - Enable "Enforce HTTPS" in Pages settings after DNS propagates. Verify the domain in GitHub to prevent takeover.
- **DNS provider:** the domain currently uses Wix nameservers, and those records go away when Wix is dropped. As far as I know, NIC Chile only stores the nameserver delegation and does not host DNS records (verify this). So the domain needs a DNS host: **Cloudflare (free)** is the usual choice. Steps: add `camtrg.cl` to Cloudflare, create the records above (DNS-only / grey cloud is fine), then Paula changes the nameservers at nic.cl to Cloudflare's.
- **Custom domain with Actions deploy:** set it in repo Settings → Pages. A `CNAME` file in the repo is ignored by Actions-based deploys.
- **Cutover order:** site live at `telescoperos-ricardo-gonzalez.github.io/camtrgweb/` → Cloudflare zone ready → switch nameservers at NIC Chile → confirm HTTPS → cancel Wix Premium.

## Open points

- Who in the group will edit content after launch? This decides whether editing YAML/Markdown on github.com is enough, or whether a git-backed CMS (e.g. Decap/Sveltia) is worth adding later.
- Which account owns the Google Forms/Sheets today?
- Is the program schedule easier for organizers to keep in a Sheet?
