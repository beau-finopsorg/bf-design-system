# beau-finopsorg design system (bf), v1.3

[![bf v1.3](https://img.shields.io/badge/bf-v1.3-c5f24a?labelColor=0a0a0b)](README.md)
[![Code: MIT](https://img.shields.io/badge/code-MIT-555)](LICENSE)
[![Docs: CC BY 4.0](https://img.shields.io/badge/docs-CC%20BY%204.0-555)](LICENSE-DOCS)
[![Last commit](https://img.shields.io/github/last-commit/beau-finopsorg/bf-design-system)](https://github.com/beau-finopsorg/bf-design-system/commits/main)
[![Open issues](https://img.shields.io/github/issues/beau-finopsorg/bf-design-system)](https://github.com/beau-finopsorg/bf-design-system/issues)

This is the visual system for public pages in the `beau-finopsorg` GitHub repos. Hand this file to any agent or contributor who builds or restyles one of those pages. If this file and `bf.css` disagree, `bf.css` wins.

This repo is the source of truth. Change the system here, then copy the files into each page's repo.

- Live template: https://beau-finopsorg.github.io/bf-design-system/
- Source: https://github.com/beau-finopsorg/bf-design-system

| File | What it is |
|---|---|
| `bf.css` | Tokens, section themes, and components |
| `bf.js` | Reveal, parallax, pin, pan, and hero field. No dependencies. |
| `index.html` | Starter template with every component on one page. Open it in a browser to see the system. |
| `doc.html` | Reading-page template (v1.1): side nav, on-this-page, prose, callouts, status, tables, steps, and pager. |
| `tool.html` | Tool-page template (v1.1): toolbar, filters, segmented buttons, dense tables, status cells, drawer, and categorical marks. |
| `assets/` | Sample screenshots used by the template. Replace them with your own. |

Reference implementation: the focus-tools homepage, https://beau-finopsorg.github.io/focus-tools/.

## 1. Rules that are not optional

1. **Unofficial notice on every page.** Put a `.bf-notice` bar before the nav, and repeat the statement in the footer. Use this text, adjusted only for the project name:
   > **Unofficial community project.** A personal and community project by Beau Nelford, FOCUS Technical Community Architect, acting in a personal and community capacity. Not an official FOCUS, FinOps Foundation, or Linux Foundation publication. If a tool and the specification disagree, the specification is right.
2. **No official branding.** Do not use the FOCUS, FinOps Foundation, or Linux Foundation logos, marks, or trademark symbols, and do not imitate their palettes. In particular, avoid FOCUS purple `#BD3BFD`, blue `#0080AF`, orange `#FF6B00`, green `#00C693`, yellow `#FFB700`, and slate `#2B3F50` as brand colors. The bf palette is graphite, paper, and signal lime. Names such as "FOCUS" may appear in text when they describe what a tool does.
3. **Real imagery only.** Images are screenshots of the actual tools, cropped to remove third-party logos. No stock photos, no AI-generated art presented as product, no fake UI.
4. **Accurate claims.** Every number on a page (versions, column counts, dates) must be checked against its source before publishing.
5. **Accessible by default.** Text contrast of at least 4.5:1, visible focus, a skip link, real headings in order, `alt` text that says what the image shows, and nothing that only works with a mouse.
6. **Motion is optional.** Every effect must degrade to a still, complete page under `prefers-reduced-motion: reduce` or with JavaScript off. `bf.css` and `bf.js` already do this; do not add motion that bypasses them.

## 2. Adopt it

Copy `bf.css` and `bf.js` into the page's repo (for example `design/`), then start from a copy of `index.html`. Copy the files rather than linking to them here, so one change can't break every page at once. Keep the version comment at the top of each file.

An agent working in another repo can get everything with `git clone https://github.com/beau-finopsorg/bf-design-system`, or by reading this README and the files from the links above.

Every page's `<head>` needs these three lines, in this order:

```html
<script>document.documentElement.classList.add('bf-js')</script>
<link rel="stylesheet" href="design/bf.css">
<script src="design/bf.js" defer></script>
```

The first line lets reveal animations hide content only when JavaScript is running. There are no web fonts, frameworks, or build steps.

## 3. Page anatomy

Pages alternate dark and light full-width sections, the way a product launch page does. A typical page:

1. `a.bf-skip`, then `aside.bf-notice` (required)
2. `header.bf-nav` with `.bf-wordmark` and up to five links. See the phone nav rule under **Wordmark and nav** in section 5.
3. Hero: `section.bf-dark.bf-hero`, with an optional `canvas[data-bf-field]` background
4. Proof: `section.bf-dark.bf-section--tight` with `.bf-stats`
5. One section per tool or idea, alternating `.bf-light`, `.bf-alt`, and `.bf-dark`. Each opens with eyebrow, headline, lede, and actions, then shows a product shot
6. Details: `.bf-bento` tiles
7. Closing call to action, dark
8. `footer.bf-footer` with the unofficial statement, licenses, and links

Every section needs exactly one theme class: `.bf-dark`, `.bf-light`, or `.bf-alt`. Components read theme variables (`--bf-fg`, `--bf-fg-2`, `--bf-line`, `--bf-card`, `--bf-accent-fg`), so the same markup works on any theme.

The light set of theme variables is also defined on `:root` (v1.1), so elements outside any section, such as JS-appended tooltips and panels, inherit working values, and scripts can read them with `getComputedStyle(document.documentElement)`. `:root` does not paint a background; only the section classes do. In dark mode (v1.3) `:root` carries the dark reading set instead; see **Dark mode** in section 4.

## 4. Tokens

| Token | Value | Use |
|---|---|---|
| `--bf-black` | `#0a0a0b` | Dark section background |
| `--bf-night` | `#121316` | Notice bar, dark tiles |
| `--bf-graphite` | `#1c1d21` | Cards on dark |
| `--bf-paper` | `#fbfbfa` | Light section background |
| `--bf-mist` | `#f2f2ef` | Alternate light background, footer |
| `--bf-ink` / `--bf-ink-2` | `#18181b` / `#55555c` | Text and secondary text on light |
| `--bf-snow` / `--bf-snow-2` | `#f5f5f4` / `#a3a3a8` | Text and secondary text on dark |
| `--bf-signal` | `#c5f24a` | The accent on dark: primary buttons, eyebrows, focus rings |
| `--bf-moss` | `#3b6a00` | The accent on light: links, eyebrows (passes AA on paper) |
| `--bf-ok` / `--bf-warn` / `--bf-bad` | `#2f9e6b` / `#c98a12` / `#d1493f` | Status only, never decoration |

Use one accent per view. Never put lime text on a light background; use moss there. Primary buttons are lime on dark sections and ink on light sections, which the theme variables handle.

Type is the system stack (SF Pro on Apple devices, Segoe UI or Roboto elsewhere) and `ui-monospace` for code and identifiers.

| Class | Size | Use |
|---|---|---|
| `.bf-display` | 48 to 116 px | The hero headline only, once per page |
| `.bf-h1` | 40 to 80 px | Section headlines |
| `.bf-h2` | 32 to 56 px | Subsection headlines |
| `.bf-h3` | 22 to 28 px | Tile and card titles |
| `.bf-lede` | 18 to 24 px | One or two sentences under a headline |
| `.bf-eyebrow` | 15 to 18 px | Short label above a headline, in the accent color |

Headlines are tight (negative letter spacing, line height near 1) and short. Prefer two or three short lines broken with `<br>` over one long line. Use `.bf-sheen` on at most one hero phrase.

**Stacking (v1.1).** Use these tokens for every `z-index`, including page-owned layers, so drawers, tooltips, and the nav stack the same way on every page:

| Token | Value | Layer |
|---|---|---|
| `--bf-z-sticky` | 10 | Sticky table headers and columns inside content |
| `--bf-z-nav` | 50 | `.bf-nav` |
| `--bf-z-notice` | 60 | `.bf-notice` |
| `--bf-z-scrim` | 65 | `.bf-scrim` behind an open drawer |
| `--bf-z-drawer` | 70 | `.bf-drawer` and any page-owned side panel or dialog |
| `--bf-z-tooltip` | 80 | `.bf-tooltip` and popovers |
| `--bf-z-skip` | 100 | `.bf-skip` |

Spacing: `--bf-gutter` (16 to 40 px) on the sides, `--bf-section` (88 to 180 px) between sections, `--bf-wide` 1240 px maximum content width, `--bf-text` 760 px for reading. Radii: 10, 18, 28 px.

**Dark mode (v1.3).** When the reader's system prefers dark, `.bf-light`, `.bf-alt`, and `:root` switch to a dark reading palette. `.bf-dark` sections, the notice, and the nav do not change, so heroes stay true black and reading sections become a lifted charcoal, and the page keeps its rhythm. Only theme variables change, so components need no dark-specific rules. Printing always uses the light palette.

| Variable | Light | Dark | Contrast in dark |
|---|---|---|---|
| `--bf-bg` (`.bf-light`) | `#fbfbfa` | `#1a1b1e` | 1.15:1 against hero black |
| `--bf-bg-alt` (`.bf-alt`, footer) | `#f2f2ef` | `#202125` | 1.07:1 against `--bf-bg` |
| `--bf-card` | `#fff` | `#26272b` | 1.15:1 against `--bf-bg` |
| `--bf-fg` | `#18181b` | `#e8e8e6` | 12.2:1 on card, 14.0:1 on bg |
| `--bf-fg-2` | `#55555c` | `#a3a3a8` | 5.5:1 on controls, 5.9:1 on card |
| `--bf-accent-fg` | moss | signal `#c5f24a` | 11.5:1 on card |
| `--bf-btn-bg` / `--bf-btn-fg` | ink / white | signal / black | 15.2:1 |
| `--bf-code-bg` | `#f0f0ec` | `#131417` | fg 15.0:1 |
| `--bf-ctl-bg` | `#fff` | `#2c2d32` | fg 11.2:1 |
| `--bf-ok`, `warn`, `bad`, `info`, `neutral` pairs | light tints | same pairs as `.bf-dark` | 6.0 to 6.8:1; neutral 4.7:1 |
| `--bf-add-bg` / `--bf-del-bg` | `#d9f2c4` / `#fbdcd8` | `#2c3416` / `#421c1a` | fg 10.6:1 / 12.1:1 |
| `--bf-tip-bg` | graphite | `#34353a` | Lifts tooltips off charcoal |
| `--bf-media-bg` | `#fff` | `#fff` | Behind `.bf-frame` and `.bf-pan` images, which are authored on white |
| `--bf-dark-edge` | none | 1 px white ring at 10% | Outlines a `.bf-tile.bf-dark` inside a light section |

The categorical marks pass 3:1 on the dark card and background without change.

To opt a page out, set `<html data-bf-theme="light">`. Use it for pages that cannot work in dark, such as print-faithful maps or diagrams with hard-coded light colors. `<html data-bf-theme="dark">` forces dark whatever the system says, so a future toggle only has to set that attribute. Page styles should read theme variables, not raw colors; a page-owned `#fff` background or `rgba(0, 0, 0, .1)` border will look wrong in dark. If a page needs its own dark values, redefine its variables under the same selectors `bf.css` uses:

```css
@media screen and (prefers-color-scheme: dark) {
  :root:not([data-bf-theme="light"]) { --my-tint: #2a2b30; }
}
:root[data-bf-theme="dark"] { --my-tint: #2a2b30; }
```

## 5. Components

Each snippet assumes it sits inside a themed section and `.bf-wrap`.

**Section intro**
```html
<div class="bf-center">
  <span class="bf-eyebrow" data-bf-reveal>Spec compare</span>
  <h2 class="bf-h1" data-bf-reveal>See exactly<br>what changed.</h2>
  <p class="bf-lede" data-bf-reveal>One or two sentences that say what the tool does.</p>
  <div class="bf-actions" data-bf-reveal>
    <a class="bf-btn" href="...">Primary action</a>
    <a class="bf-link" href="...">Secondary action</a>
  </div>
</div>
```

**Buttons:** `.bf-btn` (primary pill), `.bf-btn--ghost` (outlined), `.bf-btn--sm`, and `.bf-link` (text link with a chevron). Use one primary button per section.

**Stats:** `ul.bf-stats > li > b + span`. Use three or four numbers, each with a plain-language label.

**Product shot:** `div.bf-frame > img`. Always set `width` and `height` on the image, and `loading="lazy"` below the fold. Wrap it in `.bf-grow[data-bf-scrub]` (scales up as it arrives) or `.bf-tilt[data-bf-scrub]` (stands up as it arrives). Add `p.bf-caption` for limits or context.

**Bento:** `div.bf-bento > article.bf-tile`. Tiles span half the row by default; add `.bf-tile--wide` (full row), `.bf-tile--third`, or `.bf-tile--tall` (two rows). Add `.bf-dark` to a tile for contrast. Put a cropped screenshot in `.bf-tile__bleed` to run it off the tile's bottom edge.

**Chips:** `ul.bf-chips > li > a.bf-chip`, with an optional `span.bf-dot` and `small` for the file type. Use them for downloads and version lists.

**Cards:** `ul.bf-cards > li > a.bf-card > b + span`. The grid uses `auto-fit` (v1.1), so two cards fill the row instead of leaving empty columns. Use cards for link lists of two or more items.

**Callout:** `div.bf-callout > span.bf-badge + p`. Use it for one dated announcement at a time.

**Wordmark and nav:** `a.bf-wordmark` holding an inline SVG mark, the repo name, and `<span>unofficial</span>`. The mark is a lime rounded square with three ink bars. Keep "unofficial" in the wordmark. Wrap the repo name in `span.bf-wordmark__name` (v1.1) so it can truncate with an ellipsis on narrow phones; without it the wordmark never shrinks.

The nav is opaque dark chrome on every page, including pages whose `<body>` or first section is light. Phone rule (v1.1):

- **760 px and under:** only `li.bf-keep` links show. If they don't fit, they scroll sideways, and bf.js adds `.is-overflowing`, which fades the right edge. There is no fade when they fit.
- **480 px and under:** only the first `li.bf-keep` shows, and it is never clipped. Put the one link a phone visitor needs first, usually the repo or the main tool, and mark later links `bf-keep` only if they should show between 481 and 760 px.

**Suite nav (v1.2):** for sites that are sections of one larger site, such as the FOCUS community sites at https://beau-finopsorg.github.io/. Add `.bf-nav--suite` to the header. Its links are the sections, and `aria-current` marks the one you are in: `"page"` on the section's home, `"true"` inside it. The wordmark names the whole site and links to its root; put any words that can drop on narrow screens in `span.bf-wordmark__more` inside `.bf-wordmark__name`. Follow the header with a `nav.bf-subnav` for the section's own pages:

```html
<nav class="bf-subnav" aria-label="Tools">
  <div class="bf-wrap bf-subnav__in">
    <a class="bf-subnav__label" href="./">Tools</a>
    <ul class="bf-subnav__links"><li><a href="maps.html" aria-current="page">Schema maps</a></li>...</ul>
    <div class="bf-subnav__aside"><a href="https://github.com/...">GitHub</a></div>
  </div>
</nav>
```

- The subnav is not sticky, so sticky offsets still use `--bf-nav-h`. Breadcrumbs inside a suite start at the site root, not the section.
- Under 760 px, every suite link stays visible and the list scrolls sideways (the `bf-keep` rule does not apply), and bf.js scrolls the current link into view. The subnav does the same; under 480 px its aside is hidden.
- To group related pages (v1.3), add a `details.bf-subnav__menu` after the list: `<details class="bf-subnav__menu"><summary>Labs</summary><ul class="bf-subnav__panel"><li><a href="...">...</a></li></ul></details>`. It sits outside `.bf-subnav__links` so the scrolling list cannot clip its panel. Give the summary `aria-current="true"` when the current page is inside. bf.js closes it on Escape, an outside click, or when another menu opens.
- In the FOCUS community sites, `beau-finopsorg.github.io/scripts/sync_chrome.py` writes this markup; don't edit it by hand there.

## 6. Doc layer (v1.1)

For reading pages: explainers, reports, and guides. Start from `doc.html`. Prose sections default to `.bf-light`; the same markup works on `.bf-alt` and `.bf-dark`.

**Page shell**

```html
<header class="bf-nav bf-nav--compact">...<span class="bf-nav__title">Page title</span>...</header>
<div class="bf-light">
  <div class="bf-doc">
    <details class="bf-sidenav" open><summary>Contents</summary><div class="bf-sidenav__body">...</div></details>
    <main id="main" class="bf-doc__main">
      <header class="bf-doc__head">crumbs, eyebrow, h1.bf-doc__title, p.bf-lede, dl.bf-meta</header>
      <article class="bf-prose">...</article>
      <nav class="bf-pager">...</nav>
    </main>
    <nav class="bf-toc" aria-label="On this page"><b>On this page</b><ol>...</ol></nav>
  </div>
</div>
```

- `.bf-nav--compact` spans the full width and adds `.bf-nav__title` (hidden under 560 px).
- `.bf-doc` is a grid. The side nav column appears at 1000 px and the on-this-page column at 1280 px; both are optional. The article never exceeds `--bf-text`. Browsers without `:has()` get a single column, which is still complete.
- `details.bf-sidenav` ships `open`. bf.js closes it under 1000 px; without JS it stays open above the article. Group labels are `h2` inside it; mark the current page with `aria-current="page"`.
- `.bf-toc` lists the article's `h2` and `h3` ids. bf.js marks the section in view with `aria-current="location"`. Add `.bf-toc--inline` to show it inside the article at every width.

**Prose:** `.bf-prose` styles plain HTML: `h2` to `h4`, paragraphs, lists, `dl`, `blockquote`, inline `code`, `pre`, `kbd`, `hr`, `figure` and `figcaption`, `ins` and `del`, footnote `sup` links, and bare tables (which scroll sideways instead of widening the page). Put footnotes in `section.bf-footnotes`. Headings get a scroll margin for the sticky nav. Long unbreakable strings, such as bare URLs and identifiers in links, inline `code`, and `.bf-mono`, wrap anywhere instead of widening the page; `pre` blocks still scroll.

**Doc components**

| Component | Markup |
|---|---|
| Breadcrumb | `nav.bf-crumbs > ol > li` |
| Meta strip | `dl.bf-meta > div > dt + dd` for version, date, and run date |
| Callouts | `.bf-callout` plus `--note`, `--warn`, `--ok`, `--bad`, or `--status`; block content in `.bf-callout__body` with an optional `b.bf-callout__title` |
| Status chip | `span.bf-status` plus `--ok`, `--warn`, `--bad`, `--info`, or `--neutral`; add `--dot` for a leading dot and `--wrap` to let the text break onto more lines in narrow cards and cells |
| Badge variants | `.bf-badge--ok`, `--warn`, `--bad`, `--info`, `--neutral` (plain `.bf-badge` stays lime) |
| KPI cards | `ul.bf-kpis > li > span + b + small`, a compact stat row for inside an article |
| Steps | `ol.bf-steps > li` |
| Split | `div.bf-split` with two or more children, such as a `--bad` and an `--ok` callout for before and after |
| Panel | `div.bf-panel > .bf-panel__head (h4.bf-panel__title) + .bf-panel__body + .bf-panel__foot`, for a small interactive model |
| Pager | `nav.bf-pager > a.bf-pager__prev, a.bf-pager__next`, each with `small` and `b` |

Status text and tints come from theme variables (`--bf-ok-fg` and `--bf-ok-bg`, and the same for warn, bad, info, and neutral), so every pair passes 4.5:1 on light and dark. Status color still means status; never use it as decoration.

## 7. Tool layer (v1.1)

For dense interactive pages: schema maps, compare tools, graphs, and dashboards. Start from `tool.html`.

| Component | Markup |
|---|---|
| Shell | `main.bf-tool > .bf-toolbar + aside.bf-tool__side + .bf-tool__main`. The side panel sits left at 960 px and above, and stacks on phones. |
| Toolbar | `.bf-toolbar` with `.bf-field` groups and an optional `.bf-toolbar__spacer` |
| Field | `label.bf-field > span + control` |
| Input and select | `.bf-input`, `.bf-select`. Checkboxes, radios, and ranges take the accent through `accent-color`. |
| Segmented buttons | `.bf-seg > button`, state in `aria-pressed`. Add `data-bf-seg` and bf.js manages the state and fires a `bf:seg` event; leave it off if the page's own script does. |
| Tables | `.bf-table-wrap > table.bf-table`, plus `--compact`, `--sticky` (header sticks inside a wrap with a `max-height`), `--sticky-col` (first column stays put while a wide table scrolls sideways; combine with `--sticky` for a fixed corner), and `--zebra`. `.bf-num` right-aligns figures; `.bf-mono` for identifiers. |
| Status cells | `.bf-cell--ok`, `--warn`, `--bad`, `--info`, `--neutral` for heat grids and RAG tables |
| Diff marks | `.bf-diff-add`, `.bf-diff-del` |
| Drawer | `aside.bf-drawer#id` with `.bf-drawer__head` and `.bf-drawer__body`. Open with `[data-bf-drawer-open="id"]`, close with `[data-bf-drawer-close]` or Escape; bf.js adds the scrim and moves focus. |
| Switch | `label.bf-switch > input[type=checkbox][role=switch] + span`. A native checkbox, so keyboard, forms, and `change` events work as usual. Falls back to a plain checkbox in forced-colors mode. |
| Tooltip | `.bf-tooltip` with `role="tooltip"`. CSS-only: wrap a focusable trigger and the tip in `span.bf-tip` for hover and focus. Scripted: append it anywhere, set `left` and `top`, and toggle `.is-open`; add `--interactive` if it holds links. Hidden tooltips are `display: none`, so they never cause overflow, and at 560 px and under an open tooltip pins to the screen margins at the bottom. |
| Categorical marks | `--bf-cat-1` to `--bf-cat-8`. `.bf-cat-N` sets `--bf-c` for `fill`, `stroke`, or `background`. `ul.bf-key > li.bf-cat-N > i` is the legend. |

**Full-viewport tools.** Add `.bf-tool--fill` to `main.bf-tool` when the tool should fill the screen and scroll inside its panes, as a map or graph does. At 960 px and up it is exactly the viewport height minus the nav (minimum 480 px); the main pane and side panel scroll on their own. The notice scrolls away above it, and the required `.bf-footer` follows below it, so a visitor reaches the footer by scrolling the page past the tool. Don't fix the footer to the screen or hide it. Under 960 px the tool returns to normal page flow.

Categorical colors are for marks (fills, strokes, swatches), not text. Each passes the 3:1 non-text contrast minimum on paper, mist, black, and graphite, so one set works on light and dark canvases. Label marks with text in `--bf-fg`, and never rely on color alone: pair it with a legend, a label, or a shape. `--bf-cat-8` is a neutral gray for "other."

| Token | Value | Paper | Mist | Black | Graphite |
|---|---|---|---|---|---|
| `--bf-cat-1` | `#4a7fd9` | 3.81 | 3.51 | 5.02 | 4.27 |
| `--bf-cat-2` | `#b07d00` | 3.51 | 3.24 | 5.45 | 4.63 |
| `--bf-cat-3` | `#1f9a8a` | 3.35 | 3.10 | 5.70 | 4.85 |
| `--bf-cat-4` | `#a35bc8` | 4.15 | 3.83 | 4.61 | 3.92 |
| `--bf-cat-5` | `#c45a2c` | 4.19 | 3.86 | 4.57 | 3.89 |
| `--bf-cat-6` | `#cc4b7c` | 4.17 | 3.85 | 4.58 | 3.90 |
| `--bf-cat-7` | `#6b8f1d` | 3.64 | 3.36 | 5.25 | 4.47 |
| `--bf-cat-8` | `#7c7c84` | 4.00 | 3.69 | 4.78 | 4.07 |

## 8. Migrating an existing page

1. **Drop** web font links (IBM Plex, Source Code Pro), FOCUS and Foundation logos and favicons, every ™, copyright lines for the specification's publisher, the old yellow unofficial banner, and the page's own header, nav, and footer styles.
2. **Add** the three head lines, the skip link, `.bf-notice`, `.bf-nav--compact`, and `.bf-footer`.
3. **Replace** legacy patterns:

   | Legacy | bf |
   |---|---|
   | `site-header`, `hbrand` | `bf-nav bf-nav--compact`, `bf-wordmark` |
   | `unofficial-banner`, `unofficial-footer` | `bf-notice`, `bf-footer` |
   | `site-layout`, `site-leftnav`, `site-content`, `site-toc` | `bf-doc`, `details.bf-sidenav`, `bf-doc__main`, `bf-toc` |
   | `doc-eyebrow`, `doc-title`, `doc-lede` | `bf-eyebrow`, `bf-doc__title`, `bf-lede` in `bf-doc__head` |
   | `callout`, `callout warn`, `callout good` | `bf-callout--note`, `--warn`, `--ok` |
   | quoted rule text in a callout | `blockquote` in `.bf-prose` |
   | `status-chip`, `pill` | `bf-status` with a variant |
   | `kpi`, `kpi-label`, `kpi-val`, `kpi-sub` | `bf-kpis > li > span, b, small` |
   | `toy`, `toy-head`, `toy-title`, `toy-body`, `toy-foot` | `bf-panel`, `__head`, `__title`, `__body`, `__foot` |
   | `seg` with `aria-pressed` | `bf-seg` (same markup) |
   | `steps` | `bf-steps` |
   | `pain` and `gain` pairs | `bf-split` with `bf-callout--bad` and `--ok` |
   | `idx-card`, `colcard` | `bf-card` |
   | RAG cells (`cell g`, `cell a`, `cell r`) | `bf-cell--ok`, `--warn`, `--bad` |
   | diff colors in compare tools | `bf-diff-add`, `bf-diff-del` |
   | `reveal` on prose sections | remove; reveal headlines and shots only |

4. **Map the palette** to tokens, never to new hex values:

   | Legacy color | bf token |
   |---|---|
   | FOCUS purple and its dark shade, used as the accent | `var(--bf-accent-fg)` (moss on light, lime on dark) |
   | purple tint backgrounds | `var(--bf-code-bg)`, or `var(--bf-info-bg)` for a highlight |
   | greens for good or present | `--bf-ok-fg`, `--bf-ok-bg` |
   | oranges and ambers for caution | `--bf-warn-fg`, `--bf-warn-bg` |
   | reds for missing or wrong | `--bf-bad-fg`, `--bf-bad-bg` |
   | slate and navy headings or bars | `--bf-ink` on light, `--bf-night` or `.bf-dark` for dark bars |
   | translucent ink and line tokens | `--bf-fg`, `--bf-fg-2`, `--bf-line` |
   | dark canvases | `.bf-dark` (`--bf-black`, `--bf-graphite`) |
   | per-category colors in maps and graphs | `--bf-cat-1` to `--bf-cat-8`, in a fixed order documented on the page |

5. **Delete local patches** that v1.1 now covers: wrapping rules for long URLs or identifiers in prose, `white-space` overrides on status chips, hand-rolled sticky first columns, phone nav fixes (wordmark shrinking, hiding a second kept link, removing the nav fade), an opaque or light-page override for `.bf-nav`, theme variables copied onto `:root` or `body`, `auto-fit` overrides on `.bf-cards`, custom toggle and tooltip styles, and raw `z-index` numbers (use the `--bf-z-*` tokens).
6. **Check** with the checklist below. Every number on the page still needs to match its source after the restyle.

## 9. Motion

`bf.js` turns attributes into scroll-linked CSS variables. CSS does the movement, so every effect has a still fallback.

| Attribute | Effect |
|---|---|
| `data-bf-reveal` | Fades up once on entering the viewport. Stagger with `style="--bf-delay:.08s"`. |
| `data-bf-scrub` | Writes `--bf-p` from 0 (entering at the bottom) to 1 (leaving the top). Pair with `.bf-grow` or `.bf-tilt`. |
| `data-bf-parallax` | Drifts against the scroll. Set the strength with `style="--bf-speed:.2"` (0.1 to 0.4). |
| `data-bf-pin` | A tall track (`--bf-pin-length`, default 260vh) whose `.bf-pin__stage` sticks while `--bf-p` runs 0 to 1. |
| `data-bf-pan` | Inside a pin, slides a wide image (or `.bf-pan__track`) fully across. Add `.bf-progress > i` for a progress bar. |
| `details.bf-sidenav`, `.bf-toc`, `[data-bf-seg]`, `[data-bf-drawer-open]` | Doc and tool helpers (v1.1). See sections 6 and 7. |
| `.bf-nav__links` | Gains `.is-overflowing` only when its links do not fit, which turns on the edge fade (v1.1). |
| `canvas[data-bf-field]` | Hero background of drifting monospace words from `data-words="A,B,C"`. Use the project's own vocabulary, such as column names or commands. |

Limits: one pinned section per page, one hero field, and a parallax speed of 0.4 at most. Reveal headlines and shots, not body paragraphs. Under reduced motion, pins collapse to normal flow, pans become horizontally scrollable, and nothing moves.

## 10. Writing

- Headlines make one claim in a few words ("The whole specification. One sheet."). Ledes say plainly what the tool does and for whom.
- Use sentence case, Chicago style, and no em dashes.
- State limits next to the claim they limit, such as "Covers 1.0 through 1.4" under the spec compare shot.
- Don't use superlatives you can't prove, and don't imply endorsement by the FOCUS project or the FinOps Foundation.

## 11. Checklist before publishing

- [ ] Notice bar and footer statement present
- [ ] No official logos, marks, or FOCUS brand colors used as branding
- [ ] Every number and date checked against its source
- [ ] Screenshots are current and cropped of third-party logos
- [ ] Images have `width`, `height`, and descriptive `alt`
- [ ] Checked at 390 px and 1440 px with no horizontal scroll
- [ ] Checked with reduced motion on and with JavaScript off
- [ ] Keyboard: skip link first, visible focus on every link and button
- [ ] No console errors
- [ ] Doc and tool pages: side nav usable on phones, tables scroll inside their wrap, drawer closes with Escape
- [ ] Nav at 390 px: wordmark and the first kept link both visible and unclipped, no fade unless the links overflow
- [ ] Every `z-index` uses a `--bf-z-*` token; full-viewport tools still show the footer below the tool
- [ ] Checked with the system in dark mode: no white panels, no dark text on charcoal, or the page sets `data-bf-theme="light"`

## Licenses

- Code, CSS, and HTML/JS: [MIT](LICENSE), Copyright (c) 2026 Beau Nelford.
- Written documentation: [CC BY 4.0](LICENSE-DOCS). See [LICENSE-NOTES.md](LICENSE-NOTES.md).
