---
name: ux-review
description: >
  Review a Chợ Tốt design for UX quality — information architecture, usability, accessibility,
  and marketplace-specific patterns. Accepts a Figma link, screenshot, or design description and
  returns a structured review with severity-rated issues and concrete improvement suggestions.
  Use when the user says "review this design", "check UX", "UX review", "is this usable",
  "review trải nghiệm", "check IA", "information architecture", "accessibility check",
  "usability review", "critique this screen", "đánh giá UX", "review flow này",
  "có vấn đề gì về UX không", or when a design needs evaluation before finalising.
  This skill is built for Chợ Tốt's marketplace context — 4 verticals, buyer/seller journeys,
  mobile-first Vietnamese market. Always use this instead of generic design critique tools
  when reviewing Chợ Tốt designs.
metadata:
  version: "1.0.0"
  stage: "Design review / QA"
---

# UX Review — Chợ Tốt Design Quality Check

Evaluate a design against four UX quality layers: Information Architecture, Usability, Accessibility, and Marketplace UX Patterns. Every issue is rated by severity and comes with a concrete suggestion — not just "this is wrong" but "here's how to fix it."

## Why this matters at Chợ Tốt

In the Delta Force pipeline, designs go from Figma → spec → Claude Code → production fast. There's less room for "we'll catch it in QA." A UX issue that reaches production on Monday is live to millions of users by Tuesday. This review catches problems while they're still cheap to fix — in Figma, not in code.

## Input

Ask the user for:
- **Design to review** — Figma link, screenshot, or description
- **Context** — what screen/feature is this? What's the user trying to do?
- **Vertical** — GDS, PTY, JOB, VEH (affects which marketplace patterns apply)
- **Platform** — Web, App, or both
- **User role** — Buyer flow, Seller flow, or both

If Figma MCP is connected and a link is provided, pull the screenshot and design context automatically.

## Review Framework

Run all four layers. For each issue found, rate it:

| Severity | Meaning | Action |
|----------|---------|--------|
| 🔴 Critical | Blocks task completion or causes significant confusion | Must fix before ship |
| 🟡 Major | Degrades experience noticeably but user can work around it | Should fix this sprint |
| 🟢 Minor | Polish item, not blocking | Fix when convenient |

---

### Layer 1 — Information Architecture

Evaluate how information is structured, prioritised, and navigable.

**Content Hierarchy**
- Does the visual hierarchy match the importance hierarchy? The most important action/info should be the most visually prominent.
- Is there a clear primary action on this screen? If there are multiple CTAs competing for attention, that's a problem.
- Is the information grouped logically? Related items should be visually close. Unrelated items should have clear separation.

**Navigation & Wayfinding**
- Does the user know where they are? (breadcrumb, highlighted tab, page title)
- Does the user know where they can go? (visible navigation, clear links)
- Can the user get back? (back button, close, cancel — especially important in multi-step flows)
- For multi-step flows: is progress visible? (step indicator, progress bar)

**Content Density**
- Is there too much on this screen? The "squint test" — if you squint at the design, can you still identify the primary action?
- Are there elements that could be progressive-disclosed (show on demand) instead of shown upfront?
- On mobile: can the most important content be seen without scrolling?

