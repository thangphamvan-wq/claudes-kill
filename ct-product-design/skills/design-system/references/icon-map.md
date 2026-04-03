# Icon System — Complete Mapping

Source: Figma DS v3.0 file `DfQM6G9p8PSNEoOzNGRjWD`, page node `35:8818`.

---

## Naming Convention

```
{IconName}-{style}
```

- **Styles:** `fill`, `outline`, `duotone` (rare), `circle` (Chevron family), `active-fill` (Heart, Bookmark)
- **Size:** All icons are **24×24** px
- **Casing:** PascalCase for icon name, lowercase for style suffix
- **Exceptions:** Some icons use lowercase throughout (e.g. `insert-outline`, `tag-fill`, `car-fill`)

### Common Gotchas

| Label in Figma | Actual Component Name | Note |
|---|---|---|
| Current location | `CurrentLocation-fill/outline` | Space removed in component name |
| Ticket percent | `Ticket-percent-fill/outline` | Hyphenated in component |
| Shopping cart | `shoppingcart-fill/outline` | Lowercased, no space |
| Live stream | `livestream-fill/outline` | Lowercased, no space |
| Camera number | `camera-fill/camera-outine` | **Typo in Figma**: `outine` not `outline` |
| Minor | `minus-fill/minus-outline` | Label says Minor, component says minus |
| arrowrefresh | `arrowswitch-outline/fill` | Label ≠ component name |
| Volume | `Volume-mute-fill/outline` | Mute variant only |
| Volume - mute | `Volume-fill/Volume-mute-outline` | Mixed naming |
| Smartphone | `Smartphone-fill/Smartphone-stroke` | Uses `stroke` instead of `outline` |
| Sort | `Sort-Ascending/Default/Descending` | 3 directional variants, no fill/outline |
| Verified Shop | `Verified Shop` | Single variant, no fill/outline |

---

## General Icons (137 icons)

### Standard fill + outline (most icons)

