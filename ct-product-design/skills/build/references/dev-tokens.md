# Dev Tokens — CSS-Ready Reference

React + Linaria v6 implementation values. Use these exact values in Linaria `css` tagged templates.

---

## Brand Colors per Vertical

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

---

## Semantic Tokens by CSS Property

### `background-color`

| Token | Value | Notes |
|---|---|---|
| background-primary | `#FFFFFF` | |
| background-app | `#F7F7F7` | |
| background-secondary | `#F4F4F4` | |
| background-tertiary | `#E8E8E8` | |
| background-disable | `#C0C0C0` | |
| background-brand | per-vertical | GDS `#FFD400` / PTY `#FA6819` / JOB `#306BD9` / VEH `#FFD400` |
| background-appwrapper | `#FFD400` | **Always** Chotot 100 — all verticals |
| background-chotot | `#FFD400` | Always Chotot 100 |
| background-brand-light | per-vertical | GDS `#FFF8D6` / PTY `#FFF1E3` / JOB `#F2F6FC` / VEH `#FFF8D6` |
| background-info | `#306BD9` | |
| background-error | `#F0325E` | |
| background-success | `#12A154` | |
| background-warning | `#FB7328` | |
| background-inverted | `#222222` | |
| background-overlay | `#22222280` | 50% opacity |
| background-overlay-inverted | `#FFFFFF1A` | 10% opacity |
| background-error-light | `#FEEBEF` | |
| background-info-light | `#F2F6FC` | |
| background-success-light | `#ECF9F1` | |
| background-warning-light | `#FFF4EC` | |

### `color` (text)

| Token | Value |
|---|---|
| text-primary | `#222222` |
| text-secondary | `#595959` |
| text-tertiary | `#8C8C8C` |
| text-brand | per-vertical (GDS `#CC8F00` / PTY `#FA6819` / JOB `#306BD9` / VEH `#CC8F00`) |
| text-on-background | per-vertical (GDS/VEH `#222222` / PTY/JOB `#FFFFFF`) |
| text-link | `#306BD9` |
| text-chotot | `#FFD400` |
| text-error | `#F0325E` |
| text-success | `#12A154` |
| text-info | `#306BD9` |
| text-warning | `#FB7328` |
| text-disabled | `#C0C0C0` |
| text-blank | `#FFFFFF` |
| text-overlay | `#FFFFFFBF` |
| text-overlay-secondary | `#FFFFFF80` |

### `color` (icon / SVG fill)

| Token | Value |
|---|---|
| icon-primary | `#222222` |
| icon-secondary | `#595959` |
| icon-tertiary | `#8C8C8C` |
| icon-brand | per-vertical (GDS/VEH `#FFBA00` / PTY `#FA6819` / JOB `#306BD9`) |
| icon-chotot | `#FFBA00` |
| icon-chotot-bold | `#CC8F00` |
| icon-on-background | per-vertical (GDS/VEH `#222222` / PTY/JOB `#FFFFFF`) |
| icon-blank | `#FFFFFF` |
| icon-info | `#306BD9` |
| icon-success | `#12A154` |
| icon-error | `#F0325E` |
| icon-warning | `#FB7328` |
| icon-disabled | `#C0C0C0` |

### `border-color`

| Token | Value |
|---|---|
| border-divider | `#F4F4F4` |
| border-thin | `#E8E8E8` |
| border-regular | `#DDDDDD` |
| border-bold | `#8C8C8C` |
| border-overlay | `#FFFFFF80` |
| border-blank | `#FFFFFF` |
| border-black | `#222222` |
| border-active | per-vertical (same as brand primary) |
| border-brand | per-vertical (same as brand primary) |
| border-info | `#306BD9` |
| border-success | `#12A154` |
| border-error | `#F0325E` |
| border-warning | `#FB7328` |
| border-disabled | `#C0C0C0` |

### Button `background-color`

| Token | Value |
|---|---|
| button-primary | per-vertical (same as brand primary) |
| button-secondary | per-vertical (same as brand-light) |
| button-info | `#306BD9` |
| button-success | `#12A154` |
| button-error | `#F0325E` |
| button-chotot | `#FFD400` |
| button-blank | `#FFFFFF` |
| button-disabled | `#C0C0C0` |
| button-appwrapper | per-vertical (same as brand primary) |
| button-neutral | `#222222` |
| button-tonal-success | `#ECF9F1` |
| button-tonal-error | `#FEEBEF` |
| button-tonal-info | `#F2F6FC` |
| button-tonal-neutral | `#F4F4F4` |

### Interaction States

| Token | GDS | PTY | JOB | VEH |
|---|---|---|---|---|
| interaction-brand-hover | `#FFE884` | `#FB7328` | `#548AF0` | `#FFE884` |
| interaction-brand-pressed | `#FFC800` | `#D14200` | `#1952BA` | `#FFC800` |
| interaction-chotot-hover | `#FFE884` | all verticals |
| interaction-chotot-pressed | `#FFC800` | all verticals |
| interaction-error-hover | `#F35B7E` | all verticals |
| interaction-error-pressed | `#CB294E` | all verticals |
| interaction-info-hover | `#548AF0` | all verticals |
| interaction-info-pressed | `#1952BA` | all verticals |
| interaction-success-hover | `#26C06E` | all verticals |
| interaction-success-pressed | `#108446` | all verticals |
| interaction-warning-hover | `#FFA97B` | all verticals |
| interaction-warning-pressed | `#E16725` | all verticals |
| interaction-neutral-hover | `#595959` | all verticals |
| interaction-neutral-pressed | `#404040` | all verticals |

### `text-decoration-color`

| Token | Value |
|---|---|
| text-link decoration | `#24A3A3` (Teal 400) |

---

## Font Weights

```
light:       300
regular:     400
medium:      500    ← NOT 700
semi-bold:   600
bold:        700
extra-bold:  800
```

## Skeleton

| Token | Value |
|---|---|
| skeleton-background | `#F4F4F4` |
| skeleton-item | `#E8E8E8` |
