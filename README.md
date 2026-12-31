# Style Study

Six web design demos, one style at a time. Each style is a single HTML page
whose content is a description of the style plus the prompt that produced it.

## Status

- Art Deco — built (`index.html`)
- Soviet Constructivism — not started
- Cassette Futurism — not started
- Frutiger Aero / Y2K — not started
- Art Nouveau — not started
- Baroque / Maximalist Cathedral — not started

## How it works

Everything lives in `index.html`: CSS and JS inline, no build step, no server.

- Themes are scoped by `<html data-theme="…">`. Shared structure uses CSS
  variables; each theme adds its own `[data-theme="…"]` token block and, where
  needed, structural rules.
- Content lives in the `STYLES` array in the script. An entry with
  `ready: false` shows a disabled tab in the top pill.
- The pill is sticky (top), a single row on desktop and a 3×2 grid under 620px.
- No raster images. Ornament is CSS gradients and inline SVG.

## Run

Open `index.html` in a browser. Network access is needed for the Google Fonts
used by the Art Deco theme.
