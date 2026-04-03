# Component Specifications — Chợ Tốt Design System

Source: Figma DS v3.0 file `DfQM6G9p8PSNEoOzNGRjWD`, node `12310:166284`.

---

## 1. Announcer

List item component with multiple content slots.

**Slots:** prefix area, icon, text content, price info, discount badge, input stepper.

**Use cases:** Product list items, cart items, notification items.

**Token usage:**
- Background: `background-primary` (`#FFFFFF`)
- Text: `text-primary` (`#222222`), `text-secondary` (`#595959`)
- Price: `text-brand` (per-vertical)
- Discount badge: `background-error` (`#F0325E`), `text-blank` (`#FFFFFF`)
- Border: `border-divider` (`#F4F4F4`)

---

## 2. Button

Primary action component with multiple variants.

**Variants:**
- **Primary:** `button-primary` background (per-vertical), `text-on-background` text
- **Secondary (tonal):** `button-secondary` background (per-vertical light), `text-brand` text
- **Tonal semantic:** success, error, info, neutral
- **Neutral:** `button-neutral` (`#222222`) background, `text-blank` text
- **Disabled:** `button-disabled` (`#C0C0C0`), `text-blank` (`#FFFFFF`)

**Interaction states:**
- Hover: `interaction-brand-hover` (per-vertical)
- Pressed: `interaction-brand-pressed` (per-vertical)

**Typography:** Label / Caption (12px / bold 700 / 18px) or Label / Section (14px / bold 700 / 20px)

---

## 3. Chip

Filter selection component.

**Variants:** Selected, unselected, with icon, with close button.

**Token usage:**
- Unselected: `background-primary`, `border-regular` (`#DDDDDD`), `text-primary`
- Selected: `background-brand-light` (per-vertical), `border-brand` (per-vertical), `text-brand`

---

## 4. Checkbox

Binary selection control.

**States:** Unchecked, checked, disabled, error.

**Token usage:**
- Unchecked: `border-regular` (`#DDDDDD`)
- Checked: `background-brand` (per-vertical), `icon-blank` (`#FFFFFF`)
- Disabled: `background-disable` (`#C0C0C0`)
- Error: `border-error` (`#F0325E`)

---

## 5. Radio

Single selection from group.

**States:** Unselected, selected, disabled.

**Token usage:** Same pattern as Checkbox.

---

## 6. Toggle

On/off switch control.

**States:** Off, on, disabled.

**Token usage:**
- Off: `background-tertiary` (`#E8E8E8`)
- On: `background-brand` (per-vertical)
- Disabled: `background-disable` (`#C0C0C0`)

---

## 7. SnackBar

Toast/notification feedback bar.

**Variants:** Info, success, warning, error.

**Token usage:**
- Info: `background-info` (`#306BD9`), `text-blank`
- Success: `background-success` (`#12A154`), `text-blank`
- Warning: `background-warning` (`#FB7328`), `text-blank`
- Error: `background-error` (`#F0325E`), `text-blank`

---

## 8. Slider

Range selection control.

**Token usage:**
- Track: `background-tertiary` (`#E8E8E8`)
- Active track: `background-brand` (per-vertical)
- Thumb: `background-brand` (per-vertical)

---

## 9. Tab

Tab navigation component.

**States:** Active, inactive, disabled.

**Token usage:**
- Active: `text-brand` (per-vertical), `border-brand` (per-vertical) underline
- Inactive: `text-secondary` (`#595959`)
- Typography: Label / Section (14px / bold 700 / 20px)

---

## 10. Drawer

Bottom or side panel overlay.

**Variants:** Bottom drawer, side drawer.

**Token usage:**
- Background: `background-primary` (`#FFFFFF`)
- Overlay: `background-overlay` (`#22222280`)
- Handle: `background-tertiary` (`#E8E8E8`)
- Border: `border-thin` (`#E8E8E8`)

---

## 11. Tooltips

Contextual help popover.

**Token usage:**
- Background: `background-inverted` (`#222222`)
- Text: `text-blank` (`#FFFFFF`)
- Arrow: matches background

---

## 12. Input Field

