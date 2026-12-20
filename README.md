<p align="center">
  <img src="gallery/icon.svg" width="80" height="80" alt="">
</p>

<h1 align="center">Reading</h1>

<p align="center">
  Settle in with long notes: warm paper and soft brown ink in Light, warm charcoal in Dark, and a book serif in a calm column of about 66 characters.
</p>

<p align="center">
  <a href="https://github.com/valley-app"><img src="https://img.shields.io/badge/Valley-theme-4163e4" alt="Valley theme"></a>
  <a href="manifest.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fvalley-app%2Fvalley-theme-reading%2Fmain%2Fmanifest.json&query=%24.version&label=version&color=4163e4" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/valley-app/valley-theme-reading?color=4163e4" alt="License"></a>
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://github.com/nausicaa-io.png?size=56" width="28" height="28" alt="" align="center"></a>&nbsp;
  A theme for <a href="https://github.com/valley-app">Valley</a> by <a href="https://github.com/nausicaa-io">nausicaa</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/note.png">
  <img src="gallery/light/note.png" alt="A reading-circle note in reading view, set in a serif typeface in a narrow centred column, with the file tree open on the left.">
</picture>

## A page made for long reading

Notes are set in a book serif at a line height of 1.6, in a centred column of about 66 characters, with modest serif headings and more space above them than below. Quotes, code and embeds sit on a soft fill instead of rules or bars, and links are warm brown with a light underline.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/editing.png">
  <img src="gallery/light/editing.png" alt="The same note in editing mode, showing the checklist, the table and a short code block in warm colours.">
</picture>

Editing keeps the same column and serif. Code blocks use warm syntax colours on the sidebar tone, inline code a soft brown tint, and there is room below the last line, so it never has to sit at the bottom edge.

## The same calm in every plugin

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/calendar.png">
  <img src="gallery/light/calendar.png" alt="The Calendar week view with editorial meetings, interviews and the reading circle, in the same warm colours and typefaces as the notes.">
</picture>

Calendar, sidebars, menus and tooltips take the paper colours, the sans-serif interface type and crisp 7px corners. The named colours and chart colours that plugins use are tuned for both modes.

## Paper by day, charcoal by night

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/modes.png">
  <img src="gallery/light/modes.png" alt="The same note in Dark and Light, split diagonally: Dark on the left, Light on the right.">
</picture>

Light sets soft brown ink on warm paper; Dark sets warm light text on charcoal. Neither mode uses pure white or black for the page or its text. The theme follows Valley's Light and Dark appearance, which you switch in the status bar.

## What the theme includes

- **Icons.** Valley's default icons; the theme's own icon (`icon.svg`) is an open book with a ribbon marker.
- **Details.** Corners of 7px (5px on small elements) and no pill shapes on buttons, segmented controls or tags. No accent bars and no borders on quotes, code blocks, callouts, embeds or tags; only the hairlines between panes stay, and the one under the tab strip runs on under the right sidebar. Menus and modals sit on the page colour with a soft shadow, and tooltips are a warm ink chip in Light and a raised warm charcoal chip in Dark.

## Palette

| Colour | Light | Dark | Used for |
| --- | --- | --- | --- |
| Page | `#fbf5e8` | `#25211c` | Note page, menus, modals, controls |
| Chrome | `#eee4d2` | `#302a23` | Sidebars, tab strip, code blocks, table headers |
| Window | `#e4d7bd` | `#3d342a` | Window background |
| Title ink | `#3d3024` | `#eee2cc` | Headings, bold |
| Ink | `#534535` | `#d6c7af` | Body text |
| Secondary | `#74614d` | `#b4a38a` | Secondary text, fifth- and sixth-level headings |
| Accent | `#886039` | `#d8b98e` | Accent |
| Accent text | `#80592f` | `#d8b98e` | Links, accent text |
| Tooltip | `#3d3024` | `#453b30` | Tooltip chip |

## Fonts

- **Iowan Old Style** (notes and headings) — a macOS system font, not bundled; elsewhere the text falls back to Palatino Linotype, Palatino or Georgia.
- **Avenir Next** (interface) — a macOS system font, not bundled; elsewhere the system sans-serif.
- **SFMono-Regular** (code) — a system font where installed, not bundled; otherwise Consolas or the system monospace.

## Contrast

| Pair | Light | Dark |
| --- | --- | --- |
| Body text on the note page | 8.51:1 | 9.63:1 |
| Headings and bold on the note page | 11.73:1 | 12.48:1 |
| Secondary text on the note page | 5.42:1 | 6.50:1 |
| Secondary text on the sidebar | 4.68:1 | 5.77:1 |

Body text meets 4.5:1 in both modes.

---

## About this repository

- `manifest.json` defines the theme identity: id `reading`, name, version, description and author.
- `theme.css` holds the whole look as Valley design tokens: one block each for Light and Dark (surfaces, text, accent, syntax, the named `--color-*` colours and the `--chart-*` series) scoped to `[data-design-theme='reading']`, then the shared type, layout and shape tokens.
- The theme bundles no fonts and no icons, so it has no `config.json` and no `assets/`: it names system fonts only and uses Valley's default icons.
- `icon.svg` is the theme's icon in Valley, an original drawing; `gallery/icon.svg` is the header tile of this page.
- `SHOWCASE.md` and `gallery/` are the Community and website previews; `tests/showcase/shots.json` lists the four gallery shots.
- `community.json` carries the Community listing metadata.

## Installation

Download [this repository](https://github.com/valley-app/valley-theme-reading), copy the folder into `.valley/design/themes/local/` of your realm, open **Settings → Themes** and choose **Apply theme**. Once it is listed in the Valley Community, it can also be installed from **Settings → Themes → Community**.

Themes are free.

## License

MIT — see [LICENSE](LICENSE).
