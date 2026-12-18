# Armarius — Obsidian Theme

An illuminated manuscript theme for [Obsidian](https://obsidian.md), originally designed for **[Armarius](https://armarius.apoapsis.me)** — the *Ars Magica 5th Edition* Saga Manager — and adapted for Obsidian with all thirteen Houses of Hermes, Scriptorum, and Dark Grimoire.

> Created by **Apoapsis**. 100% offline and self-contained — all fonts, paper textures, and sigil watermarks are embedded with zero external network requests.

---

## Features

- **14 Sub-Themes (Light & Dark) + Dark Grimoire**:
  - **Scriptorum** *(default)* — aged parchment and iron-gall ink by day, candlelight in a stone scriptorium by night.
  - **13 Houses of Hermes**, each following Obsidian's Light/Dark switch automatically:
    - *True Lineages*: Bonisagus, Guernicus, Mercere, Tremere *(Cinzel inscriptional headings, square-cut frames & square ornaments)*
    - *Mystery Cults*: Bjornaer, Criamon, Merinita, Verditius *(Uncial Antiqua headings, rounded frames & corner rings)*
    - *Societates*: Ex Miscellanea, Flambeau, Jerbiton, Tytalus *(Blackletter titles, chamfered lozenge corners, chevrons & quartered livery initials)*
    - *Renounced*: Diedne *(worn dashed frame with two corners scraped away and a blind-pressed tail sign)*
  - **Dark Grimoire** — always-dark ink-black vellum and burnished gold leaf.
- **Bespoke Paper Textures & Sigil Watermarks**: Every House brings its own tileable paper surface and faint sidebar/empty-tab sigil watermark (both toggleable in Style Settings).
- **13 Manuscript Embellishments (A–M)**: Illuminated opening initials, small-caps first lines, rubric pilcrows, family heading ornaments, corner frames, ruled margins, wide-screen margin glosses (`> [!gloss]`), wax-sealed notes (`> [!secret]`), ledger tables, lozenge bullets, and closing *Explicit* colophons.
- **Cards & Gilt Leaves**: two box styles for dashboards and callouts, in each House's colours with its own corner ornaments. A *card* is a see-through panel with a fine border and small corners, made for stat tiles (a count with a label), summaries and short lists; kanban cards in Bases board views are drawn as cards automatically. A *gilt leaf* is a burnished gold frame with a flourish in each corner, for a dashboard's main columns. Add `|tile` or `|leaf` to a callout (`> [!note|tile]`), give an HTML block `class="am-tile"` or `class="am-leaf"`, or add `am-tiled` / `am-leafed` to a note's `cssclasses` to style every callout nested inside another.
- **Finishing Touches** (each switchable in Style Settings): gilt-rod scroll bars (a gold rod on a hairline track with a small diamond at each end), manuscript buttons, a soft gilt sheen across cards when you point at them (off when your system asks for reduced motion), gold keyboard focus rings, clean tables inside cards and leaves, and an optional wash on the open file and tab.
- **Per-Note House Overrides**: Style any individual note in a different House's livery by adding `cssclasses: [armarius, am-theme-tremere]` (or any House slug) to its YAML frontmatter.
- **Works Out of the Box**: Defaults cleanly to Scriptorum Light/Dark without plugins; install **Style Settings** to switch between all 14 Houses and customize typography and embellishments.

---

## Screenshots

### House Sub-Themes & Family Forms
Each House in light mode beside the same note in dark, grouped by family.

![Scriptorum and Dark Grimoire](https://raw.githubusercontent.com/apoapsis138/obsidian-armarius-theme/main/docs/screenshots/04-gallery-01-scriptorum.jpg)
![The True Lineages: Bonisagus, Guernicus, Mercere, Tremere](https://raw.githubusercontent.com/apoapsis138/obsidian-armarius-theme/main/docs/screenshots/04-gallery-02-true-lineages.jpg)
![The Mystery Cults: Bjornaer, Criamon, Merinita, Verditius](https://raw.githubusercontent.com/apoapsis138/obsidian-armarius-theme/main/docs/screenshots/04-gallery-03-mystery-cults.jpg)
![The Societates: Ex Miscellanea, Flambeau, Jerbiton, Tytalus](https://raw.githubusercontent.com/apoapsis138/obsidian-armarius-theme/main/docs/screenshots/04-gallery-04-societates.jpg)
![The Renounced: Diedne](https://raw.githubusercontent.com/apoapsis138/obsidian-armarius-theme/main/docs/screenshots/04-gallery-05-renounced.jpg)

### Scriptorum (Light)
![Home Page — Scriptorum Light](https://raw.githubusercontent.com/apoapsis138/obsidian-armarius-theme/main/docs/screenshots/01-home-scriptorum-light.png)

### House Bonisagus (Light) — Heraldry, Margin Gloss, Bookshelf & Wax Seal
![Example Covenant — House Bonisagus Light](https://raw.githubusercontent.com/apoapsis138/obsidian-armarius-theme/main/docs/screenshots/02-covenant-bonisagus-light.png)

### House Tremere (Dark)
![Magus Sheet — House Tremere Dark](https://raw.githubusercontent.com/apoapsis138/obsidian-armarius-theme/main/docs/screenshots/03-magus-tremere-dark.png)

### Cards & Gilt Leaves
![Stat tiles over two gilt leaves — House Tremere Dark](https://raw.githubusercontent.com/apoapsis138/obsidian-armarius-theme/main/docs/screenshots/06-cards-leaves-tremere-dark.png)
![Stat tiles over two gilt leaves — Scriptorum Light](https://raw.githubusercontent.com/apoapsis138/obsidian-armarius-theme/main/docs/screenshots/08-cards-leaves-scriptorum-light.png)

### The Page Frame Scrolls With the Page
![Page frame mid-scroll](https://raw.githubusercontent.com/apoapsis138/obsidian-armarius-theme/main/docs/screenshots/05-frame-scrolls.png)

### New Style Settings
![Style Settings — finishing touches](https://raw.githubusercontent.com/apoapsis138/obsidian-armarius-theme/main/docs/screenshots/07-style-settings.png)

---

## Installation

1. Open Obsidian **Settings → Appearance → Themes → Manage** and search for **Armarius** *(or install via BRAT using this repository URL)*.
2. *(Recommended)* Install the **Style Settings** community plugin to switch between Houses, toggle paper textures/sigils, and customize embellishments A–M under **Settings → Style Settings → Armarius**.
---

## Style Guide

### Houses & Family Forms

Open **Settings → Style Settings → Armarius → House & Surfaces → House / Sub-theme** to switch between **Scriptorum**, all **13 Houses of Hermes** (each following Obsidian's Light / Dark mode) and **Dark Grimoire** (always dark).

Each House brings its own colours, tileable paper texture, sidebar and empty-tab sigil watermark, and its **family's** typography and ornaments:

| Family | Houses | Heading Font & Ornaments |
|---|---|---|
| Scriptorum | Scriptorum, Dark Grimoire | Uncial Antiqua · gilt flourishes & fleurons (`❦`) |
| True Lineages | Bonisagus, Guernicus, Mercere, Tremere | Cinzel · square-cut corners & square rules (`▪`) |
| Mystery Cults | Bjornaer, Criamon, Merinita, Verditius | Uncial Antiqua · rounded frame & corner rings (`◎`) |
| Societates | Ex Miscellanea, Flambeau, Jerbiton, Tytalus | Manufacturing Consent blackletter · chamfered lozenges, chevrons (`» … «`) & quartered initials |
| Renounced | Diedne | Uncial Antiqua · worn dashed frame, two corners scraped away, blind-pressed tail sign |

**One note in another House.** Add the House's class to the note's `cssclasses` and that note takes the House's colours, corners and family ornaments while the rest of the vault stays as it is:

```yaml
---
cssclasses:
  - armarius
  - am-theme-tremere
---
```

### Manuscript Embellishments (A–L)

Unless noted, these apply in **Reading View** on notes with `cssclasses: [armarius]`, and each has its own switch in Style Settings.

- **A. Opening initial** — styles the first letter of the paragraph right after a `> [!infobox]` callout (*House livery*, *Lapis*, *Vermilion* or *Plain*).
- **B. Small-capital first line** — sets the first line of that opening paragraph in small capitals.
- **C. Rubric pilcrows** — puts `¶` before every `###` heading.
- **D. Family ornaments** — centres `##` headings between the family's ornaments and turns `---` into an ornamental break.
- **E. Frame & corner ornaments** — draws a double-rule frame with the family's corners round the page. It scrolls with the page.
- **F. Ruled margin** — a faint double rubric rule down the left of the text.
- **G. Vellum grain & edge vignette** — an edge vignette when the frame is off, and a faint grain when paper textures are hidden.
- **H. Glosses in the margin** — on screens 1200 px or wider, `> [!gloss]` callouts float into the left margin with a manicule (`☞`).
- **I. Wax seal** *(every note)* — `> [!secret]` callouts get a scalloped wax seal and `· sealed`.
- **J. Ledger tables** — Markdown tables get double ink rules top and bottom and old-style figures.
- **K. Lozenge bullets** — list bullets become gilt lozenges (`◆`).
- **L. Explicit** — a closing colophon (`❧ Explicit ☙` or the family's own) at the foot of each note.

### Cards & Gilt Leaves

Two box styles for callouts, dashboards and HTML blocks, in the House's own colours and corners.

- **Card** — a see-through panel with a fine border, a soft shadow and small House corners, for stat tiles (a count with a label), summaries and short lists. Use `> [!note|tile]`, or `class="am-tile"` on an HTML element. Kanban cards in Bases board views are drawn as cards automatically.
- **Gilt leaf** — a burnished gold frame with a flourish in each corner, with the page's paper showing through, for a dashboard's main columns or a featured block. Use `> [!note|leaf]`, or `class="am-leaf"`.
- **A whole page at once** — add `am-tiled` or `am-leafed` to a note's `cssclasses` and every callout *inside another callout* becomes a card or leaf. The outer callout stays plain.

A row of stat tiles in HTML:

```html
<div style="display:grid;grid-template-columns:repeat(3,1fr);gap:14px">
  <div class="am-tile"><b>Magi</b><br>4</div>
  <div class="am-tile"><b>Vis in store</b><br>23</div>
  <div class="am-tile"><b>Open stories</b><br>2</div>
</div>
```

### Finishing Touches

Each can be turned off in **Style Settings → Armarius → Vault & Widgets**.

- **Gilt-rod scroll bars** — a hairline track with a small gold diamond at each end and a burnished gold rod for the handle.
- **Manuscript buttons** — buttons in the text serif with no fill and a shadowed right and bottom edge.
- **Gilt sheen** — a soft band of light sweeps across a card or leaf when you point at it. It never plays when your system asks for reduced motion.
- **Gold focus rings** — the outline round whatever the keyboard is on, in the House's heading colour.
- **Clean tables in boxes** — tables inside cards and leaves get a firm border, a quiet rule under each row and headings in the House's colour.
- **Chosen-row wash** *(off by default)* — the open file and tab get a fading wash in the House's colour, with a ❧ beside the file name.
- **Hide properties in reading view** — hides the Properties panel in Reading View on `armarius` notes.

The **Season dial** and **M. Library view** settings only set CSS variables (`--am-dial`, `--am-library-default`) for your own widgets or scripts to read; they change nothing by themselves.

---

## Licences & Attribution

See [LICENSE](LICENSE) (GPL-3.0-only) and [NOTICE.md](NOTICE.md) for full details:

- **Theme CSS & generated paper textures**: **GPL-3.0-only**, © 2026 **Apoapsis**.
- **House sigil watermarks**: Adapted from Atlas Games's Open Ars Magica symbols — Based on the material for *Ars Magica*, ©1993–2024, licensed by Trident, Inc. d/b/a Atlas Games®, under **CC-BY-SA 4.0**.
- **Embedded fonts**: *EB Garamond*, *Uncial Antiqua*, *Cinzel*, and *Manufacturing Consent* under the **SIL Open Font License 1.1**.
