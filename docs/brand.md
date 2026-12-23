# Brand

Tokens mirror the So Sketchy app's default UX pack (`DefaultUXPack.swift`), except Ink muted, which
is darker here so small text passes on Paper.
Light-only on the site to match the app's default appearance.

## Palette

| Token | Hex | Role |
|---|---|---|
| Coral | `#C75B6A` | Accent (title, underlines, focus ring) |
| Coral deep | `#A9455A` | Links and other small coral text |
| Paper | `#FAF9F7` | Page background |
| Stone | `#E6E2DE` | Subtle surfaces, separator |
| Ink | `#1C1917` | Body text |
| Ink soft | `#44403C` | Secondary text |
| Ink muted | `#746B67` | Tertiary text |

## Contrast

| Foreground | Background | Ratio | Pass |
|---|---|---|---|
| Ink on Paper | `#1C1917` / `#FAF9F7` | 16.6:1 | AAA |
| Ink soft on Paper | `#44403C` / `#FAF9F7` | 9.8:1 | AAA |
| Coral deep on Paper | `#A9455A` / `#FAF9F7` | 5.4:1 | AA |
| White on Coral deep | `#FFFFFF` / `#A9455A` | 5.7:1 | AA |
| Ink muted on Paper | `#746B67` / `#FAF9F7` | 4.9:1 | AA |
| Coral on Paper | `#C75B6A` / `#FAF9F7` | 3.9:1 | Large text and non-text only |

## Where tokens live

CSS custom properties in `src/styles/global.css` under `@layer base > :root`.
