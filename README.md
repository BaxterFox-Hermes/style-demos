# Style Study

Six web design demos, one style at a time. Each style is a single HTML page
whose content is a description of the style plus the prompt that produced it.

## Status

- Art Deco — built
- Soviet Constructivism — built
- Cassette Futurism — not started
- Frutiger Aero / Y2K — not started
- Art Nouveau — not started
- Baroque / Maximalist Cathedral — not started

## How it works

Everything lives in `index.html`: CSS and JS inline, no build step, no server.

- Themes are scoped by `<html data-theme="…">`. Shared structure uses CSS
  variables; each theme adds its own `[data-theme="…"]` token block plus
  whatever structural rules it needs.
- Content lives in the `STYLES` array in the script. An entry with
  `ready: false` shows a disabled tab in the top pill.
- The picker is sticky (top): one row on desktop, a 3×2 grid under 620px. It
  restyles itself per theme, and the last theme used is remembered in
  localStorage.
- No raster images. Ornament is CSS gradients, clip-path and inline SVG.
- Fonts come from Google Fonts (Art Deco: Poiret One, Josefin Sans, Jost;
  Soviet: Anton, Oswald; Courier Prime for prompt text everywhere).

## Run

Open `index.html` in a browser.
