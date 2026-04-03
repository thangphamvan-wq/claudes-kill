---
name: build
description: >
  Build Chợ Tốt UI — from Figma link to React + Linaria code, or rapid HTML/CSS prototypes.
  Use when the user asks to "implement this", "hand off to dev", "code this component",
  "convert to React", "Linaria tokens", "dev specs", "CSS-in-JS tokens",
  "prototype a screen", "build a mockup", "create an HTML preview", "make a quick UI",
  "prototype this page", "mock up a listing card", "implement from Figma",
  or needs to turn a design into working code.
metadata:
  version: "0.2.0"
---

# Build — Chợ Tốt Design System

Turn designs into code: either rapid HTML/CSS prototypes or production React + Linaria v6 components.

## References (load on demand)

| File | When to load — ask user first |
|------|-------------|
| `references/css-variables.md` | Only for HTML Prototype mode — load when actually building the HTML file |
| `references/dev-tokens.md` | Only for React + Linaria mode — load when writing component code |
| `../design-system/references/icon-map.md` | Only if the design uses icons and you need exact Figma component names |

**Important:** Do NOT load all reference files upfront. Only load the file relevant to the chosen mode, and only at the moment you need it. This saves significant tokens.

## Determine Build Mode

Ask the user (or infer from context) which mode:

| Mode | Output | When |
|------|--------|------|
| **Prototype** | Single `.html` file | Quick validation, stakeholder review, early exploration |
| **Dev handoff** | React + Linaria v6 code | Production implementation, Figma → code |

---

## Mode 1: HTML Prototype

### Setup

1. When ready to write the HTML file, load `references/css-variables.md` for the CSS variables template. Do not load it during planning.
2. Detect vertical from context: if the Figma design comes from a specific vertical (GDS/PTY/JOB/VEH), use that vertical's tokens automatically. Only ask if truly ambiguous. Default GDS if unspecified.
3. Detect platform from context: if the design is a mobile screen (status bar, bottom nav), it's App. If it has browser-like layout, it's Web.

### Single Screen vs Multi-Screen Flow

Before building, determine whether the design is a single screen or a multi-screen flow:

**Single screen:** One screen/component → output one full-screen view.

**Multi-screen flow (IMPORTANT):** When the Figma section contains multiple screens (e.g., an onboarding flow, a multi-step form, a user journey):
- Each screen must be **full-screen** — occupying the entire viewport, exactly as it would appear on a real device.
- Navigation between screens uses **swipe gestures** (left/right) or **tap transitions** — not tabs, not button selectors, not dropdown menus.
- Do NOT add any navigation chrome that doesn't exist in the original design: no vertical switcher, no screen selector buttons, no step indicators (unless they exist in the Figma design itself).
- The flow should feel like swiping through screens on a real phone.
- Implementation: use CSS `scroll-snap` for horizontal swipe, or JS-based screen transitions.

**What NOT to add to prototypes:**
- Do NOT add a GDS/PTY/JOB/VEH vertical switcher UI. The vertical is baked into the CSS variables automatically.
- Do NOT add screen selector tabs/buttons for multi-screen flows. Screens are navigated by the flow's own UI (buttons, swipes, taps as designed in Figma).
- Do NOT add any UI that isn't in the original Figma design. The prototype should look exactly like the design — nothing more, nothing less.

### Build Rules

- **Single file:** HTML + inline `<style>` + `<script>`.
- **Font:** Always load Reddit Sans from Google Fonts:
  ```html
  <link href="https://fonts.googleapis.com/css2?family=Reddit+Sans:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
  ```
- **Vertical tokens:** Apply the correct vertical class on `<body>` (e.g., `vertical-gds`) based on the detected vertical. Do NOT show a switcher UI — the vertical is a build-time decision, not a runtime toggle.
- **Colors:** Never hardcode brand hex — always use CSS variables (`var(--brand)`, `var(--text-brand)`).
- **Typography:** Use the 17 semantic utility classes:

| Class | Size | Weight | Line-height |
|-------|------|--------|-------------|
| `.body-annotation` | 10px | 400 | 16px |
| `.body-caption` | 12px | 400 | 18px |
| `.body-section` | 14px | 400 | 20px |
| `.body-page` | 16px | 400 | 24px |
| `.display-section` | 24px | 600 | 32px |
| `.display-page` | 32px | 600 | 40px |
| `.header-caption` | 14px | 600 | 20px |
| `.header-section` | 16px | 600 | 24px |
| `.header-page` | 20px | 600 | 28px |
| `.label-annotation` | 10px | 700 | 16px |
| `.label-caption` | 12px | 700 | 18px |
| `.label-section` | 14px | 700 | 20px |
| `.label-page` | 16px | 700 | 24px |
| `.tagline-footext` | 10px | 500 | 16px |
| `.tagline-annotation` | 12px | 500 | 18px |
| `.tagline-caption` | 14px | 500 | 20px |
| `.tagline-section` | 16px | 500 | 20px |

- **Links:** `color: var(--text-link, #306BD9); text-decoration-color: #24A3A3;`
- **Output:** Save as `.html` file. For multi-screen flows, all screens are in one file with swipe/tap navigation.

### Multi-Screen Flow Implementation

When building a flow with multiple screens, use this pattern:

