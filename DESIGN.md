---
name: North
description: Warm, quiet interfaces with light surfaces and dark green navigation.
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
  warning: "#8a5a14"
  warning-surface: "#fff3db"
  critical: "#a54232"
  critical-surface: "#fbf0ed"
  placeholder: "#f5f7f2"
  nav-dot: "#bc653d"
typography:
  title:
    fontFamily: "Onest, system-ui, sans-serif"
    fontSize: "28px"
    fontWeight: 700
    lineHeight: "35px"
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
  next-card:
    backgroundColor: "{colors.hedgerow}"
    textColor: "{colors.paper}"
    rounded: "{rounded.card}"
    padding: "24px"
  nav-item:
    textColor: "{colors.pale-pebble}"
    rounded: "{rounded.control}"
    padding: "8px"
    height: "46px"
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
    padding: "0 8px"
    height: "22px"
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
  menu:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "4px"
  notice:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sheet}"
    padding: "12px 16px"
  notice-warning:
    backgroundColor: "{colors.warning-surface}"
  notice-critical:
    backgroundColor: "{colors.critical-surface}"
  toast:
    backgroundColor: "{colors.hedgerow}"
    textColor: "{colors.paper}"
    typography: "{typography.small}"
    rounded: "{rounded.sheet}"
    padding: "8px 16px"
---

# Design System: North

Open [preview.html](preview.html) locally for a sample dashboard and the component gallery. Use [tokens.css](tokens.css) for the CSS custom properties and [COMPONENTS.md](COMPONENTS.md) for reusable markup, states and accessibility guidance.

## Overview

**Light Walls, Painted Joinery**

North pairs plaster-pale walls and paper surfaces with warm stone edges and deep bottle-green navigation, like painted joinery. The result feels like a calm, well-made room. Typography, alignment and visible gaps give the content its structure, so not everything needs a card, icon or badge.

- Onest throughout, with three text weights.
- Hedgerow for navigation and the one next thing to do. Ink for actions.
- Fine warm borders, tailored corners and restrained shadows.
- Words and icons alongside assessment colour.

### Page principles

1. **One thing leads.** Give a page at most one dark card, for the next thing to do. With nothing to do, a plain line says so.
2. **Width has a job.** A wide screen puts different questions side by side. A phone takes the same content one section at a time.
3. **Say what it means.** Put the reading in words as well as in bars and charts, and say when information is missing.
4. **Act in place.** Confirm an action where it was done and offer Undo.
5. **Say each thing once.** Leave out a label, heading or link that repeats its neighbour.

## Colors

| Role | Colours and use |
| --- | --- |
| Light surfaces | Pale pebble for the page and row hover, Paper for fields, cards, menus and sheets. |
| Edges and tracks | Lichen for outer edges, Linen for inner dividers, tracks and the segmented tray, Pebble for control outlines. |
| Text and actions | Ink for main text, figures, filled actions and light-surface focus. Moss for supporting text, placeholders and chevrons. |
| Navigation | Hedgerow for the surface and Hedgerow raised for the current destination. Pale pebble for sidebar labels, Hedgerow muted for resting phone labels and secondary text, Paper for selected text, counts and focus. A small orange dot stands for a count on the compact rail. |
| Progress and assessment | Oak for progress, Fern for a positive assessment and Ochre for attention and field errors. |
| Page notices | Warning and Critical, each with its pale surface, for news about the page as a whole, such as a failed save. |

**The One Joinery Rule.** Keep Hedgerow for the navigation, the one next-thing card and a passing toast. Use Ink for actions on light surfaces.

**The Assessment Colour Rule.** Use Fern and Ochre alongside an icon and words for a whole section’s assessment. Keep individual figures, item states and “Not up to date” in Ink. Field errors use an Ochre border and icon with Ink guidance.

## Typography

Use the bundled Onest variable font with system-ui and sans-serif fallbacks. The font files cover Latin and Latin Extended and carry the [SIL Open Font License](fonts/OFL.txt).

| Role | Size / line height | Weight | Use |
| --- | --- | --- | --- |
| Title | 28 / 35 px | 700 | The page’s name, such as its month |
| Heading | 20 / 28 px | 700 | Section and sheet titles, and an overview’s main figures |
| Body | 16 / 24 px | 400, 600 | Content; 600 for labels, names, figures, statuses and buttons |
| Small | 13 / 18 px | 400, 600 | Supporting lines, notes, tabs, compact controls and phone navigation |
| Caption | 12 / 16 px | 600 | Compact annotations |

Use 700 for selected navigation and tabs. Text in a notice is 14px.

**The Figures Rule.** Use lining figures. Add tabular figures only for aligned columns and values that change in place. Set numeric variants after any CSS font shorthand.

## Layout

Use the 4, 8, 12, 16, 24, 32 and 48px spacing scale.

