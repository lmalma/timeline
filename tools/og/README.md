# OG image generator

`og-image.png` (1200×630, referenced by the Open Graph / Twitter meta in
`index.html`) is rendered from `og.html` with headless Chrome.

Layout: the timeline spine sits on the **right**, the Hebrew title block on the
**left** — a horizontal mirror of the on-site reading order so the artwork frames
the text from the side the eye lands on first in a (LTR) social-card preview.

## Regenerate

```sh
chrome --headless --disable-gpu --hide-scrollbars --force-device-scale-factor=1 \
  --window-size=1200,630 --screenshot=og-image.png "file:///ABS/PATH/tools/og/og.html"
```

(Any Chromium works — `chrome`, `msedge`, `chromium`.) The page pulls the Rubik
webfont from Google Fonts, so run it online. Move the result to the repo root as
`og-image.png`.