```html
<div class="flow-container">
  <!-- Each screen is full-viewport -->
  <div class="screen active" id="screen-1">
    <!-- Screen 1 content — exact replica of Figma frame -->
  </div>
  <div class="screen" id="screen-2">
    <!-- Screen 2 content -->
  </div>
  <!-- ... more screens -->
</div>

<style>
  .flow-container { width: 100%; height: 100vh; overflow: hidden; position: relative; }
  .screen {
    position: absolute; top: 0; left: 0; width: 100%; height: 100%;
    display: none; overflow-y: auto;
  }
  .screen.active { display: block; }
</style>

<script>
  // Screens transition via tappable elements in the design (buttons, links, areas)
  // or via swipe gestures — matching the Figma prototype interactions
  function goToScreen(id) {
    document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
    document.getElementById(id).classList.add('active');
  }
</script>
```

The key principle: **every interaction that navigates between screens should come from elements that exist in the original design** (e.g., a "Tiếp tục" button, tapping a city on the map, the "Bỏ qua" skip link). Never add external navigation.

---

## Mode 2: React + Linaria Dev Handoff

### Stack

- **Framework:** React + TypeScript
- **Styling:** Linaria v6 (zero-runtime CSS-in-JS)
- **Font:** Reddit Sans (weights: 300–800)
- **Verticals:** Controlled by CSS variable mode class

### Setup

1. If Figma link provided → use Figma MCP to get design context and screenshot first.
2. When ready to write component code, load `references/dev-tokens.md` for CSS-ready token values. Do not load during planning.
3. Map design to DS tokens — never use raw hex for brand-dependent values.

### Implementation Pattern

```tsx
import { css } from '@linaria/core';

const button = css`
  background-color: var(--background-brand);
  color: var(--text-on-background);
  font-family: 'Reddit Sans', sans-serif;
  font-size: 14px;
  font-weight: 700;
  line-height: 20px;
  border: none;
  border-radius: 8px;
  cursor: pointer;

  &:hover {
    background-color: var(--interaction-brand-hover);
  }

  &:active {
    background-color: var(--interaction-brand-pressed);
  }

  &:disabled {
    background-color: var(--button-disabled);
    color: var(--text-blank);
    cursor: not-allowed;
  }
`;
```

### Vertical Mode Switching

```tsx
type Vertical = 'gds' | 'pty' | 'job' | 'veh';

const AppWrapper: React.FC<{ vertical: Vertical; children: React.ReactNode }> = ({ vertical, children }) => (
  <div className={`vertical-${vertical}`}>
    {children}
  </div>
);
```

### Typography Map

```
Style               → size / weight / line-height
─────────────────────────────────────────────────
Body/Annotation     → 10px / 400 / 16px
Body/Caption        → 12px / 400 / 18px
Body/Section        → 14px / 400 / 20px
Body/Page           → 16px / 400 / 24px
Display/Section     → 24px / 600 / 32px
Display/Page        → 32px / 600 / 40px
Header/Caption      → 14px / 600 / 20px
Header/Section      → 16px / 600 / 24px
Header/Page         → 20px / 600 / 28px
Label/Annotation    → 10px / 700 / 16px
Label/Caption       → 12px / 700 / 18px
Label/Section       → 14px / 700 / 20px
Label/Page          → 16px / 700 / 24px
Tagline/Footext     → 10px / 500 / 16px
Tagline/Annotation  → 12px / 500 / 18px
Tagline/Caption     → 14px / 500 / 20px
Tagline/Section     → 16px / 500 / 20px
```

---

## Button Icon Color Rule (CRITICAL)

Primary buttons use these exact Figma variable bindings:

| Element | Token | GDS/VEH | PTY/JOB |
|---------|-------|---------|---------|
| Background | `button-primary` | `#FFD400` | `#FA6819` / `#306BD9` |
| Text | `text-on-background` | `#222222` | `#FFFFFF` |
| Icon | `icon-on-background` | `#222222` | `#FFFFFF` |

**The #1 mistake:** Using `icon-primary` (#222222 always) instead of `icon-on-background` (changes per vertical). On PTY/JOB the icon MUST be white, matching the text.

Implementation:

```tsx
// ✅ CORRECT — icon color follows vertical
const icon = css`
  color: var(--icon-on-background);
`;

// ❌ WRONG — icon always dark regardless of vertical
const icon = css`
  color: var(--icon-primary);  /* or hardcoded #222222 */
`;
```

```html
<!-- ✅ CORRECT -->
<button style="background: var(--button-primary); color: var(--text-on-background);">
  <svg fill="var(--icon-on-background)">...</svg>
  Gọi
</button>
```

This applies to ALL elements inside primary/brand buttons: text, icons, and any decorative SVG must use the `-on-background` variant tokens.

---

## Common Mistakes Checklist (both modes)

Before finalizing, verify:

- [ ] PTY brand = `#FA6819` (NOT `#FF8800`)
- [ ] `font-weight-medium` = 500 (NOT 700)
- [ ] Display/Header weight = semi-bold 600 (NOT bold 700)
- [ ] `text-brand` GDS = `#CC8F00` (NOT `#FFD400`)
- [ ] `icon-brand` GDS = `#FFBA00` (NOT `#FFD400`)
- [ ] `background-appwrapper` = `#FFD400` for ALL verticals
- [ ] `text-on-background`: GDS/VEH = `#222222`, PTY/JOB = `#FFFFFF`
- [ ] `icon-on-background`: GDS/VEH = `#222222`, PTY/JOB = `#FFFFFF`
- [ ] **Button icons use `icon-on-background`** (NOT `icon-primary`) — must match text color on brand backgrounds

## Icon Mapping

When implementing icons, use exact Figma component names. Watch for common mismatches — load `../design-system/references/icon-map.md` for the full mapping.

Key gotchas: Minor→`minus`, arrowrefresh→`arrowswitch`, Camera number has typo `outine`, Smartphone uses `stroke` not `outline`.
