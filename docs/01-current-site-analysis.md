# Current site analysis: www.camtrg.cl

Captured 2026-11-22. Raw captures are in [`../recovered/`](../recovered/).

## TL;DR

- The site is a **Wix** site. It is not a custom build: there is no code to recover, only content.
- The **domain is the real asset**. It is registered at NIC Chile to **Paula Zepeda** (a board member, who built the early versions of the site). It is paid through **2028-01-12**, and its DNS points to Wix nameservers.
- **There is no email on the domain** (no MX records). The organizers use Gmail addresses, so moving DNS won't break email.
- The live site is still up. All text and all 47 images were recovered at original resolution.

## Hosting / technical facts

| Item | Finding |
|---|---|
| Platform | Wix (`<meta name="generator" content="Wix.com Website Builder">`), served via Cloudflare/Wix CDN |
| Wix plan | Premium: a custom domain is connected and there's no Wix ad banner. **Someone is paying for it.** Find out who, and when it renews. |
| Wix media owner prefix | `3f2ca4_…`. The same Wix user ID prefix appears on uploads from 2023 (Wayback PDF) through 2026, which suggests the site stayed in **one Wix account** the whole time. |
| Wix apps used | Table Master (registrant list and program grids), Wix Forms (contact form), Pay Button (Classic), Lumifish Pop-Up, Conversion Popup, ShoutOut (legacy), Subscriptions, Wix CMS |
| Registration | Google Forms (linked out), e.g. `forms.gle/Jq3oV7mA5kUFrs129` and `forms.gle/Z9sjetJ9sNh8cDaV6` (talks/workshops), `forms.gle/b7diWV81uJQpbnSb7` |
| Sitemap last mod | 2026-07-06 |

## Domain (WHOIS, whois.nic.cl)

```
Registrant name: PAULA ZEPEDA
Registrar:       NIC Chile
Created:         2022-01-12
Expires:         2028-01-12
Name servers:    ns2.wixdns.net, ns3.wixdns.net
```

DNS: `www` CNAME → `cdn3.wixdns.net`; apex A → 185.230.63.x (Wix). No MX, no TXT.

**Implication:** whoever controls the NIC Chile account for this domain can point it anywhere, **without any Wix access**. NIC Chile has its own account/password recovery for the registrant.

## Site map (12 pages)

| URL | Menu label | Content summary |
|---|---|---|
| `/` | Inicio | Banner slider (5 slides), welcome text for the XII Campamento 2026 (Mar 20–22, Complejo Turístico Valle del Sol, Carén, Monte Patria) and its history: since 2003, open to the public for 11 years |
| `/donde-y-como-llegar` | Cómo llegar | Directions by public transport (Ovalle → Feria Modelo → buses to Carén) and by car |
| `/alojamiento` | Alojamiento | Camping vs cabins, contact for cabins |
| `/alimentacion` | Alimentación | Meal plan per day, dietary-restriction contact |
| `/programa` | Programa | Activities description, flea market, 3 Table Master grids (Fri/Sat/Sun schedule) |
| `/desarrolloprograma` | Desarrollo Programa | Arrival / accreditation / day-by-day flow |
| `/general-3` | Galería de Imágenes | Pro Gallery, CAM TRG 2025 photos |
| `/inscripcion` | Inscripción y Aranceles | Rules, deposit, payment details, 4 fee alternatives ($65k / $46k / $45k / $33k CLP), links to Google Forms |
| `/lista-de-inscritos` | Lista de Inscritos | Table Master grid with participant names and payment status |
| `/nos-apoyan` | Nos apoyan | ~30 supporter logos (astronomy clubs) |
| `/contacto` | Contacto | Wix contact form (name, email, subject, message) |
| `/coming-soon-01` | (hidden) | Old "X Campamento 2024" teaser page, still published |

Organizers named on the site: Agrupación Telescoperos Ricardo González (TRG), Complejo Turístico Valle del Sol, AstroErrantes Rancagua. Contacts shown publicly: nelsonveas22@gmail.com, +56995444565, astroerrantesrancagua@gmail.com.

## What was recovered vs. not

| Content | Status |
|---|---|
| All page text | ✅ `recovered/pages-text/*.md` |
| All images (47, original resolution) | ✅ `recovered/media/` (page mapping in `_media-by-page.txt`). `3f2ca4_*` and `c4d438_*` are both the group's own uploads, from **two different Wix accounts**: `c4d438_` holds older material such as "LOGO TRG" and "campamento telescopero 2017", which suggests the site was copied or moved between accounts at some point. `11062b_*` is a Wix stock photo. |
| Group logo | ✅ `recovered/media/3f2ca4_bc5df1e060594b8fb4b93919fe30ffbe~mv2.png` |
| 2023 PDF (from Wayback; no longer live) | ✅ `recovered/files/3f2ca4_177aa071….pdf` (contents not yet reviewed) |
| Table Master data (program grid, registrant list) | ❌ Loaded in an iframe through a tokenized Wix API. **Simplest fix: open `/programa` in a browser and copy the tables.** The registrant list holds personal data and probably comes from a Google Form/Sheet the organizers already own. |
| Layout / design / code | ❌ Not usefully recoverable. Wix serves ~400 KB of generated JS/JSON per page, and Wix has no HTML export. A rebuild is cleaner. |
| Older editions | Partially available on the Wayback Machine (captures from 2023-03, 2024-05 and later). |

## Notes / inconsistencies spotted in current content

- Page titles still say "Cam TRG 2025" while the content says 2026.
- `/inscripcion` says "EL DOMINGO 15 DE MARZO **2025**" in one place and "15 de Marzo 2026" in another.
- "resistente a la lactosa" should probably read "intolerante a la lactosa".
- `/programa` links to `docs.google.com/404` (a broken link).
- The bank account details are published in plain text. Decide whether to keep them in the new site.