**Chợ Tốt-specific IA checks:**
- Listing screens: Is price the most prominent info after the photo? (price is the #1 decision factor on Chợ Tốt)
- Search/filter: Can the user narrow results without excessive tapping? Each additional tap in a filter flow costs ~15% of users.
- Seller flow: Is the "đăng tin" (post ad) path obvious and short? Seller friction directly impacts supply.
- Cross-vertical: If this pattern exists in another vertical, is the IA consistent? (e.g., filter patterns should feel familiar across GDS, PTY, JOB, VEH)

---

### Layer 2 — Usability

Evaluate using Nielsen's 10 heuristics, contextualised for Chợ Tốt marketplace.

**1. Visibility of System Status**
- Loading: Does the user see feedback within 1 second of any action? (skeleton, spinner, progress)
- Submission: After posting an ad or sending a message, is there clear confirmation?
- Errors: Are error states visible and specific? ("Vui lòng nhập số điện thoại hợp lệ" not just "Lỗi")

**2. Match Between System and Real World**
- Language: Is the Vietnamese natural and conversational? Avoid technical jargon.
- Mental model: Does the flow match how a Vietnamese buyer/seller thinks about the transaction?
  - Buyer mental model: Browse → Compare → Contact seller → Negotiate → Meet
  - Seller mental model: Take photos → Set price → Describe item → Post → Manage inquiries
- Currency/number format: "1.200.000 đ" not "1,200,000 VND"

**3. User Control and Freedom**
- Can the user undo? (unsend message, edit posted ad, remove photo)
- Can the user exit without losing work? (save draft on "đăng tin" flow)
- Are destructive actions confirmed? ("Xóa tin?" with clear undo option)

**4. Consistency and Standards**
- Does this screen follow the same patterns as similar screens in the app?
- Are the same actions named the same way throughout? ("Liên hệ" vs "Gọi" vs "Nhắn tin" — pick one per context and stick with it)
- Do icons mean the same thing here as elsewhere in the app?

**5. Error Prevention**
- Form inputs: Are there input masks/constraints that prevent wrong formats? (phone: 10 digits, price: numbers only)
- Photo upload: Is there guidance on photo quality before the user uploads 10 bad photos?
- Price input: Is there a sanity check? (e.g., listing a motorbike for 500đ is probably a mistake)

**6. Recognition Rather Than Recall**
- Category selection: Can the user browse categories, or must they type and remember the exact name?
- Saved searches / recent views: Does the app remember what the user was looking at?
- Form fields: Are there helpful defaults or examples? ("VD: iPhone 15 Pro Max 256GB" in the title field)

**7. Flexibility and Efficiency**
- Power users: Can a seller who posts 50 ads/month do it efficiently? (templates, duplicate previous ad)
- First-time users: Is the "đăng tin" flow guided enough for someone posting their first ad?
- Search: Can users search by keyword, category, location, and price range without friction?

**8. Aesthetic and Minimalist Design**
- Is every element on this screen earning its space? Remove what doesn't help the user complete their task.
- On listing cards: photo, title, price, location, time — is there anything else that doesn't need to be there?

**9. Help Users Recognise, Diagnose, and Recover from Errors**
- Error messages: Do they say what went wrong AND what to do about it?
- Empty states: When there are no results, does the design suggest what to try differently?
- Network errors: Is there a clear retry mechanism? (especially important for Vietnamese mobile networks)

**10. Help and Documentation**
- For complex flows (e.g., "Đẩy tin", payment, premium features): is there contextual help?
- Are tooltips or info icons used for features that aren't self-explanatory?

---

### Layer 3 — Accessibility

Evaluate for real-world accessibility in the Vietnamese mobile market.

**Visual Accessibility**
- Colour contrast: Text on backgrounds meets WCAG AA (4.5:1 for normal text, 3:1 for large text). Pay special attention to:
  - White text on brand colours (PTY orange #FA6819, JOB blue #306BD9 — both pass. GDS yellow #FFD400 — fails for white text, which is why GDS uses dark text)
  - Light grey text (#8C8C8C) on white backgrounds — check ratio
  - Text over photos (listing cards with price overlay)
- Don't rely on colour alone to convey information (error = red + icon + text, not just red)

**Touch & Interaction**
- Touch targets: Minimum 44×44pt for all tappable elements. Common violations:
  - Small "×" close buttons
  - Tightly packed filter chips
  - Text links without enough padding
- Spacing between targets: At least 8pt gap between adjacent tappable elements to prevent mis-taps
- Gesture accessibility: If swipe is used (e.g., photo carousel), is there also a tap alternative? (dots, arrows)

**Screen Reader & Assistive Tech**
- Images: Do listing photos have meaningful alt text? (not "image1.jpg" but "Xe Honda Wave 2020")
- Icons: Do icon-only buttons have labels? (heart icon needs "Lưu tin" label for screen readers)
- Form inputs: Are labels associated with inputs? (not just placeholder text that disappears on focus)
- Reading order: Does the DOM order match the visual order?

**Situational Accessibility (Vietnam-specific)**
- Outdoor readability: Many Vietnamese users browse Chợ Tốt outdoors (markets, streets). Is contrast high enough for bright sunlight?
- One-handed use: On screens > 5.5", can the primary action be reached with one thumb? (bottom half of screen)
- Older users: Chợ Tốt's user base includes people 40-60+ selling household items. Is the font size readable? (minimum 14px for body text)
- Slow connections: Does the design degrade gracefully on 3G? (skeleton loading, progressive image loading, not a blank screen)

---

### Layer 4 — Marketplace UX Patterns

Evaluate patterns specific to C2C/classified marketplace UX.

**Trust & Safety Signals**
- Seller credibility: Is seller verification status (badge, reviews, response rate) visible before the buyer initiates contact?
- Photo authenticity: Does the design encourage real photos? (camera-first upload, not gallery-first)
- Price transparency: Is the price unambiguous? "Thương lượng" (negotiable) should be clearly marked, not just an empty price field.
- Scam indicators: Does the design help users spot suspicious listings? (too-good-to-be-true prices, stock photos)

**Conversion Friction**
- Listing-to-contact: How many taps from viewing a listing to contacting the seller? Target: ≤ 2 taps.
- Post-ad completion rate: Count the number of required fields. Each additional required field reduces completion by ~10%.
- Registration wall: Is the user forced to register before they can do something valuable? (browsing should be free, contacting may require login)

**Supply vs Demand UX**
- Seller experience: Posting an ad should feel as easy as posting on social media. If it takes > 3 minutes, the flow is too complex.
- Buyer experience: Finding the right listing should feel like browsing, not searching a database. Visual browsing > text-heavy lists.
- Both sides: After a transaction, is there a prompt to rate/review? (builds marketplace trust loop)

**Vertical-Specific Patterns**

| Vertical | Key UX considerations |
|----------|----------------------|
| GDS (Goods) | Quick browse, impulse-buy feel. Photo is king. Price comparison is fast. |
| PTY (Property) | High-consideration purchase. Needs detailed filters (area, rooms, price range). Map view important. Multiple photos expected. |
| JOB (Jobs) | Two distinct users (employer/jobseeker). Application flow must be simple. Salary transparency matters. |
| VEH (Vehicle) | Technical specs matter (year, km, engine). Buyers compare side-by-side. Trust signals extra important (vehicle history, inspection). |

---

## Output Format

After reviewing all 4 layers, produce this structured report:

```markdown
# UX Review: [Screen/Feature Name]

**Vertical:** [GDS/PTY/JOB/VEH] | **Platform:** [Web/App] | **User:** [Buyer/Seller/Both]
**Reviewed:** [date] | **Designer:** [name]

## Summary

[2-3 sentences: overall assessment. Is this ready to ship? What's the biggest concern?]

**Score: [X] / 20** (5 points per layer, see scoring below)

---

## 🔴 Critical Issues (must fix)

### [Issue title]
**Layer:** [IA / Usability / Accessibility / Marketplace]
**Where:** [specific element or area in the design]
**Problem:** [what's wrong and why it matters to the user]
**Suggestion:** [concrete fix, referencing DS components if applicable]

---

## 🟡 Major Issues (should fix)

### [Issue title]
**Layer:** [IA / Usability / Accessibility / Marketplace]
**Where:** [specific element or area]
**Problem:** [description]
**Suggestion:** [concrete fix]

---

## 🟢 Minor Issues (polish)

- [Issue]: [one-line description + suggestion]
- [Issue]: [one-line description + suggestion]

---

## ✅ What's Working Well

[List 2-3 things the design does well — positive feedback matters for team morale and helps the designer know what to keep]

---

## Layer Scores

| Layer | Score | Notes |
|-------|-------|-------|
| Information Architecture | /5 | [one-line summary] |
| Usability | /5 | [one-line summary] |
| Accessibility | /5 | [one-line summary] |
| Marketplace Patterns | /5 | [one-line summary] |

### Scoring Guide
- 5: Excellent — no issues found
- 4: Good — minor issues only
- 3: Acceptable — some major issues but fundamentally sound
- 2: Needs work — critical issues present
- 1: Redesign needed — fundamental problems in this layer
```

## Scoring Calibration

To keep scores consistent across reviews, use these anchors:

**Information Architecture**
- 5: Clear hierarchy, obvious primary action, user always knows where they are
- 3: Hierarchy mostly clear but some competing elements or unclear navigation
- 1: User would be confused about what to do or where to look first

**Usability**
- 5: Follows all heuristics, error prevention in place, efficient for both new and returning users
- 3: Most heuristics followed but some gaps in error handling or efficiency
- 1: Multiple heuristic violations that would cause user frustration or task failure

**Accessibility**
- 5: Meets WCAG AA, good touch targets, works in Vietnamese mobile contexts
- 3: Most contrast ratios pass but some touch target or labelling issues
- 1: Significant contrast failures, small touch targets, no alt text

**Marketplace Patterns**
- 5: Trust signals present, conversion friction minimal, vertical-appropriate UX
- 3: Basic marketplace patterns present but missing some trust or efficiency optimisations
- 1: Missing critical trust signals, high friction, or patterns that don't fit the vertical

## Rules

1. **Be specific, not vague.** "The CTA is unclear" → "The 'Liên hệ' button is the same visual weight as 'Lưu tin', making it unclear which is the primary action. Make 'Liên hệ' a primary button and 'Lưu tin' an icon-only secondary."
2. **Reference DS components in suggestions.** When suggesting a fix, reference the exact Chợ Tốt DS component. "Use Button/primary for the CTA" not "make it stand out more."
3. **Always include positives.** A review that's only negative is demoralising and less effective. Highlight what works.
4. **Prioritise by user impact.** A confusing primary CTA is more critical than a slightly-off border radius.
5. **Consider the Vietnamese user.** Language, cultural context, device usage patterns, network conditions — these aren't edge cases, they're the default.
6. **Don't redesign — review.** Flag issues and suggest directions. The designer makes the final design decision.
