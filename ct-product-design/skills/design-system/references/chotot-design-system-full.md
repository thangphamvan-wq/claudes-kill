# CHOTOT Design System v3.0 — Complete Reference

> **Single-file reference** combining all design tokens and component documentation.
> Use the Table of Contents below to jump to any section.

---

## Table of Contents

- [Design System Tokens — CHOTOT Design System v3.0](#ds-token)
- [Announcer Component — CHOTOT Design System v3.0](#announcer)
- [Avatar Component — CHOTOT Design System v3.0](#avatar)
- [Breadcrumbs Item Component — CHOTOT Design System v3.0](#breadcrumbs-item)
- [Button Component — CHOTOT Design System v3.0](#button)
- [Checkbox Component — CHOTOT Design System v3.0](#checkbox)
- [Chip Component — CHOTOT Design System v3.0](#chip)
- [Drawer Component — CHOTOT Design System v3.0](#drawer)
- [Empty State Component — CHOTOT Design System v3.0](#empty-state)
- [Icon Button Component — CHOTOT Design System v3.0](#icon-button)
- [Icon System — General — CHOTOT Design System v3.0](#icon-system)
- [Input Field Component — CHOTOT Design System v3.0](#input-field)
- [Input Field — Currency Component — CHOTOT Design System v3.0](#input-field-currency)
- [Input Field — Dropdown Component — CHOTOT Design System v3.0](#input-field-dropdown)
- [Input Field — Multi-Select Dropdown Component — CHOTOT Design System v3.0](#input-field-multi-select-dropdown)
- [Input Field — Range Component — CHOTOT Design System v3.0](#input-field-range)
- [Input Field — Search Component — CHOTOT Design System v3.0](#input-field-search)
- [Input Field — Text Area Component — CHOTOT Design System v3.0](#input-field-textarea)
- [Navigation — Desktop Component — CHOTOT Design System v3.0](#navigation-desktop)
- [Radio Component — CHOTOT Design System v3.0](#radio)

---

<a id="ds-token"></a>
## Design System Tokens — CHOTOT Design System v3.0

### Overview

This document covers all design tokens used in the CHOTOT Design System. Tokens are organized into three top-level categories:

1. **Color** — Primitive color scales and per-brand semantic themes
2. **Measurement** — Spacing, padding, radius, and stroke
3. **Typography** — Font primitives and usage-level type styles

---

### Table of Contents

- [1. Color Primitives](#1-color-primitives)
  - [Gray](#gray)
  - [Red](#red)
  - [Green](#green)
  - [Orange](#orange)
  - [Blue](#blue)
  - [Yellow](#yellow)
  - [Overlay](#overlay)
  - [Brand Palettes](#brand-palettes)
- [2. Semantic Themes](#2-semantic-themes)
  - [Logo](#logo)
  - [Border](#border)
  - [Background](#background)
  - [Text](#text)
  - [Icon](#icon)
  - [Interaction](#interaction)
  - [Button](#button)
  - [Skeleton](#skeleton)
- [3. Measurement](#3-measurement)
  - [Spacing (Gap)](#spacing-gap)
  - [Padding](#padding)
  - [Radius](#radius)
  - [Stroke](#stroke)
- [4. Typography Primitives](#4-typography-primitives)
- [5. Typography Usage Styles](#5-typography-usage-styles)

---

### 1. Color Primitives

Primitive color scales are the raw source of truth. They are not used directly in components — semantic theme tokens alias into these values.

#### Gray

| Token | Value | Swatch |
|-------|-------|--------|
| `gray-0` | `#ffffff` | ⬜ |
| `gray-25` | `#f7f7f7` | ⬜ |
| `gray-50` | `#f4f4f4` | ⬜ |
| `gray-75` | `#e8e8e8` | ⬜ |
| `gray-100` | `#dddddd` | ◻️ |
| `gray-200` | `#c0c0c0` | 🔲 |
| `gray-300` | `#a7a7a7` | 🔲 |
| `gray-400` | `#8c8c8c` | 🔲 |
| `gray-500` | `#737373` | ⬛ |
| `gray-600` | `#595959` | ⬛ |
| `gray-700` | `#404040` | ⬛ |
| `gray-800` | `#2e2e2e` | ⬛ |
| `gray-900` | `#222222` | ⬛ |

#### Red

| Token | Value |
|-------|-------|
| `red-50` | `#feebef` |
| `red-75` | `#fcd6df` |
| `red-100` | `#fbc2cf` |
| `red-200` | `#f9adbf` |
| `red-300` | `#f6849e` |
| `red-400` | `#f35b7e` |
| `red-500` | `#f0325e` |
| `red-600` | `#cb294e` |
| `red-700` | `#a6203f` |
| `red-800` | `#82162f` |
| `red-900` | `#5d0d20` |

#### Green

| Token | Value |
|-------|-------|
| `green-50` | `#ecf9f1` |
| `green-75` | `#d9f2e4` |
| `green-100` | `#abe7c5` |
| `green-200` | `#6ed498` |
| `green-300` | `#26c06e` |
| `green-400` | `#12a154` |
| `green-500` | `#108446` |
| `green-600` | `#0f6638` |
| `green-700` | `#0d4a29` |
| `green-800` | `#0e3a22` |
| `green-900` | `#082b18` |

#### Orange

| Token | Value |
|-------|-------|
| `orange-50` | `#fff4ec` |
| `orange-75` | `#ffe4d5` |
| `orange-100` | `#ffceb4` |
| `orange-200` | `#ffa97b` |
| `orange-300` | `#fb7328` |
| `orange-400` | `#e16725` |
| `orange-500` | `#c44e0e` |
| `orange-600` | `#993600` |
| `orange-700` | `#6d2600` |
| `orange-800` | `#591f00` |
| `orange-900` | `#471900` |

#### Blue

| Token | Value |
|-------|-------|
| `blue-50` | `#f2f6fc` |
| `blue-75` | `#e4ecfb` |
| `blue-100` | `#cadbf7` |
| `blue-200` | `#a3c0f5` |
| `blue-300` | `#7fa7f0` |
| `blue-400` | `#548af0` |
| `blue-500` | `#306bd9` |
| `blue-600` | `#1952ba` |
| `blue-700` | `#113b8a` |
| `blue-800` | `#0b2f70` |
| `blue-900` | `#0b234f` |

#### Yellow

| Token | Value |
|-------|-------|
| `yellow-50` | `#fff8d6` |
| `yellow-75` | `#ffed9f` |
| `yellow-100` | `#ffd400` |
| `yellow-200` | `#ffc800` |
| `yellow-300` | `#ffba00` |
| `yellow-400` | `#cc8f00` |
| `yellow-500` | `#9e6c00` |
| `yellow-600` | `#7f5500` |
| `yellow-700` | `#603f00` |
| `yellow-800` | `#4f3200` |
| `yellow-900` | `#432900` |

#### Overlay

| Token | Value |
|-------|-------|
| `gray-0---10%` | `rgba(255, 255, 255, 0.10)` |
| `gray-0---50%` | `rgba(255, 255, 255, 0.50)` |
| `gray-0---75%` | `rgba(255, 255, 255, 0.75)` |
| `gray-900---50%` | `rgba(34, 34, 34, 0.50)` |

#### Brand Palettes

Each product brand ships its own primitive palette alongside the shared scales.

##### Chợ Tốt (`chotot`)

| Token | Value |
|-------|-------|
| `chotot-50` | `#fff8d6` |
| `chotot-75` | `#ffe884` |
| `chotot-100` | `#ffd400` |
| `chotot-200` | `#ffc800` |
| `chotot-300` | `#ffba00` |
| `chotot-400` | `#cc8f00` |
| `chotot-500` | `#9e6c00` |
| `chotot-600` | `#7f5500` |
| `chotot-700` | `#603f00` |
| `chotot-800` | `#4f3200` |
| `chotot-900` | `#432900` |

##### Nhà Tốt (`nhatot`)

| Token | Value |
|-------|-------|
| `nhatot-50` | `#fff1e3` |
| `nhatot-75` | `#ffe5cf` |
| `nhatot-100` | `#ffcfab` |
| `nhatot-200` | `#ffaf7a` |
| `nhatot-300` | `#fb7328` |
| `nhatot-400` | `#fa6819` |
| `nhatot-500` | `#d14200` |
| `nhatot-600` | `#a33100` |
| `nhatot-700` | `#752506` |
| `nhatot-800` | `#5e1a03` |
| `nhatot-900` | `#451608` |

##### Việc Làm Tốt (`vieclamtot`)

| Token | Value |
|-------|-------|
| `vieclamtot-50` | `#f2f6fc` |
| `vieclamtot-75` | `#e4ecfb` |
| `vieclamtot-100` | `#cadbf7` |
| `vieclamtot-200` | `#a3c0f5` |
| `vieclamtot-300` | `#7fa7f0` |
| `vieclamtot-400` | `#548af0` |
| `vieclamtot-500` | `#306bd9` |
| `vieclamtot-600` | `#1952ba` |
| `vieclamtot-700` | `#113b8a` |
| `vieclamtot-800` | `#0b2f70` |
| `vieclamtot-900` | `#0b234f` |

##### Chợ Tốt Xe (`chototxe`)

| Token | Value |
|-------|-------|
| `chototxe-50` | `#fff8d6` |
| `chototxe-75` | `#ffe884` |
| `chototxe-100` | `#ffd400` |
| `chototxe-200` | `#ffc800` |
| `chototxe-300` | `#ffba00` |
| `chototxe-400` | `#cc8f00` |
| `chototxe-500` | `#9e6c00` |
| `chototxe-600` | `#7f5500` |
| `chototxe-700` | `#603f00` |
| `chototxe-800` | `#4f3200` |
| `chototxe-900` | `#432900` |

---

### 2. Semantic Themes

Semantic tokens give meaning to primitive values. They are defined per brand theme. The system ships four themes: `gds` (Chợ Tốt), `veh` (Chợ Tốt Xe), `pty` (Nhà Tốt), `job` (Việc Làm Tốt).

Token names are **identical across all themes** — only their resolved values differ.

#### Logo

| Token | gds | veh | pty | job |
|-------|-----|-----|-----|-----|
| `logo-primary` | `#ffba00` | `#ffd400` | `#fa6819` | `#306bd9` |
| `logo-secondary` | `#ffba00` | `#ffba00` | `#ffba00` | `#ffba00` |
| `logo-on-black` | `#ffffff` | `#ffffff` | `#ffffff` | `#ffffff` |

#### Border

| Token | gds | veh | pty | job | Usage |
|-------|-----|-----|-----|-----|-------|
| `border-divider` | `#f4f4f4` | `#f4f4f4` | `#f4f4f4` | `#f4f4f4` | Subtle section dividers |
| `border-thin` | `#e8e8e8` | `#e8e8e8` | `#e8e8e8` | `#e8e8e8` | Thin lines |
| `border-regular` | `#dddddd` | `#dddddd` | `#dddddd` | `#dddddd` | Default borders |
| `border-bold` | `#8c8c8c` | `#8c8c8c` | `#8c8c8c` | `#8c8c8c` | Emphasized borders |
| `border-active` | `#ffd400` | `#ffd400` | `#fa6819` | `#306bd9` | Focus / selected state |
| `border-brand` | `#ffd400` | `#ffd400` | `#fa6819` | `#306bd9` | Brand accent border |
| `border-info` | `#306bd9` | `#306bd9` | `#306bd9` | `#306bd9` | Informational |
| `border-success` | `#12a154` | `#12a154` | `#12a154` | `#12a154` | Success state |
| `border-error` | `#f0325e` | `#f0325e` | `#f0325e` | `#f0325e` | Error state |
| `border-warning` | `#fb7328` | `#fb7328` | `#fb7328` | `#fb7328` | Warning state |
| `border-disabled` | `#c0c0c0` | `#c0c0c0` | `#c0c0c0` | `#c0c0c0` | Disabled state |
| `border-black` | `#222222` | `#222222` | `#222222` | `#222222` | High-contrast border |
| `border-blank` | `#ffffff` | `#ffffff` | `#ffffff` | `#ffffff` | White / invisible border |
| `border-overlay` | `rgba(255,255,255,0.50)` | `rgba(255,255,255,0.50)` | `rgba(255,255,255,0.50)` | `rgba(255,255,255,0.50)` | Borders on dark surfaces |

#### Background

##### Light Backgrounds

| Token | gds | veh | pty | job | Usage |
|-------|-----|-----|-----|-----|-------|
| `background-primary` | `#ffffff` | `#ffffff` | `#ffffff` | `#ffffff` | Main surface |
| `background-app` | `#f7f7f7` | `#f7f7f7` | `#f7f7f7` | `#f7f7f7` | App shell / page bg |
| `background-secondary` | `#f4f4f4` | `#f4f4f4` | `#f4f4f4` | `#f4f4f4` | Secondary surface |
| `background-tertiary` | `#e8e8e8` | `#e8e8e8` | `#e8e8e8` | `#e8e8e8` | Tertiary surface |
| `background-disable` | `#c0c0c0` | `#c0c0c0` | `#c0c0c0` | `#c0c0c0` | Disabled surface |
| `background-brand-light` | `#fff8d6` | `#fff8d6` | `#fff1e3` | `#f2f6fc` | Tinted brand surface |
| `background-brand-light-secondary` | `#ffe884` | `#ffe884` | `#ffe5cf` | `#e4ecfb` | Deeper tinted brand surface |
| `background-error-light` | `#feebef` | `#feebef` | `#feebef` | `#feebef` | Error tint |
| `background-info-light` | `#f2f6fc` | `#f2f6fc` | `#f2f6fc` | `#f2f6fc` | Info tint |
| `background-success-light` | `#ecf9f1` | `#ecf9f1` | `#ecf9f1` | `#ecf9f1` | Success tint |
| `background-warning-light` | `#fff4ec` | `#fff4ec` | `#fff4ec` | `#fff4ec` | Warning tint |

##### Solid Backgrounds

| Token | gds | veh | pty | job | Usage |
|-------|-----|-----|-----|-----|-------|
| `background-brand` | `#ffd400` | `#ffd400` | `#fa6819` | `#306bd9` | Primary brand fill |
| `background-chotot` | `#ffd400` | `#ffd400` | `#ffd400` | `#ffd400` | Chợ Tốt fill (always yellow) |
| `background-appwrapper` | `#ffd400` | `#ffd400` | `#ffd400` | `#ffd400` | App wrapper fill |
| `background-inverted` | `#222222` | `#222222` | `#222222` | `#222222` | Dark inverted surface |
| `background-info` | `#306bd9` | `#306bd9` | `#306bd9` | `#306bd9` | Info fill |
| `background-success` | `#12a154` | `#12a154` | `#12a154` | `#12a154` | Success fill |
| `background-error` | `#f0325e` | `#f0325e` | `#f0325e` | `#f0325e` | Error fill |
| `background-warning` | `#fb7328` | `#fb7328` | `#fb7328` | `#fb7328` | Warning fill |
| `background-overlay` | `rgba(34,34,34,0.50)` | `rgba(34,34,34,0.50)` | `rgba(34,34,34,0.50)` | `rgba(34,34,34,0.50)` | Modal scrim |
| `background-overlay-inverted` | `rgba(255,255,255,0.10)` | `rgba(255,255,255,0.10)` | `rgba(255,255,255,0.10)` | `rgba(255,255,255,0.10)` | Light overlay on dark |

#### Text

| Token | gds | veh | pty | job | Usage |
|-------|-----|-----|-----|-----|-------|
| `text-primary` | `#222222` | `#222222` | `#222222` | `#222222` | Default body text |
| `text-secondary` | `#595959` | `#595959` | `#595959` | `#595959` | Supporting text |
| `text-tertiary` | `#8c8c8c` | `#8c8c8c` | `#8c8c8c` | `#8c8c8c` | Placeholder / hint text |
| `text-on-background` | `#222222` | `#222222` | `#ffffff` | `#ffffff` | Text on brand bg |
| `text-brand` | `#cc8f00` | `#cc8f00` | `#fa6819` | `#306bd9` | Brand-colored text |
| `text-link` | `#306bd9` | `#306bd9` | `#306bd9` | `#306bd9` | Hyperlinks |
| `text-info` | `#306bd9` | `#306bd9` | `#306bd9` | `#306bd9` | Informational |
| `text-success` | `#12a154` | `#12a154` | `#12a154` | `#12a154` | Success message |
| `text-error` | `#f0325e` | `#f0325e` | `#f0325e` | `#f0325e` | Error message |
| `text-warning` | `#fb7328` | `#fb7328` | `#fb7328` | `#fb7328` | Warning message |
| `text-chotot` | `#ffd400` | `#ffd400` | `#ffd400` | `#ffd400` | Chợ Tốt yellow (always) |
| `text-disabled` | `#c0c0c0` | `#c0c0c0` | `#c0c0c0` | `#c0c0c0` | Disabled text |
| `text-blank` | `#ffffff` | `#ffffff` | `#ffffff` | `#ffffff` | White text (on dark bg) |
| `text-overlay` | `rgba(255,255,255,0.75)` | — | — | — | Primary overlay text |
| `text-overlay-secondary` | `rgba(255,255,255,0.50)` | — | — | — | Secondary overlay text |

#### Icon

| Token | gds | veh | pty | job | Usage |
|-------|-----|-----|-----|-----|-------|
| `icon-primary` | `#222222` | `#222222` | `#222222` | `#222222` | Default icon |
| `icon-secondary` | `#595959` | `#595959` | `#595959` | `#595959` | Supporting icon |
| `icon-tertiary` | `#8c8c8c` | `#8c8c8c` | `#8c8c8c` | `#8c8c8c` | Subtle icon |
| `icon-on-background` | `#222222` | `#222222` | `#ffffff` | `#ffffff` | Icon on brand bg |
| `icon-brand` | `#ffba00` | `#ffba00` | `#fa6819` | `#306bd9` | Brand-colored icon |
| `icon-chotot` | `#ffba00` | `#ffba00` | `#ffba00` | `#ffba00` | Chợ Tốt icon (always) |
| `icon-chotot-bold` | `#cc8f00` | `#cc8f00` | `#cc8f00` | `#cc8f00` | Bold Chợ Tốt icon |
| `icon-info` | `#306bd9` | `#306bd9` | `#306bd9` | `#306bd9` | Info icon |
| `icon-success` | `#12a154` | `#12a154` | `#12a154` | `#12a154` | Success icon |
| `icon-error` | `#f0325e` | `#f0325e` | `#f0325e` | `#f0325e` | Error icon |
| `icon-warning` | `#fb7328` | `#fb7328` | `#fb7328` | `#fb7328` | Warning icon |
| `icon-blank` | `#ffffff` | `#ffffff` | `#ffffff` | `#ffffff` | White icon (on dark bg) |
| `icon-disabled` | `#c0c0c0` | `#c0c0c0` | `#c0c0c0` | `#c0c0c0` | Disabled icon |

#### Interaction

Interaction tokens define background color changes on hover and pressed states.

##### Solid Interactions

| Token | gds | veh | pty | job | Usage |
|-------|-----|-----|-----|-----|-------|
| `interaction-brand-hover` | `#ffe884` | `#ffe884` | `#fb7328` | `#548af0` | Brand button hover |
| `interaction-brand-pressed` | `#ffba00` | `#ffba00` | `#d14200` | `#1952ba` | Brand button pressed |
| `interaction-chotot-hover` | `#ffe884` | `#ffe884` | `#ffe884` | `#ffe884` | Chotot hover (always) |
| `interaction-chotot-pressed` | `#ffc800` | `#ffc800` | `#ffc800` | `#ffc800` | Chotot pressed (always) |

> **⚠ `interaction-brand-pressed` vs `interaction-chotot-pressed`:**
> - `interaction-brand-pressed` — per-vertical pressed color. Use for brand-colored buttons that follow the vertical theme (GDS/VEH = `#ffba00`, PTY = `#d14200`, JOB = `#1952ba`).
> - `interaction-chotot-pressed` — always `#ffc800` regardless of vertical. Use for elements that must stay in Chợ Tốt yellow even in PTY/JOB (e.g. cross-vertical navigation, Chợ Tốt logo interactions).
> - For GDS/VEH these are similar but NOT identical (`#ffba00` vs `#ffc800`). Always use the correct token.
| `interaction-success-hover` | `#26c06e` | `#26c06e` | `#26c06e` | `#26c06e` | Success hover |
| `interaction-success-pressed` | `#108446` | `#108446` | `#108446` | `#108446` | Success pressed |
| `interaction-error-hover` | `#f35b7e` | `#f35b7e` | `#f35b7e` | `#f35b7e` | Error hover |
| `interaction-error-pressed` | `#cb294e` | `#cb294e` | `#cb294e` | `#cb294e` | Error pressed |
| `interaction-info-hover` | `#548af0` | `#548af0` | `#548af0` | `#548af0` | Info hover |
| `interaction-info-pressed` | `#1952ba` | `#1952ba` | `#1952ba` | `#1952ba` | Info pressed |
| `interaction-warning-hover` | `#ffa97b` | `#ffa97b` | `#ffa97b` | `#ffa97b` | Warning hover |
| `interaction-warning-pressed` | `#e16725` | `#e16725` | `#e16725` | `#e16725` | Warning pressed |
| `interaction-neutral-hover` | `#595959` | `#595959` | `#595959` | `#595959` | Neutral/Black hover |
| `interaction-neutral-pressed` | `#404040` | `#404040` | `#404040` | `#404040` | Neutral/Black pressed |

##### Light Interactions

| Token | gds | veh | pty | job | Usage |
|-------|-----|-----|-----|-----|-------|
| `interaction-primary-hover` | `#f4f4f4` | `#f4f4f4` | `#f4f4f4` | `#f4f4f4` | Secondary/Tertiary/Ghost hover |
| `interaction-brand-light-hover` | `#fff8d6` | `#fff8d6` | `#ffe5cf` | `#e4ecfb` | Brand tonal hover |
| `interaction-brand-light-pressed` | `#ffd400` | `#ffd400` | `#ffcfab` | `#cadbf7` | Brand tonal pressed |
| `interaction-neutral-light-hover` | `#e8e8e8` | `#e8e8e8` | `#e8e8e8` | `#e8e8e8` | Neutral light hover |
| `interaction-neutral-light-pressed` | `#dddddd` | `#dddddd` | `#dddddd` | `#dddddd` | Neutral light pressed |
| `interaction-success-light-hover` | `#d9f2e4` | `#d9f2e4` | `#d9f2e4` | `#d9f2e4` | Success tonal hover |
| `interaction-success-light-pressed` | `#abe7c5` | `#abe7c5` | `#abe7c5` | `#abe7c5` | Success tonal pressed |
| `interaction-error-light-hover` | `#fcd6df` | `#fcd6df` | `#fcd6df` | `#fcd6df` | Error tonal hover |
| `interaction-error-light-pressed` | `#fbc2cf` | `#fbc2cf` | `#fbc2cf` | `#fbc2cf` | Error tonal pressed |
| `interaction-info-light-hover` | `#e4ecfb` | `#e4ecfb` | `#e4ecfb` | `#e4ecfb` | Info tonal hover |
| `interaction-info-light-pressed` | `#cadbf7` | `#cadbf7` | `#cadbf7` | `#cadbf7` | Info tonal pressed |
| `interaction-warning-light-hover` | `#ffe4d5` | `#ffe4d5` | `#ffe4d5` | `#ffe4d5` | Warning tonal hover |
| `interaction-warning-light-pressed` | `#ffceb4` | `#ffceb4` | `#ffceb4` | `#ffceb4` | Warning tonal pressed |

#### Button

##### Solid Button Backgrounds

| Token | gds | veh | pty | job | Usage |
|-------|-----|-----|-----|-----|-------|
| `button-primary` | `#ffd400` | `#ffd400` | `#fa6819` | `#306bd9` | Primary button bg |
| `button-success` | `#12a154` | `#12a154` | `#12a154` | `#12a154` | Success button bg |
| `button-error` | `#f0325e` | `#f0325e` | `#f0325e` | `#f0325e` | Error button bg |
| `button-info` | `#306bd9` | `#306bd9` | `#306bd9` | `#306bd9` | Info button bg |
| `button-neutral` | `#222222` | `#222222` | `#222222` | `#222222` | Black-Primary button bg |
| `button-blank` | `#ffffff` | `#ffffff` | `#ffffff` | `#ffffff` | Tertiary button bg |
| `button-chotot` | `#ffd400` | `#ffd400` | `#ffd400` | `#ffd400` | Chợ Tốt button (always) |
| `button-appwrapper` | `#ffd400` | `#ffd400` | `#fa6819` | `#306bd9` | App-level CTA |
| `button-disabled` | `#c0c0c0` | `#c0c0c0` | `#c0c0c0` | `#c0c0c0` | Disabled bg (all types) |

##### Tonal Button Backgrounds

| Token | gds | veh | pty | job | Usage |
|-------|-----|-----|-----|-----|-------|
| `button-secondary` | `#fff8d6` | `#fff8d6` | `#fff1e3` | `#f2f6fc` | Secondary (tonal) button bg |
| `button-tonal-neutral` | `#f4f4f4` | `#f4f4f4` | `#f4f4f4` | `#f4f4f4` | Neutral tonal bg |
| `button-tonal-success` | `#ecf9f1` | `#ecf9f1` | `#ecf9f1` | `#ecf9f1` | Success tonal bg |
| `button-tonal-error` | `#feebef` | `#feebef` | `#feebef` | `#feebef` | Error tonal bg |
| `button-tonal-info` | `#f2f6fc` | `#f2f6fc` | `#f2f6fc` | `#f2f6fc` | Info tonal bg |

#### Skeleton

| Token | Value | Usage |
|-------|-------|-------|
| `skeleton-background` | `#f4f4f4` | Skeleton container fill |
| `skeleton-item` | `#e8e8e8` | Animated shimmer element |

---

### 3. Measurement

#### Spacing (Gap)

Used for `gap` between flex/grid children.

| Token | Value |
|-------|-------|
| `gap-min-2` | `2px` |
| `gap-2x-small-4` | `4px` |
| `gap-2x-small-6` | `6px` |
| `gap-x-small-8` | `8px` |
| `gap-small-12` | `12px` |
| `gap-medium-16` | `16px` |
| `gap-large-20` | `20px` |

#### Padding

Used for internal component padding.

| Token | Value |
|-------|-------|
| `padding-min-2` | `2px` |
| `padding-2x-small-4` | `4px` |
| `padding-2x-small-6` | `6px` |
| `padding-x-small-8` | `8px` |
| `padding-small-12` | `12px` |
| `padding-medium-16` | `16px` |
| `padding-large-20` | `20px` |

#### Radius

| Token | Value | Usage |
|-------|-------|-------|
| `radius-ad-small` | `4px` | Small ad cards |
| `radius-ad` | `6px` | Standard ad cards |
| `radius-card-small` | `8px` | Buttons, small cards |
| `radius-card` | `12px` | Standard cards |
| `radius-decoration` | `16px` | Decorative / large cards |
| `radius-modal` | `20px` | Modals, bottom sheets |
| `radius-pill` | `999px` | Pill shape / circles |

#### Stroke

| Token | Value | Usage |
|-------|-------|-------|
| `stroke-divider` | `1px` | Default borders |
| `stroke-action` | `2px` | Focus rings, active borders |
| `stroke-emphasize` | `3px` | Emphasized outlines |

---

### 4. Typography Primitives

Two font families are available. **Reddit Sans** is the primary typeface used across all components.

#### Font Families

| Token | Value |
|-------|-------|
| `font-family` (Reddit Sans) | `Reddit Sans` |
| `font-family` (Inter) | `Inter` |

#### Font Sizes

| Token | Value |
|-------|-------|
| `font-size-10` | `10px` |
| `font-size-12` | `12px` |
| `font-size-14` | `14px` |
| `font-size-16` | `16px` |
| `font-size-18` | `18px` |
| `font-size-20` | `20px` |
| `font-size-24` | `24px` |
| `font-size-32` | `32px` |

#### Font Weights

| Token | Value | Name |
|-------|-------|------|
| `font-weight-light` | `300` | Light |
| `font-weight-regular` | `400` | Regular |
| `font-weight-medium` | `500` | Medium |
| `font-weight-semi-bold` | `600` | Semi Bold |
| `font-weight-bold` | `700` | Bold |
| `font-weight-extra-bold` | `800` | Extra Bold |

#### Line Heights

| Token | Value |
|-------|-------|
| `line-height-16` | `16px` |
| `line-height-18` | `18px` |
| `line-height-20` | `20px` |
| `line-height-24` | `24px` |
| `line-height-26` | `26px` |
| `line-height-28` | `28px` |
| `line-height-32` | `32px` |
| `line-height-40` | `40px` |

---

### 5. Typography Usage Styles

Semantic type styles compose the primitives above into named roles. All styles use **Reddit Sans**.

#### Display

Large editorial headings and page-level titles.

| Style | Font Size | Weight | Line Height | Letter Spacing |
|-------|-----------|--------|-------------|----------------|
| `display-page` | `32px` | `700` | `40px` | `0px` |
| `display-section` | `24px` | `700` | `32px` | `0px` |
| `display-caption` | `20px` | `700` | `28px` | `0px` |
| `display-annotation` | `18px` | `700` | `26px` | `0px` |

#### Header

Section and component-level headers.

| Style | Font Size | Weight | Line Height | Letter Spacing |
|-------|-----------|--------|-------------|----------------|
| `header-page` | `20px` | `600` | `28px` | `0px` |
| `header-section` | `16px` | `600` | `24px` | `0px` |
| `header-caption` | `14px` | `600` | `20px` | `0px` |
| `header-annotation` | `12px` | `600` | `18px` | `0px` |

#### Label

Interactive element labels (buttons, tabs, form labels).

| Style | Font Size | Weight | Line Height | Letter Spacing |
|-------|-----------|--------|-------------|----------------|
| `label-page` | `16px` | `700` | `24px` | `0px` |
| `label-section` | `14px` | `700` | `20px` | `0px` |
| `label-caption` | `12px` | `700` | `18px` | `0px` |
| `label-annotation` | `10px` | `700` | `16px` | `0px` |

#### Body

Long-form and descriptive text.

| Style | Font Size | Weight | Line Height | Letter Spacing |
|-------|-----------|--------|-------------|----------------|
| `body-page` | `16px` | `400` | `24px` | `0px` |
| `body-section` | `14px` | `400` | `20px` | `0px` |
| `body-caption` | `12px` | `400` | `18px` | `0px` |
| `body-annotation` | `10px` | `400` | `16px` | `0px` |

#### Tagline

Supporting, medium-weight descriptive text.

| Style | Font Size | Weight | Line Height | Letter Spacing |
|-------|-----------|--------|-------------|----------------|
| `tagline-section` | `16px` | `500` | `20px` | `0px` |
| `tagline-caption` | `14px` | `500` | `20px` | `0px` |
| `tagline-annotation` | `12px` | `500` | `18px` | `0px` |
| `tagline-footext` | `10px` | `500` | `16px` | `0px` |

#### Miscellaneous

| Token | Value | Usage |
|-------|-------|-------|
| `text.text-link` | `#306bd9` | Standalone hyperlink color (same as `text-link` semantic token) |

> **⚠ Note:** This value was corrected from `#24a3a3` to `#306bd9` to match the semantic token `text-link` defined above. All hyperlink colors should use `#306bd9` consistently across verticals.

---

### Typography Scale Summary

| Style group | Sizes available | Weight |
|-------------|-----------------|--------|
| Display | 32 / 24 / 20 / 18 | **Bold 700** |
| Header | 20 / 16 / 14 / 12 | **Semi Bold 600** |
| Label | 16 / 14 / 12 / 10 | **Bold 700** |
| Body | 16 / 14 / 12 / 10 | Regular 400 |
| Tagline | 16 / 14 / 12 / 10 | Medium 500 |

---

### Brand Theme Quick Reference

| Property | gds (Chợ Tốt) | veh (CT Xe) | pty (Nhà Tốt) | job (Việc Làm) |
|----------|--------------|-------------|---------------|----------------|
| Brand color | `#ffd400` yellow | `#ffd400` yellow | `#fa6819` orange | `#306bd9` blue |
| Text on brand | dark `#222222` | dark `#222222` | light `#ffffff` | light `#ffffff` |
| Icon on brand | dark `#222222` | dark `#222222` | light `#ffffff` | light `#ffffff` |
| Border active | `#ffd400` | `#ffd400` | `#fa6819` | `#306bd9` |
| Button hover | `#ffe884` | `#ffe884` | `#fb7328` | `#548af0` |
| Button pressed | `#ffba00` | `#ffba00` | `#d14200` | `#1952ba` |

---

### Quick Gotchas — Common Implementation Mistakes

These mistakes occur repeatedly during implementation. Engineers should verify these are correct in every build.

**Color gotchas:**
- PTY brand = `#fa6819` (NOT `#ff8800`)
- `text-brand` GDS/VEH = `#cc8f00` (NOT `#ffd400` — that's `text-chotot`)
- `icon-brand` GDS/VEH = `#ffba00` (NOT `#ffd400` — that's `icon-chotot`)
- `background-appwrapper` = `#ffd400` for ALL verticals (always yellow, even PTY/JOB)
- `text-on-background`: GDS/VEH = `#222222` (dark), PTY/JOB = `#ffffff` (light) — mismatch breaks contrast
- `text-link` = `#306bd9` across ALL verticals (not vertical-specific)

**Typography gotchas:**
- Display weight = **Bold 700** (NOT semi-bold 600)
- Header weight = **Semi Bold 600** (NOT bold 700)
- `font-weight-medium` = 500 (NOT 700 — common IDE autocomplete error)
- Body weight = Regular 400, Tagline weight = Medium 500, Label weight = Bold 700

**Button gotchas:**
- Button icons use `icon-on-background` (NOT `icon-primary`) — the icon must contrast with the brand-colored button background
- `interaction-brand-pressed` is per-vertical; `interaction-chotot-pressed` (`#ffc800`) is always yellow
- For GDS/VEH: `interaction-brand-pressed` = `#ffba00` ≠ `interaction-chotot-pressed` = `#ffc800` — use the correct token

---

### CSS Variable Format

Token names in this document use the short form (e.g. `text-primary`, `background-app`). In CSS / Linaria implementation, use the full slash-separated path format from Figma:

```
/* Short form (this document) → Full CSS variable path */
text-primary        → var(--text/text-primary)
background-app      → var(--background/light/background-app)
icon-brand          → var(--icon/icon-brand)
border-regular      → var(--border/border-regular)
interaction-brand-hover   → var(--interaction/solid/interaction-brand-hover)
interaction-brand-light-hover → var(--interaction/light/interaction-brand-light-hover)
```

The full path follows the pattern: `--[category]/[subcategory]/[token-name]`. Subcategory is present for tokens with light/solid variants (backgrounds, interactions). Check the Figma variables panel for the exact path.

---

<a id="announcer"></a>
## Announcer Component — CHOTOT Design System v3.0

### Overview

The Announcer is an inline notification banner used to communicate contextual feedback — informational, success, warning, error, or neutral messages — to the user. It sits inline within page content (not a floating toast). It has two device layouts (`Desktop` / `Mobile`), six `type` variants, optional title, description, close button, and a text-link action button. A `Skeleton` type provides a loading placeholder.

---

### Visual Preview

| Type | Background | Icon | Button colour |
|------|-----------|------|--------------|
| Info | Light blue `#f2f6fc` | ⓘ Blue | Blue link |
| Warning | Light orange `#fff4ec` | ⚠ Orange | Orange |
| Success | Light green `#ecf9f1` | ✔ Green | Green |
| Error | Light pink `#feebef` | ⚠ Red | Red/error |
| Neutral | Light grey `#f4f4f4` | ⓘ Grey | Dark/primary |
| Skeleton | Light grey `#f4f4f4` | Grey circle | Grey bar |

---

### Props

| Prop | Type / Values | Default |
|------|--------------|---------|
| `type` | `"🔵 Info"` \| `"🟢 Success"` \| `"🟠 Warning"` \| `"🔴 Error"` \| `"⚪️ Neutral"` \| `"💀 Skeleton"` | `"🔵 Info"` |
| `device` | `"🖥️ Desktop"` \| `"📱 Mobile"` | `"🖥️ Desktop"` |
| `title` | `true` \| `false` | `true` |
| `description` | `true` \| `false` | `true` |
| `button` | `true` \| `false` | `true` |
| `closeButton` | `true` \| `false` | `true` |
| `inputTitle` | string | `"Title"` |
| `content` | string | `"Content"` |
| `changeIcon` | ReactNode \| `null` | `null` |

> `changeIcon` only applies to the `Neutral` type — it overrides the default info icon with a custom ReactNode.

---

### Anatomy

```
┌─────────────────────────────────────────┐
│  [Icon]  Title                       [×] │  ← group_content: icon + content (flex row)
│          Content                         │    content: title + description (flex col)
│                            Text button   │  ← text button (bottom-right, button=true)
└─────────────────────────────────────────┘
```

**Skeleton state:**

```
┌─────────────────────────────────────────┐
│  [○]  ████████████████████              │  ← grey circle + two grey text bars
│       ███████                           │
│                     [███████]           │  ← grey button bar
└─────────────────────────────────────────┘
```

---

### Layout & Dimensions

| Property | Token | Value |
|----------|-------|-------|
| Width | — | `343px` |
| Border radius | `--radius/radius-card` | `12px` |
| Overflow | — | `clip` |
| Gap (content ↔ button) | `--spacing/gap-min-2` | `2px` |
| Gap (icon ↔ content area) | `--spacing/gap-x-small-8` | `8px` |
| Gap (title ↔ description) | `--spacing/gap-2x-small-4` | `4px` |

#### Padding by Device

| Device | H padding | Token | V padding | Token |
|--------|----------|-------|----------|-------|
| Desktop | `20px` | `--padding/usage/pad-section-desktop` | `16px` | `--padding/usage/v-pad-section-desktop` |
| Mobile | `16px` | `--padding/padding-medium-16` | `12px` | `--padding/padding-small-12` |

---

### Background Colours by Type

| Type | Background Token | Background Colour |
|------|-----------------|------------------|
| Info | `--background/light/background-info-light` | `#f2f6fc` |
| Warning | `--background/light/background-warning-light` | `#fff4ec` |
| Success | `--background/light/background-success-light` | `#ecf9f1` |
| Error | `--background/light/background-error-light` | `#feebef` |
| Neutral | `--background/light/background-secondary` | `#f4f4f4` |
| Skeleton | `--background/light/background-secondary` | `#f4f4f4` |

---

### Icon (Left)

All icons render at **20×20px** as SVG image assets. The Neutral type can accept a custom `changeIcon` override.

| Type | Icon | Inset |
|------|------|-------|
| Info | Info-outline (blue circle ⓘ) | `8.33%` all sides |
| Warning | Warning-fill (orange triangle ⚠) | `12.5%` top/bottom, `8.33%` left/right |
| Success | Check-fill (green circle ✔) | `8.33%` all sides, no overflow clip |
| Error | Warning-fill (red triangle ⚠) | `12.5%` top/bottom, `8.33%` left/right |
| Neutral | Info-outline (grey ⓘ) or `changeIcon` | `8.33%` all sides |
| Skeleton | Grey placeholder circle | — |

---

### Close Button (`×`)

Rendered when `closeButton=true`. Positioned **absolute top-right** of the content column.

| Property | Value |
|----------|-------|
| Icon | `Close-outline` |
| Size | 20×20px |
| Inset | `29.17%` all sides (renders ~5.83px inner icon) |
| Spacer | A 20×20px transparent `padding-20px` div is added to the title row to prevent text overlapping the close button |

---

### Title Row

Shown when `title=true` (all types except Skeleton).

| Property | Token | Value |
|----------|-------|-------|
| Typography | `label-section` | 14px Bold 700, line-height 20px |
| Color | `--text/text-primary` | `#222222` |
| Layout | `flex` row, `flex-1` text + close spacer | — |

---

### Description Row

Shown when `description=true` (all types except Skeleton).

| Property | Token | Value |
|----------|-------|-------|
| Typography | `body-section` | 14px Regular 400, line-height 20px |
| Color | `--text/text-primary` | `#222222` |

---

### Text Button (Bottom)

Right-aligned text-link action button. Shown when `button=true`. Colour matches the semantic type.

| Type | Text colour | Token |
|------|------------|-------|
| Info | `#306bd9` | `--text/text-link` |
| Warning | `#fb7328` | `--text/text-warning` |
| Success | `#12a154` | `--text/text-success` |
| Error | `#f0325e` | `--text/text-error` |
| Neutral | `#222222` | `--text/text-primary` |
| Skeleton | Grey bar placeholder | `--skeleton/skeleton-item` #e8e8e8 |

Typography: `label-section` — 14px Bold 700, `text-center`, `overflow-hidden text-ellipsis whitespace-nowrap`.

---

### Skeleton State

When `type="💀 Skeleton"` and `device="🖥️ Desktop"`:

| Element | Dimensions | Colour |
|---------|-----------|--------|
| Icon placeholder | 20×20px circle | `--skeleton/skeleton-item` #e8e8e8 |
| Title bar | 183×20px, radius 4px | `--skeleton/skeleton-item` #e8e8e8 |
| Description bar | 70×20px, radius 4px | `--skeleton/skeleton-item` #e8e8e8 |
| Button placeholder | 83×32px, radius 4px | `--skeleton/skeleton-item` #e8e8e8 |

> Skeleton is only defined for Desktop. Mobile skeleton is not a listed variant.

---

### Typography Summary

| Element | Style | Size | Weight | Line-height |
|---------|-------|------|--------|-------------|
| Title | `label-section` | 14px | 700 Bold | 20px |
| Description / Content | `body-section` | 14px | 400 Regular | 20px |
| Text button label | `label-section` | 14px | 700 Bold | 20px |

Font family: **Reddit Sans** (all elements).

---

### Behavior Notes

- **Inline placement** — the Announcer sits inline within page content, not as a floating overlay. Use it inside forms, detail pages, or section headers to provide contextual feedback.
- **`closeButton=false`** removes the `×` icon; also removes the 20px title-row spacer, giving the title the full available width.
- **`button=false`** hides the text-link action entirely; use when the Announcer is purely informational with no follow-up action needed.
- **`title=false` + `description=false`** can reduce the component to icon-only + optional button — useful for compact one-line banners.
- **`changeIcon`** (Neutral only) — pass a custom 20×20px ReactNode to replace the default info icon, e.g. for product-specific or branded messaging.
- **Semantic colours are not interchangeable** — use `Error` for destructive/blocking conditions, `Warning` for cautionary/non-blocking conditions, `Success` for confirmations, `Info` for neutral guidance, `Neutral` for non-semantic contextual messages.

---

### Token Reference Summary

```
/* Container */
--radius/radius-card:         12px
--spacing/gap-min-2:          2px    /* Outer gap between content group and button */
--spacing/gap-x-small-8:      8px    /* Icon ↔ content column gap */
--spacing/gap-2x-small-4:     4px    /* Title ↔ description gap */

/* Padding */
--padding/usage/pad-section-desktop:   20px   /* Desktop H */
--padding/usage/v-pad-section-desktop: 16px   /* Desktop V */
--padding/padding-medium-16:           16px   /* Mobile H */
--padding/padding-small-12:            12px   /* Mobile V */

/* Backgrounds */
--background/light/background-info-light:    #f2f6fc
--background/light/background-warning-light: #fff4ec
--background/light/background-success-light: #ecf9f1
--background/light/background-error-light:   #feebef
--background/light/background-secondary:     #f4f4f4   /* Neutral + Skeleton */

/* Text */
--text/text-primary:  #222222   /* Title, description, Neutral button */
--text/text-link:     #306bd9   /* Info button */
--text/text-warning:  #fb7328   /* Warning button */
--text/text-success:  #12a154   /* Success button */
--text/text-error:    #f0325e   /* Error button */

/* Skeleton */
--skeleton/skeleton-item:          #e8e8e8
--border-radius/radius-rounded-4:  4px

/* Typography */
--label/section/label-section-font-size:    14px
--label/section/label-section-font-weight:  700
--label/section/label-section-line-height:  20px

--body/section/body-section-font-size:    14px
--body/section/body-section-font-weight:  400
--body/section/body-section-line-height:  20px
```

---

### Figma Node Reference

| Variant | Node ID |
|---------|---------|
| Announcer (full frame) | `1311:20700` |
| Desktop — Info | `1055:24386` |
| Desktop — Warning | `1311:20701` |
| Desktop — Success | `1323:24629` |
| Desktop — Error | `1311:20809` |
| Desktop — Neutral | `2529:5583` |
| Desktop — Skeleton | `1311:20823` |
| Mobile — Info | `2589:5995` |
| Mobile — Warning | `2589:5986` |
| Mobile — Success | `2589:6004` |
| Mobile — Error | `2589:6013` |
| Mobile — Neutral | `2589:5977` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="avatar"></a>
## Avatar Component — CHOTOT Design System v3.0

### Overview

The Avatar is a circular image component used to represent a user or the Chợ Tốt brand identity. It comes in 7 sizes and 2 types: `Person` (user photo placeholder) and `Chotot` (the branded yellow Chợ Tốt circle). All variants are perfectly circular, achieved via per-size SVG mask clipping.

---

### Visual Preview

| Type | Description |
|------|-------------|
| `Person` | Circular user photo — orange duck mascot as Figma placeholder; replace with real user photo in production |
| `Chotot` | Circular yellow branded avatar showing the "chợTỐT" wordmark — used for official system/brand messages |

Both types are available in all 7 sizes, resulting in 14 total variants.

---

### Props

| Prop | Values | Default |
|------|--------|---------|
| `size` | `"20px"` \| `"32px"` \| `"40px"` \| `"48px"` \| `"64px"` \| `"72px"` \| `"80px"` | `"20px"` |
| `type` | `"Person"` \| `"Chotot"` | `"Person"` |

---

### Sizes

All avatars are square containers clipped to a circle via CSS `mask-image`.

| Size | Container | Typical use |
|------|-----------|-------------|
| `20px` | 20×20px | Inline mentions, dense lists, small metadata |
| `32px` | 32×32px | Comment threads, compact list items |
| `40px` | 40×40px | Chat messages, notification items |
| `48px` | 48×48px | Standard profile rows, card headers |
| `64px` | 64×64px | Profile summary sections |
| `72px` | 72×72px | Profile headers, seller info panels |
| `80px` | 80×80px | Full profile pages, large seller cards |

---

### Types

#### `Person`

A circular user photo avatar. In Figma the placeholder is the CHOTOT orange duck mascot; in production this should be replaced with the user's actual photo.

- Image fills the full circular container (`object-cover`)
- When no photo is available, a fallback placeholder should be provided at the application level

#### `Chotot`

A circular branded avatar featuring the yellow Chợ Tốt wordmark ("chợTỐT"). Used to represent the Chợ Tốt platform itself in contexts such as:
- System-generated messages
- Official chat bots or support accounts
- Brand-owned listings or posts

---

### Anatomy

```
┌──────────┐
│  ╭────╮  │
│ │ img │  │  ← image clipped to circle via SVG mask
│  ╰────╯  │
└──────────┘
  size×size px (square container, circular display)
```

- **Container:** Square `size × size` px, `position: relative`
- **Mask:** Per-size SVG mask applied via CSS `mask-image` to produce a pixel-perfect circle
- **Image:** Fills 100% of container with `object-cover` and `pointer-events: none`

---

### Implementation Notes

- Each size uses a **dedicated SVG mask asset** to ensure pixel-perfect circular clipping at every resolution (no border-radius rounding).
- The mask and image layer are absolutely positioned and fill the container (`inset-0`).
- There are no border, shadow, or state (hover/active) styles on the Avatar itself — interactive states (e.g. clickable profile) are handled by the parent element.
- No design tokens are used — avatar appearance is entirely image-driven.

---

### Token Reference

The Avatar component does not use design tokens. All visual properties (size, shape, colour) are determined by the image asset and the size prop.

---

### Behavior Notes

- The `Person` avatar should display the user's uploaded photo at runtime; the duck mascot is a Figma design placeholder only.
- The `Chotot` avatar is a static branded asset and should not be used for real user accounts.
- At `20px` the avatar is very small — reserve it for contexts where space is extremely constrained (inline chips, breadcrumb-level metadata).
- No loading skeleton is defined within this component — implement a skeleton/placeholder at the consuming component level.

---

### Figma Node Reference

| Variant | Node ID |
|---------|---------|
| Avatar (full frame) | `2589:2651` |
| Person — 20px | `2589:2655` |
| Person — 32px | `2589:2658` |
| Person — 40px | `3203:16492` |
| Person — 48px | `2589:2661` |
| Person — 64px | `2589:2664` |
| Person — 72px | `2589:2667` |
| Person — 80px | `3203:16495` |
| Chotot — 20px | `3258:14015` |
| Chotot — 32px | `3258:14012` |
| Chotot — 40px | `3258:14009` |
| Chotot — 48px | `3258:14006` |
| Chotot — 64px | `3258:14003` |
| Chotot — 72px | `3258:14000` |
| Chotot — 80px | `3258:13997` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="breadcrumbs-item"></a>
## Breadcrumbs Item Component — CHOTOT Design System v3.0

### Overview

The Breadcrumbs Item is a single step within a breadcrumb navigation trail. Each item renders a separator `/` followed by a text label. The visual treatment of the label changes based on whether the item represents the current page, a navigable previous page, or is being hovered.

---

### Visual Preview

| Status | Appearance |
|--------|------------|
| Default / Current Page | `/` + dark label — non-interactive, indicates the active page |
| Hyper link / Previous Page | `/` + muted label — navigable link to a previous page |
| Hover | `/` + dark underlined label — hover state of a previous-page link |

---

### Props

| Prop | Values | Default |
|------|--------|---------|
| `status` | `Default/ Current Page` \| `Hyper link/ Previous Page` \| `Hover` | `Default/ Current Page` |
| `text` | string | `"Text"` |

---

### Anatomy

Each item is a horizontal flex row containing two elements:

```
[ / ]  [ Text label ]
```

1. **Separator** — a `/` character, always rendered in `text-tertiary`
2. **Text label** — the page name, styled per `status`

---

### Layout & Spacing

| Property | Token | Value |
|----------|-------|-------|
| Direction | — | Horizontal flex row |
| Gap (between separator and label) | `--spacing/gap-x-small-8` | `8px` |
| Padding right | `--padding/padding-2x-small-4` | `4px` |

---

### States

#### Default / Current Page

Indicates the page the user is currently on. Non-interactive.

| Element | Token | Value |
|---------|-------|-------|
| Separator color | `--text/text-tertiary` | `#8c8c8c` |
| Label color | `--text/text-primary` | `#222222` |
| Text decoration | — | None |
| Cursor | — | Default (not a link) |

#### Hyper link / Previous Page

A navigable link to a previous level in the hierarchy.

| Element | Token | Value |
|---------|-------|-------|
| Separator color | `--text/text-tertiary` | `#8c8c8c` |
| Label color | `--text/text-tertiary` | `#8c8c8c` |
| Text decoration | — | None |
| Cursor | — | Pointer |

#### Hover

Applied when the user hovers over a previous-page link.

| Element | Token | Value |
|---------|-------|-------|
| Separator color | `--text/text-tertiary` | `#8c8c8c` |
| Label color | `--text/text-primary` | `#222222` |
| Text decoration | — | `underline` |
| Cursor | — | Pointer |

---

### Typography

All text in the Breadcrumbs Item uses the `body-caption` style.

| Token | Value |
|-------|-------|
| `--body/caption/body-caption-font-family` | `Reddit Sans` |
| `--body/caption/body-caption-font-size` | `12px` |
| `--body/caption/body-caption-font-weight` | `400` (Regular) |
| `--body/caption/body-caption-line-height` | `18px` |
| `--body/page/body-page-letter-spacing` | `0px` |

---

### Token Reference Summary

```
/* Text colors */
--text/text-primary:     #222222   /* Current page label & hover label */
--text/text-tertiary:    #8c8c8c   /* Separator (all states), previous page label */

/* Spacing */
--spacing/gap-x-small-8:      8px   /* Gap between separator and label */
--padding/padding-2x-small-4: 4px   /* Right padding on container */

/* Typography */
--body/caption/body-caption-font-size:    12px
--body/caption/body-caption-font-weight:  400
--body/caption/body-caption-line-height:  18px
```

---

### Behavior Notes

- The separator `/` is always visible and always uses `text-tertiary`. It is not interactive.
- The first item in a breadcrumb trail typically has no leading separator — the separator is a prefix of each subsequent item.
- Only `Hyper link / Previous Page` and `Hover` items should be wrapped in an anchor/link element. `Default / Current Page` is non-interactive.
- On hover, the label switches from `text-tertiary` to `text-primary` and gains an underline, giving clear affordance that the item is clickable.

---

### Figma Node Reference

| Component | Node ID |
|-----------|---------|
| Breadcrumbs Item (frame) | `995:18527` |
| Default / Current Page | `995:18525` |
| Hyper link / Previous Page | `995:18526` |
| Hover | `995:18532` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="button"></a>
## Button Component — CHOTOT Design System v3.0

### Overview

The Button component is a core interactive element in the CHOTOT Design System. It supports 4 sizes, 6 visual types, 2 shape variants (rounded / pill), and 6 interaction states.

---

### Visual Preview

| Type | Active |
|------|--------|
| Primary | Yellow background (`#ffd400`), dark label |
| Primary - Success | Green background (`#12a154`), white label |
| Black - Primary | Black background (`#222222`), white label |
| Secondary | Light neutral background (`#f4f4f4`), dark label |
| Tertiary | White background with border (`#dddddd`), dark label |
| Ghost | Transparent background, no border, dark label |

---

### Props / Variants

| Prop | Values | Default |
|------|--------|---------|
| `size` | `XL - 48px` \| `L - 40px` \| `M - 32px` \| `S - 24px` | `M - 32px` |
| `type` | `Primary` \| `Primary - success` \| `Black - Primary` \| `Secondary` \| `Tertiary` \| `Ghost` | `Primary` |
| `state` | `Active` \| `Hover` \| `Pressed` \| `Loading` \| `Disabled` \| `Skeleton` | `Active` |
| `isPill` | `Yes` \| `No` | `No` |
| `iconLeft` | boolean | `true` |
| `inputText` | string | `"Button"` |

---

### Sizes

| Size token | Height | Horizontal padding | Vertical padding |
|------------|--------|--------------------|------------------|
| `XL - 48px` | 48px | `--padding/padding-small-12` (12px) | `--padding/padding-2x-small-4` (4px) |
| `L - 40px` | 40px | `--padding/padding-small-12` (12px) | `--padding/padding-2x-small-4` (4px) |
| `M - 32px` | 32px | `--padding/padding-small-12` (12px) | `--padding/padding-2x-small-4` (4px) |
| `S - 24px` | 24px | `--padding/padding-small-12` (12px) | `--padding/padding-2x-small-4` (4px) |

Icon size is 20×20px across all sizes.

---

### Types

#### Primary
- **Background (Active):** `--button/solid/button-primary` → `#ffd400`
- **Background (Hover):** `--interaction/solid/interaction-brand-hover` → `#ffe884`
- **Background (Pressed):** `--interaction/solid/interaction-brand-pressed` → `#ffba00`
- **Background (Disabled):** `--button/solid/button-disabled` → `#c0c0c0`
- **Text / Icon:** `--text/text-on-background` → `#222222`

#### Primary - Success
- **Background (Active):** `--button/solid/button-success` → `#12a154`
- **Background (Hover):** `--interaction/solid/interaction-success-hover` → `#26c06e`
- **Background (Pressed):** `--interaction/solid/interaction-success-pressed` → `#108446`
- **Background (Disabled):** `--button/solid/button-disabled` → `#c0c0c0`
- **Text / Icon:** `--text/text-blank` → `#ffffff`

#### Black - Primary
- **Background (Active):** `--button/solid/button-neutral` → `#222222`
- **Background (Hover):** `--interaction/solid/interaction-neutral-hover` → `#595959`
- **Background (Pressed):** `--interaction/solid/interaction-neutral-pressed` → `#404040`
- **Background (Disabled):** `--button/solid/button-disabled` → `#c0c0c0`
- **Text / Icon:** `--text/text-blank` → `#ffffff`

#### Secondary
- **Background (Active):** `--button/tonal/button-tonal-neutral` → `#f4f4f4`
- **Background (Hover):** `--interaction/light/interaction-primary-hover` → `#f4f4f4`
- **Background (Pressed):** `--interaction/light/interaction-neutral-light-pressed` → `#dddddd`
- **Background (Disabled):** `--button/solid/button-disabled` → `#c0c0c0`
- **Text / Icon:** `--text/text-primary` → `#222222`

#### Tertiary
- **Background (Active):** `--button/solid/button-blank` → `#ffffff`
- **Background (Hover):** `--interaction/light/interaction-primary-hover` → `#f4f4f4`
- **Background (Pressed):** `--interaction/light/interaction-neutral-light-pressed` → `#dddddd`
- **Background (Disabled):** `--button/solid/button-disabled` → `#c0c0c0`
- **Border:** `--border/border-regular` → `#dddddd`, width: `--stroke/stroke-divider` → `1px`
- **Text / Icon:** `--text/text-primary` → `#222222`

#### Ghost
- **Background:** Transparent (no background)
- **Border:** None
- **Background (Hover):** `--interaction/light/interaction-primary-hover` → `#f4f4f4`
- **Background (Pressed):** `--interaction/light/interaction-neutral-light-pressed` → `#dddddd`
- **Background (Disabled):** `--button/solid/button-disabled` → `#c0c0c0`
- **Text / Icon:** `--text/text-primary` → `#222222`

---

### States

| State | Description |
|-------|-------------|
| **Active** | Default resting state |
| **Hover** | Cursor over button — slightly lighter/darker background |
| **Pressed** | Mouse/touch down — deeper background shift |
| **Loading** | Shows a loading spinner; label may be hidden |
| **Disabled** | Non-interactive; background → `#c0c0c0`, text/icon → `--text/text-disabled` (`#c0c0c0`) |
| **Skeleton** | Placeholder state during content load; uses `--skeleton/skeleton-background` (`#f4f4f4`) |

---

### Shape

| `isPill` | Border radius token | Resolved value |
|----------|---------------------|----------------|
| `No` | `--radius/radius-card-small` | `8px` |
| `Yes` | `--radius/radius-pill` | `999px` |

---

### Typography (Label)

Token group: `Label/Section`

| Token | Value |
|-------|-------|
| `--label/section/label-section-font-family` | `Reddit Sans` |
| `--label/section/label-section-font-size` | `14px` |
| `--label/section/label-section-font-weight` | `700` (Bold) |
| `--label/section/label-section-line-height` | `20px` |
| `--label/section/label-section-letter-spacing` | `0px` |

---

### Spacing

| Token | Value | Usage |
|-------|-------|-------|
| `--spacing/gap-2x-small-4` | `4px` | Gap between icon and label |
| `--padding/padding-small-12` | `12px` | Horizontal (left/right) padding |
| `--padding/padding-2x-small-4` | `4px` | Vertical (top/bottom) padding |

---

### Token Reference Summary

```
/* Backgrounds */
--button/solid/button-primary:         #ffd400   /* Primary active */
--button/solid/button-success:         #12a154   /* Primary - success active */
--button/solid/button-neutral:         #222222   /* Black - Primary active */
--button/solid/button-blank:           #ffffff   /* Tertiary active */
--button/solid/button-disabled:        #c0c0c0   /* All types disabled */
--button/tonal/button-tonal-neutral:   #f4f4f4   /* Secondary active */

/* Interaction - solid */
--interaction/solid/interaction-brand-hover:       #ffe884
--interaction/solid/interaction-brand-pressed:     #ffba00
--interaction/solid/interaction-success-hover:     #26c06e
--interaction/solid/interaction-success-pressed:   #108446
--interaction/solid/interaction-neutral-hover:     #595959
--interaction/solid/interaction-neutral-pressed:   #404040

/* Interaction - light */
--interaction/light/interaction-primary-hover:            #f4f4f4
--interaction/light/interaction-neutral-light-pressed:    #dddddd

/* Text */
--text/text-on-background:   #222222   /* Primary label (on yellow bg) */
--text/text-primary:         #222222   /* Secondary / Tertiary / Ghost label */
--text/text-blank:           #ffffff   /* Success / Black-Primary label */
--text/text-disabled:        #c0c0c0   /* Disabled label */

/* Border (Tertiary only) */
--border/border-regular:    #dddddd
--stroke/stroke-divider:    1px

/* Shape */
--radius/radius-card-small:  8px   /* isPill=No */
--radius/radius-pill:        999px /* isPill=Yes */

/* Spacing */
--spacing/gap-2x-small-4:      4px
--padding/padding-small-12:    12px
--padding/padding-2x-small-4:  4px

/* Skeleton */
--skeleton/skeleton-background:  #f4f4f4
--skeleton/skeleton-item:        #e8e8e8
```

---

### Multi-brand Support

The design system supports multiple brands. Button color tokens are overridden per brand via theme. The token names stay the same but resolve to different values:

| Token | `gds` (Chợ Tốt) | `pty` (Nhà Tốt) | `job` (Việc Làm Tốt) | `veh` |
|-------|-----------------|-----------------|----------------------|-------|
| `button-primary` | `#ffd400` | `#fa6819` | `#306bd9` | `#ffd400` |
| `button-secondary` (tonal) | `#fff8d6` | `#fff1e3` | `#f2f6fc` | `#fff8d6` |
| `text-on-background` | `#222222` | `#ffffff` | `#ffffff` | `#222222` |

---

### Figma Node Reference

| Component | Node ID |
|-----------|---------|
| Button (frame, full set) | `42:31461` |
| M / Primary / Active / isPill=No | `42:31498` |
| M / Secondary / Active / isPill=No | `42:31516` |
| M / Tertiary / Active / isPill=No | `42:31642` |
| M / Ghost / Active / isPill=No | `42:31714` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="checkbox"></a>
## Checkbox Component — CHOTOT Design System v3.0

### Overview

The Checkbox is a 24×24px selection control with three distinct modes: a standard individual checkbox, a bulk "select all" checkbox (checked), and a bulk indeterminate checkbox. All modes share the same size, border radius, and hit-area container.

---

### Visual Preview

| Mode | Default | Hover | Pressed | Disabled |
|------|---------|-------|---------|---------|
| Standard — Unchecked | Empty box, grey border | Dark border, grey fill | Yellow fill + yellow border | Solid grey |
| Bulk — All Selected | Yellow fill + checkmark | Lighter yellow + checkmark | Deeper yellow + checkmark | Grey fill + checkmark |
| Bulk — Indeterminate | Minus icon | Minus icon (hover) | Minus icon (pressed) | Minus icon (disabled) |

---

### Props

| Prop | Values | Default |
|------|--------|---------|
| `state` | `Default` \| `Hover` \| `Pressed` \| `Disabled` | `Default` |
| `bulkSelection` | `true` \| `false` | `false` |
| `unselectSelect` | `true` \| `false` | `false` |

#### Mode matrix

| `bulkSelection` | `unselectSelect` | Mode |
|-----------------|------------------|------|
| `false` | `false` | Standard unchecked checkbox |
| `false` | `true` | Standard checked checkbox |
| `true` | `true` | Bulk — all items selected (checkmark) |
| `true` | `false` | Bulk — indeterminate (minus icon) |

---

### Anatomy

```
┌─────────────────────┐  ← 24×24px outer container (hit area)
│  ┌───────────────┐  │  ← 2px inset on all sides
│  │  20×20px box  │  │
│  │  [icon/check] │  │
│  └───────────────┘  │
└─────────────────────┘
```

- **Outer container:** 24×24px, `overflow: hidden`
- **Inner box:** 20×20px, positioned `2px` from all edges
- **Border radius:** `--radius/radius-ad-small` = `4px` (applied to both container and box)
- **Border width (when present):** `--stroke/stroke-action` = `2px`
- **Check icon:** 16×16px, centered within the 24×24px container
- **Indeterminate icon (Union):** 20×20px SVG asset (minus shape)

---

### Mode 1 — Standard Unchecked (`bulkSelection=false`, `unselectSelect=false`)

Empty box only, no icon.

| State | Box Background | Border Color | Border Width |
|-------|---------------|--------------|-------------|
| Default | `--background/light/background-primary` `#ffffff` | `--border/border-regular` `#dddddd` | `--stroke/stroke-action` `2px` |
| Hover | `--background/light/background-tertiary` `#e8e8e8` | `--border/border-black` `#222222` | `--stroke/stroke-action` `2px` |
| Pressed | `--interaction/light/interaction-brand-light-pressed` `#ffd400` | `--border/border-brand` `#ffd400` | `--stroke/stroke-action` `2px` |
| Disabled | `--icon/icon-disabled` `#c0c0c0` (solid fill) | — (no border) | — |

> **Pressed** previews the about-to-be-selected state with a brand yellow fill before the click completes.

---

### Mode 2 — Bulk All Selected (`bulkSelection=true`, `unselectSelect=true`)

Filled box with a white checkmark icon. Used for "select all" header controls.

| State | Box Background | Check Icon Color |
|-------|---------------|-----------------|
| Default | `--background/solid/background-brand` `#ffd400` | `--icon/icon-on-background` `#222222` |
| Hover | `--interaction/solid/interaction-brand-hover` `#ffe884` | `--icon/icon-on-background` `#222222` |
| Pressed | `--interaction/solid/interaction-brand-pressed` `#ffba00` | `--icon/icon-on-background` `#222222` |
| Disabled | `--icon/icon-disabled` `#c0c0c0` (solid fill) | `--icon/icon-blank` `#ffffff` |

> No border is applied in this mode — the box is a solid fill only.

---

### Mode 3 — Bulk Indeterminate (`bulkSelection=true`, `unselectSelect=false`)

Displays a minus/dash (indeterminate) icon indicating partial selection. Uses SVG asset images per state.

| State | Visual |
|-------|--------|
| Default | Indeterminate minus icon — default colours |
| Hover | Indeterminate minus icon — hover variant |
| Pressed | Indeterminate minus icon — pressed variant |
| Disabled | Indeterminate minus icon — disabled/muted variant |

> The indeterminate icon is rendered as a full 20×20px SVG asset positioned at `left: 2px, top: 2px`.

---

### Shared Tokens

```
/* Container */
size: 24 × 24px

/* Inner box */
size: 20 × 20px
inset: 2px (all sides)
--radius/radius-ad-small: 4px   /* border-radius */

/* Border (Standard unchecked only) */
--stroke/stroke-action: 2px     /* border-width */

/* Check icon size */
16 × 16px (centered in 24px container)
```

---

### Token Reference Summary

```
/* Standard unchecked backgrounds */
--background/light/background-primary:              #ffffff   /* Default */
--background/light/background-tertiary:             #e8e8e8   /* Hover */
--interaction/light/interaction-brand-light-pressed:#ffd400   /* Pressed */
--icon/icon-disabled:                               #c0c0c0   /* Disabled */

/* Standard unchecked borders */
--border/border-regular:   #dddddd   /* Default */
--border/border-black:     #222222   /* Hover */
--border/border-brand:     #ffd400   /* Pressed */

/* Bulk selected backgrounds */
--background/solid/background-brand:            #ffd400   /* Default */
--interaction/solid/interaction-brand-hover:    #ffe884   /* Hover */
--interaction/solid/interaction-brand-pressed:  #ffba00   /* Pressed */
--icon/icon-disabled:                           #c0c0c0   /* Disabled */

/* Icons */
--icon/icon-on-background:  #222222   /* Check icon on yellow bg */
--icon/icon-blank:          #ffffff   /* Check icon on disabled grey bg */

/* Shape & stroke */
--radius/radius-ad-small:  4px
--stroke/stroke-action:    2px
```

---

### Behavior Notes

- The **2px inset** on the inner box gives a subtle visual padding within the 24×24px touch target, keeping the active area generously sized.
- The **Pressed (unchecked)** state fills the box with `#ffd400` — the same brand yellow as the selected state — providing a visual "about to check" preview on mouse down.
- The **Bulk Indeterminate** state (minus icon) should be shown when some but not all items in a list are selected.
- The **Bulk All-Selected** state (checkmark) should be shown when every item in the list is selected.
- `Disabled` in all modes removes interactivity and applies a flat `#c0c0c0` fill with no border.

---

### Figma Node Reference

| Variant | Node ID |
|---------|---------|
| Checkbox (full frame) | `558:6225` |
| Standard / Default / Unchecked | `558:6230` |
| Standard / Hover / Unchecked | `615:723` |
| Standard / Pressed / Unchecked | `671:4895` |
| Standard / Disabled / Unchecked | `558:6235` |
| Bulk / Default / Selected | `558:6226` |
| Bulk / Hover / Selected | `671:4891` |
| Bulk / Pressed / Selected | `618:2125` |
| Bulk / Disabled / Selected | `995:18957` |
| Bulk / Default / Indeterminate | `558:6232` |
| Bulk / Hover / Indeterminate | `671:4897` |
| Bulk / Pressed / Indeterminate | `671:4886` |
| Bulk / Disabled / Indeterminate | `995:18961` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="chip"></a>
## Chip Component — CHOTOT Design System v3.0

### Overview

The Chip is a compact, pill-shaped interactive element used for filtering, selection, or categorisation. It supports an optional left icon, a text label, and a right icon that changes role based on selection state (dropdown arrow when unselected, dismiss/close when selected).

---

### Visual Preview

| Style | Unselected | Selected |
|-------|------------|----------|
| Fill | Light grey pill, dark text | Black pill, white text |
| Outline | White pill with border, dark text | Light grey pill with black border, dark text |

---

### Props

| Prop | Values | Default |
|------|--------|---------|
| `size` | `Large 40px` \| `Medium 32px` \| `Small 24px` | `Small 24px` |
| `style` | `Fill` \| `Outline` | `Fill` |
| `select` | `true` \| `false` | `false` |
| `state` | `Default` \| `Hover` \| `Disable` | `Default` |
| `leftIcon` | boolean | `true` |
| `rightIcon` | boolean | `true` |
| `text` | boolean | `true` |
| `changeLIcon` | ReactNode \| null | `null` |

---

### Anatomy

```
[ Left Icon ]  [ Text label ]  [ Right Icon ]
```

- **Left Icon** — optional leading icon, scales with size
- **Text label** — chip label text
- **Right Icon** — context-sensitive:
  - `select=false` → **chevron-down** (indicates dropdown/filter action)
  - `select=true` → **dismiss ×** (indicates removable/deselectable)

---

### Sizes

All chips are pill-shaped (`border-radius: --radius/radius-pill` = `999px`).

| Size | Height | Icon size | H padding (L/R) | V padding | Gap |
|------|--------|-----------|-----------------|-----------|-----|
| `Large 40px` | 40px | 24 × 24px | `--padding/padding-medium-16` (16px) | `--padding/padding-x-small-8` (8px) | `--spacing/gap-2x-small-4` (4px) |
| `Medium 32px` | 32px | 20 × 20px | `--padding/padding-small-12` (12px) | `--padding/padding-2x-small-4` (4px) | `--spacing/gap-2x-small-4` (4px) |
| `Small 24px` | 24px | 16 × 16px | `--padding/padding-x-small-8` (8px) | 3px | `--spacing/gap-min-2` (2px) |

---

### Typography

Text style scales with size:

| Size | Typography style | Font size | Weight | Line height | Letter spacing |
|------|-----------------|-----------|--------|-------------|----------------|
| `Large 40px` | `tagline-section` | `--tagline/section/tagline-section-font-size` (16px) | `--tagline/section/tagline-section-font-weight` (500 Medium) | 20px | 0px |
| `Medium 32px` | `tagline-caption` | `--tagline/caption/tagline-caption-font-size` (14px) | `--tagline/caption/tagline-caption-font-weight` (500 Medium) | 20px | 0px |
| `Small 24px` | `tagline-annotation` | `--tagline/annotation/tagline-annotation-font-size` (12px) | `--tagline/annotation/tagline-annotation-font-weight` (500 Medium) | 18px | 0px |

Font family: **Reddit Sans** (all sizes)

---

### Styles & States

#### Fill Style

##### Unselected (`select=false`)

| State | Background | Text | Icon |
|-------|-----------|------|------|
| Default | `--background/light/background-secondary` `#f4f4f4` | `--text/text-primary` `#222222` | `--icon/icon-primary` `#222222` |
| Hover | `--interaction/light/interaction-neutral-light-hover` `#e8e8e8` | `--text/text-primary` `#222222` | `--icon/icon-primary` `#222222` |
| Disable | `--background/light/background-secondary` `#f4f4f4` | `--text/text-disabled` `#c0c0c0` | `--icon/icon-disabled` `#c0c0c0` |

##### Selected (`select=true`)

| State | Background | Text | Icon |
|-------|-----------|------|------|
| Default | `--background/solid/background-inverted` `#222222` | `--text/text-blank` `#ffffff` | `--icon/icon-blank` `#ffffff` |
| Hover | `--interaction/solid/interaction-neutral-hover` `#595959` | `--text/text-blank` `#ffffff` | `--icon/icon-blank` `#ffffff` |
| Disable | `--button/solid/button-disabled` `#c0c0c0` | `--text/text-blank` `#ffffff` | `--icon/icon-blank` `#ffffff` |

---

#### Outline Style

##### Unselected (`select=false`)

| State | Background | Border | Text | Icon |
|-------|-----------|--------|------|------|
| Default | `--background/light/background-primary` `#ffffff` | `--border/border-regular` `#dddddd` | `--text/text-primary` `#222222` | `--icon/icon-primary` `#222222` |
| Hover | `--interaction/light/interaction-neutral-light-hover` `#e8e8e8` | `--border/border-regular` `#dddddd` | `--text/text-primary` `#222222` | `--icon/icon-primary` `#222222` |
| Disable | `--background/light/background-secondary` `#f4f4f4` | `--border/border-regular` `#dddddd` | `--text/text-disabled` `#c0c0c0` | `--icon/icon-disabled` `#c0c0c0` |

##### Selected (`select=true`)

| State | Background | Border | Text | Icon |
|-------|-----------|--------|------|------|
| Default | `--background/light/background-secondary` `#f4f4f4` | `--border/border-black` `#222222` | `--text/text-primary` `#222222` | `--icon/icon-primary` `#222222` |
| Hover | `--interaction/light/interaction-neutral-light-hover` `#e8e8e8` | `--border/border-black` `#222222` | `--text/text-primary` `#222222` | `--icon/icon-primary` `#222222` |
| Disable | `--background/light/background-secondary` `#f4f4f4` | `--border/border-disabled` `#c0c0c0` | `--text/text-disabled` `#c0c0c0` | `--icon/icon-disabled` `#c0c0c0` |

Border width (Outline style, all states): `--stroke/stroke-divider` = `1px`

---

### State Summary Matrix

| Style | Select | Default bg | Hover bg | Disable bg | Text (Default/Hover) | Text (Disable) |
|-------|--------|-----------|---------|-----------|----------------------|----------------|
| Fill | No | `#f4f4f4` | `#e8e8e8` | `#f4f4f4` | `#222222` | `#c0c0c0` |
| Fill | Yes | `#222222` | `#595959` | `#c0c0c0` | `#ffffff` | `#ffffff` |
| Outline | No | `#ffffff` | `#e8e8e8` | `#f4f4f4` | `#222222` | `#c0c0c0` |
| Outline | Yes | `#f4f4f4` | `#e8e8e8` | `#f4f4f4` | `#222222` | `#c0c0c0` |

---

### Token Reference Summary

```
/* Backgrounds */
--background/light/background-primary:     #ffffff   /* Outline unselected default */
--background/light/background-secondary:   #f4f4f4   /* Fill unselected default/disable; Outline disable */
--background/solid/background-inverted:    #222222   /* Fill selected default */
--button/solid/button-disabled:            #c0c0c0   /* Fill selected disable */

/* Interactions */
--interaction/light/interaction-neutral-light-hover:  #e8e8e8  /* All hover (unselected) */
--interaction/solid/interaction-neutral-hover:        #595959  /* Fill selected hover */

/* Borders (Outline only) */
--border/border-regular:    #dddddd   /* Outline unselected */
--border/border-black:      #222222   /* Outline selected */
--border/border-disabled:   #c0c0c0   /* Outline selected disabled */
--stroke/stroke-divider:    1px

/* Text */
--text/text-primary:    #222222   /* Default/Hover unselected & Outline selected */
--text/text-blank:      #ffffff   /* Fill selected */
--text/text-disabled:   #c0c0c0   /* All disabled */

/* Icons */
--icon/icon-primary:    #222222
--icon/icon-blank:      #ffffff
--icon/icon-disabled:   #c0c0c0

/* Shape */
--radius/radius-pill:   999px   /* All chips */

/* Spacing — Large */
--padding/padding-medium-16:   16px   /* H padding */
--padding/padding-x-small-8:   8px    /* V padding */
--spacing/gap-2x-small-4:      4px    /* Item gap */

/* Spacing — Medium */
--padding/padding-small-12:    12px   /* H padding */
--padding/padding-2x-small-4:  4px    /* V padding */
--spacing/gap-2x-small-4:      4px    /* Item gap */

/* Spacing — Small */
--padding/padding-x-small-8:   8px    /* Left padding */
--spacing/gap-x-small-8:       8px    /* Right padding */
--spacing/gap-min-2:            2px    /* Item gap */
```

---

### Behavior Notes

- The right icon **changes meaning** based on `select`:
  - `select=false` → chevron-down: suggests the chip opens a filter/dropdown
  - `select=true` → dismiss ×: allows the user to deselect/remove the chip
- The `Disable` state is **visually non-interactive** but does not necessarily apply `pointer-events: none` — implement cursor and interaction handling in code.
- `leftIcon`, `rightIcon`, and `text` can each be independently hidden (set to `false`) for icon-only or text-only variants.
- The Fill selected state uses an **inverted (dark) background** — same token as `button-neutral` / `background-inverted`.

---

### Figma Node Reference

| Variant | Node ID |
|---------|---------|
| Chip (full frame) | `44:8364` |
| S / Fill / No / Default | `12236:831` |
| S / Fill / Yes / Default | `12236:839` |
| S / Outline / No / Default | `12236:847` |
| S / Outline / Yes / Default | `12236:851` |
| M / Fill / No / Default | `44:8405` |
| M / Fill / Yes / Default | `44:8425` |
| M / Outline / No / Default | `44:8415` |
| M / Outline / Yes / Default | `44:8435` |
| L / Fill / No / Default | `44:8445` |
| L / Fill / Yes / Default | `44:8465` |
| L / Outline / No / Default | `44:8455` |
| L / Outline / Yes / Default | `44:8475` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="drawer"></a>
## Drawer Component — CHOTOT Design System v3.0

### Overview

The Drawer is a modal panel that slides up from the bottom of the screen (Mobile) or appears as a centered/anchored overlay (Desktop). It consists of a fixed header with a title and optional action icons, a scrollable body area for content, an optional bottom action button, and an optional carousel indicator (Slick dots). The corner radius differs per platform: fully rounded on Desktop, top-only rounded on Mobile.

---

### Visual Preview

| Platform | Shape | Width | Height |
|----------|-------|-------|--------|
| Desktop | Fully rounded (all 4 corners) | 480px | 497px |
| Mobile | Top-only rounded (top-left + top-right) | 375px | 497px |

---

### Props

| Prop | Values | Default |
|------|--------|---------|
| `platform` | `🖥️ Desktop` \| `📱 Mobile` | `🖥️ Desktop` |
| `carousel` | `true` \| `false` | `true` |
| `closeButton` | `true` \| `false` | `true` |
| `rightIconLink` | `true` \| `false` | `true` |
| `children` | ReactNode | — |

---

### Anatomy

```
┌──────────────────────────────────────────┐  ← Drawer container (shadow + rounded corners)
│  [×]  Title text               [🔗 link] │  ← Header (48px fixed height)
│──────────────────────────────────────────│  ← 1px divider
│                                          │
│              Body / Children             │  ← Flex-1 scrollable area
│                                          │
│  ●  ○  ○  ○                             │  ← Carousel dots (if carousel=true)
│──────────────────────────────────────────│  ← 1px divider
│  [        Primary Action Button        ] │  ← Full-width CTA button
└──────────────────────────────────────────┘
```

**Zones:**
1. **Header** — fixed 48px, close icon (left) + title (centre-left) + optional right icon link
2. **Body** — flex-1, receives `children`, scrollable
3. **Carousel dots** — Slick pagination indicator (optional)
4. **Bottom button** — full-width Primary L button (optional but present in all documented variants)

---

### Layout & Dimensions

| Property | Desktop | Mobile |
|----------|---------|--------|
| Container width | 480px | 375px |
| Container height | 497px | 497px |
| Border radius | `--radius/radius-modal` `20px` (all corners) | `--radius/radius-modal` `20px` (top corners only) |
| Box shadow | `0px 4px 16px 0px rgba(34,34,34,0.12)` | `0px 4px 16px 0px rgba(34,34,34,0.12)` |

---

### Header

| Property | Token | Value |
|----------|-------|-------|
| Height | — | 48px |
| Background | `--background/light/background-primary` | `#ffffff` |
| Bottom border | `--border/border-thin` | `#e8e8e8`, `1px` |
| Horizontal padding | — | 20px |
| Vertical padding | — | 12px |
| Close icon (left) | `--icon/icon-primary` | `#222222`, 24×24px |
| Action icon (right, when `rightIconLink=true`) | `--icon/icon-primary` | `#222222`, 24×24px |

#### Header Title Typography

| Token | Value |
|-------|-------|
| Style | `header-section` |
| `--header/section/header-section-font-family` | `Reddit Sans` |
| `--header/section/header-section-font-size` | `16px` |
| `--header/section/header-section-font-weight` | `600` (SemiBold) |
| `--header/section/header-section-line-height` | `24px` |
| Color | `--text/text-primary` `#222222` |

> **Platform note:** On Mobile (app), the header title has an underline beneath it. On Web/Desktop it does not. ("Hiện tại App có gạch ngang dưới title. Web thì không.")

---

### Body

| Property | Token | Value |
|----------|-------|-------|
| Background | `--background/light/background-primary` | `#ffffff` |
| Flex behaviour | — | `flex: 1` (fills remaining height between header and bottom button) |
| Horizontal padding | — | 20px |
| Vertical padding | — | 16px |

Body receives `children` — any content (lists, forms, text, etc.) can be placed here.

---

### Carousel Dots (Slick)

Visible when `carousel=true`. Displayed between the body area and the bottom divider.

| State | Shape | Size | Color | Opacity |
|-------|-------|------|-------|---------|
| Active | Pill | 16×8px | `--icon/icon-brand` `#ffba00` | 100% |
| Inactive | Circle | 8×8px | `--icon/icon-brand` `#ffba00` | 70% |

**Border radius for active pill:** `--radius/radius-pill` = `999px`

#### Carousel Container Padding

| Platform | Horizontal padding | Vertical padding |
|----------|--------------------|-----------------|
| Desktop | 20px | — |
| Mobile | 16px | 12px |

---

### Bottom Button

Full-width Primary button (Large size) anchored to the bottom of the drawer.

| Property | Token | Value |
|----------|-------|-------|
| Height | — | 40px (Large button) |
| Width | — | 100% |
| Background | `--button/solid/button-primary` | `#ffd400` |
| Border radius | `--radius/radius-card-small` | `8px` |
| Top border | `--border/border-thin` | `#e8e8e8`, `1px` |
| Text color | `--text/text-primary` | `#222222` |

#### Bottom Button Typography

| Token | Value |
|-------|-------|
| Style | `label-page` |
| `--label/page/label-page-font-size` | `16px` |
| `--label/page/label-page-font-weight` | `700` (Bold) |
| `--label/page/label-page-line-height` | `24px` |

---

### Token Reference Summary

```
/* Container */
--radius/radius-modal:   20px   /* Border radius — all corners (Desktop) / top only (Mobile) */
shadow-floating:         0px 4px 16px 0px rgba(34,34,34,0.12)

/* Header */
--background/light/background-primary:  #ffffff   /* Header & body background */
--border/border-thin:                   #e8e8e8   /* Header bottom divider & button top border */
--text/text-primary:                    #222222   /* Title text color */
--icon/icon-primary:                    #222222   /* Close & action icons */

/* Header typography */
--header/section/header-section-font-size:    16px
--header/section/header-section-font-weight:  600
--header/section/header-section-line-height:  24px

/* Carousel dots */
--icon/icon-brand:       #ffba00   /* Active + inactive dot color */
--radius/radius-pill:    999px     /* Active dot pill shape */

/* Bottom button */
--button/solid/button-primary:           #ffd400
--radius/radius-card-small:              8px

/* Bottom button typography */
--label/page/label-page-font-size:    16px
--label/page/label-page-font-weight:  700
--label/page/label-page-line-height:  24px
```

---

### Behavior Notes

- **Platform shape:** Desktop uses `radius-modal` (20px) on all 4 corners. Mobile applies the same radius to the top-left and top-right only, leaving the bottom edge flush with the screen edge.
- **Close button (`closeButton=true`):** Renders a close/dismiss icon on the left side of the header. When `closeButton=false`, the icon is hidden.
- **Right icon link (`rightIconLink=true`):** Renders an action icon (e.g. share, info) on the right side of the header. When `false`, the icon is hidden.
- **Carousel (`carousel=true`):** Shows Slick pagination dots between body content and the bottom button. The active dot is elongated (pill) in brand yellow; inactive dots are smaller circles at 70% opacity.
- **Body scrolling:** The body section (`flex: 1`) should scroll vertically when its content overflows the available height.
- **Mobile title underline:** In the native mobile app context, a decorative underline appears beneath the header title. This is not applied on Web/Desktop.

---

### Figma Node Reference

| Variant | Node ID |
|---------|---------|
| Drawer (full frame) | `1323:22590` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="empty-state"></a>
## Empty State Component — CHOTOT Design System v3.0

### Overview

The Empty State component consists of two parts:

1. **Empty Illustration (`EmptyIllus`)** — a 200×200px illustration asset that communicates a specific empty/error scenario (404, maintenance, no results, etc.)
2. **Empty State Template (`EmptyStateTemplate`)** — the full empty state layout combining an illustration, a title, a description, and an optional CTA button.

Both parts are used together on screens where no content is available to display.

---

### Visual Preview

#### Empty Illustrations

| State | Description |
|-------|-------------|
| `404` | Astronaut mascot on dark space background with "404" text |
| `Maintainance` | Mascot in construction hat with barrier |
| `Disconnection` | Mascot on island with no WiFi signal |
| `Keyword - No result` | Mascot detective searching with magnifying glass |
| `Filter - No result` | Mascot in UFO with floating question-mark file |
| `Not available` | Mascot floating with "404" on white/light background |
| `404 (White)` | Astronaut mascot on white/light background |
| `Grant Access` | Mascot at laptop — access request scenario |
| `Working` | Mascot at desk — active working scenario |
| `Waiting CV` | Mascot with CV document — job awaiting scenario |
| `No reward` | Mascot at desk with error screen — no reward scenario |

#### Empty State Template

```
┌─────────────────────────────┐
│     [Illustration 200px]    │  ← EmptyIllus (200×200px)
│                             │
│          Title              │  ← display-annotation, bold
│        Description          │  ← body-section, regular
│                             │
│    [  Primary Button  ]     │  ← Full-width Primary L (40px)
└─────────────────────────────┘
```

---

### Part 1 — Empty Illustration (`EmptyIllus`)

#### Props

| Prop | Values | Default |
|------|--------|---------|
| `state` | `404` \| `Maintainance` \| `Disconnection` \| `Keyword - No result` \| `Filter - No result` \| `Not available` \| `404 (White)` \| `Grant Access` \| `Working` \| `Waiting CV` \| `No reward` | `404` |

#### Dimensions

| Property | Value |
|----------|-------|
| Width | 200px |
| Height | 200px |
| Display | Square container (`size: 200×200px`) |
| Image fit | `object-cover`, fills full container |

#### Figma Node Reference

| State | Node ID |
|-------|---------|
| EmptyIllus (full frame) | `14424:12210` |
| 404 | `14424:12211` |
| Maintainance | `14424:12213` |
| Disconnection | `14424:12215` |
| Keyword - No result | `14424:12217` |
| Filter - No result | `14424:12219` |
| Not available | `14424:12221` |
| 404 (White) | `14424:12223` |
| Grant Access | `14568:6248` |
| Working | `15774:7526` |
| Waiting CV | `16210:13413` |
| No reward | `17086:7009` |

---

### Part 2 — Empty State Template (`EmptyStateTemplate`)

#### Props

| Prop | Values | Default |
|------|--------|---------|
| `showTittle` | `true` \| `false` | `true` |
| `showDescription` | `true` \| `false` | `true` |
| `showButton` | `true` \| `false` | `true` |

> Note: `showTittle` follows the Figma prop name spelling (double-t).

---

### Layout & Dimensions

| Property | Token | Value |
|----------|-------|-------|
| Width | — | 293px |
| Background | `--background/light/background-primary` | `#ffffff` |
| Padding top | `--padding/padding-x-small-8` | `8px` |
| Padding bottom | — | `40px` |
| Padding horizontal | `--padding/padding-medium-16` | `16px` |
| Direction | — | Flex column, `align-items: center`, `justify-content: center` |
| Gap (illustration → text container) | — | Implicit (illustration is `shrink-0`, container fills width) |

---

### Anatomy

#### Illustration

- Uses `EmptyIllus` component, 200×200px, `shrink-0`

#### Text Container

| Property | Token | Value |
|----------|-------|-------|
| Width | — | 100% |
| `max-width` | — | 700px |
| `text-align` | — | `center` |
| Gap (title ↔ description) | — | `4px` |
| Outer gap (text container ↔ button) | `--spacing/gap-x-small-8` | `16px` |
| Padding | `--spacing/spacing-0` | `0px` |

##### Title

| Property | Token | Value |
|----------|-------|-------|
| Visibility | `showTittle` | hidden when `false` |
| Typography style | `display-annotation` | — |
| Font family | `--display/annotation/display-annotation-font-family` | `Reddit Sans` |
| Font size | `--display/annotation/display-annotation-font-size` | `18px` |
| Font weight | `--display/annotation/display-annotation-font-weight` | `700` (Bold) |
| Line height | `--display/annotation/display-annotation-line-height` | `26px` |
| Letter spacing | `--display/annotation/display-annotation-letter-spacing` | `0px` |
| Color | `--text/text-primary` | `#222222` |

##### Description

| Property | Token | Value |
|----------|-------|-------|
| Visibility | `showDescription` | hidden when `false` |
| Typography style | `body-section` | — |
| Font family | `--body/section/body-section-font-family` | `Reddit Sans` |
| Font size | `--body/section/body-section-font-size` | `14px` |
| Font weight | `--body/section/body-section-font-weight` | `400` (Regular) |
| Line height | `--body/section/body-section-line-height` | `20px` |
| Letter spacing | `--body/section/body-section-letter-spacing` | `0px` |
| Color | `--text/text-secondary` | `#595959` |

#### Bottom Button

| Property | Token | Value |
|----------|-------|-------|
| Visibility | `showButton` | hidden when `false` |
| Type | Primary (Large) | — |
| Height | — | `40px` |
| Width | — | `max-width: 600px`, fills container |
| Background | `--button/solid/button-primary` | `#ffd400` |
| Border radius | `--radius/radius-card-small` | `8px` |
| Padding horizontal | `--padding/padding-medium-16` | `16px` |
| Padding vertical | `--padding/padding-x-small-8` | `8px` |
| Gap (icon + label) | `--spacing/gap-x-small-8` | `8px` |

##### Button Label Typography

| Token | Value |
|-------|-------|
| Style | `label-page` |
| `--label/page/label-page-font-family` | `Reddit Sans` |
| `--label/page/label-page-font-size` | `16px` |
| `--label/page/label-page-font-weight` | `700` (Bold) |
| `--label/page/label-page-line-height` | `24px` |
| `--label/page/label-page-letter-spacing` | `0px` |
| Color | `--text/text-on-background` | `#222222` |

---

### Token Reference Summary

```
/* Layout */
--background/light/background-primary:  #ffffff   /* Template background */
--padding/padding-x-small-8:            8px       /* Top padding */
--padding/padding-medium-16:            16px      /* Horizontal padding */

/* Text Container spacing */
--spacing/spacing-0:      0px   /* Text container padding */

/* Title — display-annotation */
--display/annotation/display-annotation-font-size:    18px
--display/annotation/display-annotation-font-weight:  700
--display/annotation/display-annotation-line-height:  26px
--display/annotation/display-annotation-letter-spacing: 0px
--text/text-primary:                                   #222222

/* Description — body-section */
--body/section/body-section-font-size:    14px
--body/section/body-section-font-weight:  400
--body/section/body-section-line-height:  20px
--body/section/body-section-letter-spacing: 0px
--text/text-secondary:                      #595959

/* Bottom Button */
--button/solid/button-primary:   #ffd400
--radius/radius-card-small:      8px
--spacing/gap-x-small-8:         8px   /* Button gap */

/* Button label — label-page */
--label/page/label-page-font-size:    16px
--label/page/label-page-font-weight:  700
--label/page/label-page-line-height:  24px
--text/text-on-background:            #222222
```

---

### Behavior Notes

- **Illustration is always shown** — the `EmptyIllus` component renders regardless of `showTittle`, `showDescription`, and `showButton` values. Combine illustration state selection with layout visibility flags to compose context-appropriate empty states.
- **All three text/button sections are independently toggleable** — this allows minimal variants (illustration only), partial variants (illustration + title), or full variants (illustration + title + description + button).
- **Button label and action are consumer-supplied** — the template provides the button shell; the calling component should set the label text and `onClick` handler.
- **Max-width constraints** — the text container caps at `700px` and the button container at `600px`, preventing the layout from stretching too wide when used outside of the default 293px container.
- **`state` on `EmptyIllus`** should be chosen semantically:
  - Use `404` / `404 (White)` for page-not-found and generic error screens
  - Use `Maintainance` for scheduled downtime
  - Use `Disconnection` for network/connectivity errors
  - Use `Keyword - No result` for search with no matches
  - Use `Filter - No result` for filtered lists with no matches
  - Use `Not available` for content that is unavailable or restricted
  - Use `Grant Access`, `Working`, `Waiting CV`, `No reward` for job/career-specific empty states

---

### Figma Node Reference

| Component | Node ID |
|-----------|---------|
| Empty Illustrations (full frame) | `14424:12210` |
| Empty State Template | `14424:12197` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="icon-button"></a>
## Icon Button Component — CHOTOT Design System v3.0

### Overview

The Icon Button is a square, icon-only interactive element. It shares the same type system, states, and shape variants as the Button component but contains no text label — only a single icon centered in a fixed-dimension container.

---

### Visual Preview

| Type | Active |
|------|--------|
| Primary | Yellow square (`#ffd400`), dark icon |
| Primary - Success | Green square (`#12a154`), white icon |
| Black - Primary | Black square (`#222222`), white icon |
| Secondary | Light neutral square (`#f4f4f4`), dark icon |
| Tertiary | White square with border (`#dddddd`), dark icon |
| Ghost | Transparent square, no border, dark icon |

---

### Key Difference from Button

| | Button | Icon Button |
|--|--------|-------------|
| Content | Icon + text label | Icon only |
| Dimensions | Variable width × fixed height | Fixed width = fixed height (square) |
| Padding | `12px` H / `4px` V | `4px` uniform (all sides) |
| Typography | Label/Section | — |

---

### Props / Variants

| Prop | Values | Default |
|------|--------|---------|
| `size` | `XL - 48px` \| `L - 40px` \| `M - 32px` \| `S - 24px` | `M - 32px` |
| `type` | `Primary` \| `Primary - success` \| `Black - Primary` \| `Secondary` \| `Tertiary` \| `Ghost` | `Primary` |
| `state` | `Active` \| `Hover` \| `Pressed` \| `Loading` \| `Disabled` \| `Skeleton` | `Active` |
| `isPill` | `Yes` \| `No` | `No` |
| `icon` | ReactNode | default icon |

---

### Sizes

The container is always a **square**. The icon is 20×20px across all sizes.

| Size token | Container | Padding (all sides) | Icon size |
|------------|-----------|---------------------|-----------|
| `XL - 48px` | 48 × 48px | `--padding/padding-2x-small-4` (4px) | 20 × 20px |
| `L - 40px` | 40 × 40px | `--padding/padding-2x-small-4` (4px) | 20 × 20px |
| `M - 32px` | 32 × 32px | `--padding/padding-2x-small-4` (4px) | 20 × 20px |
| `S - 24px` | 24 × 24px | `--padding/padding-2x-small-4` (4px) | 20 × 20px |

---

### Types

#### Primary
- **Background (Active):** `--button/solid/button-primary` → `#ffd400`
- **Background (Hover):** `--interaction/solid/interaction-brand-hover` → `#ffe884`
- **Background (Pressed):** `--interaction/solid/interaction-brand-pressed` → `#ffba00`
- **Background (Disabled):** `--button/solid/button-disabled` → `#c0c0c0`
- **Icon color:** `--icon/icon-on-background` → `#222222`

#### Primary - Success
- **Background (Active):** `--button/solid/button-success` → `#12a154`
- **Background (Hover):** `--interaction/solid/interaction-success-hover` → `#26c06e`
- **Background (Pressed):** `--interaction/solid/interaction-success-pressed` → `#108446`
- **Background (Disabled):** `--button/solid/button-disabled` → `#c0c0c0`
- **Icon color:** `--icon/icon-blank` → `#ffffff`

#### Black - Primary
- **Background (Active):** `--button/solid/button-neutral` → `#222222`
- **Background (Hover):** `--interaction/solid/interaction-neutral-hover` → `#595959`
- **Background (Pressed):** `--interaction/solid/interaction-neutral-pressed` → `#404040`
- **Background (Disabled):** `--button/solid/button-disabled` → `#c0c0c0`
- **Icon color:** `--icon/icon-blank` → `#ffffff`

#### Secondary
- **Background (Active):** `--button/tonal/button-tonal-neutral` → `#f4f4f4`
- **Background (Hover):** `--interaction/light/interaction-primary-hover` → `#f4f4f4`
- **Background (Pressed):** `--interaction/light/interaction-neutral-light-pressed` → `#dddddd`
- **Background (Disabled):** `--button/solid/button-disabled` → `#c0c0c0`
- **Icon color:** `--icon/icon-primary` → `#222222`

#### Tertiary
- **Background (Active):** `--button/solid/button-blank` → `#ffffff`
- **Background (Hover):** `--interaction/light/interaction-primary-hover` → `#f4f4f4`
- **Background (Pressed):** `--interaction/light/interaction-neutral-light-pressed` → `#dddddd`
- **Background (Disabled):** `--button/solid/button-disabled` → `#c0c0c0`
- **Border:** `--border/border-regular` → `#dddddd`, width: `--stroke/stroke-divider` → `1px`
- **Icon color:** `--icon/icon-primary` → `#222222`

#### Ghost
- **Background:** Transparent (no background, no border)
- **Background (Hover):** `--interaction/light/interaction-primary-hover` → `#f4f4f4`
- **Background (Pressed):** `--interaction/light/interaction-neutral-light-pressed` → `#dddddd`
- **Background (Disabled):** `--button/solid/button-disabled` → `#c0c0c0`
- **Icon color:** `--icon/icon-primary` → `#222222`

---

### States

| State | Description |
|-------|-------------|
| **Active** | Default resting state |
| **Hover** | Cursor over button — slightly lighter/darker background |
| **Pressed** | Mouse/touch down — deeper background shift |
| **Loading** | Shows a loading spinner inside the square container |
| **Disabled** | Non-interactive; background → `#c0c0c0`, icon → `--icon/icon-disabled` (`#c0c0c0`) |
| **Skeleton** | Placeholder loading state; background `--skeleton/skeleton-background` (`#f4f4f4`) |

---

### Shape

| `isPill` | Border radius token | Resolved value |
|----------|---------------------|----------------|
| `No` | `--radius/radius-card-small` | `8px` |
| `Yes` | `--radius/radius-pill` | `999px` (full circle) |

When `isPill=Yes` on a square container, the result is a **circle**.

---

### Spacing

| Token | Value | Usage |
|-------|-------|-------|
| `--padding/padding-2x-small-4` | `4px` | Uniform padding on all 4 sides |
| `--spacing/gap-2x-small-4` | `4px` | Gap (present in markup but effectively unused since only one child) |

---

### Token Reference Summary

```
/* Backgrounds */
--button/solid/button-primary:         #ffd400   /* Primary active */
--button/solid/button-success:         #12a154   /* Primary - success active */
--button/solid/button-neutral:         #222222   /* Black - Primary active */
--button/solid/button-blank:           #ffffff   /* Tertiary active */
--button/solid/button-disabled:        #c0c0c0   /* All types disabled */
--button/tonal/button-tonal-neutral:   #f4f4f4   /* Secondary active */

/* Interaction - solid */
--interaction/solid/interaction-brand-hover:       #ffe884
--interaction/solid/interaction-brand-pressed:     #ffba00
--interaction/solid/interaction-success-hover:     #26c06e
--interaction/solid/interaction-success-pressed:   #108446
--interaction/solid/interaction-neutral-hover:     #595959
--interaction/solid/interaction-neutral-pressed:   #404040

/* Interaction - light */
--interaction/light/interaction-primary-hover:            #f4f4f4
--interaction/light/interaction-neutral-light-pressed:    #dddddd

/* Icon */
--icon/icon-on-background:   #222222   /* Primary icon (on yellow bg) */
--icon/icon-primary:         #222222   /* Secondary / Tertiary / Ghost icon */
--icon/icon-blank:           #ffffff   /* Success / Black-Primary icon */
--icon/icon-disabled:        #c0c0c0   /* Disabled icon */

/* Border (Tertiary only) */
--border/border-regular:    #dddddd
--stroke/stroke-divider:    1px

/* Shape */
--radius/radius-card-small:  8px    /* isPill=No  → rounded square */
--radius/radius-pill:        999px  /* isPill=Yes → circle */

/* Spacing */
--padding/padding-2x-small-4:  4px   /* Uniform padding */

/* Skeleton */
--skeleton/skeleton-background:  #f4f4f4
--skeleton/skeleton-item:        #e8e8e8
```

---

### Multi-brand Support

Button color tokens are overridden per brand theme while token names remain constant:

| Token | `gds` (Chợ Tốt) | `pty` (Nhà Tốt) | `job` (Việc Làm Tốt) | `veh` |
|-------|-----------------|-----------------|----------------------|-------|
| `button-primary` | `#ffd400` | `#fa6819` | `#306bd9` | `#ffd400` |
| `button-tonal-neutral` (secondary) | `#f4f4f4` | `#f4f4f4` | `#f4f4f4` | `#f4f4f4` |
| `icon-on-background` | `#222222` | `#ffffff` | `#ffffff` | `#222222` |

---

### Figma Node Reference

| Component | Node ID |
|-----------|---------|
| Icon Button (frame, full set) | `13185:2090` |
| M / Primary / Active / isPill=No | `13185:2091` |
| M / Secondary / Active / isPill=No | `13185:2397` |
| M / Tertiary / Active / isPill=No | `13185:2493` |
| M / Ghost / Active / isPill=No | `13185:2601` |
| M / Primary - success / Active / isPill=No | `13185:2097` |
| M / Black - Primary / Active / isPill=No | `13185:2103` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="icon-system"></a>
## Icon System — General — CHOTOT Design System v3.0

### Overview

The CHOTOT Icon System ("Icon System - General") is a library of **24×24px SVG symbol icons** used across all brand verticals. Each icon is available in two standard variants — **`-fill`** (solid, filled shape) and **`-outline`** (stroke/outlined shape). A subset of icons also provides a **`-duotone`** variant (two-tone layered colour). A small number of icons exist in only one variant or carry a special suffix.

All icons are referenced by symbol name and rendered as inline SVG. There are no design tokens governing icon colour — colour is applied at the consumer level via `--icon/*` tokens (e.g. `--icon/icon-primary`, `--icon/icon-secondary`, `--icon/icon-brand`, `--icon/icon-disabled`, `--icon/icon-blank`).

---

### Icon Size

| Size | Usage |
|------|-------|
| 24×24px | Standard — all icons in this system |
| 20×20px | Reduced — used inside compact controls (e.g. chips, badges, close buttons) |
| 16×16px | Small — used inside dense UI elements |

---

### Variants

| Suffix | Description |
|--------|-------------|
| `-fill` | Solid filled shape — use for selected, active, or high-emphasis states |
| `-outline` | Stroke outline shape — use for default/resting states |
| `-duotone` | Two-tone layered icon — use for illustrative or decorative contexts |
| `-stroke` | Stroke-only variant (Smartphone only) |
| (none) | Special/brand asset — no fill/outline distinction |

---

### Icon Catalogue

Icons are grouped below by functional category. Each row lists the base name and the available variants.

#### Navigation & Directional

| Icon name | Variants |
|-----------|---------|
| `Arrowup` | fill, outline |
| `Arrowdown` | fill, outline |
| `Arrowleft` | fill, outline |
| `Arrowright` | fill, outline |
| `DoubleArrowup` | fill, outline |
| `DoubleArrowdown` | fill, outline |
| `arrowswitch` | fill, outline |
| `Chevronup` | fill, outline |
| `Chevrondown` | fill, outline |
| `Chevronleft` | fill, outline |
| `Chevronright` | fill, outline |
| `Chevronup-circle` | fill, outline |
| `Chevrondown-circle` | fill, outline |
| `Chevronleft-circle` | fill, outline |
| `Chevronright-circle` | fill, outline |

#### UI Controls & Layout

| Icon name | Variants |
|-----------|---------|
| `Menu` | fill, outline |
| `Ellipsis` | fill, outline |
| `Morevertical` | fill, outline |
| `Verticalnavigation` | fill, outline |
| `Close` | fill, outline |
| `Plus` | fill, outline |
| `minus` | fill, outline |
| `Filter` | fill, outline |
| `Sort-Ascending` | (single) |
| `Sort-Default` | (single) |
| `Sort-Descending` | (single) |
| `Gridview` | fill, outline |
| `Listview` | fill, outline |
| `maximize` | fill, outline |
| `minimize` | fill, outline |
| `Check` | fill, outline |
| `CircleCheck` | fill, outline |
| `insert` | fill, outline |

#### Search & Discovery

| Icon name | Variants |
|-----------|---------|
| `Search` | fill, outline |
| `Filter` | fill, outline |
| `Sparkle` | fill, outline |
| `MagicWand` | fill, outline |
| `Click` | fill, outline |

#### Communication & Social

| Icon name | Variants |
|-----------|---------|
| `Chat` | fill, outline, **duotone** |
| `Comment` | fill, outline |
| `Mail` | fill, outline |
| `SMS` | fill, outline |
| `Notification` | fill, outline |
| `Phone` | fill, outline |
| `Phonecall` | fill, outline |
| `Send` | fill, outline, **duotone** |
| `Share` | fill, outline |
| `Feedback` | fill, outline |
| `Headphone` | fill, outline |
| `Speaker` | fill, outline |
| `Volume` | fill, outline |
| `Volume-mute` | fill, outline |
| `Facebook` | fill, outline |
| `Zalo` | fill |
| `apple` | fill |
| `google` | fill |

#### User & Account

| Icon name | Variants |
|-----------|---------|
| `User` | fill, outline, **duotone** |
| `Profile` | fill, outline |
| `Boyface` | fill, outline |
| `Groupofuser` | fill, outline |
| `Addfriend` | fill, outline |
| `Logout` | fill, outline |
| `Lock` | fill, outline |
| `Hide` | fill, outline |
| `Unhide` | fill, outline |
| `Setting` | fill, outline |
| `Dashboard` | fill, outline |
| `Addashboard` | fill, outline |
| `private-seller-ava` | (single, avatar asset) |

#### Location & Maps

| Icon name | Variants |
|-----------|---------|
| `Location` | fill, outline |
| `CurrentLocation` | fill, outline |
| `Pin` | fill, outline |
| `House` | fill, outline |
| `home` | fill, **duotone** |
| `Building` | fill, outline |

#### Commerce & Transactions

| Icon name | Variants |
|-----------|---------|
| `Handbag` | fill, outline |
| `shoppingcart` | fill, outline |
| `Shop` | fill, outline |
| `Tag` | fill, outline, **duotone** |
| `Ticket-percent` | fill, outline |
| `Money` | fill, outline |
| `Wallet` | fill, outline |
| `Cardpayment` | fill, outline |
| `Cardinfo` | fill, outline |
| `Globalpayment` | fill, outline |
| `Fee` | fill, outline |
| `Package` | fill, outline |
| `Delivery` | fill, outline |
| `Promotion` | fill, outline |
| `Gift` | fill, outline |
| `car` | fill, outline |
| `Suitcase` | fill, outline |

#### Media & Content

| Icon name | Variants |
|-----------|---------|
| `Camera` | fill, outline *(two symbol pairs exist: `Camera`/`camera` — capitalisation varies)* |
| `Image` | fill, outline |
| `Video` | fill, outline |
| `livestream` | fill, outline |
| `play` | fill, outline |
| `pause` | fill, outline |
| `scan` | fill, outline |
| `Upload` | fill, outline |
| `Download` | fill, outline |
| `Device` | fill, outline |
| `Smartphone` | fill, stroke |

#### Editing & Actions

| Icon name | Variants |
|-----------|---------|
| `Edit` | fill, outline |
| `Duplicate` | fill, outline |
| `Trashbin` | fill, outline |
| `Retry` | fill, outline |
| `Unpublish` | fill, outline |
| `recurring` | fill, outline |
| `Note` | fill, outline |
| `Report` | fill, outline |

#### Status & Feedback

| Icon name | Variants |
|-----------|---------|
| `Info` | fill, outline |
| `Warning` | fill, outline |
| `Help` | fill, outline |
| `Star` | fill, outline |
| `Circlestar` | fill, outline |
| `Heart` | fill, outline |
| `Like` | fill, outline |
| `Bookmark` | fill, outline |
| `Stats` | fill, outline |

#### Time & Scheduling

| Icon name | Variants |
|-----------|---------|
| `Calendar` | fill, outline |
| `Clock` | fill, outline |
| `Alarm` | fill, outline |
| `Hourglass` | fill, outline |

#### Badges & Trust

| Icon name | Variants |
|-----------|---------|
| `Verify` | fill, outline |
| `Certificate` | fill, outline |
| `Shieldcheck` | fill, outline |
| `Shieldplus` | fill, outline |
| `Medal` | fill, outline |
| `Partnerbadge` | fill |
| `Verified Shop` | (single, composite asset) |

#### Chotot-Specific & Brand

| Icon name | Variants | Notes |
|-----------|---------|-------|
| `CTFeed` | fill, outline | Chợ Tốt Feed feature icon |
| `Dongtot` | fill | "Đồng Tốt" brand icon |
| `GoiPro` | fill | "Gói Pro" subscription icon |
| `SDA` | fill, outline | |
| `Bump` | fill, outline | Listing bump feature |
| `Bumpdays` | fill, outline | Multi-day bump feature |
| `Sellfaster` | fill, outline | "Bán nhanh" accelerator icon |
| `Sellerinfo` | fill, outline | Seller information |
| `Cupid` | fill, outline | Promotions / love feature |

#### Lightning / Power States

| Icon name | Variants |
|-----------|---------|
| `lightningauto` | fill, outline |
| `lightningon` | fill, outline |
| `lightningoff` | fill, outline |

---

### Duotone Icons

Only the following icons have a `-duotone` variant:

| Icon | Use case |
|------|---------|
| `Chat-duotone` | Illustrative chat / empty state |
| `home-duotone` | Illustrative home / real estate |
| `send-duotone` | Illustrative send / messaging empty state |
| `User-duotone` | Illustrative profile / avatar fallback |
| `tag-duotone` | Illustrative tag / deals empty state |

Duotone icons are not typically used as interactive UI icons — reserve them for illustrations, empty states, or feature headers.

---

### Naming Convention

```
{IconName}-{variant}

Examples:
  Heart-fill         → solid heart
  Heart-outline      → outlined heart
  Chat-duotone       → two-tone chat illustration
  Sort-Ascending     → sort direction (no variant suffix)
  Verified Shop      → composite trust badge (no variant suffix)
```

Icon names use **PascalCase** for proper nouns (e.g. `Cardpayment`, `Shieldcheck`) and **camelCase** for some utility icons (e.g. `car`, `home`, `play`). When referencing by symbol ID, use the exact name as listed.

---

### Usage Guidelines

- **Fill vs Outline:** Use `-fill` for the active/selected/pressed state of interactive icons (e.g. a bookmarked item, an active nav tab). Use `-outline` for the default/resting state.
- **Colour:** Do not hardcode icon colour. Apply `--icon/*` CSS tokens at the consumer level:
  - `--icon/icon-primary` `#222222` — default dark icons
  - `--icon/icon-secondary` `#595959` — secondary/subdued icons
  - `--icon/icon-tertiary` `#8c8c8c` — placeholder/hint icons
  - `--icon/icon-brand` — brand-colour icons (vertical-specific)
  - `--icon/icon-disabled` `#c0c0c0` — disabled state
  - `--icon/icon-blank` `#ffffff` — icons on dark/coloured backgrounds
  - `--icon/icon-error` `#f0325e` — error/destructive icons
- **Size:** Render at 24×24px by default. Scale to 20px or 16px only in space-constrained contexts.
- **Hit area:** Wrap 24px icons in a 40×40px touchable container for interactive icons to meet minimum tap-target requirements.
- **Accessibility:** Always provide an `aria-label` or accompanying visible label when an icon is the sole interactive element.

---

### Token Reference (Icon Colour)

```
--icon/icon-primary:    #222222   /* Default dark */
--icon/icon-secondary:  #595959   /* Subdued */
--icon/icon-tertiary:   #8c8c8c   /* Placeholder / hint */
--icon/icon-disabled:   #c0c0c0   /* Disabled state */
--icon/icon-blank:      #ffffff   /* On dark / coloured bg */
--icon/icon-error:      #f0325e   /* Error / destructive */
--icon/icon-on-background: #222222  /* On brand-yellow bg */

/* Brand icon colour — per vertical */
--icon/icon-brand (gds/veh): #ffd400
--icon/icon-brand (pty):     #fa6819
--icon/icon-brand (job):     #306bd9
```

---

### Figma Node Reference

| Item | Node ID |
|------|---------|
| Icon System — General (full frame) | `52:39059` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

> **Drive archive:** Original SVG source files are archived at `https://drive.google.com/drive/u/1/folders/1nQDIVTrwvd0YXvj5BJQPjfJaggPWshoC`

---

<a id="input-field"></a>
## Input Field Component — CHOTOT Design System v3.0

### Overview

The Input Field is a single-line text input with a floating label pattern. When empty (`fillText=false`) it shows a centred placeholder label; once text is entered (`fillText=true`) the label shrinks and floats to the top of the field while the entered value appears below it. It supports left/right icons, a required-field asterisk, an optional help/error/warning text below the field, and seven distinct status states.

---

### Visual Preview

| Status | Border | Background | Notes |
|--------|--------|-----------|-------|
| Default / Out Focus | `border-thin` `#e8e8e8` | `#ffffff` | Placeholder label visible |
| Hover | `border-black` `#222222` | `#ffffff` | Darker border on mouse-over |
| Focus On | `border-black` `#222222` | `#ffffff` | Active typing state (border-black when fillText=true) |
| Warning | `border-warning` `#fb7328` | `#ffffff` | Orange border, orange help text |
| Error | `border-error` `#f0325e` | `#ffffff` | Red border, red label (fillText) & help text |
| Success | `border-thin` `#e8e8e8` | `#ffffff` | Green check icon replaces right icon |
| Disable | `border-disabled` `#c0c0c0` | `#f4f4f4` | Grey bg, no interaction |

---

### Props

| Prop | Type / Values | Default |
|------|--------------|---------|
| `status` | `Default/ Out Focus` \| `Hover` \| `Focus On` \| `Error` \| `Success` \| `Disable` \| `Warning` | `Default/ Out Focus` |
| `fillText` | `true` \| `false` | `false` |
| `label` | `true` \| `false` | `true` |
| `requirement` | `true` \| `false` | `true` |
| `helpText` | `true` \| `false` | `true` |
| `iconLeft` | `true` \| `false` | `false` |
| `iconRight` | `true` \| `false` | `true` |
| `clearText` | `true` \| `false` | `true` |
| `validationIcon` | `true` \| `false` | `true` |
| `changeIconL` | ReactNode \| `null` | `null` |
| `changeIconR` | ReactNode \| `null` | `null` |
| `inputLabel` | string | `"Label"` |
| `inputText` | string | `"Text"` |
| `inputHelpText` | string | `"This is help/error text."` |

---

### Anatomy

```
┌──────────────────────────────────────────────────┐
│  [Icon L]  Label *                  [Icon R / ×] │  ← input-field (48px)
└──────────────────────────────────────────────────┘
   This is help/error text.                          ← help text (optional)
```

**When `fillText=true` (floating label mode):**

```
┌──────────────────────────────────────────────────┐
│  [Icon L]  Label *                  [Icon R / ✓] │
│            Text                                   │
└──────────────────────────────────────────────────┘
   This is help/error text.
```

---

### Layout & Dimensions

| Property | Token | Value |
|----------|-------|-------|
| Outer container width | — | `300px` |
| Outer gap (field ↔ help text) | `--spacing/gap-2x-small-4` | `4px` |
| Field height | — | `48px` |
| Field border radius | `--radius/radius-card` | `12px` |
| Field border width | `--stroke/stroke-action` | `2px` |
| Field padding horizontal | `--padding/padding-medium-16` | `16px` |
| Field padding vertical | `--padding/padding-min-2` | `2px` |
| Gap between internal elements | `--spacing/gap-x-small-8` | `8px` |

---

### Status — Border & Background

| Status | Background Token | Background | Border Token | Border |
|--------|-----------------|-----------|-------------|--------|
| Default / Out Focus | `--background/light/background-primary` | `#ffffff` | `--border/border-thin` | `#e8e8e8` |
| Hover | `--background/light/background-primary` | `#ffffff` | `--border/border-black` | `#222222` |
| Focus On (`fillText=false`) | `--background/light/background-primary` | `#ffffff` | `--border/border-thin` | `#e8e8e8` |
| Focus On (`fillText=true`) | `--background/light/background-primary` | `#ffffff` | `--border/border-black` | `#222222` |
| Warning | `--background/light/background-primary` | `#ffffff` | `--border/border-warning` | `#fb7328` |
| Error | `--background/light/background-primary` | `#ffffff` | `--border/border-error` | `#f0325e` |
| Success | `--background/light/background-primary` | `#ffffff` | `--border/border-thin` | `#e8e8e8` |
| Disable | `--background/light/background-secondary` | `#f4f4f4` | `--border/border-disabled` | `#c0c0c0` |

---

### Internal Text — Two Modes

#### Mode A: Empty / Placeholder (`fillText=false`)

The label floats in the vertical centre of the field as a placeholder.

| Status | Label text color | `*` color |
|--------|-----------------|----------|
| Default / Hover / Warning / Error | `--text/text-secondary` `#595959` | `--text/text-error` `#f0325e` |
| Disable | `--text/text-tertiary` `#8c8c8c` | `--text/text-tertiary` `#8c8c8c` |

Typography: `body-section` — 14px Regular 400, line-height 20px.

#### Mode B: Has Value / Floating Label (`fillText=true`)

The field shows two lines: a mini floating label above, and the entered value below.

##### Floating mini-label

| Status | Label color | `*` color |
|--------|------------|----------|
| Default / Hover / Focus On / Warning / Success | `--text/text-primary` `#222222` | `--text/text-error` `#f0325e` |
| Error | `--text/text-error` `#f0325e` | `--text/text-error` `#f0325e` |
| Disable | `--text/text-secondary` `#595959` | `--text/text-secondary` `#595959` |

Typography: `label-annotation` — 10px Bold 700, line-height 16px.

##### Entered value text

| Status | Text color |
|--------|-----------|
| Default / Hover / Focus On / Warning / Error / Success | `--text/text-primary` `#222222` |
| Disable | `--text/text-tertiary` `#8c8c8c` |

Typography: `body-section` — 14px Regular 400, line-height 20px.

---

### Icons

#### Left Icon (`iconLeft=true`)

| Property | Value |
|----------|-------|
| Size | 24×24px |
| Override | `changeIconL` prop accepts a custom ReactNode |

#### Right Icon (`iconRight=true`)

The right icon changes based on `status` and `fillText`:

| Condition | Icon | Size |
|-----------|------|------|
| Default / Hover / Warning / Error(`fillText=false`) / Disable / Focus On(`fillText=true`) | Info icon `ⓘ` | 20×20px |
| Error + `fillText=true` + `clearText=true` | Close-fill `×` | 20×20px |
| Success + `fillText=true` + `validationIcon=true` | CircleCheck-fill `✓` | 20×20px |

Override right icon with `changeIconR` prop.

---

### Help Text

Displayed below the input field when `helpText=true`. Horizontal padding: `--padding/padding-small-12` (12px).

| Status | Help text color | Token |
|--------|----------------|-------|
| Default / Hover / Disable / Focus On(`fillText=true`) / Success | `#595959` | `--text/text-secondary` |
| Warning | `#fb7328` | `--text/text-warning` |
| Error | `#f0325e` | `--text/text-error` |

Typography: `body-annotation` — 10px Regular 400, line-height 16px.

---

### Typography Summary

| Element | Style | Size | Weight | Line-height |
|---------|-------|------|--------|-------------|
| Placeholder label / entered value | `body-section` | 14px | 400 | 20px |
| Floating mini-label | `label-annotation` | 10px | 700 | 16px |
| Help / error / warning text | `body-annotation` | 10px | 400 | 16px |

Font family: **Reddit Sans** (all elements).

---

### Token Reference Summary

```
/* Field container */
--radius/radius-card:        12px
--stroke/stroke-action:      2px
--padding/padding-medium-16: 16px   /* H padding */
--padding/padding-min-2:     2px    /* V padding */
--spacing/gap-x-small-8:     8px    /* Internal gap */
--spacing/gap-2x-small-4:    4px    /* Field ↔ help text gap */

/* Backgrounds */
--background/light/background-primary:    #ffffff   /* All states except Disable */
--background/light/background-secondary:  #f4f4f4   /* Disable */

/* Borders */
--border/border-thin:      #e8e8e8   /* Default / Out Focus, Focus On (empty), Success */
--border/border-black:     #222222   /* Hover, Focus On (filled) */
--border/border-warning:   #fb7328   /* Warning */
--border/border-error:     #f0325e   /* Error */
--border/border-disabled:  #c0c0c0   /* Disable */

/* Text */
--text/text-primary:    #222222   /* Entered value, floating label (default) */
--text/text-secondary:  #595959   /* Placeholder label, disable floating label, help text */
--text/text-tertiary:   #8c8c8c   /* Placeholder (disable), entered value (disable) */
--text/text-error:      #f0325e   /* Required *, error label & help text */
--text/text-warning:    #fb7328   /* Warning help text */

/* Typography — floating mini-label */
--label/annotation/label-annotation-font-size:    10px
--label/annotation/label-annotation-font-weight:  700
--label/annotation/label-annotation-line-height:  16px
--label/annotation/label-annotation-letter-spacing: 0px

/* Typography — placeholder / entered value */
--body/section/body-section-font-size:    14px
--body/section/body-section-font-weight:  400
--body/section/body-section-line-height:  20px
--body/section/body-section-letter-spacing: 0px

/* Typography — help text */
--body/annotation/body-annotation-font-size:    10px
--body/annotation/body-annotation-font-weight:  400
--body/annotation/body-annotation-line-height:  16px
--body/annotation/body-annotation-letter-spacing: 0px

/* Help text padding */
--padding/padding-small-12: 12px
```

---

### Behavior Notes

- **Floating label pattern:** When `fillText=false` the `inputLabel` is displayed as a 14px placeholder centred vertically in the field. When `fillText=true` it shrinks to 10px Bold and rises to the top of the field, making room for the 14px entered value below it.
- **`requirement=true`** appends a red `*` after the label in all states except Disable (where it inherits the muted colour).
- **`label=false`** hides the floating mini-label entirely when `fillText=true` — only the entered value is shown.
- **Right icon is context-sensitive:** the default info icon `ⓘ` is replaced by a clear `×` when there is an error with entered text, and by a check `✓` on success.
- **Focus On without fillText** uses `border-thin` (same as Default), not `border-black`. The black border on Focus On only activates once the field has entered text (`fillText=true`).
- **Help text visibility** is per-status: only visible in Default, Hover, Disable, Focus On (`fillText=true`), Success, Warning, and Error states.
- **Disable** state removes interaction: grey background, muted border, tertiary text colour.

---

### Figma Node Reference

| Variant | Node ID |
|---------|---------|
| Input Field — Input (full frame) | `899:29336` |
| Default / Out Focus (empty) | `899:29108` |
| Hover (empty) | `903:30322` |
| Hover (filled) | `903:31300` |
| Focus On (filled) | `899:29337` |
| Default / Out Focus (filled) | `903:30546` |
| Warning (empty) | `5070:14348` |
| Warning (filled) | `3495:10932` |
| Error (empty) | `903:30669` |
| Error (filled) | `899:29377` |
| Success (filled) | `899:29397` |
| Disable (empty) | `903:30723` |
| Disable (filled) | `903:30526` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="input-field-currency"></a>
## Input Field — Currency Component — CHOTOT Design System v3.0

### Overview

The Currency Input is a specialised single-line text input designed for monetary values. It shares the same floating label pattern, 48px height, and status colour system as the standard Input Field, but adds a persistent right-aligned **currency unit** label (default `đ`) rendered in `header-caption` (SemiBold). There is no `Success` state and no clear/validation icon — the right side is reserved exclusively for the currency unit.

---

### Visual Preview

| Status | `fillText=false` | `fillText=true` |
|--------|-----------------|-----------------|
| Default / Out Focus | `border-thin` — placeholder left, `đ` right (muted) | `border-thin` — floating label + value + `đ` (dark) |
| Hover | `border-black` — placeholder left, `đ` right (muted) | `border-black` — floating label + value + `đ` (dark) |
| Focus On | `border-thin` (no placeholder) | `border-black` — floating label + value + `đ` (dark) |
| Warning | — | `border-warning` orange — floating label + value + `đ` |
| Error | `border-error` — placeholder left, `đ` right (muted) | `border-error` — red floating label + value + `đ` |
| Disable | `border-disabled` grey bg — muted placeholder + `đ` (disabled) | `border-disabled` grey bg — muted text + `đ` (disabled) |

---

### Props

| Prop | Type / Values | Default |
|------|--------------|---------|
| `status` | `Default/ Out Focus` \| `Hover` \| `Focus On` \| `Error` \| `Disable` \| `Warning` | `Default/ Out Focus` |
| `fillText` | `true` \| `false` | `false` |
| `currencyUnit` | string | `"đ"` |
| `label` | `true` \| `false` | `true` |
| `requirement` | `true` \| `false` | `true` |
| `helpText` | `true` \| `false` | `true` |
| `iconLeft` | `true` \| `false` | `false` |
| `iconRight` | `true` \| `false` | `false` |
| `changeIconL` | ReactNode \| `null` | `null` |
| `changeIconR` | ReactNode \| `null` | `null` |
| `inputLabel` | string | `"Label"` |
| `inputText` | string | `"Text"` |
| `inputHelpText` | string | `"This is help/error text."` |

---

### Anatomy

```
┌───────────────────────────────────────────────┐
│  [Icon L]  Label *            [value text]  đ │  ← fillText=false: placeholder + currency unit
└───────────────────────────────────────────────┘
   This is help/error text.
```

**When `fillText=true` (floating label mode):**

```
┌───────────────────────────────────────────────┐
│  [Icon L]  Label *                            │
│            Text                             đ │  ← entered value + currency unit right-aligned
└───────────────────────────────────────────────┘
   This is help/error text.
```

The currency unit is **always visible** on the right edge of the field, in all states.

---

### Layout & Dimensions

| Property | Token | Value |
|----------|-------|-------|
| Container width | — | `300px` |
| Outer gap (field ↔ help text) | `--spacing/gap-2x-small-4` | `4px` |
| Field height | — | `48px` |
| Field border radius | `--radius/radius-card` | `12px` |
| Field border width | `--stroke/stroke-action` | `2px` |
| Field padding horizontal | `--padding/padding-medium-16` | `16px` |
| Field padding vertical | `--padding/padding-min-2` | `2px` |
| Gap between internal elements | `--spacing/gap-x-small-8` | `8px` |
| Gap between entered value and currency unit | `--spacing/gap-small-12` | `12px` |

---

### Status — Border & Background

| Status | Background Token | Background | Border Token | Border |
|--------|-----------------|-----------|-------------|--------|
| Default / Out Focus | `--background/light/background-primary` | `#ffffff` | `--border/border-thin` | `#e8e8e8` |
| Hover | `--background/light/background-primary` | `#ffffff` | `--border/border-black` | `#222222` |
| Focus On (`fillText=false`) | `--background/light/background-primary` | `#ffffff` | `--border/border-thin` | `#e8e8e8` |
| Focus On (`fillText=true`) | `--background/light/background-primary` | `#ffffff` | `--border/border-black` | `#222222` |
| Warning (`fillText=true`) | `--background/light/background-primary` | `#ffffff` | `--border/border-warning` | `#fb7328` |
| Error | `--background/light/background-primary` | `#ffffff` | `--border/border-error` | `#f0325e` |
| Disable | `--background/light/background-secondary` | `#f4f4f4` | `--border/border-disabled` | `#c0c0c0` |

---

### Internal Text — Two Modes

#### Mode A: Empty / Placeholder (`fillText=false`)

Layout is **right-justified**: placeholder label grows to fill available width on the left; currency unit is fixed to the right.

##### Placeholder label

| Status | Color | Token |
|--------|-------|-------|
| Default / Hover / Error | `#595959` | `--text/text-secondary` |
| Disable | `#595959` | `--text/text-secondary` |

The required asterisk `*` uses `--text/text-error` `#f0325e` (Default/Hover/Error) or `--text/text-tertiary` `#8c8c8c` (Disable).

Typography: `body-section` — 14px Regular 400, line-height 20px.

##### Currency unit (empty state)

| Status | Color | Token |
|--------|-------|-------|
| Default / Hover / Error | `#8c8c8c` | `--text/text-tertiary` |
| Disable | `#c0c0c0` | `--text/text-disabled` |

#### Mode B: Has Value / Floating Label (`fillText=true`)

Two-line layout: mini floating label on top, then a row containing the entered value (left) and currency unit (right).

##### Floating mini-label

| Status | Label color | Token |
|--------|------------|-------|
| Default / Hover / Focus On / Warning | `#222222` | `--text/text-primary` |
| Error | `#f0325e` | `--text/text-error` |
| Disable | `#595959` | `--text/text-secondary` |

The required asterisk `*` inherits the label colour. For Disable it uses `--text/text-tertiary` `#8c8c8c`.

Typography: `label-annotation` — 10px Bold 700, line-height 16px.

##### Entered value text

| Status | Color | Token |
|--------|-------|-------|
| Default / Hover / Focus On / Warning / Error | `#222222` | `--text/text-primary` |
| Disable | `#8c8c8c` | `--text/text-tertiary` |

Typography: `body-section` — 14px Regular 400, line-height 20px.

##### Currency unit (filled state)

| Status | Color | Token |
|--------|-------|-------|
| Default / Hover / Focus On / Warning / Error | `#222222` | `--text/text-primary` (inherited from group) |
| Disable | `#c0c0c0` | `--text/text-disabled` |

Typography: `header-caption` — 14px SemiBold 600, line-height 20px.

---

### Icons

Left and right icon slots exist but both default to `false`. When enabled:

| Icon | Size | Override prop |
|------|------|--------------|
| Left icon (`iconLeft=true`) | 24×24px | `changeIconL` |
| Right icon (`iconRight=true`) | 20×20px | `changeIconR` |

> When `iconRight=true`, the right icon renders **in addition to** the currency unit — the unit is part of the text-input area, not the icon slot.

---

### Help Text

Displayed below the field when `helpText=true`. Horizontal padding: `--padding/padding-small-12` (12px).

| Status | Visibility | Color | Token |
|--------|-----------|-------|-------|
| Default / Out Focus | Always | `#595959` | `--text/text-secondary` |
| Hover | Always | `#595959` | `--text/text-secondary` |
| Disable | Always | `#595959` | `--text/text-secondary` |
| Focus On | `fillText=true` only | `#595959` | `--text/text-secondary` |
| Warning | `fillText=true` only | `#fb7328` | `--text/text-warning` |
| Error | Always | `#f0325e` | `--text/text-error` |

Typography: `body-annotation` — 10px Regular 400, line-height 16px.

---

### Typography Summary

| Element | Style | Size | Weight | Line-height |
|---------|-------|------|--------|-------------|
| Placeholder label / entered value | `body-section` | 14px | 400 | 20px |
| Currency unit | `header-caption` | 14px | **600** | 20px |
| Floating mini-label | `label-annotation` | 10px | 700 | 16px |
| Help / error / warning text | `body-annotation` | 10px | 400 | 16px |

Font family: **Reddit Sans** (all elements).

> The currency unit uses **SemiBold (600)** while the entered value uses Regular (400) — both at 14px — visually distinguishing the unit from the amount.

---

### Comparison with Standard Input Field

| Feature | Input Field | Currency Input |
|---------|------------|---------------|
| `Success` state | Yes | **No** |
| Right trailing element | Info / Clear / Check icon | **Currency unit (always)** |
| Clear icon | On Error + fillText | **No** |
| Validation icon | `validationIcon` prop | **No** |
| `iconLeft` default | `false` | `false` |
| `iconRight` default | `true` | **`false`** |
| Currency unit prop | — | `currencyUnit` (default `"đ"`) |
| Value ↔ unit gap | — | `gap-small-12` (12px) |

---

### Token Reference Summary

```
/* Field container */
--radius/radius-card:        12px
--stroke/stroke-action:      2px
--padding/padding-medium-16: 16px   /* H padding */
--padding/padding-min-2:     2px    /* V padding */
--spacing/gap-x-small-8:     8px    /* Internal element gap */
--spacing/gap-small-12:      12px   /* Value ↔ currency unit gap */
--spacing/gap-2x-small-4:    4px    /* Field ↔ help text gap */

/* Backgrounds */
--background/light/background-primary:    #ffffff
--background/light/background-secondary:  #f4f4f4   /* Disable */

/* Borders */
--border/border-thin:      #e8e8e8
--border/border-black:     #222222   /* Hover, Focus On (filled) */
--border/border-warning:   #fb7328
--border/border-error:     #f0325e
--border/border-disabled:  #c0c0c0

/* Text */
--text/text-primary:    #222222   /* Entered value, floating label (default), currency unit (filled) */
--text/text-secondary:  #595959   /* Placeholder, disable floating label, help text */
--text/text-tertiary:   #8c8c8c   /* Currency unit (empty), disable * */
--text/text-disabled:   #c0c0c0   /* Currency unit (disable), disable * */
--text/text-error:      #f0325e   /* Error label, * asterisk, error help text */
--text/text-warning:    #fb7328   /* Warning help text */

/* Typography — currency unit */
--header/caption/header-caption-font-size:      14px
--header/caption/header-caption-font-weight:    600
--header/caption/header-caption-line-height:    20px
--header/caption/header-caption-letter-spacing: 0px

/* Typography — floating mini-label */
--label/annotation/label-annotation-font-size:      10px
--label/annotation/label-annotation-font-weight:    700
--label/annotation/label-annotation-line-height:    16px
--label/annotation/label-annotation-letter-spacing: 0px

/* Typography — placeholder / entered value */
--body/section/body-section-font-size:      14px
--body/section/body-section-font-weight:    400
--body/section/body-section-line-height:    20px
--body/section/body-section-letter-spacing: 0px

/* Typography — help text */
--body/annotation/body-annotation-font-size:      10px
--body/annotation/body-annotation-font-weight:    400
--body/annotation/body-annotation-line-height:    16px
--body/annotation/body-annotation-letter-spacing: 0px

/* Help text padding */
--padding/padding-small-12: 12px
```

---

### Behavior Notes

- **Currency unit is always visible** — it appears in the right-aligned position regardless of `fillText`, `status`, or icon visibility. Its colour shifts from muted (`text-tertiary`) when empty to dark (`text-primary`) when the field is filled.
- **`currencyUnit` prop** accepts any string — use `"đ"` for Vietnamese dong, or substitute any other currency symbol/abbreviation as needed.
- **No clear or validation icon** — the right side is reserved for the currency unit. Unlike the standard Input Field, there is no `×` on Error or `✓` on Success.
- **No `Success` state** — validation success is not visually indicated in this component.
- **Warning help text** is only shown when `fillText=true`, matching the Text Area behaviour.
- **Focus On empty** uses `border-thin`, matching the default. The `border-black` only activates when `fillText=true` and the user is actively focused.

---

### Figma Node Reference

| Variant | Node ID |
|---------|---------|
| Input Field — Currency (full frame) | `1310:18064` |
| Default / Out Focus (empty) | `1310:18065` |
| Hover (empty) | `1310:18075` |
| Error (empty) | `1310:18085` |
| Disable (empty) | `1310:18095` |
| Focus On (filled) | `1310:18105` |
| Default / Out Focus (filled) | `1310:18116` |
| Hover (filled) | `1310:18127` |
| Error (filled) | `1310:18138` |
| Disable (filled) | `1310:18162` |
| Warning (filled) | `3495:10943` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="input-field-dropdown"></a>
## Input Field — Dropdown Component — CHOTOT Design System v3.0

### Overview

The Dropdown Input is a select/picker variant of the Input Field. It uses the same 48px floating-label field with a persistent **chevron-down** arrow on the right to indicate it opens a list. When focused with a selection, a **Popover** list appears directly below. A special `Focus On - Multi Chip` status supports displaying multiple selected values as inline chip tags inside the field, with a clear `×` button alongside the chevron.

---

### Visual Preview

| Status | `fillText=false` | `fillText=true` |
|--------|-----------------|-----------------|
| Default / Out Focus | `border-thin` — placeholder + chevron ▾ | `border-thin` — floating label + value + chevron ▾ |
| Hover | `border-black` — placeholder + chevron ▾ | `border-black` — floating label + value + chevron ▾ |
| Focus On | `border-thin` | `border-black` — floating label + value + chevron ▾ + **Popover** |
| Focus On - Multi Chip | — | `border-black` — floating label + chips + `×` + chevron ▾ + **Popover** |
| Error | `border-error` — red placeholder + chevron ▾ | `border-error` — red label + value + chevron ▾ |
| Disable | `border-disabled` grey bg — muted placeholder + grey chevron ▾ | `border-disabled` grey bg — muted label + value + grey chevron ▾ |

---

### Props

| Prop | Type / Values | Default |
|------|--------------|---------|
| `status` | `Default/ Out Focus` \| `Hover` \| `Focus On` \| `Error` \| `Disable` \| `Focus On - Multi Chip` | `Default/ Out Focus` |
| `fillText` | `true` \| `false` | `false` |
| `label` | string | `"Label"` |
| `label1` | `true` \| `false` | `true` |
| `requirement` | `true` \| `false` | `true` |
| `helpText` | `true` \| `false` | `true` |
| `iconLeft` | `true` \| `false` | `false` |
| `iconL` | ReactNode \| `null` | `null` |
| `content` | string | `"Text"` |
| `dropdownPopOver` | `true` \| `false` | `true` |
| `inputHelpText` | string | `"This is help/error text."` |

> **Prop note:** `label` is the label text string; `label1` is the boolean that toggles its visibility. `content` is the selected value string (equivalent to `inputText` in other variants).

---

### Anatomy

```
┌────────────────────────────────────────────────┐
│  [Icon L]  Label *               [value]     ▾ │  ← fillText=false: placeholder + chevron
└────────────────────────────────────────────────┘
   This is help/error text.
```

**When `fillText=true` (floating label + single selection):**

```
┌────────────────────────────────────────────────┐
│  [Icon L]  Label *                           ▾ │
│            Text                                │
└────────────────────────────────────────────────┘
   ┌──────────────────────────────────────────┐   ← Popover (Focus On only)
   │ List                                     │
   │ List                                     │
   └──────────────────────────────────────────┘
```

**When `status = Focus On - Multi Chip` + `fillText=true`:**

```
┌────────────────────────────────────────────────┐
│  Label *                                       │
│  [Chip] [Chip]                       [×]     ▾ │  ← chips + clear icon + chevron
└────────────────────────────────────────────────┘
   ┌──────────────────────────────────────────┐
   │ List                                     │
   │ List                                     │
   └──────────────────────────────────────────┘
```

---

### Layout & Dimensions

| Property | Token | Value |
|----------|-------|-------|
| Container width | — | `300px` |
| Outer gap (field ↔ help text / popover) | `--spacing/gap-2x-small-4` | `4px` |
| Field height | — | `48px` |
| Field border radius | `--radius/radius-card` | `12px` |
| Field border width | `--stroke/stroke-action` | `2px` |
| Field padding horizontal | `--padding/padding-medium-16` | `16px` |
| Field padding vertical | `--padding/padding-min-2` | `2px` |
| Gap between internal elements | `--spacing/gap-x-small-8` | `8px` |

---

### Status — Border & Background

| Status | Background Token | Background | Border Token | Border |
|--------|-----------------|-----------|-------------|--------|
| Default / Out Focus | `--background/light/background-primary` | `#ffffff` | `--border/border-thin` | `#e8e8e8` |
| Hover | `--background/light/background-primary` | `#ffffff` | `--border/border-black` | `#222222` |
| Focus On (`fillText=false`) | `--background/light/background-primary` | `#ffffff` | `--border/border-thin` | `#e8e8e8` |
| Focus On (`fillText=true`) | `--background/light/background-primary` | `#ffffff` | `--border/border-black` | `#222222` |
| Focus On - Multi Chip (`fillText=true`) | `--background/light/background-primary` | `#ffffff` | `--border/border-black` | `#222222` |
| Error | `--background/light/background-primary` | `#ffffff` | `--border/border-error` | `#f0325e` |
| Disable | `--background/light/background-secondary` | `#f4f4f4` | `--border/border-disabled` | `#c0c0c0` |

---

### Internal Text — Two Modes

#### Mode A: Empty / Placeholder (`fillText=false`)

| Status | Placeholder color | Token |
|--------|-----------------|-------|
| Default / Hover / Error | `#595959` | `--text/text-secondary` |
| Disable | `#8c8c8c` | `--text/text-tertiary` |

Required `*`: `--text/text-error` `#f0325e` (Default/Hover/Error); muted/unstyled on Disable.

Typography: `body-section` — 14px Regular 400, line-height 20px.

#### Mode B: Has Selection / Floating Label (`fillText=true`)

##### Floating mini-label

| Status | Label color | Token |
|--------|------------|-------|
| Default / Hover / Focus On / Focus On - Multi Chip | `#222222` | `--text/text-primary` |
| Error | `#f0325e` | `--text/text-error` |
| Disable | `#595959` | `--text/text-secondary` |

Required `*` inherits label colour.

Typography: `label-annotation` — 10px Bold 700, line-height 16px.

##### Selected value text (single selection)

Shown for Default, Hover, Focus On statuses.

| Status | Color | Token |
|--------|-------|-------|
| Default / Hover / Focus On | `#222222` | `--text/text-primary` |
| Error | `#222222` | `--text/text-primary` |
| Disable | `#8c8c8c` | `--text/text-tertiary` |

Typography: `body-section` — 14px Regular 400, line-height 20px.

---

### Chevron-Down Icon

Always present on the right of the field (24×24px).

| Status | Icon colour |
|--------|------------|
| Default / Hover / Focus On / Error | Dark (active) |
| Disable | Muted grey |
| Focus On - Multi Chip | Dark (active) — rendered alongside `×` close icon |

---

### Focus On - Multi Chip Mode

When `status = "Focus On - Multi Chip"` and `fillText=true`, the selected value area renders **inline chip tags** instead of plain text, plus a `×` clear button.

#### Chip tags

| Property | Token | Value |
|----------|-------|-------|
| Background | `--background/light/background-secondary` | `#f4f4f4` |
| Border radius | `99px` (pill) | — |
| Padding horizontal | — | `8px` |
| Padding vertical | — | `2px` |
| Gap between chips | `--spacing/gap-2x-small-4` | `4px` |
| Gap within chip (icon + label) | — | `2px` |

##### Chip label typography

| Token | Value |
|-------|-------|
| Style | `body-caption` |
| `--body/caption/body-caption-font-size` | `12px` |
| `--body/caption/body-caption-font-weight` | `400` |
| `--body/caption/body-caption-line-height` | `18px` |
| Color | `--text/text-primary` `#222222` |

#### Clear icon (`×`)

A 20×20px `Close-fill` icon appears between the chips area and the chevron when in Multi Chip mode.

#### Right trailing icons in Multi Chip mode

```
[chips area]  [×  20px]  [▾  24px]
```

---

### Popover (Dropdown List)

The popover appears **below the field** when `fillText=true` AND `status` is `Focus On` or `Focus On - Multi Chip` AND `dropdownPopOver=true`.

#### Popover container

| Property | Token | Value |
|----------|-------|-------|
| Background | `--background/light/background-primary` | `#ffffff` |
| Border | `--border/border-thin` | `#e8e8e8`, `--stroke/stroke-divider` `1px` |
| Border radius | `--radius/radius-card` | `12px` |
| Shadow | `Shadow/Shadow-below` | `0px 4px 8px 0px rgba(89,89,89,0.15)` |
| Padding vertical | `--padding/padding-2x-small-4` | `4px` |
| Width | — | `100%` (matches field) |

#### Popover list items

| Property | Token | Value |
|----------|-------|-------|
| Background | `--background/light/background-primary` | `#ffffff` |
| Bottom border | `--border/border-divider` | `#f4f4f4`, `--stroke/stroke-divider` `1px` |
| Padding horizontal | `--padding/padding-medium-16` | `16px` |
| Padding vertical | `--padding/padding-small-12` | `12px` |
| Gap | `--spacing/gap-x-small-8` | `8px` |
| Text color | `--text/text-primary` | `#222222` |
| Text height | — | `24px` |

Typography: `body-section` — 14px Regular 400, line-height 20px.

---

### Help Text

Displayed below the field (or below the popover when open) when `helpText=true`. Horizontal padding: `--padding/padding-small-12` (12px).

| Status | Visibility | Color | Token |
|--------|-----------|-------|-------|
| Default / Out Focus | Always | `#595959` | `--text/text-secondary` |
| Hover | Always | `#595959` | `--text/text-secondary` |
| Disable | Always | `#595959` | `--text/text-secondary` |
| Focus On (`fillText=true`) | Yes | `#595959` | `--text/text-secondary` |
| Focus On - Multi Chip (`fillText=true`) | Yes | `#595959` | `--text/text-secondary` |
| Error | Always | `#f0325e` | `--text/text-error` |

Typography: `body-annotation` — 10px Regular 400, line-height 16px.

---

### Typography Summary

| Element | Style | Size | Weight | Line-height |
|---------|-------|------|--------|-------------|
| Placeholder / selected value | `body-section` | 14px | 400 | 20px |
| Floating mini-label | `label-annotation` | 10px | 700 | 16px |
| Multi Chip tag text | `body-caption` | 12px | 400 | 18px |
| Help / error text | `body-annotation` | 10px | 400 | 16px |
| Popover list item | `body-section` | 14px | 400 | 20px |

Font family: **Reddit Sans** (all elements).

---

### Token Reference Summary

```
/* Field container */
--radius/radius-card:        12px
--stroke/stroke-action:      2px
--padding/padding-medium-16: 16px   /* H padding */
--padding/padding-min-2:     2px    /* V padding */
--spacing/gap-x-small-8:     8px    /* Internal gap */
--spacing/gap-2x-small-4:    4px    /* Field ↔ popover/help gap; chip gap */

/* Backgrounds */
--background/light/background-primary:    #ffffff
--background/light/background-secondary:  #f4f4f4   /* Disable bg; chip bg */

/* Borders */
--border/border-thin:      #e8e8e8   /* Default, Focus On (empty) */
--border/border-black:     #222222   /* Hover, Focus On (filled), Multi Chip */
--border/border-error:     #f0325e   /* Error */
--border/border-disabled:  #c0c0c0   /* Disable */

/* Text */
--text/text-primary:    #222222   /* Selected value, floating label (default/hover/focus) */
--text/text-secondary:  #595959   /* Placeholder (default/hover/error), disable label, help text */
--text/text-tertiary:   #8c8c8c   /* Placeholder (disable), selected value (disable) */
--text/text-error:      #f0325e   /* Error label, * asterisk, error help text */

/* Typography — floating mini-label */
--label/annotation/label-annotation-font-size:      10px
--label/annotation/label-annotation-font-weight:    700
--label/annotation/label-annotation-line-height:    16px

/* Typography — placeholder / selected value / popover items */
--body/section/body-section-font-size:    14px
--body/section/body-section-font-weight:  400
--body/section/body-section-line-height:  20px

/* Typography — chip tags */
--body/caption/body-caption-font-size:    12px
--body/caption/body-caption-font-weight:  400
--body/caption/body-caption-line-height:  18px

/* Typography — help text */
--body/annotation/body-annotation-font-size:    10px
--body/annotation/body-annotation-font-weight:  400
--body/annotation/body-annotation-line-height:  16px

/* Popover */
--border/border-divider:    #f4f4f4   /* Popover border & list item dividers */
--stroke/stroke-divider:    1px
Shadow/Shadow-below:        0px 4px 8px 0px rgba(89,89,89,0.15)
--padding/padding-2x-small-4: 4px   /* Popover V padding */
--padding/padding-small-12:   12px  /* List item V padding & help text H padding */
```

---

### Behavior Notes

- **Chevron is always shown** — unlike the standard Input Field where the right icon is context-sensitive, the chevron-down is always present to signal dropdown affordance.
- **Popover appears only when focused with a selection** — `dropdownPopOver=true` AND `fillText=true` AND status is `Focus On` or `Focus On - Multi Chip`. It does not appear when the field is empty.
- **`Focus On - Multi Chip`** is for multi-select dropdowns where the selected items appear as dismissible chips inside the field. A `×` clear-all button appears between the chips and the chevron.
- **No `Warning` or `Success` states** — this component only has 6 statuses (Default/Out Focus, Hover, Focus On, Error, Disable, Focus On - Multi Chip).
- **`label1=false`** hides the label/placeholder text entirely — the field shows only the value or nothing.
- **Focus On empty** uses `border-thin` (not `border-black`); the dark border activates only once a selection has been made (`fillText=true`).
- **Disable empty** uses `text-tertiary` for the placeholder (not `text-secondary` like other states).

---

### Figma Node Reference

| Variant | Node ID |
|---------|---------|
| Input Field — Dropdown (full frame) | `929:38086` |
| Default / Out Focus (empty) | `912:38054` |
| Hover (empty) | `936:38648` |
| Error (empty) | `936:38660` |
| Disable (empty) | `944:38729` |
| Default / Out Focus (filled) | `929:38087` |
| Hover (filled) | `936:38684` |
| Focus On (filled) | `951:39175` |
| Focus On - Multi Chip (filled) | `1769:26515` |
| Error (filled) | `936:38699` |
| Disable (filled) | `936:38714` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="input-field-multi-select-dropdown"></a>
## Input Field — Multi-Select Dropdown Component — CHOTOT Design System v3.0

### Overview

The Multi-Select Dropdown is a dropdown input where **all selected values are always rendered as inline chip tags** inside the field. Unlike the standard Dropdown (which only shows chips in the `Focus On - Multi Chip` status), this component shows chips in every `fillText=true` state. A special `Focus On` state hides the chips and shows a plain placeholder to indicate the user is actively typing a new search term into the field. A Popover suggestion list appears when focused with text.

---

### Visual Preview

| Status | `fillText=false` | `fillText=true` |
|--------|-----------------|-----------------|
| Default / Out Focus | `border-thin` — placeholder + chevron ▾ | `border-thin` — floating label + chips + chevron ▾ |
| Hover | `border-black` — placeholder + chevron ▾ | `border-black` — floating label + chips + chevron ▾ |
| Focus On | `border-black` — placeholder + chevron ▾ | `border-black` — placeholder label + chevron ▾ + **Popover** |
| Focus On - Multi Chip | — | `border-black` — floating label + chips + `×` + chevron ▾ + **Popover** |
| Error | `border-error` — red placeholder + chevron ▾ | `border-error` — red floating label + chips + chevron ▾ |
| Disable | `border-disabled` grey bg — muted placeholder + grey chevron ▾ | `border-disabled` grey bg — muted label + disabled chips + grey chevron ▾ |

---

### Props

| Prop | Type / Values | Default |
|------|--------------|---------|
| `status` | `Default/ Out Focus` \| `Hover` \| `Error` \| `Disable` \| `Focus On - Multi Chip` \| `Focus On` | `Default/ Out Focus` |
| `fillText` | `true` \| `false` | `false` |
| `label` | string | `"Label"` |
| `label1` | `true` \| `false` | `true` |
| `requirement` | `true` \| `false` | `true` |
| `helpText` | `true` \| `false` | `true` |
| `iconLeft` | `true` \| `false` | `false` |
| `iconL` | ReactNode \| `null` | `null` |
| `dropdownPopOver` | `true` \| `false` | `true` |
| `inputHelpText` | string | `"This is help/error text."` |

> There is no `content` prop — selected values are always represented as chip tags, not a single text string.

---

### Anatomy

**`fillText=false` — placeholder mode:**

```
┌──────────────────────────────────────────────┐
│  [Icon L]  Label *                         ▾ │
└──────────────────────────────────────────────┘
   This is help/error text.
```

**`fillText=true`, status ≠ `Focus On` — chips mode:**

```
┌──────────────────────────────────────────────┐
│  [Icon L]  Label *                           │
│            [Chip] [Chip]         [×]       ▾ │  ← × only in Focus On - Multi Chip
└──────────────────────────────────────────────┘
   This is help/error text.
   ┌────────────────────────────────────────┐   ← Popover (Focus On - Multi Chip only)
   │ List                                   │
   │ List                                   │
   └────────────────────────────────────────┘
```

**`fillText=true`, status = `Focus On` — active typing mode:**

```
┌──────────────────────────────────────────────┐
│  [Icon L]  Label *                         ▾ │  ← placeholder (chips hidden, typing mode)
└──────────────────────────────────────────────┘
   This is help/error text.
   ┌────────────────────────────────────────┐
   │ List                                   │
   │ List                                   │
   └────────────────────────────────────────┘
```

---

### Layout & Dimensions

| Property | Token | Value |
|----------|-------|-------|
| Container width | — | `300px` |
| Outer gap (field ↔ help text / popover) | `--spacing/gap-2x-small-4` | `4px` |
| Field height | — | `48px` |
| Field border radius | `--radius/radius-card` | `12px` |
| Field border width | `--stroke/stroke-action` | `2px` |
| Field padding horizontal | `--padding/padding-medium-16` | `16px` |
| Field padding vertical | `--padding/padding-min-2` | `2px` |
| Gap between internal elements | `--spacing/gap-x-small-8` | `8px` |
| Gap between chips | `--spacing/gap-2x-small-4` | `4px` |

---

### Status — Border & Background

| Status | Background | Border Token | Border |
|--------|-----------|-------------|--------|
| Default / Out Focus | `#ffffff` | `--border/border-thin` | `#e8e8e8` |
| Hover | `#ffffff` | `--border/border-black` | `#222222` |
| Focus On (`fillText=false`) | `#ffffff` | `--border/border-thin` | `#e8e8e8` |
| Focus On (`fillText=true`) | `#ffffff` | `--border/border-black` | `#222222` |
| Focus On - Multi Chip (`fillText=true`) | `#ffffff` | `--border/border-black` | `#222222` |
| Error | `#ffffff` | `--border/border-error` | `#f0325e` |
| Disable | `#f4f4f4` | `--border/border-disabled` | `#c0c0c0` |

---

### Internal Text

#### Placeholder Mode (`fillText=false`, or `Focus On` + `fillText=true`)

Shows centred placeholder label text and chevron.

| Status | Placeholder color | Token |
|--------|-----------------|-------|
| Default / Hover / Error | `#595959` | `--text/text-secondary` |
| Focus On + `fillText=true` | `#595959` | `--text/text-secondary` |
| Disable | `#8c8c8c` | `--text/text-tertiary` |

Required `*`: `--text/text-error` `#f0325e` (Default/Hover/Error/FocusOn); unstyled/muted on Disable.

Typography: `body-section` — 14px Regular 400, line-height 20px.

#### Chips Mode (`fillText=true`, status ≠ `Focus On`)

Shows floating mini-label above, chip tags row below.

##### Floating mini-label

| Status | Label color | Token |
|--------|------------|-------|
| Default / Hover / Focus On - Multi Chip | `#222222` | `--text/text-primary` |
| Error | `#f0325e` | `--text/text-error` |
| Disable | `#595959` | `--text/text-secondary` |

Required `*` inherits label colour (Disable: unstyled/muted).

Typography: `label-annotation` — 10px Bold 700, line-height 16px.

---

### Chip Tags

#### Active chips (Default / Hover / Focus On - Multi Chip / Error)

| Property | Token | Value |
|----------|-------|-------|
| Background | `--background/light/background-secondary` | `#f4f4f4` |
| Border radius | `99px` (pill) | — |
| Padding horizontal | — | `8px` |
| Padding vertical | — | `2px` |
| Gap between chips | `--spacing/gap-2x-small-4` | `4px` |
| Gap within chip | — | `2px` |
| Text color | `--text/text-primary` | `#222222` |

#### Disabled chips (Disable + `fillText=true`)

| Property | Token | Value |
|----------|-------|-------|
| Background | `--background/light/background-tertiary` | `#e8e8e8` |
| Text color | `--text/text-disabled` | `#c0c0c0` |

> Disabled chips use a **darker grey background** (`background-tertiary` #e8e8e8) compared to active chips (`background-secondary` #f4f4f4).

Chip label typography: `body-caption` — 12px Regular 400, line-height 18px.

---

### Trailing Icons (right side of field)

| Status | Right icons |
|--------|------------|
| Default / Hover / Error (any fillText) | Chevron ▾ (24×24px, dark) |
| Focus On — `fillText=false` | Chevron ▾ (24×24px, dark) |
| Focus On — `fillText=true` | Chevron ▾ (24×24px, dark) |
| Focus On - Multi Chip + `fillText=true` | Close-fill `×` (20×20px) + Chevron ▾ (24×24px) |
| Disable (any fillText) | Chevron ▾ (24×24px, muted grey) |

---

### Popover (Dropdown List)

Appears when `fillText=true` AND (`status === "Focus On"` OR `status === "Focus On - Multi Chip"`) AND `dropdownPopOver=true`.

| Property | Token | Value |
|----------|-------|-------|
| Background | `--background/light/background-primary` | `#ffffff` |
| Border | `--border/border-thin` | `#e8e8e8`, `--stroke/stroke-divider` `1px` |
| Border radius | `--radius/radius-card` | `12px` |
| Shadow | `Shadow/Shadow-below` | `0px 4px 8px 0px rgba(89,89,89,0.15)` |
| Padding vertical | `--padding/padding-2x-small-4` | `4px` |
| Height | — | `104px` (2 list items) |

List items: `body-section` (14px Regular), `text-primary` #222, padding H 16px / V 12px, separated by `border-divider` #f4f4f4 1px.

---

### Help Text

Shown below the field when `helpText=true`. Padding H: `--padding/padding-small-12` (12px).

| Status | Color | Token |
|--------|-------|-------|
| Default / Hover / Disable / Focus On (`fillText=true`) / Focus On - Multi Chip (`fillText=true`) | `#595959` | `--text/text-secondary` |
| Error | `#f0325e` | `--text/text-error` |

Typography: `body-annotation` — 10px Regular 400, line-height 16px.

---

### Typography Summary

| Element | Style | Size | Weight | Line-height |
|---------|-------|------|--------|-------------|
| Placeholder label | `body-section` | 14px | 400 | 20px |
| Floating mini-label | `label-annotation` | 10px | 700 | 16px |
| Chip tag text | `body-caption` | 12px | 400 | 18px |
| Help text | `body-annotation` | 10px | 400 | 16px |
| Popover list item | `body-section` | 14px | 400 | 20px |

Font family: **Reddit Sans** (all elements).

---

### Comparison with Regular Dropdown (`929:38086`)

| Feature | Dropdown | **Multi-Select Dropdown** |
|---------|----------|--------------------------|
| `fillText=true` content | Single text value | **Always chips** |
| Chips in Default+filled | No | **Yes** |
| Chips in Hover+filled | No | **Yes** |
| Chips in Error+filled | No | **Yes** |
| Disabled chip bg | `background-secondary` #f4f4f4 | **`background-tertiary` #e8e8e8** |
| Disabled chip text | `text-primary` | **`text-disabled` #c0c0c0** |
| `Focus On` + `fillText=true` | Floating label + value | **Placeholder label (typing mode)** |
| Popover trigger | Focus On + fillText OR Focus On - Multi Chip + fillText | **Same** |
| `content` prop | Yes (single value string) | **No** |

---

### Token Reference Summary

```
/* Field container */
--radius/radius-card:        12px
--stroke/stroke-action:      2px
--padding/padding-medium-16: 16px
--padding/padding-min-2:     2px
--spacing/gap-x-small-8:     8px   /* Internal element gap */
--spacing/gap-2x-small-4:    4px   /* Chip gap; field ↔ popover/help gap */

/* Backgrounds */
--background/light/background-primary:    #ffffff
--background/light/background-secondary:  #f4f4f4   /* Disable field; active chip bg */
--background/light/background-tertiary:   #e8e8e8   /* Disable chip bg */

/* Borders */
--border/border-thin:      #e8e8e8
--border/border-black:     #222222   /* Hover, Focus On (filled), Focus On - Multi Chip */
--border/border-error:     #f0325e
--border/border-disabled:  #c0c0c0

/* Text */
--text/text-primary:    #222222   /* Floating label, active chip text */
--text/text-secondary:  #595959   /* Placeholder (active), disable label, help text */
--text/text-tertiary:   #8c8c8c   /* Placeholder (disable) */
--text/text-disabled:   #c0c0c0   /* Disable chip text */
--text/text-error:      #f0325e   /* Error label, *, error help text */

/* Typography — floating mini-label */
--label/annotation/label-annotation-font-size:      10px
--label/annotation/label-annotation-font-weight:    700
--label/annotation/label-annotation-line-height:    16px

/* Typography — placeholder */
--body/section/body-section-font-size:    14px
--body/section/body-section-font-weight:  400
--body/section/body-section-line-height:  20px

/* Typography — chip tags */
--body/caption/body-caption-font-size:    12px
--body/caption/body-caption-font-weight:  400
--body/caption/body-caption-line-height:  18px

/* Typography — help text */
--body/annotation/body-annotation-font-size:    10px
--body/annotation/body-annotation-font-weight:  400
--body/annotation/body-annotation-line-height:  16px

/* Popover */
--border/border-divider:       #f4f4f4
--stroke/stroke-divider:       1px
Shadow/Shadow-below:           0px 4px 8px 0px rgba(89,89,89,0.15)
--padding/padding-2x-small-4:  4px
--padding/padding-small-12:    12px
```

---

### Behavior Notes

- **Chips are the primary content** — this component has no single-text-value mode when `fillText=true`. Any selected values should be modelled as an array and rendered as chips.
- **`Focus On` hides chips and shows placeholder** — when the user clicks into the field to type a new search term, `status` changes from `Focus On - Multi Chip` to `Focus On`. This removes the chips from view, shows the plain placeholder label, and opens the Popover to display search suggestions. Chips are preserved in state but not shown during typing.
- **`Focus On - Multi Chip`** is the resting focused state — chips are visible, the `×` clear-all button appears, and the Popover is open.
- **Disabled chips** use a visually heavier grey background (`background-tertiary` #e8e8e8) vs active chips (`background-secondary` #f4f4f4) to make the disabled state clearly distinct.
- **Chevron-down is always shown** on the right — it does not disappear in any state.
- **`×` close icon** appears only in `Focus On - Multi Chip` + `fillText=true` — between the chips area and the chevron.
- **Popover** requires both `fillText=true` AND a focused status (`Focus On` or `Focus On - Multi Chip`); it does not appear when the field is empty.

---

### Figma Node Reference

| Variant | Node ID |
|---------|---------|
| Input Field — Multi-Select Dropdown (full frame) | `8907:6848` |
| Default / Out Focus (empty) | `8907:6849` |
| Hover (empty) | `8907:6859` |
| Error (empty) | `8907:6869` |
| Disable (empty) | `8907:6879` |
| Default / Out Focus (filled — chips) | `8907:6889` |
| Hover (filled — chips) | `8907:6901` |
| Error (filled — chips) | `8907:6913` |
| Disable (filled — chips) | `8907:6925` |
| Focus On - Multi Chip (filled) | `8907:6950` |
| Focus On (filled — typing mode) | `14264:23590` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="input-field-range"></a>
## Input Field — Range Component — CHOTOT Design System v3.0

### Overview

The Range Input is a price-range entry control composed of two side-by-side **Currency Input** fields — "Từ" (From) and "Đến" (To) — separated by a bold dash `–`. Both fields share the same state at all times and always display a `đ` currency unit on the right. Unlike the standalone Currency Input, there is no `fillText` prop: the component uses `Focus On` and `Error` states to activate the floating-label (filled) layout, and all other states show the placeholder layout.

---

### Visual Preview

| Style | Layout |
|-------|--------|
| Default | `border-thin` — "Từ" placeholder + `đ` right (muted) — `–` — "Đến" placeholder + `đ` right (muted) |
| Hover | `border-black` — same layout, darker border |
| Focus On | `border-black` — floating mini-labels + "Text" value + `đ` right (dark) |
| Error | `border-error` red — red floating mini-labels + "Text" value + `đ` right |
| Disable | `border-disabled` grey bg — muted labels + disabled `đ` |

---

### Props

| Prop | Type / Values | Default |
|------|--------------|---------|
| `style` | `Default` \| `Hover` \| `Focus On` \| `Error` \| `Disable` | `Default` |
| `helpText` | `true` \| `false` | `true` |

> There is no `fillText`, `requirement`, `iconLeft`, `iconRight`, `currencyUnit`, or per-field content prop. Both fields are controlled entirely by `style`.

---

### Anatomy

```
┌─────────────────────┐       ┌─────────────────────┐
│  Từ              đ  │   –   │  Đến             đ  │   ← Default/Hover/Disable (placeholder mode)
└─────────────────────┘       └─────────────────────┘
   This is help/error text.
```

**When `style = "Focus On"` or `"Error"` (floating label mode):**

```
┌─────────────────────┐       ┌─────────────────────┐
│  Từ                 │   –   │  Đến                │
│  Text            đ  │       │  Text            đ  │   ← mini-label + value + currency unit
└─────────────────────┘       └─────────────────────┘
   This is help/error text.
```

---

### Layout & Dimensions

| Property | Token | Value |
|----------|-------|-------|
| Container width | — | `300px` |
| Outer gap (field row ↔ help text) | `--spacing/gap-2x-small-4` | `4px` |
| Gap between From field, dash, and To field | `--spacing/gap-small-12` | `12px` |
| Each currency field | `flex: 1` | Equal width, fills available space |
| Field height | — | `48px` |
| Field border radius | `--radius/radius-card` | `12px` |
| Field border width | `--stroke/stroke-action` | `2px` |
| Field padding horizontal | `--padding/padding-medium-16` | `16px` |
| Field padding vertical | `--padding/padding-min-2` | `2px` |
| Gap within each field | `--spacing/gap-x-small-8` | `8px` |

---

### Status — Border & Background (both fields)

| Style | Background Token | Background | Border Token | Border |
|-------|-----------------|-----------|-------------|--------|
| Default | `--background/light/background-primary` | `#ffffff` | `--border/border-thin` | `#e8e8e8` |
| Hover | `--background/light/background-primary` | `#ffffff` | `--border/border-black` | `#222222` |
| Focus On | `--background/light/background-primary` | `#ffffff` | `--border/border-black` | `#222222` |
| Error | `--background/light/background-primary` | `#ffffff` | `--border/border-error` | `#f0325e` |
| Disable | `--background/light/background-secondary` | `#f4f4f4` | `--border/border-disabled` | `#c0c0c0` |

---

### Internal Text — Two Layout Modes

The layout mode is driven by `style`, not a `fillText` prop:

| Style | Layout mode |
|-------|------------|
| Default / Hover / Disable | **Placeholder mode** — label centred, `đ` right-aligned |
| Focus On / Error | **Floating label mode** — mini-label top, value + `đ` row below |

#### Placeholder Mode (Default / Hover / Disable)

Both fields show their label text ("Từ" / "Đến") centred vertically on the left, with the `đ` unit right-aligned.

##### Placeholder label ("Từ" / "Đến")

| Style | Color | Token |
|-------|-------|-------|
| Default / Hover | `#595959` | `--text/text-secondary` |
| Disable | `#595959` | `--text/text-secondary` |

Typography: `body-section` — 14px Regular 400, line-height 20px.

##### Currency unit `đ` (placeholder mode)

| Style | Color | Token |
|-------|-------|-------|
| Default / Hover | `#8c8c8c` | `--text/text-tertiary` |
| Disable | `#c0c0c0` | `--text/text-disabled` |

Typography: `header-caption` — 14px SemiBold 600, line-height 20px.

#### Floating Label Mode (Focus On / Error)

Both fields show a mini floating label on top and an entered value row below.

##### Floating mini-label ("Từ" / "Đến")

| Style | Color | Token |
|-------|-------|-------|
| Focus On | `#222222` | `--text/text-primary` |
| Error | `#f0325e` | `--text/text-error` |

Typography: `label-annotation` — 10px Bold 700, line-height 16px.

##### Entered value text

Both Focus On and Error: color `#222222` (`--text/text-primary`).

Typography: `body-section` — 14px Regular 400, line-height 20px.

##### Currency unit `đ` (floating mode)

Both Focus On and Error: inherits group color `#222222` (`--text/text-primary`).

Typography: `header-caption` — 14px SemiBold 600, line-height 20px.

---

### Dash Separator

A bold `–` character rendered between the two fields.

| Property | Token | Value |
|----------|-------|-------|
| Typography style | `label-section` | — |
| Font size | `--label/section/label-section-font-size` | `14px` |
| Font weight | `--label/section/label-section-font-weight` | `700` (Bold) |
| Line height | `--label/section/label-section-line-height` | `20px` |
| Color | `--text/text-primary` | `#222222` |

The dash is `shrink-0` and does not change colour across states.

---

### Help Text

Displayed below the field row when `helpText=true`. Horizontal padding: `--padding/padding-small-12` (12px).

| Style | Color | Token | Default text |
|-------|-------|-------|-------------|
| Default / Hover / Focus On / Disable | `#595959` | `--text/text-secondary` | "This is help/error text." |
| Error | `#f0325e` | `--text/text-error` | "Vui lòng nhập số" _(Please enter a number)_ |

Typography: `body-annotation` — 10px Regular 400, line-height 16px.

---

### Typography Summary

| Element | Style | Size | Weight | Line-height |
|---------|-------|------|--------|-------------|
| Placeholder label ("Từ" / "Đến") | `body-section` | 14px | 400 | 20px |
| Floating mini-label | `label-annotation` | 10px | 700 | 16px |
| Entered value text | `body-section` | 14px | 400 | 20px |
| Currency unit `đ` | `header-caption` | 14px | **600** | 20px |
| Dash separator `–` | `label-section` | 14px | **700** | 20px |
| Help text | `body-annotation` | 10px | 400 | 16px |

Font family: **Reddit Sans** (all elements).

---

### Token Reference Summary

```
/* Container */
--spacing/gap-small-12:      12px   /* Between From, dash, and To fields */
--spacing/gap-2x-small-4:    4px    /* Field row ↔ help text */

/* Each field */
--radius/radius-card:        12px
--stroke/stroke-action:      2px
--padding/padding-medium-16: 16px   /* Field H padding */
--padding/padding-min-2:     2px    /* Field V padding */
--spacing/gap-x-small-8:     8px    /* Field internal gap */
--spacing/gap-min-2:         2px    /* Label row gap */
--spacing/gap-small-12:      12px   /* Value ↔ currency unit gap (floating mode) */

/* Backgrounds */
--background/light/background-primary:    #ffffff
--background/light/background-secondary:  #f4f4f4   /* Disable */

/* Borders */
--border/border-thin:      #e8e8e8   /* Default */
--border/border-black:     #222222   /* Hover, Focus On */
--border/border-error:     #f0325e   /* Error */
--border/border-disabled:  #c0c0c0   /* Disable */

/* Text */
--text/text-primary:    #222222   /* Floating label (Focus On), value, currency unit (floating), dash */
--text/text-secondary:  #595959   /* Placeholder label, help text */
--text/text-tertiary:   #8c8c8c   /* Currency unit (placeholder, Default/Hover) */
--text/text-disabled:   #c0c0c0   /* Currency unit (Disable) */
--text/text-error:      #f0325e   /* Floating label (Error), error help text */

/* Typography — floating mini-label */
--label/annotation/label-annotation-font-size:      10px
--label/annotation/label-annotation-font-weight:    700
--label/annotation/label-annotation-line-height:    16px
--label/annotation/label-annotation-letter-spacing: 0px

/* Typography — placeholder / entered value */
--body/section/body-section-font-size:      14px
--body/section/body-section-font-weight:    400
--body/section/body-section-line-height:    20px
--body/section/body-section-letter-spacing: 0px

/* Typography — currency unit */
--header/caption/header-caption-font-size:      14px
--header/caption/header-caption-font-weight:    600
--header/caption/header-caption-line-height:    20px
--header/caption/header-caption-letter-spacing: 0px

/* Typography — dash separator */
--label/section/label-section-font-size:      14px
--label/section/label-section-font-weight:    700
--label/section/label-section-line-height:    20px
--label/section/label-section-letter-spacing: 0px

/* Typography — help text */
--body/annotation/body-annotation-font-size:      10px
--body/annotation/body-annotation-font-weight:    400
--body/annotation/body-annotation-line-height:    16px
--body/annotation/body-annotation-letter-spacing: 0px

/* Help text padding */
--padding/padding-small-12: 12px
```

---

### Behavior Notes

- **Both fields always share the same `style`** — there is no way to put the From field in one state and the To field in another through props.
- **No `fillText` prop** — the floating-label layout is triggered automatically by `style="Focus On"` or `style="Error"`. In all other states the placeholder layout is used.
- **Currency unit is hardcoded as `đ`** in the Figma component — there is no `currencyUnit` prop override at the Range level (unlike the standalone Currency Input).
- **Error help text is in Vietnamese** — the default error message is "Vui lòng nhập số" (Please enter a number), reflecting the numeric-only constraint of price range inputs.
- **No `requirement` asterisk** — neither field shows a `*` indicator.
- **Dash separator is always `text-primary`** — it does not change colour or become muted on Disable.

---

### Figma Node Reference

| Variant | Node ID |
|---------|---------|
| Input Field — Range (full frame) | `1310:19228` |
| Default | `1310:19135` |
| Hover | `1310:19131` |
| Focus On | `12340:24746` |
| Error | `1310:19130` |
| Disable | `1310:19134` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="input-field-search"></a>
## Input Field — Search Component — CHOTOT Design System v3.0

### Overview

The Search Input is a specialised text field for keyword/query entry. It has a fixed search `🔍` icon on the left, a clear `×` button that appears when text is present, and an optional suggestions **Popover** that opens on `Focus On` regardless of whether text has been entered. It has only 4 states (no Error, Warning, or Success), no required-field asterisk, and uses `style` (not `status`) as the state prop name.

---

### Visual Preview

| Style | `fillText=false` | `fillText=true` |
|-------|-----------------|-----------------|
| Default / Out Focus | `border-thin` — search icon + placeholder | `border-thin` — search icon + floating label + value + `×` |
| Hover | `border-black` — search icon + placeholder | `border-black` — search icon + floating label + value + `×` |
| Focus On | `border-black` — search icon + placeholder + **Popover** | `border-black` — search icon + floating label + value + `×` + **Popover** |
| Disable | `border-disabled` grey bg — muted search icon + muted placeholder | `border-disabled` grey bg — muted search icon + muted label + value |

---

### Props

| Prop | Type / Values | Default |
|------|--------------|---------|
| `style` | `Default/ Out Focus` \| `Hover` \| `Focus On` \| `Disable` | `Default/ Out Focus` |
| `fillText` | `true` \| `false` | `false` |
| `label` | `true` \| `false` | `true` |
| `helpText` | `true` \| `false` | `true` |
| `iconSearch` | `true` \| `false` | `true` |
| `dropdown` | `true` \| `false` | `true` |
| `inputLabel` | string | `"Search"` |
| `inputText` | string | `"Text"` |
| `inputHelpText` | string | `"This is help text."` |

> **Note:** There is no `requirement`, `status`, `iconRight`, `changeIconL`, `changeIconR`, or validation-related props. The state prop is named `style`, not `status`.

---

### Anatomy

```
┌────────────────────────────────────────────────┐
│  🔍  Search                                    │  ← fillText=false: search icon + placeholder
└────────────────────────────────────────────────┘
   This is help text.
```

**When `fillText=true`:**

```
┌────────────────────────────────────────────────┐
│  🔍  Search                               [×]  │  ← floating label + clear icon
│      Text                                      │  ← entered value
└────────────────────────────────────────────────┘
   This is help text.
```

**When `style = "Focus On"` + `dropdown=true`:**

```
┌────────────────────────────────────────────────┐
│  🔍  Search                                    │
└────────────────────────────────────────────────┘
   This is help text.
┌────────────────────────────────────────────────┐  ← Popover (absolute, below field)
│  List                                          │
│  List                                          │
└────────────────────────────────────────────────┘
```

---

### Layout & Dimensions

| Property | Token | Value |
|----------|-------|-------|
| Container width | — | `300px` |
| Outer gap (field ↔ help text) | `--spacing/gap-2x-small-4` | `4px` |
| Field height | — | `48px` |
| Field border radius | `--radius/radius-card` | `12px` |
| Field border width | `--stroke/stroke-action` | `2px` |
| Field padding horizontal | `--padding/padding-medium-16` | `16px` |
| Field padding vertical | `--padding/padding-min-2` | `2px` |
| Gap between internal elements | `--spacing/gap-x-small-8` | `8px` |

---

### Status — Border & Background

| Style | Background Token | Background | Border Token | Border |
|-------|-----------------|-----------|-------------|--------|
| Default / Out Focus | `--background/light/background-primary` | `#ffffff` | `--border/border-thin` | `#e8e8e8` |
| Hover | `--background/light/background-primary` | `#ffffff` | `--border/border-black` | `#222222` |
| Focus On | `--background/light/background-primary` | `#ffffff` | `--border/border-black` | `#222222` |
| Disable | `--background/light/background-secondary` | `#f4f4f4` | `--border/border-disabled` | `#c0c0c0` |

> Unlike other Input Field variants, **Hover always uses `border-black`** regardless of `fillText`. There is no distinction between empty and filled border for Hover/Focus On.

---

### Search Icon (Left)

Always rendered on the left when `iconSearch=true` (24×24px).

| Style | Icon colour |
|-------|------------|
| Default / Hover / Focus On | Dark (active) |
| Disable | Muted grey |

---

### Internal Text

#### Mode A: Empty / Placeholder (`fillText=false`)

| Style | Placeholder color | Token |
|-------|-----------------|-------|
| Default / Hover / Focus On | `#595959` | `--text/text-secondary` |
| Disable | `#8c8c8c` | `--text/text-tertiary` |

No required `*` asterisk — search inputs do not use field requirement indicators.

Typography: `body-section` — 14px Regular 400, line-height 20px.

#### Mode B: Has Value / Floating Label (`fillText=true`)

##### Floating mini-label (when `label=true`)

| Style | Label color | Token |
|-------|------------|-------|
| Default / Hover / Focus On | `#222222` | `--text/text-primary` |
| Disable | `#595959` | `--text/text-secondary` |

Typography: `label-annotation` — 10px Bold 700, line-height 16px.

##### Entered value text

| Style | Color | Token |
|-------|-------|-------|
| Default / Hover / Focus On | `#222222` | `--text/text-primary` |
| Disable | `#8c8c8c` | `--text/text-tertiary` |

Typography: `body-section` — 14px Regular 400, line-height 20px.

---

### Clear Icon (`×`)

A 20×20px `Close-fill` icon renders on the right when `fillText=true`. Shown for Default, Hover, and Focus On only — **not** shown on Disable.

| Condition | Clear icon |
|-----------|-----------|
| `fillText=true` + Default / Hover / Focus On | Visible |
| `fillText=true` + Disable | Hidden |
| `fillText=false` (any style) | Hidden |

---

### Popover (Suggestions List)

The Popover renders when `style === "Focus On"` AND `dropdown=true` — **regardless of `fillText`**. It is positioned absolutely below the field (`bottom: -108px`).

> This differs from the Dropdown Input where the popover only appears when `fillText=true`.

#### Popover container

| Property | Token | Value |
|----------|-------|-------|
| Background | `--background/light/background-primary` | `#ffffff` |
| Border | `--border/border-thin` | `#e8e8e8`, `--stroke/stroke-divider` `1px` |
| Border radius | `--radius/radius-card` | `12px` |
| Shadow | `Shadow/Shadow-below` | `0px 4px 8px 0px rgba(89,89,89,0.15)` |
| Padding vertical | `--padding/padding-2x-small-4` | `4px` |
| Position | Absolute | `bottom: -108px`, `left: 0`, `right: 0` |
| Height | — | `108px` (fixed, 2 list items) |

#### Popover list items

| Property | Token | Value |
|----------|-------|-------|
| Background | `--background/light/background-primary` | `#ffffff` |
| Bottom border | `--border/border-divider` | `#f4f4f4`, `--stroke/stroke-divider` `1px` |
| Padding horizontal | `--padding/padding-medium-16` | `16px` |
| Padding vertical | `--padding/padding-small-12` | `12px` |
| Gap | `--spacing/gap-x-small-8` | `8px` |
| Text color | `--text/text-primary` | `#222222` |
| Row height | — | `24px` |

Typography: `body-section` — 14px Regular 400, line-height 20px.

---

### Help Text

Always shown when `helpText=true`. Color is **always `text-secondary`** — there are no error or warning colour variants for the search input's help text.

| Property | Token | Value |
|----------|-------|-------|
| Color | `--text/text-secondary` | `#595959` |
| Padding horizontal | `--padding/padding-small-12` | `12px` |

Typography: `body-annotation` — 10px Regular 400, line-height 16px.

---

### Typography Summary

| Element | Style | Size | Weight | Line-height |
|---------|-------|------|--------|-------------|
| Placeholder / entered value | `body-section` | 14px | 400 | 20px |
| Floating mini-label | `label-annotation` | 10px | 700 | 16px |
| Help text | `body-annotation` | 10px | 400 | 16px |
| Popover list item | `body-section` | 14px | 400 | 20px |

Font family: **Reddit Sans** (all elements).

---

### Comparison with Other Input Field Variants

| Feature | Standard Input | Dropdown | **Search** |
|---------|---------------|----------|-----------|
| States | 7 (inc. Warning/Success) | 6 (inc. Multi Chip) | **4 only** |
| State prop name | `status` | `status` | **`style`** |
| Error state | Yes | Yes | **No** |
| Warning state | Yes | No | **No** |
| Success state | Yes | No | **No** |
| Required `*` | Yes | Yes | **No** |
| Left icon | Optional | Optional | **Search icon (default on)** |
| Right icon | Info/Clear/Check | Chevron | **Clear `×` (when filled)** |
| Hover border | fillText-dependent | fillText-dependent | **Always `border-black`** |
| Popover trigger | — | Focus On + fillText | **Focus On only (any fillText)** |
| Help text colours | Secondary/Error/Warning | Secondary/Error | **Secondary only** |

---

### Token Reference Summary

```
/* Field container */
--radius/radius-card:        12px
--stroke/stroke-action:      2px
--padding/padding-medium-16: 16px   /* H padding */
--padding/padding-min-2:     2px    /* V padding */
--spacing/gap-x-small-8:     8px    /* Internal gap */
--spacing/gap-2x-small-4:    4px    /* Field ↔ help text gap */

/* Backgrounds */
--background/light/background-primary:    #ffffff
--background/light/background-secondary:  #f4f4f4   /* Disable */

/* Borders */
--border/border-thin:      #e8e8e8   /* Default / Out Focus */
--border/border-black:     #222222   /* Hover, Focus On */
--border/border-disabled:  #c0c0c0   /* Disable */

/* Text */
--text/text-primary:    #222222   /* Entered value, floating label (active states) */
--text/text-secondary:  #595959   /* Placeholder (active), disable label, help text */
--text/text-tertiary:   #8c8c8c   /* Placeholder + entered value (Disable) */

/* Typography — floating mini-label */
--label/annotation/label-annotation-font-size:      10px
--label/annotation/label-annotation-font-weight:    700
--label/annotation/label-annotation-line-height:    16px
--label/annotation/label-annotation-letter-spacing: 0px

/* Typography — placeholder / entered value */
--body/section/body-section-font-size:      14px
--body/section/body-section-font-weight:    400
--body/section/body-section-line-height:    20px
--body/section/body-section-letter-spacing: 0px

/* Typography — help text */
--body/annotation/body-annotation-font-size:      10px
--body/annotation/body-annotation-font-weight:    400
--body/annotation/body-annotation-line-height:    16px
--body/annotation/body-annotation-letter-spacing: 0px

/* Popover */
--border/border-divider:       #f4f4f4   /* List item dividers */
--stroke/stroke-divider:       1px
Shadow/Shadow-below:           0px 4px 8px 0px rgba(89,89,89,0.15)
--padding/padding-2x-small-4:  4px    /* Popover V padding */
--padding/padding-small-12:    12px   /* List item V padding & help text H padding */
```

---

### Behavior Notes

- **Search icon** (`iconSearch=true`) is always on the left — unlike other variants where `iconLeft` defaults to `false`. It can be hidden by setting `iconSearch=false`.
- **Clear `×` appears automatically** when `fillText=true` (except Disable) — there is no separate `clearText` prop.
- **Popover opens on Focus regardless of text** — `dropdown=true` shows the suggestions list as soon as `style="Focus On"`, making it suitable for showing recent searches or suggestions before the user types.
- **No Error/Warning/Success states** — search inputs handle invalid states through the suggestions list rather than inline field validation.
- **Hover always activates `border-black`** — both empty and filled hover states use the same dark border, unlike other variants where the filled/empty distinction affects the hover border.
- **No required asterisk** — the `requirement` prop does not exist on this component.
- **`label=false`** hides the floating mini-label when `fillText=true`, showing only the entered value.

---

### Figma Node Reference

| Variant | Node ID |
|---------|---------|
| Input Field — Search (full frame) | `956:39902` |
| Default / Out Focus (empty) | `956:39901` |
| Hover (empty) | `956:39903` |
| Focus On (empty) | `956:40204` |
| Disable (empty) | `956:39923` |
| Default / Out Focus (filled) | `956:40133` |
| Hover (filled) | `956:40154` |
| Focus On (filled) | `6561:19783` |
| Disable (filled) | `956:40180` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="input-field-textarea"></a>
## Input Field — Text Area Component — CHOTOT Design System v3.0

### Overview

The Text Area is the multi-line variant of the Input Field. It shares the same floating label pattern, status colour system, and help text behaviour as the single-line Input Field, but with key differences: it has a fixed taller height, no left/right icons, and a clear `×` button that appears inside the field whenever text is present. There is no `Success` state in this variant.

---

### Visual Preview

| Status | `fillText=false` | `fillText=true` |
|--------|-----------------|-----------------|
| Default | `border-thin` placeholder | `border-thin` floating label + value + `×` |
| Hover | `border-black` placeholder | `border-black` floating label + value + `×` |
| Focus On | `border-thin` (no placeholder) | `border-black` floating label + value + `×` |
| Warning | — (no placeholder shown) | `border-warning` orange floating label + value + `×` |
| Error | `border-error` red placeholder | `border-error` red floating label + value + `×` |
| Disable | `border-disabled` grey bg | `border-disabled` grey bg, muted text |

---

### Props

| Prop | Type / Values | Default |
|------|--------------|---------|
| `status` | `Default` \| `Hover` \| `Focus On` \| `Error` \| `Disable` \| `Warning` | `Default` |
| `fillText` | `true` \| `false` | `false` |
| `label` | `true` \| `false` | `true` |
| `requirement` | `true` \| `false` | `true` |
| `helpErrorText` | `true` \| `false` | `true` |
| `clearIcon` | `true` \| `false` | `true` |
| `inputLabel` | string | `"Label"` |
| `inputText` | string | `"Text"` |
| `inputHelpText` | string | `"This is help text."` |

> **Note:** There is no `iconLeft`, `iconRight`, `validationIcon`, or `Success` state — these exist only in the single-line Input Field variant.

---

### Anatomy

```
┌─────────────────────────────────────────────┐
│  Label *                               [×]  │  ← fillText=true: floating label + clear icon
│  Text                                       │  ← entered value (multi-line)
│                                             │
└─────────────────────────────────────────────┘
   This is help text.                          ← help text (optional)
```

**When `fillText=false`:**

```
┌─────────────────────────────────────────────┐
│  Label *                                    │  ← placeholder centred at top-left
│                                             │
│                                             │
└─────────────────────────────────────────────┘
   This is help text.
```

---

### Layout & Dimensions

| Property | Token | Value |
|----------|-------|-------|
| Total container height | — | `108px` (flex column) |
| Container width | — | `300px` |
| Outer gap (field ↔ help text) | `--spacing/gap-2x-small-4` | `4px` |
| Field border radius | `--radius/radius-card` | `12px` |
| Field border width | `--stroke/stroke-action` | `2px` |
| Field padding horizontal | `--padding/padding-medium-16` | `16px` |
| Field padding vertical | `--padding/padding-2x-small-4` | `4px` |
| Text-input inner padding V | `--padding/padding-min-2` | `2px` |
| Gap between label and value (fillText=true) | `--spacing/gap-min-2` | `2px` |
| Internal gap (fillText=true, has clear icon) | `--spacing/gap-x-small-8` | `8px` |

---

### Status — Border & Background

| Status | `fillText` | Background Token | Background | Border Token | Border |
|--------|-----------|-----------------|-----------|-------------|--------|
| Default | false | `--background/light/background-primary` | `#ffffff` | `--border/border-thin` | `#e8e8e8` |
| Default | true | `--background/light/background-primary` | `#ffffff` | `--border/border-thin` | `#e8e8e8` |
| Hover | false | `--background/light/background-primary` | `#ffffff` | `--border/border-black` | `#222222` |
| Hover | true | `--background/light/background-primary` | `#ffffff` | `--border/border-black` | `#222222` |
| Focus On | false | `--background/light/background-primary` | `#ffffff` | `--border/border-thin` | `#e8e8e8` |
| Focus On | true | `--background/light/background-primary` | `#ffffff` | `--border/border-black` | `#222222` |
| Warning | true | `--background/light/background-primary` | `#ffffff` | `--border/border-warning` | `#fb7328` |
| Error | false | `--background/light/background-primary` | `#ffffff` | `--border/border-error` | `#f0325e` |
| Error | true | `--background/light/background-primary` | `#ffffff` | `--border/border-error` | `#f0325e` |
| Disable | false / true | `--background/light/background-secondary` | `#f4f4f4` | `--border/border-disabled` | `#c0c0c0` |

---

### Internal Text

#### Mode A: Empty / Placeholder (`fillText=false`)

Placeholder label shown at top-left of field. Visible only in **Default**, **Hover**, and **Error** states (not Warning, Focus On empty, or Disable).

| Status | Placeholder color |
|--------|-----------------|
| Default / Hover / Error | `--text/text-secondary` `#595959` |
| Disable | `--text/text-secondary` `#595959` |

The required asterisk `*` is shown in `--text/text-error` `#f0325e` (except Disable, where it is unstyled/muted).

Typography: `body-section` — 14px Regular 400, line-height 20px.

#### Mode B: Has Value / Floating Label (`fillText=true`)

Two-line layout inside the field: mini floating label on top, entered value below.

##### Floating mini-label

| Status | Label color |
|--------|------------|
| Default / Hover / Focus On / Warning | `--text/text-primary` `#222222` |
| Error | `--text/text-error` `#f0325e` |
| Disable | `--text/text-secondary` `#595959` |

The required asterisk `*` inherits the label colour per status.

Typography: `label-annotation` — 10px Bold 700, line-height 16px.

##### Entered value text

| Status | Text color |
|--------|-----------|
| Default / Hover / Focus On / Warning / Error | `--text/text-primary` `#222222` |
| Disable | `--text/text-tertiary` `#8c8c8c` |

Typography: `body-section` — 14px Regular 400, line-height 20px.

---

### Clear Icon (`×`)

A 20×20px `Close-fill` icon is shown in the right area of the field, vertically centred, when `fillText=true` and `clearIcon=true`.

| Status + fillText | Clear icon visible |
|-------------------|--------------------|
| Default + true | Yes |
| Hover + true | Yes |
| Focus On + true | Yes |
| Warning + true | Yes |
| Error + true | Yes |
| Disable + true | **No** |

> There are no left/right icon props on the Text Area — the clear icon is the only trailing element.

---

### Help Text

Displayed below the field when `helpErrorText=true`. Horizontal padding: `--padding/padding-small-12` (12px).

| Status | Visibility condition | Help text color | Token |
|--------|---------------------|----------------|-------|
| Default | Always | `#595959` | `--text/text-secondary` |
| Hover | Always | `#595959` | `--text/text-secondary` |
| Disable | Always | `#595959` | `--text/text-secondary` |
| Focus On | `fillText=true` only | `#595959` | `--text/text-secondary` |
| Warning | `fillText=true` only | `#fb7328` | `--text/text-warning` |
| Error | Always | `#f0325e` | `--text/text-error` |

> Warning help text is **only visible when `fillText=true`**. It does not show on an empty Warning-state textarea.

Typography: `body-annotation` — 10px Regular 400, line-height 16px.

---

### Typography Summary

| Element | Style | Size | Weight | Line-height |
|---------|-------|------|--------|-------------|
| Placeholder label / entered value | `body-section` | 14px | 400 | 20px |
| Floating mini-label | `label-annotation` | 10px | 700 | 16px |
| Help / error / warning text | `body-annotation` | 10px | 400 | 16px |

Font family: **Reddit Sans** (all elements).

---

### Comparison with Single-line Input Field

| Feature | Input Field (single-line) | Text Area |
|---------|--------------------------|-----------|
| Height | 48px | ~100px (108px total with help text) |
| `Success` state | Yes | **No** |
| Left icon | Optional (`iconLeft`) | **No** |
| Right icon | Optional (`iconRight`) | **No** |
| Clear icon | Conditional (Error + fillText) | Any status with fillText |
| Validation icon | `validationIcon` prop | **No** |
| Help text prop name | `helpText` | `helpErrorText` |
| Warning empty state | Shows placeholder | **No placeholder shown** |
| Focus On empty border | `border-thin` | `border-thin` |

---

### Token Reference Summary

```
/* Field container */
--radius/radius-card:           12px
--stroke/stroke-action:         2px
--padding/padding-medium-16:    16px   /* H padding */
--padding/padding-2x-small-4:   4px    /* V padding */
--padding/padding-min-2:        2px    /* Inner text area V padding */
--spacing/gap-x-small-8:        8px    /* Internal gap (with clear icon) */
--spacing/gap-min-2:            2px    /* Label ↔ value gap */
--spacing/gap-2x-small-4:       4px    /* Field ↔ help text gap */

/* Backgrounds */
--background/light/background-primary:    #ffffff   /* All states except Disable */
--background/light/background-secondary:  #f4f4f4   /* Disable */

/* Borders */
--border/border-thin:      #e8e8e8   /* Default, Focus On (empty) */
--border/border-black:     #222222   /* Hover, Focus On (filled) */
--border/border-warning:   #fb7328   /* Warning */
--border/border-error:     #f0325e   /* Error */
--border/border-disabled:  #c0c0c0   /* Disable */

/* Text */
--text/text-primary:    #222222   /* Entered value, floating label (default/hover/focus/warning) */
--text/text-secondary:  #595959   /* Placeholder label, disable floating label, help text */
--text/text-tertiary:   #8c8c8c   /* Entered value (disable) */
--text/text-error:      #f0325e   /* Error label, required *, error help text */
--text/text-warning:    #fb7328   /* Warning help text */

/* Typography — floating mini-label */
--label/annotation/label-annotation-font-size:      10px
--label/annotation/label-annotation-font-weight:    700
--label/annotation/label-annotation-line-height:    16px
--label/annotation/label-annotation-letter-spacing: 0px

/* Typography — placeholder / entered value */
--body/section/body-section-font-size:      14px
--body/section/body-section-font-weight:    400
--body/section/body-section-line-height:    20px
--body/section/body-section-letter-spacing: 0px

/* Typography — help text */
--body/annotation/body-annotation-font-size:      10px
--body/annotation/body-annotation-font-weight:    400
--body/annotation/body-annotation-line-height:    16px
--body/annotation/body-annotation-letter-spacing: 0px

/* Help text padding */
--padding/padding-small-12: 12px
```

---

### Behavior Notes

- **Floating label** — same as single-line: centred 14px placeholder when empty, shrinks to 10px Bold and rises to the top once text is entered.
- **Clear icon always visible when filled** (except Disable) — unlike the single-line variant where it only appears on Error, the Text Area shows `×` for Default, Hover, Focus On, Warning, and Error when `fillText=true`.
- **Warning state empty** — no placeholder label is rendered. The Warning state is only meaningful when `fillText=true`.
- **No `Success` state** — this component has 6 statuses vs 7 in the single-line Input Field.
- **Multi-line growth** — the Figma frame is fixed at 108px total, but in implementation the textarea should be allowed to grow vertically with content.
- **Disable** state removes all interaction: grey background, muted border, tertiary entered text, no clear icon.

---

### Figma Node Reference

| Variant | Node ID |
|---------|---------|
| Input Field — Text Area (full frame) | `902:30203` |
| Default (empty) | `902:30194` |
| Hover (empty) | `903:30316` |
| Error (empty) | `903:31294` |
| Disable (empty) | `903:31281` |
| Default (filled) | `903:31287` |
| Hover (filled) | `903:31360` |
| Focus On (filled) | `903:30217` |
| Warning (filled) | `3499:14095` |
| Error (filled) | `903:30224` |
| Disable (filled) | `903:31567` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="navigation-desktop"></a>
## Navigation — Desktop Component — CHOTOT Design System v3.0

### Overview

The Desktop Navigation is a 64px-tall full-width top bar ("Appwrapper / Navigation / Top Navigation") that spans 1440px. It supports two layout types — `Uni/ Scroliing` (standard scrolled/inner-page nav) and `Homepage` (landing-page nav with centered tabs) — across four brand verticals. A `skeleton` prop renders a loading placeholder and a `muaBan` prop toggles the "Đăng bán" CTA visibility.

---

### Visual Preview

| Type | Description |
|------|-------------|
| `Uni/ Scroliing` | Three-zone bar: Logo zone left · Search feature centre · Function group right |
| `Homepage` | Two-zone bar: Logo+tagline left · Function group right · **Tab Group centred absolutely** |

Both types come in 4 brand verticals and support a `skeleton` loading state.

---

### Props

| Prop | Values | Default |
|------|--------|---------|
| `type` | `"Uni/ Scroliing"` \| `"Homepage"` | `"Uni/ Scroliing"` |
| `vertical` | `"Chợ Tốt"` \| `"Chợ Tốt Xe"` \| `"Việc Làm Tốt"` \| `"Nhà Tốt"` | `"Chợ Tốt"` |
| `skeleton` | `true` \| `false` | `false` |
| `muaBan` | `true` \| `false` | `true` |

---

### Anatomy

#### `Uni/ Scroliing` type

```
┌──────────────────────────────────────────────────────────────────────────────────────┐  64px
│  [≡] [Brand Logo]  │  [📍 City ▾]  [🔍 Search placeholder         🔍]  │  [🔔][💬][❤] [Quản lý tin] [Đăng bán] [Avatar ▾]  │
└──────────────────────────────────────────────────────────────────────────────────────┘
   ← Logo zone →       ←————————— Search feature (flex-1) ————————→   ←— Group function ——————————————————————————————→
```

#### `Homepage` type

```
┌──────────────────────────────────────────────────────────────────────────────────────┐  64px
│  [Brand Logo]  Người bán uy tín  │        [Sản phẩm · Xe cộ · Bất động sản · Việc làm]        │  [🔔][💬][❤] [Quản lý tin] [Đăng bán] [Avatar ▾]  │
└──────────────────────────────────────────────────────────────────────────────────────┘
   ← Logo + tagline (left) →                  ↑ Tab Group (absolute centre)                        ← Function group (right) ——→
```

---

### Container

| Property | Token | Value |
|----------|-------|-------|
| Width | — | `1440px` (full-width) |
| Height | — | `64px` |
| Background | `--background/light/background-primary` | `#ffffff` |
| Border bottom | `--border/border-divider` / `--stroke/stroke-divider` | `#f4f4f4`, `1px` |
| Padding horizontal | `--padding/padding-medium-16` | `16px` |
| Internal gap | `--spacing/gap-x-small-8` | `8px` |

---

### Zone 1 — Logo (`Uni/ Scroliing`)

Contains a hamburger menu icon and the brand logo image asset.

| Element | Size | Notes |
|---------|------|-------|
| Menu (hamburger) icon | 40×40px | Icon button; `icon-primary` #222222 |
| Brand logo SVG | varies by vertical | Inline SVG or image asset; no token colours |

#### Zone 1 — Logo + Tagline (`Homepage`)

| Element | Detail |
|---------|--------|
| Brand logo | Same SVG asset as above |
| Seller tagline | `"Người bán uy tín"` — `body-section` 14px Regular 400, `--text/text-secondary` #595959 |

---

### Zone 2 — Search Feature (`Uni/ Scroliing` only)

A `flex-1` row containing a **Location Pill** and a **Search Bar**.

#### Location Pill

| Property | Token | Value |
|----------|-------|-------|
| Background | `--button/tonal/button-secondary` | `#f4f4f4` |
| Border | `--border/border-brand` | Brand colour (see table below) |
| Border width | `--stroke/stroke-action` | `2px` |
| Border radius | `99px` (pill) | — |
| Padding horizontal | `--padding/padding-small-12` | `12px` |
| Height | — | `40px` |
| Gap | `--spacing/gap-2x-small-4` | `4px` |

Contents: location icon (20×20px, `icon-brand`) + city name text + `chevron-down` icon (16×16px).

| Typography | Token | Value |
|-----------|-------|-------|
| City name | `header-caption` | 14px SemiBold 600, line-height 20px |
| Color | `--text/text-primary` | `#222222` |

#### Brand border colours for Location Pill

| Vertical | Border color | Token |
|----------|-------------|-------|
| Chợ Tốt | `#ffd400` | `--border/border-brand` (gds) |
| Chợ Tốt Xe | `#ffd400` | `--border/border-brand` (veh) |
| Nhà Tốt | `#fa6819` | `--border/border-brand` (pty) |
| Việc Làm Tốt | `#306bd9` | `--border/border-brand` (job) |

#### Search Bar

| Property | Token | Value |
|----------|-------|-------|
| Background | `--background/light/background-secondary` | `#f4f4f4` |
| Border radius | `99px` (pill) | — |
| Height | — | `40px` |
| Padding horizontal | `--padding/padding-small-12` | `12px` |
| Flex | `flex-1` | Fills remaining space |

Contents (left → right):

| Element | Size | Style |
|---------|------|-------|
| Search icon (left) | 20×20px | `icon-tertiary` #8c8c8c |
| Placeholder text | flex-1 | `body-section` 14px Regular, `--text/text-tertiary` #8c8c8c |
| Submit button (circle) | 32×32px | Brand-colour fill (see CTA table); contains 20×20px white search icon |

---

### Zone 3 — Group Function (both types)

Right-aligned group. Elements left → right:

| Element | Size | Notes |
|---------|------|-------|
| Icon buttons (×3) | 24×24px icon in 40×40px hit area | Notification 🔔, Chat 💬, Wishlist ❤; `icon-primary` #222222; each may carry a **badge** |
| "Quản lý tin" button | — | `button-secondary` style; white bg + `border-thin` #e8e8e8; `text-primary` #222222; `label-section` 14px Bold |
| CTA button (`muaBan=true`) | — | Brand-coloured primary button (see CTA table); `label-section` 14px Bold |
| Account avatar pill | 32px avatar + `chevron-down-outline` 24px | White bg, `border-thin` #e8e8e8 1px, pill shape |

#### CTA Button per Vertical

| Vertical | Label | Background | Text color | Token |
|----------|-------|-----------|-----------|-------|
| Chợ Tốt | "Đăng bán" | `#ffd400` | `#222222` | `--background/solid/background-brand` |
| Chợ Tốt Xe | "Bán xe" | `#ffd400` | `#222222` | `--background/solid/background-brand` |
| Nhà Tốt | "Đăng tin" | `#fa6819` | `#ffffff` | `--background/solid/background-brand` (pty) |
| Việc Làm Tốt | "Đăng tuyển" | `#306bd9` | `#ffffff` | `--background/solid/background-brand` (job) |

> When `muaBan=false`, the CTA button is hidden entirely.

#### "Quản lý tin" button — `Homepage` variant

On the `Homepage` type, "Quản lý tin" renders with a white/blank background (no border), using `icon-blank` / `text-blank` — matching the dark navbar background colour used in some brand headers.

---

### Badge (Notification Indicator)

Appears on icon buttons when there is an unread count.

| Property | Token | Value |
|----------|-------|-------|
| Background | `--background/solid/background-error` | `#f0325e` |
| Border | `--border/border-blank` | `#ffffff`, `1px` |
| Text color | `--text/text-blank` | `#ffffff` |
| Typography | `label-annotation` | 10px Bold 700, line-height 16px |
| Min width | — | `16px` (pill, expands for 2+ digits) |
| Border radius | `99px` (pill) | — |
| Position | Absolute | Top-right of icon button |

---

### Account Avatar Pill

| Property | Token | Value |
|----------|-------|-------|
| Background | `--background/light/background-primary` | `#ffffff` |
| Border | `--border/border-thin` | `#e8e8e8`, `1px` |
| Border radius | `99px` (pill) | — |
| Height | — | `40px` |
| Gap | `--spacing/gap-2x-small-4` | `4px` |
| Avatar size | — | `32×32px` (circular, see Avatar component) |
| Chevron icon | — | `chevron-down-outline` 24×24px, `icon-primary` #222222 |

---

### Tab Group (Homepage only)

Centred absolutely within the nav bar. Contains 4 tabs corresponding to the four marketplaces.

| Tab | Label |
|-----|-------|
| 1 | Sản phẩm |
| 2 | Xe cộ |
| 3 | Bất động sản |
| 4 | Việc làm |

#### Tab Typography

| State | Style | Weight | Token |
|-------|-------|--------|-------|
| Active | `label-section` | 14px Bold 700 | `--text/text-primary` (or white on coloured bg) |
| Inactive | `body-section` | 14px Regular 400 at **40% opacity** | Same colour at reduced opacity |

#### Tab text colour by background

| Background | Tab text color |
|-----------|----------------|
| White (`#ffffff`) | `--text/text-primary` #222222 |
| Coloured header bg | `--text/text-blank` #ffffff |

---

### Skeleton State (`skeleton=true`)

Replaces logo and search feature zones with animated gradient placeholder shapes. Group function is also replaced with grey pill placeholders.

| Element | Appearance |
|---------|-----------|
| Logo placeholder | Rounded rectangle, `background-secondary` #f4f4f4 → white gradient |
| Search bar placeholder | Full-width pill, same gradient |
| Icon button placeholders | Circle shapes, same gradient |
| Button placeholders | Pill shapes, same gradient |

No text or interactive elements are rendered in skeleton state.

---

### Behavior Notes

- **`Uni/ Scroliing`** is used on all inner pages and after the user scrolls past the homepage hero — it always shows the search feature.
- **`Homepage`** is the landing-page variant — the search feature is hidden and replaced by the centred Tab Group for marketplace navigation.
- **Tab Group position is absolute** — it does not participate in the flex layout of the left/right zones, allowing it to be truly centred regardless of the size of the left or right content.
- **`muaBan=false`** hides the CTA button; use this when the user is already in a post/listing flow where re-promoting "Đăng bán" would be redundant.
- **Badge** on icon buttons should be conditionally rendered based on unread notification/message counts from application state.
- **Account pill** should link to the authenticated user's profile/account page; when unauthenticated, replace with a "Đăng nhập" (Login) text link or button.
- **Brand vertical** drives three visual elements simultaneously: Location Pill border colour, Search Bar submit button colour, and CTA button colour/label.

---

### Token Reference Summary

```
/* Container */
--background/light/background-primary:  #ffffff   /* Nav background */
--border/border-divider:                #f4f4f4   /* Bottom border */
--stroke/stroke-divider:                1px
--padding/padding-medium-16:            16px      /* H padding */
--spacing/gap-x-small-8:                8px       /* Internal gap */

/* Location Pill */
--button/tonal/button-secondary:        #f4f4f4   /* Pill background */
--border/border-brand:                  brand colour per vertical
--stroke/stroke-action:                 2px
--padding/padding-small-12:             12px

/* Search Bar */
--background/light/background-secondary: #f4f4f4

/* Text */
--text/text-primary:    #222222
--text/text-secondary:  #595959   /* Tagline */
--text/text-tertiary:   #8c8c8c   /* Search placeholder, search icon */
--text/text-blank:      #ffffff   /* White labels on dark/coloured backgrounds */

/* Badge */
--background/solid/background-error:  #f0325e
--border/border-blank:                #ffffff
--text/text-blank:                    #ffffff

/* CTA — per vertical */
--background/solid/background-brand (gds/veh): #ffd400
--background/solid/background-brand (pty):     #fa6819
--background/solid/background-brand (job):     #306bd9

/* Account pill */
--border/border-thin: #e8e8e8

/* Typography */
--header/caption/header-caption-font-size:    14px    /* City name, currency */
--header/caption/header-caption-font-weight:  600
--header/caption/header-caption-line-height:  20px

--label/section/label-section-font-size:      14px    /* Active tab, CTA, "Quản lý tin" */
--label/section/label-section-font-weight:    700
--label/section/label-section-line-height:    20px

--body/section/body-section-font-size:        14px    /* Inactive tab, placeholder, tagline */
--body/section/body-section-font-weight:      400
--body/section/body-section-line-height:      20px

--label/annotation/label-annotation-font-size:    10px   /* Badge */
--label/annotation/label-annotation-font-weight:  700
--label/annotation/label-annotation-line-height:  16px
```

---

### Figma Node Reference

| Variant | Node ID |
|---------|---------|
| Navigation — Desktop (full frame) | `578:6484` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`

---

<a id="radio"></a>
## Radio Component — CHOTOT Design System v3.0

### Overview

The Radio button is a 24×24px circular selection control (20×20px circle + 2px padding hit area). It has two modes — unselected and selected — across four interaction states. The visual language mirrors the Checkbox component but uses a circular shape and has no bulk/indeterminate variant. All circle visuals are rendered as SVG image assets.

---

### Visual Preview

| State | Unselected (`unselectSelect=false`) | Selected (`unselectSelect=true`) |
|-------|-------------------------------------|----------------------------------|
| Default | Empty circle, light grey border | Yellow fill + checkmark |
| Hover | Empty circle, dark/black border | Lighter yellow fill + checkmark |
| Pressed | Yellow ring (about-to-select preview) | Deeper yellow fill + checkmark |
| Disabled | Solid grey circle, no border | Grey fill + muted checkmark |

---

### Props

| Prop | Values | Default |
|------|--------|---------|
| `state` | `"Default"` \| `"Hover"` \| `"Pressed"` \| `"Disabled"` | `"Default"` |
| `unselectSelect` | `true` \| `false` | `false` |

#### Mode matrix

| `unselectSelect` | Mode |
|-----------------|------|
| `false` | Unselected radio |
| `true` | Selected radio |

---

### Anatomy

```
┌─────────────────────┐  ← 24×24px outer container (hit area)
│  ┌───────────────┐  │  ← 2px padding on all sides
│  │  20×20px ○    │  │  ← circular SVG asset
│  │    [dot/✓]    │  │  ← inner icon (selected only)
│  └───────────────┘  │
└─────────────────────┘
```

- **Outer container:** 24×24px, `padding: 2px` (`--padding/padding-min-2`) on all sides
- **Inner circle:** 20×20px SVG image asset, positioned `items-start`
- **Inner icon:** checkmark/dot SVG overlaid on the circle when `unselectSelect=true`; centered within the 24×24px container

---

### Layout & Dimensions

| Property | Token | Value |
|----------|-------|-------|
| Outer container (hit area) | — | 24×24px |
| Container padding | `--padding/padding-min-2` | `2px` (all sides) |
| Inner circle | — | 20×20px |
| Inner icon position | — | `inset: 33.33% 29.17% 33.33% 33.33%` (centred within 24px container) |

---

### States — Unselected (`unselectSelect=false`)

| State | Visual | Interactivity |
|-------|--------|---------------|
| Default | Empty circle — light grey border, white fill | `<div>` — static |
| Hover | Empty circle — dark/black border, white fill | `<button>` — interactive |
| Pressed | Empty circle — yellow border + yellow fill (preview of selection) | `<button>` — interactive |
| Disabled | Solid flat grey circle, no border | `<div>` — not interactive |

#### Token reference (unselected)

| State | Fill colour | Border colour | Token |
|-------|------------|--------------|-------|
| Default | `#ffffff` | `#dddddd` | `--background/light/background-primary` + `--border/border-regular` |
| Hover | `#e8e8e8` | `#222222` | `--background/light/background-tertiary` + `--border/border-black` |
| Pressed | `#ffd400` | `#ffd400` | `--interaction/light/interaction-brand-light-pressed` + `--border/border-brand` |
| Disabled | `#c0c0c0` (solid) | — | `--icon/icon-disabled` |

---

### States — Selected (`unselectSelect=true`)

| State | Visual | Interactivity |
|-------|--------|---------------|
| Default | Yellow filled circle + dark checkmark | `<div>` — static |
| Hover | Lighter yellow circle + dark checkmark | `<button>` — interactive |
| Pressed | Deeper yellow circle + dark checkmark | `<button>` — interactive |
| Disabled | Grey filled circle + muted checkmark | `<div>` — not interactive |

#### Token reference (selected)

| State | Fill colour | Checkmark colour | Token |
|-------|------------|-----------------|-------|
| Default | `#ffd400` | `#222222` | `--background/solid/background-brand` + `--icon/icon-on-background` |
| Hover | `#ffe884` | `#222222` | `--interaction/solid/interaction-brand-hover` + `--icon/icon-on-background` |
| Pressed | `#ffba00` | `#222222` | `--interaction/solid/interaction-brand-pressed` + `--icon/icon-on-background` |
| Disabled | `#c0c0c0` | `#ffffff` | `--icon/icon-disabled` + `--icon/icon-blank` |

---

### Comparison with Checkbox

| Feature | Checkbox | Radio |
|---------|----------|-------|
| Shape | Square (4px radius) | **Circle** |
| Inner icon area | 20×20px box (inset 2px) | 20×20px circle |
| Check icon | 16×16px centred | Dot/checkmark centred |
| Bulk / Indeterminate | Yes (`bulkSelection` prop) | **No** |
| State prop name | `state` | `state` |
| Selection prop | `unselectSelect` | `unselectSelect` |
| Container size | 24×24px | 24×24px |
| Padding | 2px | 2px |
| Pressed (unselected) | Yellow fill preview | **Same** |
| Disabled style | Solid grey | **Same** |

---

### Token Reference Summary

```
/* Container */
--padding/padding-min-2: 2px   /* Hit area padding */

/* Unselected */
--background/light/background-primary:              #ffffff   /* Default fill */
--background/light/background-tertiary:             #e8e8e8   /* Hover fill */
--interaction/light/interaction-brand-light-pressed:#ffd400   /* Pressed fill */
--icon/icon-disabled:                               #c0c0c0   /* Disabled fill */

--border/border-regular:  #dddddd   /* Default border */
--border/border-black:    #222222   /* Hover border */
--border/border-brand:    #ffd400   /* Pressed border */

/* Selected */
--background/solid/background-brand:           #ffd400   /* Default fill */
--interaction/solid/interaction-brand-hover:   #ffe884   /* Hover fill */
--interaction/solid/interaction-brand-pressed: #ffba00   /* Pressed fill */
--icon/icon-disabled:                          #c0c0c0   /* Disabled fill */

--icon/icon-on-background: #222222   /* Checkmark on yellow */
--icon/icon-blank:         #ffffff   /* Checkmark on disabled grey */
```

---

### Behavior Notes

- **Default and Disabled** states render as `<div>` (non-interactive). **Hover and Pressed** states render as `<button>` with `cursor-pointer`.
- **Pressed (unselected)** previews the selected state by filling the circle with brand yellow `#ffd400` before the click registers — identical to the Checkbox pressed behaviour.
- **Radio buttons should always be used in groups** — only one option in a group can be selected at a time. This mutual-exclusion logic must be implemented at the form/group level; the component itself only reflects a single item's state.
- **No intermediate/indeterminate state** — unlike Checkbox, Radio has no bulk or partial-selection variant.
- **Disabled** removes interactivity entirely; apply `pointer-events: none` and `cursor: not-allowed` at the group/wrapper level as needed.

---

### Figma Node Reference

| Variant | Node ID |
|---------|---------|
| Radio (full frame) | `569:13817` |
| Default — Unselected | `569:13816` |
| Hover — Unselected | `615:2086` |
| Pressed — Unselected | `686:4912` |
| Disabled — Unselected | `569:13815` |
| Default — Selected | `569:13814` |
| Hover — Selected | `686:4908` |
| Pressed — Selected | `631:2155` |
| Disabled — Selected | `995:19226` |

File key: `DfQM6G9p8PSNEoOzNGRjWD`