Text input with 13 variants.

**Variants:**
1. **Input** — standard text input
2. **Input with Placeholder** — text input with floating/inline placeholder
3. **Currency** — numeric input with currency prefix
4. **Dropdown** — select with chevron
5. **MultiSelectDropdown** — multi-select with tags/chips
6. **Search-input** — with `Search-outline` icon
7. **Text-area** — multi-line input
8. **Text-area with Placeholder** — multi-line with floating placeholder
9. **Input - Range** — min/max dual input
10. **Input-group** — combined label + input
11. **Input-chat** — chat message input (see also: Chat Field)
12. **Unit** — input with unit suffix (m², kg, etc.)
13. **Currency (v2)** — updated currency input variant

**Token usage:**
- Default border: `border-regular` (`#DDDDDD`)
- Focus border: `border-active` (per-vertical)
- Error border: `border-error` (`#F0325E`)
- Placeholder text: `text-tertiary` (`#8C8C8C`)
- Input text: `text-primary` (`#222222`)
- Helper text: `text-secondary` (`#595959`)
- Error text: `text-error` (`#F0325E`)

---

## 13. Date Picker

Calendar date selection component.

**Token usage:**
- Selected date: `background-brand` (per-vertical), `text-on-background`
- Today indicator: `border-brand` (per-vertical)
- Range: `background-brand-light` (per-vertical)
- Disabled: `text-disabled` (`#C0C0C0`)

---

## 14. Pagination

Page navigation component.

**Token usage:**
- Active page: `background-brand` (per-vertical), `text-on-background`
- Inactive page: `text-primary` (`#222222`)
- Disabled arrows: `icon-disabled` (`#C0C0C0`)
- Hover: `interaction-brand-light-hover` (per-vertical)

---

## 15. Icon Button

Standalone icon action button (no text label).

**Variants:** Primary, secondary, tonal, neutral, disabled.

**Token usage:** Same as Button, but without text — only icon. Uses `icon-on-background` for primary variant.

---

## 16. Bottom Button

Fixed-position CTA button at bottom of screen (sticky footer pattern).

**Variants:** Single button, dual button (primary + secondary side by side).

**Token usage:** Same as Button. Background container: `background-primary` with `border-thin` top border.

---

## 17. Top Navigation / Header

App header bar for inner pages.

**Description:** Header, Top Navigation, Page Title, App Wrapper, Appwrapper.

**Token usage:**
- Background: `background-appwrapper` (`#FFD400` all verticals)
- Text: `text-on-background` (per-vertical)
- Icons: `icon-on-background` (per-vertical)

---

## 18. Top Navigation / Main Screen

App header bar for main/home screen.

**Description:** Header, Top Navigation, App Wrapper, Appwrapper.

**Token usage:** Same as Top Navigation / Header.

---

## 19. Bottom Navigation

App bottom tab bar.

**Token usage:**
- Active icon: `icon-brand` (per-vertical)
- Active label: `text-brand` (per-vertical)
- Inactive icon: `icon-secondary` (`#595959`)
- Inactive label: `text-secondary` (`#595959`)
- Background: `background-primary` (`#FFFFFF`)
- Border top: `border-divider` (`#F4F4F4`)

---

## 20. Search Bar

Standalone search input component (distinct from Input-field/Search-input).

**Token usage:**
- Background: `background-secondary` (`#F4F4F4`)
- Icon: `icon-secondary` (`#595959`)
- Placeholder: `text-tertiary` (`#8C8C8C`)
- Focus border: `border-active` (per-vertical)

---

## 21. AI Pattern

AI-powered interaction pattern component.

**Use cases:** AI-generated suggestions, smart replies, AI-assisted features.

---

## 22. Chat Field

Dedicated chat message input component (separate from Input-field/Input-chat).

**Use cases:** Buyer-seller chat, customer support, in-app messaging.

**Token usage:**
- Background: `background-primary` (`#FFFFFF`)
- Border: `border-regular` (`#DDDDDD`)
- Send button: `icon-brand` (per-vertical)
- Attachment icons: `icon-secondary` (`#595959`)
