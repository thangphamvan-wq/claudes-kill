# Chợ Tốt Design System — Guidelines v5 (Final)
> For **Figma Make** — High-fidelity prototyping context
> Source: Figma DS file `DfQM6G9p8PSNEoOzNGRjWD` (v3.0-CHOTOT-Design-System)
> Generated: 2026-03-24

---

## 1. Project Overview

| Key | Value |
|---|---|
| Figma DS file | `https://www.figma.com/design/DfQM6G9p8PSNEoOzNGRjWD/v3.0-CHOTOT-Design-System` |
| Tech stack | React + Linaria v6 + TypeScript |
| Verticals | GDS (Goods/default), VEH (Vehicle), PTY (Property), JOB (Jobs) |
| Variable Modes | Theme "1.1. Theme" with 4 modes: GDS, PTY, JOB, VEH |
| Font family | Reddit Sans |

---

## 2. Vertical Brand Summary

| Property | GDS | PTY | JOB | VEH |
|---|---|---|---|---|
| Brand palette | Chotot (Yellow) | Nhatot (Orange) | Vieclamtot (Blue) | Chototxe (Yellow) |
| Brand primary | `#FFD400` | `#FA6819` | `#306BD9` | `#FFD400` |
| text-brand | `#CC8F00` | `#FA6819` | `#306BD9` | `#CC8F00` |
| icon-brand | `#FFBA00` | `#FA6819` | `#306BD9` | `#FFBA00` |
| text-on-background | `#222222` (dark) | `#FFFFFF` (white) | `#FFFFFF` (white) | `#222222` (dark) |
| icon-on-background | `#222222` (dark) | `#FFFFFF` (white) | `#FFFFFF` (white) | `#222222` (dark) |
| hover brand | `#FFE884` | `#FB7328` | `#548AF0` | `#FFE884` |
| pressed brand | `#FFC800` | `#D14200` | `#1952BA` | `#FFC800` |
| brand-light bg | `#FFF8D6` | `#FFF1E3` | `#F2F6FC` | `#FFF8D6` |

---

## 3. Color Tokens

All tokens from Figma node `12087:31655`. Columns show resolved hex per vertical.

### 3.1 Background / Light

| Token | GDS | PTY | JOB | VEH |
|---|---|---|---|---|
| background-brand-light | `#FFF8D6` | `#FFF1E3` | `#F2F6FC` | `#FFF8D6` |
| background-primary | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` |
| background-app | `#F7F7F7` | `#F7F7F7` | `#F7F7F7` | `#F7F7F7` |
| background-secondary | `#F4F4F4` | `#F4F4F4` | `#F4F4F4` | `#F4F4F4` |
| background-tertiary | `#E8E8E8` | `#E8E8E8` | `#E8E8E8` | `#E8E8E8` |
| background-disable | `#C0C0C0` | `#C0C0C0` | `#C0C0C0` | `#C0C0C0` |
| background-error-light | `#FEEBEF` | `#FEEBEF` | `#FEEBEF` | `#FEEBEF` |
| background-info-light | `#F2F6FC` | `#F2F6FC` | `#F2F6FC` | `#F2F6FC` |
| background-success-light | `#ECF9F1` | `#ECF9F1` | `#ECF9F1` | `#ECF9F1` |
| background-warning-light | `#FFF4EC` | `#FFF4EC` | `#FFF4EC` | `#FFF4EC` |

### 3.2 Background / Solid