| Icon | fill | outline | Extra variants |
|---|---|---|---|
| Arrowup | `Arrowup-fill` | `Arrowup-outline` | |
| Arrowdown | `Arrowdown-fill` | `Arrowdown-outline` | |
| Arrowleft | `Arrowleft-fill` | `Arrowleft-outline` | |
| Arrowright | `Arrowright-fill` | `Arrowright-outline` | |
| DoubleArrowup | `DoubleArrowup-fill` | `DoubleArrowup-outline` | |
| DoubleArrowdown | `DoubleArrowdown-fill` | `DoubleArrowdown-outline` | |
| Chevrondown | `Chevrondown-fill` | `Chevrondown-outline` | `Chevrondown-circle`, `Chevrondown-circle-outline` |
| Chevronup | `Chevronup-fill` | `Chevronup-outline` | `Chevronup-circle-fill`, `Chevronup-circle-outline` |
| Chevronleft | `Chevronleft-fill` | `Chevronleft-outline` | `Chevronleft-circle-fill`, `Chevronleft-circle-outline` |
| Chevronright | `Chevronright-fill` | `Chevronright-outline` | `Chevronright-circle-fill`, `Chevronright-circle-outline` |
| Check | `Check-fill` | `Check-outline` | |
| CircleCheck | `CircleCheck-fill` | `CircleCheck-outline` | |
| Close | `Close-fill` | `Close-outline` | |
| Plus | `Plus-fill` | `Plus-outline` | |
| Minor (minus) | `minus-fill` | `minus-outline` | |
| Search | `Search-fill` | `Search-outline` | |
| Filter | `Filter-fill` | `Filter-outline` | |
| Edit | `Edit-fill` | `Edit-outline` | |
| Trashbin | `Trashbin-fill` | `Trashbin-outline` | |
| Duplicate | `Duplicate-fill` | `Duplicate-outline` | |
| Download | `Download-fill` | `Download-outline` | |
| Upload | `Upload-fill` | `Upload-outline` | |
| Share | `Share-fill` | `Share-outline` | |
| Gridview | `Gridview-fill` | `Gridview-outline` | |
| Listview | `Listview-fill` | `Listview-outline` | |
| Morevertical | `Morevertical-fill` | `Morevertical-outline` | |
| Verticalnavigation | `Verticalnavigation-fill` | `Verticalnavigation-outline` | |
| Ellipsis | `Ellipsis-fill` | `Ellipsis-outline` | |
| Menu | `Menu-fill` | `Menu-outline` | |
| Setting | `Setting-fill` | `Setting-outline` | |
| Info | `Info-fill` | `Info-outline` | |
| Help | `Help-fill` | `Help-outline` | |
| Warning | `Warning-fill` | `Warning-outline` | |
| Report | `Report-fill` | `Report-outline` | |
| Notification | `Notification-fill` | `Notification-outline` | |
| Alarm | `Alarm-fill` | `Alarm-outline` | |
| Heart | `Heart-fill` | `Heart-outline` | `Heart-active-fill` |
| Star | `Star-fill` | `Star-outline` | |
| Circlestar | `Circlestar-fill` | `Circlestar-outline` | |
| Like | `Like-fill` | `Like-outline` | |
| Bookmark | `Bookmark-fill` | `Bookmark-outline` | `Bookmark-active-fill` |
| Comment | `Comment-fill` | `Comment-outline` | |
| Chat | `Chat-fill` | `Chat-outline` | `Chat-duotone` |
| SMS | `SMS-fill` | `SMS-outline` | |
| Mail | `Mail-fill` | `Mail-outline` | |
| Send | `send-fill` | `send-outline` | `send-duotone` |
| Phone | `Phone-fill` | `Phone-outline` | |
| Phonecall | `Phonecall-fill` | `Phonecall-outline` | |
| User | `User-fill` | `User-outline` | `User-duotone` |
| Profile | `Profile-fill` | `Profile-outline` | |
| Addfriend | `Addfriend-fill` | `Addfriend-outline` | |
| Groupofuser | `Groupofuser-fill` | `Groupofuser-outline` | |
| Lock | `Lock-fill` | `Lock-outline` | |
| Hide | `Hide-fill` | `Hide-outline` | |
| Unhide | `Unhide-fill` | `Unhide-outline` | |
| Shieldplus | `Shieldplus-fill` | `Shieldplus-outline` | |
| Shieldcheck | `Shieldcheck-fill` | `Shieldcheck-outline` | |
| Location | `Location-fill` | `Location-outline` | |
| CurrentLocation | `CurrentLocation-fill` | `CurrentLocation-outline` | |
| House | `House-fill` | `House-outline` | `home-duotone` |
| Building | `Building-fill` | `Building-outline` | |
| Shop | `Shop-fill` | `Shop-outline` | |
| Calendar | `Calendar-fill` | `Calendar-outline` | |
| Clock | `Clock-fill` | `Clock-outline` | |
| Hourglass | `Hourglass-fill` | `Hourglass-outline` | |
| Camera | `Camera-fill` | `Camera-outline` | |
| Image | `Image-fill` | `Image-outline` | |
| Video | `video-fill` | `video-outline` | |
| Play | `play-fill` | `play-outline` | |
| Pause | `pause-fill` | `pause-outline` | |
| Livestream | `livestream-fill` | `livestream-outline` | |
| Minimize | `minimize-fill` | `minimize-outline` | |
| Maximize | `maximize-fill` | `maximize-outline` | |
| Volume | `Volume-mute-fill` | `Volume-mute-outline` | |
| Volume mute | `Volume-fill` | `Volume-mute-outline` | |
| Speaker | `Speaker-fill` | `Speaker-outline` | |
| Headphone | `Headphone-fill` | `Headphone-outline` | |
| Wallet | `Wallet-fill` | `Wallet-outline` | |
| Money | `Money-fill` | `Money-outline` | |
| Cardpayment | `Cardpayment-fill` | `Cardpayment-outline` | |
| Cardinfo | `Cardinfo-fill` | `Cardinfo-outline` | |
| Globalpayment | `Globalpayment-fill` | `Globalpayment-outline` | |
| Fee | `Fee-fill` | `Fee-outline` | |
| Ticket percent | `Ticket-percent-fill` | `Ticket-percent-outline` | |
| Shopping cart | `shoppingcart-fill` | `shoppingcart-outline` | |
| Tag | `tag-fill` | `tag-outline` | `tag-duotone` |
| Gift | `Gift-fill` | `Gift-outline` | |
| Promotion | `Promotion-fill` | `Promotion-outline` | |
| Medal | `Medal-fill` | `Medal-outline` | |
| Certificate | `Certificate-fill` | `Certificate-outline` | |
| Verify | `Verify-fill` | `Verify-outline` | |
| Delivery | `Delivery-fill` | `Delivery-outline` | |
| Car | `car-fill` | `car-outline` | |
| Package | `Package-fill` | `Package-outline` | |
| Scan | `scan-fill` | `scan-outline` | |
| Click | `Click-fill` | `Click-outline` | |
| Insert | `insert-fill` | `insert-outline` | |
| Retry | `Retry-fill` | `Retry-outline` | |
| Recurring | `recurring-fill` | `recurring-outline` | |
| Sparkle | `Sparkle-fill` | `Sparkle-outline` | |
| MagicWand | `MagicWand-fill` | `MagicWand-outline` | |
| Feedback | `Feedback-fill` | `Feedback-outline` | |
| Sellfaster | `Sellfaster-fill` | `Sellfaster-outline` | |
| Bump | `Bump-fill` | `Bump-outline` | |
| Bumpdays | `Bumpdays-fill` | `Bumpdays-outline` | |
| CTFeed | `CTFeed-fill` | `CTFeed-outline` | |
| Dashboard | `Dashboard-fill` | `Dashboard-outline` | |
| Addashboard | `Addashboard-fill` | `Addashboard-outline` | |
| Sellerinfo | `Sellerinfo-fill` | `Sellerinfo-outline` | |
| SDA | `SDA-fill` | `SDA-outline` | |
| Unpublish | `Unpublish-fill` | `Unpublish-outline` | |
| Note | `Note-fill` | `Note-outline` | |
| Pin | `Pin-fill` | `Pin-outline` | |
| Cupid | `Cupid-fill` | `Cupid-outline` | |
| Suitcase | `Suitcase-fill` | `Suitcase-outline` | |
| Handbag | `Handbag-fill` | `Handbag-outline` | |
| Device | `Device-fill` | `Device-outline` | |
| Smartphone | `Smartphone-fill` | `Smartphone-stroke` | |
| Logout | `Logout-fill` | `Logout-outline` | |
| Boyface | `Boyface-fill` | `Boyface-outline` | |
| Facebook | `Facebook-fill` | `Facebook-outline` | |
| lightningon | `lightningon-fill` | `lightningon-outline` | |
| lightningoff | `lightningoff-fill` | `lightningoff-outline` | |
| lightningauto | `lightningauto-fill` | `lightningauto-outline` | |
| arrowrefresh | `arrowswitch-fill` | `arrowswitch-outline` | |

