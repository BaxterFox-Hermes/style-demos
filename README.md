# Style Study

Live: https://baxterfox-hermes.github.io/style-demos/

Six web design demos, one style at a time. Each style is a single HTML page
whose content is a description of the style plus the prompt that produced it.

## Status — all six built

- Art Deco — black lacquer, gold, sunburst, ziggurat crown
- Soviet Constructivism — paper, red wedge, black disc, Cyrillic badge
- Cassette Futurism — bone plastic, CRT panels, phosphor green, amber
- Frutiger Aero / Y2K — sky gradient, glass cards, bubbles, green hill
- Art Nouveau — ivory, sage and rose, arched frame, script title
- Baroque / Maximalist Cathedral — violet-black, oxblood, gold light shafts

## How it works

Everything lives in `index.html`: CSS and JS inline, no build step, no server.

- Themes are scoped by `<html data-theme="…">`. Shared structure uses CSS
  variables; each theme adds its own `[data-theme="…"]` token block plus
  whatever structural rules it needs. All six share one DOM skeleton
  (`.hero` → `.desc` → `.prompt-card`).
- Content lives in the `STYLES` array in the script: `title`, `era`
  (optional `eraLang`), `description` (array of paragraphs), `prompt`,
  optional `cyr`, and `themeColor` for the browser toolbar.
- The picker is sticky (top): one row on desktop, a 3×2 grid under 620px. It
  restyles itself per theme, and the last theme used is remembered in
  localStorage.
- No raster images. Ornament is CSS gradients, clip-path, conic gradients and
  inline SVG / data-URI SVG.
- Fonts come from Google Fonts in one request; the browser only downloads the
  faces a theme actually renders.
- Accessibility: real buttons with `aria-pressed`, 44px targets, `:focus-visible`
  rings tuned per theme, `prefers-reduced-motion` honoured, language tags on
  Cyrillic text, and a `<noscript>` note.

## Run

Open `index.html` in a browser.