| Token | GDS | PTY | JOB | VEH |
|---|---|---|---|---|
| background-brand | `#FFD400` | `#FA6819` | `#306BD9` | `#FFD400` |
| background-appwrapper | `#FFD400` | `#FFD400` | `#FFD400` | `#FFD400` |
| background-chotot | `#FFD400` | `#FFD400` | `#FFD400` | `#FFD400` |
| background-info | `#306BD9` | `#306BD9` | `#306BD9` | `#306BD9` |
| background-error | `#F0325E` | `#F0325E` | `#F0325E` | `#F0325E` |
| background-success | `#12A154` | `#12A154` | `#12A154` | `#12A154` |
| background-warning | `#FB7328` | `#FB7328` | `#FB7328` | `#FB7328` |
| background-inverted | `#222222` | `#222222` | `#222222` | `#222222` |
| background-overlay | `#22222280` | `#22222280` | `#22222280` | `#22222280` |
| background-overlay-inverted | `#FFFFFF1A` | `#FFFFFF1A` | `#FFFFFF1A` | `#FFFFFF1A` |

### 3.3 Border

| Token | GDS | PTY | JOB | VEH |
|---|---|---|---|---|
| border-divider | `#F4F4F4` | `#F4F4F4` | `#F4F4F4` | `#F4F4F4` |
| border-thin | `#E8E8E8` | `#E8E8E8` | `#E8E8E8` | `#E8E8E8` |
| border-overlay | `#FFFFFF80` | `#FFFFFF80` | `#FFFFFF80` | `#FFFFFF80` |
| border-regular | `#DDDDDD` | `#DDDDDD` | `#DDDDDD` | `#DDDDDD` |
| border-bold | `#8C8C8C` | `#8C8C8C` | `#8C8C8C` | `#8C8C8C` |
| border-active | `#FFD400` | `#FA6819` | `#306BD9` | `#FFD400` |
| border-blank | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` |
| border-brand | `#FFD400` | `#FA6819` | `#306BD9` | `#FFD400` |
| border-info | `#306BD9` | `#306BD9` | `#306BD9` | `#306BD9` |
| border-success | `#12A154` | `#12A154` | `#12A154` | `#12A154` |
| border-error | `#F0325E` | `#F0325E` | `#F0325E` | `#F0325E` |
| border-warning | `#FB7328` | `#FB7328` | `#FB7328` | `#FB7328` |
| border-disabled | `#C0C0C0` | `#C0C0C0` | `#C0C0C0` | `#C0C0C0` |
| border-black | `#222222` | `#222222` | `#222222` | `#222222` |

### 3.4 Button / Solid

| Token | GDS | PTY | JOB | VEH |
|---|---|---|---|---|
| button-primary | `#FFD400` | `#FA6819` | `#306BD9` | `#FFD400` |
| button-info | `#306BD9` | `#306BD9` | `#306BD9` | `#306BD9` |
| button-success | `#12A154` | `#12A154` | `#12A154` | `#12A154` |
| button-error | `#F0325E` | `#F0325E` | `#F0325E` | `#F0325E` |
| button-chotot | `#FFD400` | `#FFD400` | `#FFD400` | `#FFD400` |
| button-blank | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` |
| button-disabled | `#C0C0C0` | `#C0C0C0` | `#C0C0C0` | `#C0C0C0` |
| button-appwrapper | `#FFD400` | `#FA6819` | `#306BD9` | `#FFD400` |
| button-neutral | `#222222` | `#222222` | `#222222` | `#222222` |

### 3.5 Button / Tonal

| Token | GDS | PTY | JOB | VEH |
|---|---|---|---|---|
| button-secondary | `#FFF8D6` | `#FFF1E3` | `#F2F6FC` | `#FFF8D6` |
| button-tonal-success | `#ECF9F1` | `#ECF9F1` | `#ECF9F1` | `#ECF9F1` |
| button-tonal-error | `#FEEBEF` | `#FEEBEF` | `#FEEBEF` | `#FEEBEF` |
| button-tonal-info | `#F2F6FC` | `#F2F6FC` | `#F2F6FC` | `#F2F6FC` |
| button-tonal-neutral | `#F4F4F4` | `#F4F4F4` | `#F4F4F4` | `#F4F4F4` |

### 3.6 Icon