### Special variants (non-standard naming)

| Icon | Variants | Notes |
|---|---|---|
| Sort | `Sort-Ascending`, `Sort-Default`, `Sort-Descending` | 3 directional states |
| Verified Shop | `Verified Shop` | Single variant only |
| Dongtot | `Dongtot-fill` | Fill only |
| GoiPro | `GoiPro-fill` | Fill only |
| Partner Badge | `Partnerbadge-fill` | Fill only |
| Zalo | `Zalo-fill` | Fill only (brand) |
| Google | `google-fill` | Fill only (brand) |
| Apple | `apple-fill` | Fill only (brand) |

---

## PTY (Property) Vertical Icons (21 icons)

All follow pattern: `pty-{name}-fill` / `pty-{name}-outline`

| Icon | fill | outline |
|---|---|---|
| Price m2 | `pty-pricem2-fill` | `pty-pricem2-outline` |
| Apartment Type | `pty-apartmenttype-fill` | `pty-apartmenttype-outline` |
| Property Status | `pty-propertystatus-fill` | `pty-propertystatus-outline` |
| Rooms | `pty-rooms-fill` | `pty-rooms-outline` |
| Living Size | `pty-livingsize-fill` | `pty-livingsize-outline` |
| House Type | `pty-housetype-fill` | `pty-housetype-outline` |
| Deposit | `pty-deposit-fill` | `pty-deposit-outline` |
| Direction | `pty-direction-fill` | `pty-direction-outline` |
| Size | `pty-size-fill` | `pty-size-outline` |
| Land Type | `pty-landtype-fill` | `pty-landtype-outline` |
| Ad Type | `pty-adtype-fill` | `pty-adtype-outline` |
| Toilets | `pty-toilets-fill` | `pty-toilets-outline` |
| Length | `pty-length-fill` | `pty-length-outline` |
| Property Legal Document | `pty-propertylegaldocument-fill` | `pty-propertylegaldocument-outline` |
| Commercial Type | `pty-commercialtype-fill` | `pty-commercialtype-outline` |
| PTY Characteristics | `pty-ptycharacteristics-fill` | `pty-ptycharacteristics-outline` |
| Balcony Direction | `pty-balconydirection-fill` | `pty-balconydirection-outline` |
| Furnishing Sell | `pty-furnishingsell-fill` | `pty-furnishingsell-outline` |
| Blocks | `pty-block-fill` | `pty-block-outline` |
| Floors | `pty-floors-fill` | `pty-floors-outline` |
| Floor number | `pty-floornumber-fill` | `pty-floornumber-outline` |

---

## Category Icons (Bigcate)

Category homepage illustrations — image-based, not vector components. Organized by vertical × platform:

| Frame | Vertical | Platform |
|---|---|---|
| cate-gds-web | GDS | Web |
| cate-gds-app | GDS | App |
| cate-gds-app-1line | GDS | App (single row) |
| cate-veh | VEH | Web |
| cate-veh-app | VEH | App |
| cate-job | JOB | Web + App |
| cate-elt | ELT | Web |
| cate-elt-app | ELT | App |
| cate-pty-app | PTY | App |

These are raster/illustration icons used on homepage category grids. Export as PNG from Figma, not SVG.

---

## Implementation Checklist

When implementing icons in code:

1. **Use exact component names** — match the Figma component name, not the label text
2. **Watch for casing mismatches** — some icons are PascalCase (`Arrowup-fill`), others lowercase (`car-fill`)
3. **Check for known typos** — `camera-outine` (missing 'l'), `Smartphone-stroke` (not `outline`)
4. **Vertical icons use prefix** — PTY icons always start with `pty-`
5. **Default to outline style** — use `outline` for default/inactive states, `fill` for active/selected states
6. **Duotone is rare** — only User, Chat, Send, Tag, House have duotone variants
7. **Brand icons are fill-only** — Zalo, Google, Apple, Facebook have only fill variants
