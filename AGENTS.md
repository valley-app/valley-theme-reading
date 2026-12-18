# Reading

Reading is a Valley theme for long-form reading and writing: parchment paper and warm ink in Light, warm charcoal in Dark, book typography in a calm, narrow reading column. The research behind the layout values lives in the development realm at `research/reading/`.

## Decisions

- Colours and fonts stay (18 Dec): the parchment and charcoal palettes, the brown accent, Iowan Old Style (text) and Avenir Next (interface) are kept. Colours change only where a text pair falls below 4.5:1 (secondary text and accent text on the chrome were deepened slightly). Fonts are named system fonts only; nothing proprietary is bundled.
- Layout follows the research (18 Dec): body at 90% of the user's text size (about 14.4px at the default 16px; 18 Dec: +3 px and later +1 px read oversized; Iowan's small x-height gets slightly more than the 87.5% of the other themes), line height 1.6, paragraph gap 1 em, reading column of 29 em (Iowan averages 0.44 em per character, so about 66 to 68 characters a line), a modest heading scale with more space above than below. Recheck these against `research/reading/` before changing them.
- No accent edge bars and no decorative borders (18 Dec): no stripe on the active tab, no left rule on quotes, no outlines on code blocks, callouts, embeds or tags. Quotes, code and embeds are set apart by a soft fill. Structural hairlines between panes stay; the right sidebar's icon tab bar carries a `--border-light` rule at the tab strip's bottom edge so the line runs on across the window (18 Dec).
- Corners are crisp, about 7 px (18 Dec): `--radius` and `--radius-lg` 7 px, `--control-radius` 7 px, `--radius-sm` 5 px; no pill shapes on buttons, segmented controls or tags.
- Tooltips match the theme in both modes: a warm ink chip with paper text in Light, a raised warm charcoal chip in Dark, a warm shadow and no border.
- The theme icon (`icon.svg`) is an original drawing: an open book with a ribbon marker, 24 grid, `currentColor`, stroke 1.75, round caps and joins. Never trace or copy an icon set or brand mark.
- Everything in this repository is original MIT work; research notes summarise sources in their own words with links.
