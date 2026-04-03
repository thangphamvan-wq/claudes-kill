---
name: handoff
description: >
  Generate Chợ Tốt DS-aware developer handoff specs from Figma designs. Outputs a structured spec
  sheet with correct DS token names, component variants, vertical-specific values, interaction states,
  responsive behaviour, edge cases, and known DS gotchas — ready for the Prompt-Native Engineer to
  feed into Claude Code. Use when the user says "handoff", "hand off to dev", "create dev spec",
  "design spec", "design to dev", "generate handoff", "spec sheet from Figma", "prep for engineering",
  "ready for build", "dev-ready", "implementation spec", or when a design is finalised and needs to
  be translated into a structured document that engineers can implement from. This skill is specifically
  built for Chợ Tốt's Design System (22 components, 4 verticals, React + Linaria v6 stack) and the
  Product Delta Force spec-driven development pipeline. Always use this skill instead of generic
  handoff tools when working on Chợ Tốt designs.
metadata:
  version: "1.3.0"
  stage: "Design → Engineering handoff"
---

# Handoff — Chợ Tốt Design-to-Dev Spec Generator

Generate a structured developer handoff document from a Figma design, using Chợ Tốt DS token names, component specs, and vertical-aware values. The output is designed to slot directly into the spec-driven development pipeline used by Product Delta Force builder pods.

## Why this skill exists

In the Delta Force model, the handoff spec is not a meeting or a Slack thread — it is a **machine-readable document** that the Prompt-Native Engineer feeds to Claude Code. Every missing token reference, unnamed state, or ambiguous interaction becomes a spec drift incident. This skill prevents that by generating a complete, DS-accurate spec from the design.

## References — DO NOT auto-load

These files exist in sibling skills. **Do NOT load them automatically.** This skill should run independently using the inline knowledge below. Only load a reference file if the user explicitly asks for deeper detail on a specific topic.

| File | Only load if... |
|------|----------------|
| `../design-system/references/color-tokens.md` | User asks for exact hex values not covered by the brand matrix below |
| `../design-system/references/component-specs.md` | User asks for detailed specs of a specific component |
| `../design-system/references/icon-map.md` | User asks which icon name to use for a specific concept |
| `../build/references/dev-tokens.md` | User explicitly asks for CSS-ready token values |
| `../build/references/css-variables.md` | User explicitly asks for CSS variables template |

### Inline Brand Matrix (use this instead of loading color-tokens.md)

```
             GDS          PTY          JOB          VEH
primary      #FFD400      #FA6819      #306BD9      #FFD400
text-brand   #CC8F00      #FA6819      #306BD9      #CC8F00
icon-brand   #FFBA00      #FA6819      #306BD9      #FFBA00
on-bg text   #222222      #FFFFFF      #FFFFFF      #222222
on-bg icon   #222222      #FFFFFF      #FFFFFF      #222222
hover        #FFE884      #FB7328      #548AF0      #FFE884
pressed      #FFC800      #D14200      #1952BA      #FFC800
```

### Inline Component List (use this instead of loading component-specs.md)

22 components: Announcer, Button, Icon Button, Bottom Button, Chip, Checkbox, Radio, Toggle, SnackBar, Slider, Tab, Drawer, Tooltips, Input Field (13 variants), Date Picker, Pagination, Top Navigation/Header, Top Navigation/Main Screen, Bottom Navigation, Search Bar, AI Pattern, Chat Field.

---

## Process

### 1. Gather Input

Ask the user for:
- **Figma link or screenshot** — the design to hand off
- **Vertical** — GDS, PTY, JOB, VEH, or cross-vertical (affects token values)
- **Platform** — Web, App, or both
- **Spec context** (optional) — link to the PM's spec or acceptance criteria if available

If a Figma link is provided and Figma MCP is connected, pull the design context and screenshot directly. Otherwise, work from the screenshot or description provided.

### 2. Audit Figma File & Design for Completeness

Before generating the handoff spec, run two audits: **Figma file quality** (so MCP reads the file correctly) and **design completeness** (so the spec has no gaps).

#### 2a. Figma File — MCP Readiness Audit

**Goal:** Produce a short, actionable audit — not an exhaustive list of every node. Output at most 3 sections: summary, critical fixes, and pattern rules.

**When to enforce:** Not required during Discovery/Problem Research. Required when: feature needs user interview validation, landing pages for Figma Make, or design is finalised for handoff.

