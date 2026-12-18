---
name: North
description: Warm, quiet interfaces with light surfaces and a single dark navigation region.
colors:
  pale-pebble: "#efeeeb"
  paper: "#fdfdfa"
  linen: "#e7e5de"
  lichen: "#d0d0c7"
  pebble: "#808179"
  moss: "#61655b"
  ink: "#1f241f"
  oak: "#7e5b3b"
  hedgerow: "#1c3929"
  hedgerow-raised: "#304c3c"
  hedgerow-muted: "#b4c2b6"
  fern: "#376441"
  ochre: "#84652b"
typography:
  page-title:
    fontFamily: "Onest, system-ui, sans-serif"
    fontSize: "42px"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: "-0.8px"
  page-title-compact:
    fontFamily: "Onest, system-ui, sans-serif"
    fontSize: "28px"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: "-0.6px"
  heading:
    fontFamily: "Onest, system-ui, sans-serif"
    fontSize: "20px"
    fontWeight: 700
    lineHeight: "28px"
  body:
    fontFamily: "Onest, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: "24px"
  small:
    fontFamily: "Onest, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: "18px"
  caption:
    fontFamily: "Onest, system-ui, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: "16px"
rounded:
  bar: "2px"
  segment: "4px"
  control: "6px"
  card: "8px"
  sheet: "12px"
  pill: "999px"
spacing:
  space-1: "4px"
  space-2: "8px"
  space-3: "12px"
  space-4: "16px"
  space-5: "24px"
  space-6: "32px"
  space-7: "48px"
components:
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
    rounded: "{rounded.control}"
    padding: "0 16px"
    height: "44px"
  button-primary-hover:
    backgroundColor: "color-mix(in srgb, #1f241f 85%, #fdfdfa)"
  button-primary-disabled:
    backgroundColor: "{colors.linen}"
    textColor: "{colors.moss}"
  button-outline:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "0 16px"
    height: "44px"
  button-outline-hover:
    backgroundColor: "{colors.pale-pebble}"
  button-small:
    typography: "{typography.small}"
    padding: "0 12px"
    height: "44px"
  button-quiet:
    textColor: "{colors.ink}"
    padding: "0 8px"
    height: "44px"
  button-icon:
    rounded: "{rounded.control}"
    size: "44px"
  card:
    backgroundColor: "{colors.paper}"
    rounded: "{rounded.card}"
    padding: "12px 16px"
  field:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.control}"
    height: "44px"
  choice:
    backgroundColor: "{colors.paper}"
    rounded: "{rounded.control}"
    padding: "8px 12px"
    height: "44px"
  nav-item-selected:
    backgroundColor: "{colors.hedgerow-raised}"
    textColor: "{colors.paper}"
    rounded: "{rounded.control}"
  tab-icon:
    rounded: "{rounded.control}"
    width: "56px"
    height: "28px"
  tab-icon-selected:
    backgroundColor: "{colors.hedgerow-raised}"
    textColor: "{colors.paper}"
  nav-count-badge:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.hedgerow}"
    rounded: "{rounded.pill}"
    height: "18px"
  segmented:
    backgroundColor: "{colors.linen}"
    rounded: "{rounded.control}"
    padding: "2px"
  segmented-option-selected:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    height: "44px"
  sheet:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sheet}"
    width: "560px"
---

# Design System: North

Open [preview.html](preview.html) locally for the component gallery. Use [tokens.css](tokens.css) for the CSS custom properties and [COMPONENTS.md](COMPONENTS.md) for reusable markup, states and accessibility guidance.

## Overview

**Light Walls, Painted Joinery**

North pairs plaster-pale walls and paper surfaces with warm stone edges and a single deep bottle-green navigation region. The result feels like a calm, well-made room. Typography, alignment and visible gaps give the content its structure.

The portable system follows North’s committed visual foundation. A phone presents the same content in a single column, and a wider screen can place related content beside it.

- Onest throughout, with three text weights.
- Hedgerow for navigation and Ink for actions.
- Fine warm borders, tailored corners and restrained shadows.
- Words and icons alongside assessment colour.

## Colors

