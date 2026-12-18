<div align="center">

# Forest and Cream

**A calm, high-contrast forest green and warm cream theme for Obsidian.**

[![Install in Obsidian](https://img.shields.io/badge/Install%20in-Obsidian-C9A25B?style=for-the-badge&logo=obsidian&logoColor=0B120E)](https://community.obsidian.md/themes/forest-and-cream)

![Forest and Cream Theme Preview](screenshot.png)

</div>

---

## Philosophy

Built for long-form writing, technical notes, and daily focus without visual noise:

- **Deep Forest & Warm Cream**: Low-glare `#0B120E` dark canvas and warm `#FAF8F4` paper light mode, paired with antique brass (`#C9A25B`) and pine (`#1F5139`) accents.
- **Zero visual clutter**: No heavy blurs, background textures, or compositing glitches when scrolling.
- **Crisp UI & layout**: Properly sized buttons, dropdowns, modals, command palettes, and inline titles without text clipping.
- **Harmonized plugins**: Tuned styles for Dataview, Bases, Kanban, Calendar, Canvas, Mermaid, and PDF views.

---

## Customization

Works out of the box, with optional controls via the **[Style Settings](https://community.obsidian.md/plugins/obsidian-style-settings)** plugin:

- **Accent color**: Antique Brass (default), Sage Pine, Warm Terracotta, or Archival Gold.
- **Body font style**: Sans-serif (`Fira Sans` / system) or Editorial Serif (`Newsreader` / `Georgia`).
- **Layout & UI toggles**: Full-width notes, colorful headings, active line highlight, compact floating status bar, and dimmed inactive panes.

### Per-Note `cssclasses`

Add any of these to a note's frontmatter `cssclasses`:

- `wide` or `full-width` — expand the note to full pane width (great for dashboards and wide tables).
- `no-inline-title` — hide the inline note title on landing/dashboard pages.

---

## Color Palette

### Dark Mode (Deep Forest & Brass)
| Role | Hex | Description |
| :--- | :--- | :--- |
| Background | `#0B120E` | Deep forest-obsidian canvas |
| Surface | `#101A14` | Sidebars, panels, and modals |
| Surface Alt | `#15221A` | Buttons, table headers, hover states |
| Border | `#1E2E24` | Subtle structural dividers |
| Text | `#E9E5DC` | Warm cream / parchment body text |
| Muted | `#93A398` | Sage secondary labels |
| Accent | `#C9A25B` | Antique brass links, active tabs, and highlights |
| Secondary | `#5FA382` | Sage-emerald graph nodes and tags |

### Light Mode (Warm Cream & Pine)
| Role | Hex | Description |
| :--- | :--- | :--- |
| Background | `#FAF8F4` | Warm cream paper canvas |
| Surface | `#F2EFE9` | Sidebars and panels |
| Surface Alt | `#EAE5DC` | Elevated controls and table headers |
| Border | `#DED8CC` | Soft parchment borders |
| Text | `#131B16` | Deep pine-charcoal text |
| Muted | `#525E56` | Muted moss labels |
| Accent | `#1F5139` | Deep forest green primary accent |

---

## Installation

### Community Themes (Recommended)
1. Open **Settings -> Appearance -> Themes -> Manage** in Obsidian.
2. Search for **Forest and Cream** and click **Install and use**.

### Manual Installation
1. Download `manifest.json` and `theme.css` from the [latest release](https://github.com/gryg/obsidian-forest-cream/releases/latest).
2. Place them in `<YourVault>/.obsidian/themes/Forest and Cream/`.
3. Select **Forest and Cream** under **Settings -> Appearance -> Themes**.

## Publishing a Release

Update the version in `manifest.json`, commit the change, and push a tag with
the same version (for example, `1.2.0`). The release workflow checks that the
tag matches the manifest, then publishes a GitHub Release with `manifest.json`
and `theme.css` attached as assets.