Reference: [Design Token Naming Standards for MCP](https://701search.atlassian.net/wiki/spaces/PROD/pages/4765188117).

---

**If Figma MCP is connected** — run an automated audit against the live node tree:

**Step 1 — Pull the node tree**
Use `get_design_context` to get the full layer structure. Focus on:
- Direct children of the root frame (top-level screens)
- First 2 levels deep only — do not traverse every leaf node

**Step 2 — Score 4 checks**
For each check, record status (✅ / ⚠️ / ❌) and count issues found:

| Check | Pass condition |
|-------|---------------|
| Layer depth ≤ 5 | No frame nested deeper than 5 levels |
| Descriptive names | No layer named "Frame [number]", "Rectangle [number]", or generic "Container" / "Group" without context |
| Related naming | Parent–child naming consistency: children of `post` should use `post-` prefix |
| No unnecessary duplicates | No more than 4–5 identical sibling frames (use states instead) |

**Step 3 — Output in this exact format (3 sections, no more):**

```
## Figma File Quality

**Summary:** [N] issues found — [n] critical (screen frames), [n] structural (depth/duplicates), [n] patterns (repeating names)

**Critical fixes — top-level frames only:**
| Node ID | Current Name | → Rename to |
|---------|-------------|-------------|
| [id] | [name] | [suggested-name] |
(max 10 rows — only direct children of root section)

**Pattern rules — fix by find-replace, not one by one:**
- [N]× `[pattern name]` inside `[parent frame]` → rename to `[parent]-[descriptor]` (e.g. `category-card-oto`)
- [N]× `[auto-generated name like "Frame 208566xxxx"]` → rename manually, no pattern
- [N]× `[generic name]` used at depth > 3 → prefix with parent name
```

**What NOT to do:**
- Do NOT list every individual node that has a naming issue
- Do NOT produce a table longer than 10 rows
- Do NOT audit leaf nodes (text, rectangles inside components) — focus on frames and groups only
- If total issues > 50, say so in summary and focus critical fixes on top-level only

---

**If Figma MCP is NOT connected** — use generic checklist as fallback:

```
□ Minimal layers: Frame structure ≤ 5 levels deep. No overlapping frames
□ Descriptive layer names: No "Rectangle 42", "Frame 156". Use Figma Rename Layers (Ctrl/Cmd+R)
□ Related naming: Children of `post` use `post-[attribute]` prefix
□ No unnecessary duplicates: Only distinct states, not 20 identical cards
```

#### 2b. Design Completeness Check

```
□ All interactive states present (default, hover, loading, error, empty, disabled)
□ All colours use DS tokens (no hardcoded hex)
□ All text uses typography scale (Reddit Sans, correct weight group)
□ All icons use exact Figma component names (check icon-map.md for gotchas)
□ Primary button icons use icon-on-background (NOT icon-primary)
□ Edge cases designed (empty state, max content, error state)
```

If issues are found, list them clearly and ask the designer whether to proceed anyway or fix first.

### 3. Generate the Handoff Spec

Load the relevant reference files based on what the design contains, then produce the spec using the template below.

---

## Handoff Spec Template

```markdown
# Handoff Spec: [Feature/Screen Name]

**Vertical:** [GDS / PTY / JOB / VEH]
**Platform:** [Web / App / Both]
**Figma:** [link to frame]
**Designer:** [name]
**Date:** [date]
**Pod:** [pod name if known]

---

## Overview

[1-2 sentences: what this screen/feature does and the user context]

---

## Layout Structure (YAML)

Use YAML to describe the component tree. This format is machine-readable, token-efficient, and maps directly to JSX.

**Format rules:**
- Each node has `type` (layout) or `component` (DS component)
- Layout types: `row`, `column`, `stack`, `grid`, `scroll-horizontal`
- Always include `component` + `variant` for DS components
- Use DS token names for `gap`, `padding` (e.g. `spacing-12`)
- Use `{ }` inline form for leaf nodes, block form for containers
- Add `tokens: {}` to attach token bindings directly to each node

```yaml
screen: [screen-name]
size: [width]x[height]  # e.g. 375x812 (App), 1440x900 (Desktop)
direction: column
padding: [token]
background: [token]
children:
  - type: row
    justify: space-between
    align: center
    padding: spacing-16
    children:
      - { component: [Name], variant: [variant], label: "[text]" }
      - { component: [Name], variant: [variant] }
  - type: stack
    gap: spacing-12
    children:
      - { component: Button, variant: primary, label: "[CTA text]", width: full,
          tokens: { bg: button-primary, text: text-on-background, icon: icon-on-background } }
      - { component: InputField, variant: search-input, placeholder: "[hint]",
          tokens: { border: border-regular, text: text-primary, placeholder: text-tertiary } }
  - type: grid
    columns: 2
    gap: spacing-8
    children:
      - { component: Card, repeat: 4, content: "[placeholder]" }
  - type: scroll-horizontal
    gap: spacing-8
    children:
      - { component: Chip, variant: filter, label: "[filter]", repeat: 5 }
```

**Node shorthand reference:**
| Key | Values | Notes |
|-----|--------|-------|
| `type` | `row`, `column`, `stack`, `grid`, `scroll-horizontal` | Layout containers |
| `component` | Any of the 22 DS components | Must match DS name exactly |
| `variant` | Component variant name | From DS component specs |
| `direction` | `row`, `column` | Flex direction |
| `justify` | `start`, `center`, `end`, `space-between` | Main axis |
| `align` | `start`, `center`, `end`, `stretch` | Cross axis |
| `gap` | DS spacing token | e.g. `spacing-8`, `spacing-12`, `spacing-16` |
| `padding` | DS spacing token or `[top] [right] [bottom] [left]` | |
| `repeat` | number | Shorthand for N identical siblings |
| `tokens` | `{ bg, text, icon, border }` | Inline token bindings |
| `width` | `full`, `auto`, pixel value | |
| `visible-if` | condition string | Conditional rendering hint |

### Responsive Behaviour

| Breakpoint | Layout changes |
|------------|---------------|
| Desktop (>1024px) | [describe] |
| Tablet (768–1024px) | [describe] |
| Mobile (<768px) | [describe] |

---

## DS Components Used

| # | Component | Variant | DS Token Dependencies | Notes |
|---|-----------|---------|----------------------|-------|
| 1 | [e.g. Button] | [e.g. Primary] | button-primary, text-on-background, icon-on-background | [any special behaviour] |
| 2 | [e.g. Input Field] | [e.g. Search Bar] | border-regular, text-primary, icon-secondary | |

---

## Design Tokens Map

All values below use Chợ Tốt DS token names. Engineers: use `var(--token-name)` in CSS / Linaria, never raw hex.

### Backgrounds

| Element | Token | [Vertical] Value |
|---------|-------|-----------------|
| [e.g. Page background] | background-app | #F7F7F7 |
| [e.g. CTA button] | button-primary | [per-vertical value] |

### Text

| Element | Token | Typography Class | Size/Weight/Line-height |
|---------|-------|-----------------|------------------------|
| [e.g. Page title] | text-primary | header-page | 20px / 600 / 28px |
| [e.g. Price label] | text-brand | label-section | 14px / 700 / 20px |

### Icons

| Element | Icon Name (Figma) | Style | Token |
|---------|------------------|-------|-------|
| [e.g. Search icon] | Search-outline | outline | icon-secondary |
| [e.g. CTA icon] | Phone-fill | fill | icon-on-background |

### Borders & Dividers

| Element | Token | Value |
|---------|-------|-------|
| [e.g. Card border] | border-thin | #E8E8E8 |

---

## Interaction States

| Element | State | Visual Change | Token(s) |
|---------|-------|--------------|----------|
| [CTA Button] | Default | [describe] | button-primary, text-on-background |
| [CTA Button] | Hover | Background lightens | interaction-brand-hover |
| [CTA Button] | Pressed | Background darkens | interaction-brand-pressed |
| [CTA Button] | Disabled | Grey out | button-disabled, text-blank |
| [CTA Button] | Loading | Spinner, text hidden | button-primary |

---

## Content Rules

| Element | Rule |
|---------|------|
| [Title text] | Max [N] characters, truncate with ellipsis |
| [Description] | Max [N] lines, overflow hidden |
| [Price] | Format: [e.g. "1.200.000 đ"] |
| [Image] | Aspect ratio [e.g. 4:3], placeholder on error |

---

## Edge Cases

| Case | Behaviour | Figma Frame |
|------|-----------|-------------|
| Empty state | [what to show when no data] | [frame link/name] |
| Loading | [skeleton or spinner — specify which] | [frame link/name] |
| Error | [error message, retry button?] | [frame link/name] |
| Max content | [what happens with very long text/many items] | [frame link/name] |
| Offline | [graceful degradation or error?] | [frame link/name] |

---

## Figma File Quality

**Summary:** [N] issues — [n] critical, [n] structural, [n] patterns

**Critical fixes (top-level frames only):**
| Node ID | Current Name | → Rename to |
|---------|-------------|-------------|
| [id] | [name] | [suggested-name] |

**Pattern rules:**
- [describe repeating pattern] → [fix instruction]

---

## Animations & Transitions

| Element | Trigger | Animation | Duration | Easing |
|---------|---------|-----------|----------|--------|
| [e.g. Drawer] | Tap open | Slide up from bottom | 300ms | ease-out |
| [e.g. SnackBar] | Show | Fade in + slide up | 200ms | ease-in-out |

---

## Accessibility

| Requirement | Details |
|-------------|---------|
| Focus order | [Tab sequence] |
| ARIA labels | [List elements needing labels] |
| Touch targets | Minimum 44×44pt |
| Colour contrast | [Note any areas needing verification] |

---

## Known DS Gotchas (auto-checked)

The following are common implementation mistakes for this vertical. Engineers: verify these are correct in your build.

- [ ] PTY brand = #FA6819 (NOT #FF8800)
- [ ] font-weight-medium = 500 (NOT 700)
- [ ] Display weight = bold 700 (NOT semi-bold 600)
- [ ] Header weight = semi-bold 600 (NOT bold 700)
- [ ] text-brand GDS = #CC8F00 (NOT #FFD400)
- [ ] icon-brand GDS = #FFBA00 (NOT #FFD400)
- [ ] background-appwrapper = #FFD400 for ALL verticals
- [ ] text-on-background: GDS/VEH = #222222, PTY/JOB = #FFFFFF
- [ ] Button icons use icon-on-background (NOT icon-primary)

---

## Integration with Pod Workflow

**For the PM (spec-pm):** Paste this handoff spec into Section 6 (Design Reference) of the product spec. Each component maps to acceptance criteria.

**For the Engineer (prompt-engineer):** Feed this spec to Claude Code with the Figma link. The token map and component table give Claude Code exact values — no guessing needed.

**For the QE (spec-qe):** Each interaction state and edge case in this spec is a test assertion. The "Edge Cases" table maps directly to test scenarios.
```

### 4. Vertical-Specific Token Injection

After generating the template, fill in the actual token values based on the vertical. This is where the skill earns its keep — a generic handoff tool would leave these as placeholders.

Use the inline brand matrix above to inject per-vertical values into token references. For cross-vertical features, include a comparison column showing how values differ. Only load `../build/references/dev-tokens.md` if the user explicitly asks for complete CSS-ready values beyond what the brand matrix covers.

### 5. Final Review Checklist

Before delivering the handoff spec, verify:

```
□ Every colour reference uses a DS token name (not raw hex as the primary reference)
□ Every icon uses the exact Figma component name from icon-map.md
□ Per-vertical values are correct (especially text-on-background and icon-on-background)
□ All DS components used in the design are listed with correct variants
□ Typography references use the correct weight group (Body=400, Tagline=500, Header=600, Display=700, Label=700)
□ The "Known DS Gotchas" section is populated with gotchas relevant to the selected vertical
□ Edge cases section is complete (empty, loading, error, max content, offline)
□ Interaction states cover all interactive elements (not just buttons)
□ Figma layer naming follows MCP standards (related names, no duplicates, ≤5 depth)
□ The spec is self-contained — an engineer should not need to ask the designer any questions
```

---

## Rules

1. **Token names are the primary reference, hex values are secondary.** Always write `button-primary (#FFD400 for GDS)` — token name first, resolved value in parentheses.
2. **Never skip the gotchas section.** These are real mistakes that happen repeatedly. Filter to show only the gotchas relevant to the vertical being used.
3. **Flag missing states, don't invent them.** If the Figma design is missing an error state, say "Error state: NOT DESIGNED — needs design before build" rather than making one up.
4. **Match the Delta Force language.** Use "acceptance criteria", "spec drift", "Claude Code" — this spec will be read by people in the pod system.
5. **One spec per screen or feature.** Don't combine unrelated screens into one handoff. If the design spans multiple screens, generate one spec per screen with cross-references.
6. **Check Figma file quality before generating.** If the file doesn't meet MCP readiness (layer depth, naming, duplicates), flag it for the designer first. A good spec starts from a well-structured Figma file.
7. **Always use YAML for Layout Structure.** Never use ASCII art or free-text bullet lists to describe layout. YAML is machine-readable, token-efficient (~40% fewer tokens than ASCII), and maps directly to JSX component trees. Each node must reference DS component names and token bindings.