| Token | GDS | PTY | JOB | VEH |
|---|---|---|---|---|
| icon-brand | `#FFBA00` | `#FA6819` | `#306BD9` | `#FFBA00` |
| icon-chotot | `#FFBA00` | `#FFBA00` | `#FFBA00` | `#FFBA00` |
| icon-chotot-bold | `#CC8F00` | `#CC8F00` | `#CC8F00` | `#CC8F00` |
| icon-on-background | `#222222` | `#FFFFFF` | `#FFFFFF` | `#222222` |
| icon-primary | `#222222` | `#222222` | `#222222` | `#222222` |
| icon-secondary | `#595959` | `#595959` | `#595959` | `#595959` |
| icon-tertiary | `#8C8C8C` | `#8C8C8C` | `#8C8C8C` | `#8C8C8C` |
| icon-blank | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` |
| icon-info | `#306BD9` | `#306BD9` | `#306BD9` | `#306BD9` |
| icon-success | `#12A154` | `#12A154` | `#12A154` | `#12A154` |
| icon-error | `#F0325E` | `#F0325E` | `#F0325E` | `#F0325E` |
| icon-warning | `#FB7328` | `#FB7328` | `#FB7328` | `#FB7328` |
| icon-disabled | `#C0C0C0` | `#C0C0C0` | `#C0C0C0` | `#C0C0C0` |

### 3.7 Interaction / Light

| Token | GDS | PTY | JOB | VEH |
|---|---|---|---|---|
| interaction-primary-hover | `#F4F4F4` | `#F4F4F4` | `#F4F4F4` | `#F4F4F4` |
| interaction-brand-light-hover | `#FFF8D6` | `#FFE5CF` | `#E4ECFB` | `#FFF8D6` |
| interaction-brand-light-pressed | `#FFE884` | `#FFCFAB` | `#CADBF7` | `#FFE884` |
| interaction-error-light-hover | `#FCD6DF` | `#FCD6DF` | `#FCD6DF` | `#FCD6DF` |
| interaction-error-light-pressed | `#FBC2CF` | `#FBC2CF` | `#FBC2CF` | `#FBC2CF` |
| interaction-info-light-hover | `#E4ECFB` | `#E4ECFB` | `#E4ECFB` | `#E4ECFB` |
| interaction-info-light-pressed | `#CADBF7` | `#CADBF7` | `#CADBF7` | `#CADBF7` |
| interaction-success-light-hover | `#D9F2E4` | `#D9F2E4` | `#D9F2E4` | `#D9F2E4` |
| interaction-success-light-pressed | `#ABE7C5` | `#ABE7C5` | `#ABE7C5` | `#ABE7C5` |
| interaction-warning-light-hover | `#FFE4D5` | `#FFE4D5` | `#FFE4D5` | `#FFE4D5` |
| interaction-warning-light-pressed | `#FFCEB4` | `#FFCEB4` | `#FFCEB4` | `#FFCEB4` |
| interaction-neutral-light-hover | `#E8E8E8` | `#E8E8E8` | `#E8E8E8` | `#E8E8E8` |
| interaction-neutral-light-pressed | `#DDDDDD` | `#DDDDDD` | `#DDDDDD` | `#DDDDDD` |

### 3.8 Interaction / Solid

| Token | GDS | PTY | JOB | VEH |
|---|---|---|---|---|
| interaction-chotot-hover | `#FFE884` | `#FFE884` | `#FFE884` | `#FFE884` |
| interaction-chotot-pressed | `#FFC800` | `#FFC800` | `#FFC800` | `#FFC800` |
| interaction-brand-hover | `#FFE884` | `#FB7328` | `#548AF0` | `#FFE884` |
| interaction-brand-pressed | `#FFC800` | `#D14200` | `#1952BA` | `#FFC800` |
| interaction-error-hover | `#F35B7E` | `#F35B7E` | `#F35B7E` | `#F35B7E` |
| interaction-error-pressed | `#CB294E` | `#CB294E` | `#CB294E` | `#CB294E` |
| interaction-info-hover | `#548AF0` | `#548AF0` | `#548AF0` | `#548AF0` |
| interaction-info-pressed | `#1952BA` | `#1952BA` | `#1952BA` | `#1952BA` |
| interaction-success-hover | `#26C06E` | `#26C06E` | `#26C06E` | `#26C06E` |
| interaction-success-pressed | `#108446` | `#108446` | `#108446` | `#108446` |
| interaction-warning-hover | `#FFA97B` | `#FFA97B` | `#FFA97B` | `#FFA97B` |
| interaction-warning-pressed | `#E16725` | `#E16725` | `#E16725` | `#E16725` |
| interaction-neutral-hover | `#595959` | `#595959` | `#595959` | `#595959` |
| interaction-neutral-pressed | `#404040` | `#404040` | `#404040` | `#404040` |

