# camtrgweb

New website for **CAM TRG**, the annual "Campamento Científico Astronómico" run by the amateur astronomy group *Agrupación Telescoperos Ricardo González (TRG)*, hosted in 2027 (XIII edition) by Agrupación Astronómica Aconcagua at Observatorio Pocuro (Calle Larga, Región de Valparaíso, Chile). The 2026 edition (XII) was held at Complejo Turístico Valle del Sol (Carén, Región de Coquimbo). The audience is Spanish-speaking, so site content is in **Spanish**.

## Situation

- The current site, www.camtrg.cl, is a **Wix** site. Its last maintainer lost the credentials, so nobody can edit it.
- The domain `camtrg.cl` is registered at **NIC Chile** to Paula Zepeda (a group board member who built the early site versions). It expires 2028-01-12 and its nameservers point to Wix. There is **no email on the domain**.
- The goal is to rebuild a better site from the recovered content, then repoint the domain. Plan and options: [docs/02-options.md](docs/02-options.md).

## Repo layout

- `docs/`: research and decisions
  - `01-current-site-analysis.md`: hosting facts, site map, what was or wasn't recovered
  - `02-options.md`: recovery/rebuild options and recommended plan
  - `03-architecture.md`: chosen architecture (GitHub Pages), content model, domain cutover
  - `04-visual-identity.md`: old Wix styling vs. new; the two themes (Noche / Clásico) and how to switch
- Theming: `assets/css/main.css` is the Noche theme and the base styles. `assets/css/tema-clasico.css` overrides them under `html[data-tema="clasico"]`. When changing shared styles, check both themes: the switcher is off by default, so run with `HUGO_PARAMS_SELECTORTEMA=true` to use `?tema=clasico`.
- `data/`, `content/`, `layouts/`, `assets/`, `static/`: the Hugo site
- `recovered/`: content scraped from the live site on 2026-11-22 (source material, not served)
  - `pages-text/*.md`: visible text per page
  - `media/`: all 47 images at original resolution; `_media-by-page.txt` maps them to pages
  - `files/`: PDF from the 2023 site (via the Wayback Machine)

## Conventions

- Keep the site simple and cheap: static site, free hosting, Google Forms/Sheets for registration.
- Per-edition content (dates, fees, program, menu) should live in easy-to-edit data or Markdown files, so the annual update needs no code changes.
- Treat contact data and the registrant list as personal data. Don't put registrant names in the repo.
- Stack: **Hugo (extended ≥ 0.163) static site on GitHub Pages**, deployed by `.github/workflows/hugo.yml` (same pattern as the sibling `lilas-solutions.github.io` repo). No theme: custom layouts using Hugo's new template layout (`layouts/_partials`, `layouts/_shortcodes`). DNS is planned on Cloudflare free. See [docs/03-architecture.md](docs/03-architecture.md) and [README.md](README.md).
- Per-edition data lives in `data/*.yaml`; pages pull it in through shortcodes. Prefer adding a data field + shortcode over hard-coding dates, fees or URLs in Markdown.
- Verify with `hugo --gc --minify` (it should build with no warnings). For visual checks: `hugo server` + headless Edge screenshots (`msedge --headless=new --screenshot=...`). Headless Edge clamps the window width to about 500px.
- Usage profile: very low traffic; one annual event of ~100 attendees. The site announces the event, shows the schedule, links registration (Google Forms) and the registrant list, and hosts the photo gallery afterwards. Don't over-engineer.
- GitHub repo: [telescoperos-ricardo-gonzalez/camtrgweb](https://github.com/telescoperos-ricardo-gonzalez/camtrgweb) (public, owned by the group's org; not a `lilas-solutions` project). Until the custom domain is set, Pages serves it at `https://telescoperos-ricardo-gonzalez.github.io/camtrgweb/`, so internal links must respect the base path: use `relURL` without a leading slash (`"programa/" | relURL`). Markdown `/path` links are handled by `layouts/_markup/render-link.html`.
