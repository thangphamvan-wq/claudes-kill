---
name: ideation
description: >
  DS-aware brainstorming for new Chợ Tốt features. Suggests UI options
  grounded in the 22 existing DS components, icon system, template pages,
  and vertical tokens. Use when the user says "feature idea", "brainstorm UI",
  "explore options", "what could we build", "new feature", "get idea",
  "UI options for", "how should we design", or wants to ideate on a
  new screen or flow before prototyping.
metadata:
  version: "0.3.0"
  stage: "Discovery / Ideation"
---

# Ideation — DS-Aware Feature Brainstorming

Generate UI options for new features using only what exists in the Chợ Tốt Design System. Every suggestion must be buildable with current DS components and tokens.

## Process

### 1. Understand the Request

Ask the user:
- What problem or user need does this feature address?
- Which vertical(s)? (GDS, PTY, JOB, VEH, or cross-vertical)
- Which platform? (Web, App, or both)
- Any reference screen? (Homepage, Adlisting, Adview, or new page)

### 2. Inventory Available Building Blocks

Use the DS Components Quick Reference table (at the bottom of this skill) and the brand matrix below. Do NOT auto-load reference files from other skills — this skill runs independently.

Only ask the user before loading if you need specific detail:
- `../design-system/references/component-specs.md` — only for detailed component specs
- `../design-system/references/icon-map.md` — only to find exact icon names
- `../design-system/references/color-tokens.md` — only for full token table

**Brand matrix:**
```
             GDS          PTY          JOB          VEH
primary      #FFD400      #FA6819      #306BD9      #FFD400
text-brand   #CC8F00      #FA6819      #306BD9      #CC8F00
on-bg text   #222222      #FFFFFF      #FFFFFF      #222222
```

### 3. Generate 2–3 UI Options

For each option, provide:

**Option title** — a short descriptive name

**Layout sketch** — YAML wireframe showing component tree (machine-readable, maps to JSX):
```yaml
screen: [option-name]
direction: column
children:
  - type: row
    children:
      - { component: Tab, variant: filter, labels: ["Filter A", "Filter B", "Filter C"] }
  - type: grid
    columns: 3
    gap: spacing-8
    children:
      - { component: Card, repeat: 3, content: "[placeholder]" }
  - { component: Button, variant: primary, label: "[CTA]", width: full }
```
Use `type` for layout containers (`row`, `column`, `stack`, `grid`, `scroll-horizontal`), `component` for DS components. Always include `variant`. Use `repeat: N` for identical siblings. Add `tokens: { bg, text, icon }` when token choice is non-obvious.

**DS components used** — list every component this option requires:
- Component name + variant (e.g. "Button / primary", "Input Field / Search Bar")
- Icons by exact component name (e.g. `Filter-outline`, `Search-outline`)
- Token references for brand-dependent styling

**Pros / Cons** — tradeoffs:
- Implementation complexity (how many components, new patterns needed)
- UX implications (discoverability, cognitive load, consistency)
- Cross-vertical considerations

**Template page fit** — which existing template (Homepage, Adlisting, Adview) this integrates with, or if it needs a new page pattern.

### 4. Recommend and Next Step

Recommend one option with rationale. Suggest next step:
- "Use **build** skill to create an HTML prototype of Option A"
- "Use **design-system** skill to check detailed specs for the Drawer component"
- "Open in Figma to design the high-fidelity version"

## Rules

1. **Only use existing DS components** — never invent new ones. Flag explicitly if something "requires new DS component".
2. **Reference icons by exact component name** — use `icon-map.md` names. Say `Heart-outline` not "a heart icon".
3. **Respect vertical differences** — note when brand tokens differ across verticals.
4. **Show token names** — reference `button-primary`, `text-brand`, etc. not raw hex values.
5. **Keep options distinct** — each should be a meaningfully different UX approach.
6. **Always use YAML for layout sketches** — never ASCII art. YAML is token-efficient and machine-readable for MCP/Claude Code pipeline.

## DS Components Quick Reference

| Component | Best for |
|-----------|----------|
| Button | CTAs, actions, form submit |
| Icon Button | Icon-only actions (share, favourite, close) |
| Bottom Button | Sticky footer CTAs (checkout, contact seller) |
| Input Field (13 variants) | Search, forms, filters, currency, chat, unit input |
| Chip | Filter selection, tags |
| Tab | Section switching, category navigation |
| Drawer | Detail panels, filters panel, bottom sheets |
| SnackBar | Feedback, confirmation, undo |
| Slider | Range selection (price, area) |
| Announcer | List items with price, badges, stepper |
| Checkbox / Radio / Toggle | Selection controls |
| Tooltips | Contextual help |
| Date Picker | Date/range selection |
| Pagination | List navigation |
| Top Navigation | App headers (inner pages + main screen) |
| Bottom Navigation | App tab bar |
| Search Bar | Standalone search component |
| AI Pattern | AI-powered suggestions, smart features |
| Chat Field | Buyer-seller messaging input |

## Template Pages

| Template | Use case | Variants |
|----------|----------|----------|
| Homepage | Entry point, category browsing, promotions | 4 verticals × 2 platforms |
| Adlisting | Search results, filtered listings | 4 verticals × 2 platforms |
| Adview | Single item detail, seller info, actions | 4 verticals × 2 platforms |