| Role | Colours and use |
| --- | --- |
| Light surfaces | Pale pebble for the page and row hover, Paper for fields, cards and sheets. |
| Edges and tracks | Lichen for outer edges, Linen for inner dividers, tracks and the segmented tray, Pebble for control outlines. |
| Text and actions | Ink for main text, figures, filled actions and light-surface focus. Moss for supporting text and placeholders. |
| Navigation | Hedgerow for the navigation surface, Hedgerow raised for the current destination and Hedgerow muted for resting labels. Paper gives selected text and focus contrast. |
| Progress and assessment | Oak for progress, Fern for a positive assessment and Ochre for attention and field errors. |

**The One Joinery Rule.** Reserve Hedgerow for the navigation region. Use Ink for actions on light surfaces.

**The Assessment Colour Rule.** Use Fern and Ochre alongside an icon and words for a section’s assessment. Keep individual figures and item states in Ink. Field errors use an Ochre border and icon with Ink guidance.

## Typography

Use the bundled Onest variable font with system-ui and sans-serif fallbacks. The font files cover Latin and Latin Extended and carry the [SIL Open Font License](fonts/OFL.txt).

| Role | Size / line height | Weight | Use |
| --- | --- | --- | --- |
| Page title | 28–42 px / 1.1 | 400 | Page heading |
| Heading | 20 / 28 px | 700 | Section and sheet titles |
| Body | 16 / 24 px | 400, 600 | Content, labels, controls and figures |
| Small | 13 / 18 px | 400, 600 | Supporting lines, compact controls and statuses |
| Caption | 12 / 16 px | 600 | Compact annotations |

**The Figures Rule.** Use lining figures. Add tabular figures for aligned columns and values that change in place. Set numeric variants after any CSS font shorthand.

## Layout

- Use the 4, 8, 12, 16, 24, 32 and 48px spacing scale. Leave 8px from a section heading to the first item and use 12px by 16px card insets.
- Below 768px, use one content column, 16px gutters (20px from 641px) and a 60px bottom navigation bar plus the safe area.
- From 768px, the expanded navigation is 232px wide and the page uses 48px side gutters inside a 1208px maximum width. A compact navigation rail is 68px wide.
- From 1180px, a 320px supporting panel can sit beside the main content. Use a Lichen divider and 32px inset. Keep notes to about 60ch.
- Group trackers in one surface on phones. At wider sizes give each tracker a card and use 16px between columns where each card can be at least 280px.

## Elevation & Depth

Paper on Pale pebble and a Lichen edge define cards, rows and fields.

| Depth | Value | Use |
| --- | --- | --- |
| Pop | `0 8px 24px #12241c30` | Floating menu or transient feedback |
| Dialog | `0 16px 60px #12241c30` | Centred sheet with a `#12241c66` scrim |
| Control | `0 1px 3px #28382a24` | Selected segment on a Linen tray |

## Shapes

Cards have 8px corners, controls 6px, segment inserts 4px, tracks 2px and sheets 12px. A bottom sheet rounds its top corners. Count badges can use the 999px pill radius. Use a 1px edge for ordinary borders, a 2px Ink edge for a selected choice and a 2px Ochre edge for an invalid field. Take the extra border width from padding to preserve alignment.

Use a 2px focus outline with a 2px offset in Ink, or Paper on Hedgerow. Inset it on an interactive row that reaches the card edge. Keep targets at least 44px high and icon-only controls at least 44px square.

## Components

| Pattern | Anatomy |
| --- | --- |
| Buttons | Ink filled primary, Paper outline secondary, quiet text and named icon buttons. |
| Fields | Label above a Paper input. Place guidance below, with an icon and a specific recovery message for errors. |
| Choice and segmented control | A chosen outline option has a 2px Ink edge and tick. A selected segment is Paper above a Linen tray. |
| Cards, rows and trackers | Paper surface, Lichen edge, Linen between records, aligned name and value. A tracker adds a 4px Oak-on-Linen bar, with an optional 2 × 10px Ink marker and a supporting line. |
| Navigation | Hedgerow sidebar or bottom bar. Selected shape in Hedgerow raised, text in Paper, resting labels in Hedgerow muted. |
| Sheet | Paper modal with a labelled header, scrolling body and fixed action footer. Centre it on desktop and dock it to the bottom on phones. |

## Do's and Don'ts

- **Do** use one Ink primary action per step.
- **Do** pair status with words and an icon.
- **Do** write dates in full, such as “9 November”.
- **Do** check the layout at 375 × 812 and 1440 × 900.
- Reserve shadows for floating surfaces and the selected segment.
- Reserve pill shapes for count badges.
- Start with the heading itself and put any supporting text underneath.
