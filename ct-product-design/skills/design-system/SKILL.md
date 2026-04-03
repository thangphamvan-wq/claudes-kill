---
name: design-system
description: >
  Complete Chợ Tốt Design System reference — tokens, components, and icons.
  Use when the user asks about "design tokens", "color tokens", "brand colors",
  "what color is PTY", "typography scale", "font weights", "design guidelines",
  "DS reference", "token table", "vertical colors", "interaction states",
  "button specs", "input field variants", "component specs", "announcer component",
  "drawer specs", "snackbar usage", "which icon for X", "icon name", "icon mapping",
  "icon variants", "PTY icons", "category icons", "icon fill vs outline",
  or needs any design system information for Figma or implementation work.
metadata:
  version: "0.2.0"
---

# Design System — Chợ Tốt DS v3

Single reference for all design system lookups: tokens, components, and icons. Source: Figma DS v3.0 file `DfQM6G9p8PSNEoOzNGRjWD`.

## References (load on demand)

| File | When to load |
|------|-------------|
| `references/chotot-design-system-full.md` | **Complete DS reference** — all tokens, components, icons in one file. Use this as primary source. |
| `references/color-tokens.md` | Quick token lookup (subset of full reference) |
| `references/component-specs.md` | Quick component specs (subset of full reference) |
| `references/icon-map.md` | Quick icon lookup (subset of full reference) |
| `references/logos/` | Official vertical logos (PNG, RGBA, transparent) |

### Logo Assets

| File | Vertical | Size |
|------|----------|------|
| `references/logos/gds-chotot.png` | GDS — Chợ Tốt | 660×240 |
| `references/logos/veh-chototxe.png` | VEH — Chợ Tốt Xe | 859×229 |
| `references/logos/pty-nhatot.png` | PTY — Nhà Tốt | 876×198 |
| `references/logos/job-vieclamtot.png` | JOB — Việc Làm Tốt | 648×198 |

## Verticals

| Code | Name | Brand Primary | Palette |
|------|------|--------------|---------|
| GDS | Goods (default) | `#FFD400` | Chotot (Yellow) |
| PTY | Property | `#FA6819` | Nhatot (Orange) |
| JOB | Jobs | `#306BD9` | Vieclamtot (Blue) |
| VEH | Vehicle | `#FFD400` | Chototxe (Yellow) |

## Brand Color Matrix

```
             GDS          PTY          JOB          VEH
primary      #FFD400      #FA6819      #306BD9      #FFD400
text-brand   #CC8F00      #FA6819      #306BD9      #CC8F00
icon-brand   #FFBA00      #FA6819      #306BD9      #FFBA00
on-bg text   #222222      #FFFFFF      #FFFFFF      #222222
on-bg icon   #222222      #FFFFFF      #FFFFFF      #222222
hover        #FFE884      #FB7328      #548AF0      #FFE884
pressed      #FFC800      #D14200      #1952BA      #FFC800
light-bg     #FFF8D6      #FFF1E3      #F2F6FC      #FFF8D6
```

## Typography

**Font:** Reddit Sans | **Weight groups:** Body (400), Tagline (500), Header (600), Display (700), Label (700)

| Style | Size | Weight | Line-height |
|-------|------|--------|-------------|
| Body / Annotation | 10 | 400 | 16 |
| Body / Caption | 12 | 400 | 18 |
| Body / Section | 14 | 400 | 20 |
| Body / Page | 16 | 400 | 24 |
| Display / Section | 24 | 700 | 32 |
| Display / Page | 32 | 700 | 40 |
| Header / Caption | 14 | 600 | 20 |
| Header / Section | 16 | 600 | 24 |
| Header / Page | 20 | 600 | 28 |
| Label / Annotation | 10 | 700 | 16 |
| Label / Caption | 12 | 700 | 18 |
| Label / Section | 14 | 700 | 20 |
| Label / Page | 16 | 700 | 24 |
| Tagline / Footext | 10 | 500 | 16 |
| Tagline / Annotation | 12 | 500 | 18 |
| Tagline / Caption | 14 | 500 | 20 |
| Tagline / Section | 16 | 500 | 20 |

**Text link:** color `#306BD9` (all verticals)

## Components (22)