### 3.9 Skeleton

| Token | GDS | PTY | JOB | VEH |
|---|---|---|---|---|
| skeleton-background | `#F4F4F4` | `#F4F4F4` | `#F4F4F4` | `#F4F4F4` |
| skeleton-item | `#E8E8E8` | `#E8E8E8` | `#E8E8E8` | `#E8E8E8` |

### 3.10 Text

| Token | GDS | PTY | JOB | VEH |
|---|---|---|---|---|
| text-brand | `#CC8F00` | `#FA6819` | `#306BD9` | `#CC8F00` |
| text-primary | `#222222` | `#222222` | `#222222` | `#222222` |
| text-on-background | `#222222` | `#FFFFFF` | `#FFFFFF` | `#222222` |
| text-secondary | `#595959` | `#595959` | `#595959` | `#595959` |
| text-tertiary | `#8C8C8C` | `#8C8C8C` | `#8C8C8C` | `#8C8C8C` |
| text-link | `#306BD9` | `#306BD9` | `#306BD9` | `#306BD9` |
| text-error | `#F0325E` | `#F0325E` | `#F0325E` | `#F0325E` |
| text-success | `#12A154` | `#12A154` | `#12A154` | `#12A154` |
| text-info | `#306BD9` | `#306BD9` | `#306BD9` | `#306BD9` |
| text-warning | `#FB7328` | `#FB7328` | `#FB7328` | `#FB7328` |
| text-chotot | `#FFD400` | `#FFD400` | `#FFD400` | `#FFD400` |
| text-disabled | `#C0C0C0` | `#C0C0C0` | `#C0C0C0` | `#C0C0C0` |
| text-blank | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` | `#FFFFFF` |
| text-overlay | `#FFFFFFBF` | `#FFFFFFBF` | `#FFFFFFBF` | `#FFFFFFBF` |
| text-overlay-secondary | `#FFFFFF80` | `#FFFFFF80` | `#FFFFFF80` | `#FFFFFF80` |

---

## 4. Typography

### 4.1 Primitives (from Figma node `11720:110489`)

| Token | Value |
|---|---|
| font-family | Reddit Sans |
| font-size-10 | 10 |
| font-size-12 | 12 |
| font-size-14 | 14 |
| font-size-16 | 16 |
| font-size-20 | 20 |
| font-size-24 | 24 |
| font-size-32 | 32 |
| font-weight-extra-bold | 800 |
| font-weight-bold | 700 |
| font-weight-semi-bold | 600 |
| font-weight-medium | 500 |
| font-weight-regular | 400 |
| font-weight-light | 300 |
| letter-spacing-0 | 0 |
| line-height-16 | 16 |
| line-height-18 | 18 |
| line-height-20 | 20 |
| line-height-24 | 24 |
| line-height-28 | 28 |
| line-height-32 | 32 |
| line-height-40 | 40 |

### 4.2 Semantic Text Styles (17 styles across 5 groups)

