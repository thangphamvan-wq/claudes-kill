# CT-Product-Design

Chợ Tốt Design System plugin for Claude Cowork and Claude Code. Five skills covering the full design workflow: ideation → prototyping/implementation → DS reference → UX review → developer handoff.

## Skills

| Skill | When to use | What it does |
|-------|------------|-------------|
| **ideation** | Brainstorm new features | DS-aware brainstorming — generates 2–3 UI options grounded in existing components, icons, and tokens |
| **build** | Implement from Figma or prototype | Rapid HTML/CSS prototypes or production React + Linaria v6 code with correct DS tokens |
| **design-system** | Look up any DS reference | Tokens, components, icons — one skill for all design system questions |
| **ux-review** | Review design for UX quality | Structured UX evaluation — IA, usability, accessibility, marketplace patterns — with severity ratings and fix suggestions |
| **handoff** | Design ready for engineering | DS-aware developer handoff spec with correct tokens, states, edge cases — feeds into Delta Force spec pipeline |

## Trigger Examples

- "Get idea for a new filter experience on PTY" → **ideation**
- "Prototype a listing card for the Property vertical" → **build**
- "Implement this Figma link in React + Linaria" → **build**
- "What are the button component specs?" → **design-system**
- "Which icon should I use for search?" → **design-system**
- "Show me the color tokens for JOB vertical" → **design-system**
- "Review UX của màn hình này" → **ux-review**
- "Check accessibility cho design này" → **ux-review**
- "Đánh giá trải nghiệm flow đăng tin" → **ux-review**
- "Hand off this design to dev" → **handoff**
- "Generate a dev spec from this Figma link" → **handoff**
- "Prep this screen for engineering" → **handoff**

## MCP Servers

| Server | Purpose |
|--------|---------|
| **Figma** | Live access to the Chợ Tốt DS v3.0 Figma file for screenshots, metadata, and variable definitions |

## Setup

### Figma API Key

Set the `FIGMA_API_KEY` environment variable with your Figma personal access token:

```
export FIGMA_API_KEY="your-figma-pat-here"
```

### Figma DS File

The plugin references Figma file `DfQM6G9p8PSNEoOzNGRjWD` (v3.0-CHOTOT-Design-System).

Key nodes: Color tokens `12087:31655`, Typography `11720:110489`, Components `12310:166284`, Icons `35:8818`, Templates `16284:6027`.

## Design System Overview

- **Font:** Reddit Sans
- **Verticals:** GDS (Goods), PTY (Property), JOB (Jobs), VEH (Vehicle)
- **Tech stack:** React + Linaria v6 + TypeScript
- **Icons:** 137 general + 21 PTY-specific + category illustrations
- **Components:** 22 (Announcer, Button, Icon Button, Bottom Button, Chip, Checkbox, Radio, Toggle, SnackBar, Slider, Tab, Drawer, Tooltips, Input Field (13 variants), Date Picker, Pagination, Top Navigation/Header, Top Navigation/Main Screen, Bottom Navigation, Search Bar, AI Pattern, Chat Field)
- **Template pages:** Homepage, Adlisting, Adview (× 4 verticals × 2 platforms)