| Width | Page |
| --- | --- |
| Below 768px | One column with 16px gutters (20px from 641px) and a 60px bottom bar plus the safe area. An overview shows one section at a time under [section tabs](COMPONENTS.md#section-tabs). |
| From 768px | A navigation rail 68px wide, or a 232px sidebar. 48px side gutters inside a 1208px maximum width. |
| From 1100px | An overview puts what is coming up, 300 to 360px wide, beside its sections. |
| From 1180px | A list can have a 320px supporting panel: 48px from the list, then a Lichen divider and a 32px inset. |
| From 1280px | The sidebar starts expanded. People can collapse or expand it at any width from 768px. |
| From 1380px | An overview has three columns, 32px apart, inside a 1504px maximum width. |

- Start the page header 32px from the top. Leave 24px from it to the first heading’s line, and 16px from a heading’s line to its card.
- Leave 32px between sections on phones and 48px on wider screens.
- Pad cards 12px by 16px inside their border. End a section’s status or total on the same right edge as the figures in the card below.
- Put trackers for one section in one card at every width. Separate tracker cards suit a supporting panel or a wide gap beneath a list, each at least 280px wide and 16px apart.
- Below 1180px the supporting panel follows the list.
- A list beside a supporting panel is 744px wide. Keep notes to about 60ch.
- Let a list choose its layout from its card’s width, not the screen’s.

On phones the title row stays pinned, with the page’s ⋯ and account. The date and what the figures are based on scroll away, then the section tabs pin beneath the title. Nothing pinned changes size.

## Elevation & Depth

Paper on Pale pebble and a Lichen edge define cards, rows and fields.

| Depth | Value | Use |
| --- | --- | --- |
| Pop | `0 8px 24px #12241c30` | Menu or toast |
| Dialog | `0 16px 60px #12241c30` | Centred sheet with a `#12241c66` scrim |
| Control | `0 1px 3px #28382a24` | Selected segment on a Linen tray, or the current item in a page’s own navigation |

## Shapes

Cards and menus have 8px corners, controls 6px, segment inserts 4px and tracks 2px. Sheets, notices and toasts have 12px. A bottom sheet rounds its top corners. Count badges use the 999px pill radius. Use a 1px edge for ordinary borders, a 2px Ink edge for a selected choice and a 2px Ochre edge for an invalid field. Take the extra border width from padding to preserve alignment.

Use a 2px focus outline with a 2px offset in Ink, or Paper on Hedgerow. Inset it on an interactive row that reaches the card edge, and sit it on the edge of an invalid field. Keep targets at least 44px high and icon-only controls at least 44px square. A target can overhang the space around its text rather than add to it.

Icons in content are 16px with a 1.75px stroke. Navigation icons are 22px.

## Motion

Content rises in once when it shows: 8px up and from clear, over 0.8 seconds. Pinned rows stay still. A bottom sheet slides up and an edge sheet slides in over 0.18 seconds. Answer a press at once, and hold a loading placeholder back for 0.25 seconds so a quick load never flashes it. With reduced motion, nothing moves.

## Components

| Pattern | Anatomy |
| --- | --- |
| Page header | Title or title menu, the date, what the figures are based on, then the page’s actions on the right. |
| Section | Heading with a status or total on the right. Section tabs take its place on phones. |
| Buttons | Ink filled primary, Paper outline secondary, quiet text and named icon buttons. |
| Fields | Label above a Paper input. Place guidance below, with an icon and a specific recovery message for errors. |
| Choice and segmented control | A chosen outline option has a 2px Ink edge and tick. A selected segment is Paper above a Linen tray. |
| Cards, rows and trackers | Paper surface, Lichen edge, Linen between records, aligned name and value. A tracker adds a 4px Oak-on-Linen bar, with an optional 2 × 10px Ink marker and a supporting line. |
| Next-thing card and timeline | One Hedgerow card with one Paper action, and dated stops on a Lichen line. |
| Trend chart | An Oak running total, a dotted Oak estimate and one level for the plan. |
| Navigation | Hedgerow sidebar, rail or bottom bar. Selected shape in Hedgerow raised and text in Paper or Pale pebble. |
| Messages | A notice for the page, a toast for a press, an empty state for a list and a placeholder while loading. |
| Sheet | Paper modal with a labelled header, scrolling body and fixed action footer. Centre it on desktop and dock it to the bottom on phones. An editor opens beside its list. |

## Do's and Don'ts

- **Do** use one Ink primary action per step, including for removing or discarding.
- **Do** pair status with words and an icon.
- **Do** write dates in full, such as “9 November”.
- **Do** check the layout at 375 × 812, 1440 × 900 and 2000px wide.
- Reserve shadows for floating surfaces and the selected segment.
- Reserve pill shapes for count badges.
- Start with the heading itself and put any supporting text underneath.
- Keep red for a problem with the page as a whole. A slip in a field is Ochre.