| Style | Size | Weight | Line Height | Use Case |
|---|---|---|---|---|
| **Body / Annotation** | 10 | regular (400) | 16 | Smallest body text, footnotes |
| **Body / Caption** | 12 | regular (400) | 18 | Captions, helper text |
| **Body / Section** | 14 | regular (400) | 20 | Secondary body text |
| **Body / Page** | 16 | regular (400) | 24 | Main body copy |
| **Display / Section** | 24 | semi-bold (600) | 32 | Section-level display |
| **Display / Page** | 32 | semi-bold (600) | 40 | Hero / page-level display |
| **Header / Caption** | 14 | semi-bold (600) | 20 | Small header / caption header |
| **Header / Section** | 16 | semi-bold (600) | 24 | Section-level heading |
| **Header / Page** | 20 | semi-bold (600) | 28 | Page-level heading |
| **Label / Annotation** | 10 | bold (700) | 16 | Tiny labels, badges |
| **Label / Caption** | 12 | bold (700) | 18 | Button labels, small labels |
| **Label / Section** | 14 | bold (700) | 20 | Medium labels |
| **Label / Page** | 16 | bold (700) | 24 | Large labels |
| **Tagline / Footext** | 10 | medium (500) | 16 | Smallest tagline/footext |
| **Tagline / Annotation** | 12 | medium (500) | 18 | Small taglines |
| **Tagline / Caption** | 14 | medium (500) | 20 | Medium taglines |
| **Tagline / Section** | 16 | medium (500) | 20 | Section taglines |

### 4.3 Text Link

| Property | Value |
|---|---|
| text-link color (text) | Blue 500 `#306BD9` (all verticals) |
| text-link decoration color | Teal 400 `#24A3A3` |

> **Note:** `text-link` text color (`#306BD9`) and decoration/underline color (`#24A3A3`) are defined on different Figma pages. They serve different CSS properties: `color` vs `text-decoration-color`.

---

## 5. Components

From Figma node `12310:166284`. Each has Handoff specs.

| # | Component | Description |
|---|---|---|
| 1 | Announcer | List item — prefix, icon, text content, price info, discount badge, input stepper |
| 2 | Button | Primary, secondary, tonal variants |
| 3 | Chip | Filter chips, with sample app |
| 4 | Checkbox | Check/uncheck states |
| 5 | Radio | Radio button states |
| 6 | Toggle | On/off toggle switch |
| 7 | SnackBar | Toast/notification bar |
| 8 | Slider | Range slider |
| 9 | Tab | Tab navigation |
| 10 | Drawer | Bottom/side drawer |
| 11 | Tooltips | Tooltip popover |
| 12 | Input Field | 7 variants: Currency, Placeholder, Dropdown Select, Search Bar, Text Area, Range Input, Input Group |
| 13 | Date Picker | Calendar date selection |
| 14 | Pagination | Page navigation |

---

## 6. Template Pages

From Figma node `16284:6027`. Shared page templates with 8 variants each (4 verticals × 2 platforms: Web/App):

- **Homepage**
- **Adlisting**
- **Adview**

---

## 7. Critical Corrections (v5 vs earlier versions)

| Issue | Old/Wrong Value | Correct Value |
|---|---|---|
| PTY brand color | `#FF8800` | `#FA6819` (Nhatot 400) |
| font-weight-medium | 700 | **500** |
| Display/Header weight | bold (700) | **semi-bold (600)** |
| Label weight | unspecified | **bold (700)** |
| Tagline weight | unspecified | **medium (500)** |
| text-link color | `#24A3A3` | `#306BD9` (Blue 500 — all verticals) |
| text-link decoration | unspecified | `#24A3A3` (Teal 400) |
| text-on-background GDS/VEH | assumed white | `#222222` (dark) |
| icon-on-background GDS/VEH | assumed white | `#222222` (dark) |
| background-appwrapper | varies per vertical | `#FFD400` — ALL verticals |
| text-brand GDS | `#FFD400` | `#CC8F00` (Chotot 400) |
| icon-brand GDS | `#FFD400` | `#FFBA00` (Chotot 300) |
| Typography styles count | ~6 styles | **17 semantic styles** across 5 groups |
