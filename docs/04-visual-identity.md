# Visual identity: current Wix site vs. new site

Captured 2026-11-22 from the live site (Wix theme variables in the page source, plus screenshots).

## Current Wix site

The look is light, very colorful and festive, aimed at families and children.

| Element | Style |
|---|---|
| Page background | White, with a large **mustard/yellow** content panel (~`#F0CC00`) |
| Header | The three logos (Valle del Sol, TRG, AstroErrantes) and the title "CAMPAMENTO CIENTÍFICO ASTRONÓMICO TRG CAREN 2026" in dark purple, bold sans |
| Menu bar | **Turquoise/cyan** (~`#37DDDD`) with dark text; active item **lime/olive green** (~`#A9B709`) |
| Section labels | **Purple** boxes (~`#915D8A`) with white spaced-out caps ("BIENVENIDOS") |
| Headings | **Orange** (~`#F76700`), outlined decorative font (Fredericka the Great style) |
| Callouts | **Peach** speech bubble (~`#FCCBA8` / `#F9D5C0`) |
| Fee cards | Purple and olive-green blocks, light thin font (Futura/Jura style) |
| Body text | Tahoma, black, often justified or centered, many ALL-CAPS underlined warnings |
| Imagery | Flat illustrations (a family holding hands), a camping photo slider, the event poster |

Wix theme palette (`--color_N`, RGB): white/black base; `0,136,203` blue; `255,203,5` yellow; `237,28,36` red; `247,184,0` amber; tan ramp `216,209,198 → 100,88,68`; turquoise ramp `201,248,248 → 26,115,115`; olive ramp `225,230,157 → 56,60,3`; purple ramp `218,179,212 → 54,15,48`; orange ramp `252,203,168 → 82,34,0`.

Theme fonts: Jura (60px titles), Fredericka the Great (42/30px headings), Avenir Heavy, Tahoma (body 16–17px), Georgia; Playfair Display and Futura used on some pages.

## New site (first draft)

The look is dark "night sky", designed from scratch. It **does not** reuse the Wix styling.

- Colors come from the TRG / Campamento logo: deep navy `#0A1128`, cream-yellow `#F3E7A2`, tent orange `#F2A93B`, green `#6CBF6A`.
- System font stack, left-aligned text, a full-width photo hero, cards.
- All colors are CSS custom properties at the top of `assets/css/main.css`, so changing the theme only means editing that file.

## Two themes, to present to the group (implemented 2026-11-22)

Both themes share the same pages, content and layout. Only the styling differs.

| Theme | Key | Files |
|---|---|---|
| **Noche**: dark night sky, colors from the logo (the maintainer's preference) | `noche` | `assets/css/main.css` |
| **Clásico**: the old Wix identity, cleaned up (yellow panel, turquoise menu with lime active item, purple section labels, orange Fredericka the Great titles, colored fee blocks, peach callouts, dark-turquoise footer) | `clasico` | `assets/css/tema-clasico.css` (every rule scoped to `html[data-tema="clasico"]`) |

How the switch works:
- `hugo.toml` → `params.tema` sets the default theme, and `params.selectorTema = true` shows a floating "Tema: Noche / Clásico" switcher. It is currently `false`, with Noche as the only visible theme.
- With the switcher on, preview links can force a theme with `?tema=clasico` or `?tema=noche`. The visitor's last choice is remembered in `localStorage`.
- Clásico loads two Google Fonts (Fredericka the Great, Jura). They're only requested when the switcher is on or `tema = "clasico"`.

Once the group decides, set `tema` to the chosen key and `selectorTema = false`. Optionally delete the unused stylesheet and remove it from the `resources.Concat` list in `layouts/baseof.html`.