| # | Component | Key Variants |
|---|-----------|-------------|
| 1 | Announcer | List item — prefix, icon, text content, price info, discount badge, input stepper |
| 2 | Button | Primary, secondary, tonal, neutral, disabled states |
| 3 | Chip | Filter chips with sample app |
| 4 | Checkbox | Checked / unchecked states |
| 5 | Radio | Selected / unselected states |
| 6 | Toggle | On / off switch |
| 7 | SnackBar | Toast / notification bar |
| 8 | Slider | Range slider |
| 9 | Tab | Tab navigation |
| 10 | Drawer | Bottom / side drawer |
| 11 | Tooltips | Tooltip popover |
| 12 | Input Field | 13 variants: Input, Input with Placeholder, Currency, Dropdown, MultiSelectDropdown, Search-input, Text-area, Text-area with Placeholder, Input-Range, Input-group, Input-chat, Unit, Currency v2 |
| 13 | Date Picker | Calendar date selection |
| 14 | Pagination | Page navigation |
| 15 | Icon Button | Standalone icon action button (no text label) |
| 16 | Bottom Button | Fixed-position sticky footer CTA |
| 17 | Top Navigation / Header | App header bar for inner pages |
| 18 | Top Navigation / Main Screen | App header bar for home screen |
| 19 | Bottom Navigation | App bottom tab bar |
| 20 | Search Bar | Standalone search input component |
| 21 | AI Pattern | AI-powered interaction patterns |
| 22 | Chat Field | Dedicated chat message input for buyer-seller messaging |

Load `references/component-specs.md` for detailed specs on any component.

## Icon System (137 general + 21 PTY)

**Naming:** `{IconName}-{style}` — styles: `fill`, `outline`, `duotone`, `circle`, `active-fill`
**Size:** All 24×24 px | **Default:** `outline` for inactive, `fill` for active/selected
**PTY icons:** prefixed `pty-` (e.g. `pty-rooms-fill`)

### Icons with Non-Standard Naming (common mapping errors)

| Figma Label | Actual Component | Issue |
|---|---|---|
| Minor | `minus-fill/outline` | Name mismatch |
| arrowrefresh | `arrowswitch-fill/outline` | Name mismatch |
| Camera number | `camera-fill/camera-outine` | Typo: missing "l" |
| Smartphone | `Smartphone-fill/stroke` | Uses `stroke` not `outline` |
| Sort | `Sort-Ascending/Default/Descending` | No fill/outline |
| Shopping cart | `shoppingcart-fill/outline` | Lowercased, no space |
| Current location | `CurrentLocation-fill/outline` | Space removed |
| Ticket percent | `Ticket-percent-fill/outline` | Hyphenated |
| Volume | `Volume-mute-fill/outline` | Only mute variant |

Load `references/icon-map.md` for the complete 137+ icon mapping table.

## Button Token Bindings (from Figma)

Primary button uses these exact Figma variable bindings:

| Element | Token | GDS/VEH | PTY/JOB |
|---------|-------|---------|---------|
| Background | `Button/Solid/button-primary` | `#FFD400` | `#FA6819` / `#306BD9` |
| Text | `Text/text-on-background` | `#222222` | `#FFFFFF` |
| Icon | `Icon/icon-on-background` | `#222222` | `#FFFFFF` |

**Critical:** Icons inside primary buttons MUST use `icon-on-background` (not `icon-primary`). On PTY/JOB, button icons must be white to match the text.

## Critical Corrections (v3)

| Issue | Wrong | Correct |
|-------|-------|---------|
| PTY brand color | `#FF8800` | `#FA6819` |
| font-weight-medium | 700 | **500** |
| Display weight | semi-bold (600) | **bold (700)** |
| Header weight | bold (700) | **semi-bold (600)** |
| text-brand GDS | `#FFD400` | `#CC8F00` |
| icon-brand GDS | `#FFD400` | `#FFBA00` |
| background-appwrapper | varies | `#FFD400` ALL verticals |
| text-on-background GDS/VEH | white | `#222222` (dark) |
| Button icon on PTY/JOB | `icon-primary` (#222) | **`icon-on-background`** (#FFF) |

## Figma Source Nodes

| Content | Node |
|---------|------|
| Color tokens | `12087:31655` |
| Typography | `11720:110489` |
| Components | `12310:166284` |
| Icons | `35:8818` |
| Templates | `16284:6027` |

## How to Respond

1. Identify what the user needs: token lookup, component spec, or icon mapping.
2. Load the relevant reference file(s) from the table above.
3. If Figma MCP is available, pull live screenshots using the node IDs.
4. Present information with: DS token names (not raw hex), per-vertical values for brand-dependent tokens, and any known gotchas.
