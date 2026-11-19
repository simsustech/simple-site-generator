---
'simple-site-generator': patch
'@simple-site-generator/templates': patch
---

feat(icons): `favicon-512.png`, and the `og:image` every site should ship

A link preview — WhatsApp, Signal, Slack, iMessage — reads exactly one tag,
`og:image`, and rasterises nothing: an SVG there produces a text-only preview, and a
favicon is not consulted at all. So a site without that tag pastes as a bare title,
which is the difference between a link and a mention.

`generate-icons` now writes 180 (the iOS home screen) and 512 (the link preview) on
top of 32/48/96/128/256, and the scaffolded `vitrify.config.ts` sets
`image: '/favicon-512.png'`. One artwork, one command, one tag: the preview picture
is the same mark the header draws and the tab shows, and a re-traced logo cannot
leave it on the old one.
