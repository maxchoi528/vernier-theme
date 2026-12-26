<div align="center">

# Vernier

**A precision industrial instrument theme for Obsidian.**  
Matte hardware finishes, calibrated dot-matrix grids, monospaced keycap tags, and signal-vermilion status pips.

[![Version](https://img.shields.io/badge/version-1.0.0-c13817?style=flat-square)](https://github.com/maxchoi528/vernier-theme/releases/tag/1.0.0)
[![Obsidian](https://img.shields.io/badge/Obsidian-1.5%2B-31353c?style=flat-square)](https://obsidian.md/)
[![Modes](https://img.shields.io/badge/modes-Light%20%26%20Dark-246646?style=flat-square)](#presets)
[![Style Settings](https://img.shields.io/badge/Style%20Settings-19%20controls-23508e?style=flat-square)](#customization)
[![License](https://img.shields.io/badge/license-MIT-44413b?style=flat-square)](LICENSE)

[Preview](#preview) · [Presets](#presets) · [Installation](#installation) · [Customization](#customization) · [Plugins](#plugin-compatibility) · [Accessibility](#accessibility)

<br>

![Vernier Light and Dark Workspace](screenshot.png)

</div>

---

## Highlights

- **Tactile Instrument Geometry** — Tight `2px–4px` machined radii, exposed `1px` calibration dividers, top-pip signal tabs, recessed LCD Properties panels, and an optional subtle dot-matrix canvas.
- **Technical Typography** — Clean neo-grotesque sans paired with `JetBrains Mono` / `SF Mono` for metadata, table headers, uppercase keycap `[tag]` chips, and status bars (plus full CJK fallbacks in CSS).
- **5 Matte Hardware Finishes** — `Field` (bone & vermilion), `Ceramic` (lab white & cobalt), `Anodized` (aluminum & phosphor mint), `Signal` (drafting putty & amber), and `Graphite` (ash & crimson).
- **Zero Debt & Offline Pure** — **52/52** Obsidian core tokens, `35.2 KB`, `0` `!important`, `0` `@import`, `0` external URLs inside `theme.css`, and 15 single-source `mask-image` micro-switch checkboxes.

---

## Preview

![Vernier Components Showcase](docs/components-showcase.png)

---

## Presets

![Vernier 5 Hardware Finish Presets](docs/presets-gallery.png)

| Preset | Light Surface | Dark Surface | Signal Accent (L / D) | Body Contrast (L / D) |
| --- | --- | --- | --- | ---: |
| **Field** *(default)* | Matte Bone | Anodized Gunmetal | Vermilion (`#c13817` / `#ff7247`) | `14.89x` / `14.09x` |
| **Ceramic** | Lab White | Carbon Lab | Cobalt / Cyan | `16.18x` / `14.28x` |
| **Anodized** | Brushed Aluminum | Slate Alloy | Forest / Mint | `15.31x` / `13.85x` |
| **Signal** | Drafting Putty | Graphite Chassis | Amber / Safety Gold | `14.76x` / `14.25x` |
| **Graphite** | Neutral Ash | Matte Obsidian | Crimson / Rose | `15.46x` / `14.70x` |

---

## Installation

1. Open **Settings → Appearance → Themes → Manage** in Obsidian.
2. Search for **Vernier**, click **Install and use**.
3. *(Recommended)* Install [**Style Settings**](obsidian://show-plugin?id=obsidian-style-settings) to switch hardware finishes, adjust column width, callout modules, and tab indicators.

<details>
<summary><strong>Manual Installation</strong></summary>

Download `theme.css` and `manifest.json` from the [latest release](https://github.com/maxchoi528/vernier-theme/releases/latest) and copy them into `<your-vault>/.obsidian/themes/Vernier/`.

</details>

---

## Customization

19 Style Settings controls across 5 groups: **Instrument Finish & Signal Accent**, **Typography & Scale**, **Instrument Modules**, **Chassis & Controls**, and **Accessibility & Mobile**.

Helper `cssclasses`: `cards`, `list-cards`, `table-wide`.

Extended task checkboxes: `[ ]` `[x]` `[!]` `[?]` `[/]` `[-]` `[>]` `[<]` `[*]` `[i]` `[I]` `[b]` `[l]` `[$]` `[S]`.

---

## Plugin Compatibility

Style Settings · Dataview · Obsidian Bases · Kanban · Calendar · Canvas · Graph.

---

## Accessibility

- WCAG AAA body contrast across all 10 preset × mode combinations (`13.85x`–`16.18x`) and AA+ accents (`4.54x`–`9.76x`).
- Full `:focus-visible` keyboard outlines, `42px` `.is-mobile` touch targets, `prefers-reduced-motion`, and clean print styles.

---

## Contributing & License

- See [CONTRIBUTING.md](CONTRIBUTING.md) or open an issue on GitHub.
- Licensed under [MIT](LICENSE).
- Optional support: [Buy Max a coffee on Ko-fi](https://ko-fi.com/hearthcraft).
