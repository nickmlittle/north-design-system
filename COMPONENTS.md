# North components

[Open the preview](preview.html) directly in a modern browser. It bundles the styles, icons and Onest. To reuse the foundation in another project, copy [tokens.css](tokens.css) and the [fonts](fonts/) directory together, then take the relevant selectors from the preview’s `components` style block. The snippets below use those selectors.

## Buttons

Use filled Ink for the primary action, a Paper outline for a secondary action, and quiet text for low-emphasis actions. Buttons use a 44px minimum height with 6px corners. A compact outline button can use the small type role and 12px inline padding at the same height. Set native `disabled` for an unavailable action. Give an icon-only button an accessible name.

```html
<button class="button button--primary" type="submit">Confirm</button>
<button class="button button--outline" type="button">Reset</button>
<button class="button button--quiet" type="button">Cancel</button>
```

## Fields and validation

Use a visible label linked to its field. Paper, the 1px Pebble edge and 6px corners apply across inputs. Use 16px text, including on touch. Invalid fields take a 2px Ochre edge while the message uses Ink and a supplementary Ochre icon. Set `aria-invalid` after validation and associate the recovery message with `aria-describedby`.

```html
<div class="field">
  <label for="reference">Reference</label>
  <input id="reference" aria-invalid="true" aria-describedby="reference-error">
  <p class="field-error" id="reference-error">Enter a reference.</p>
</div>
```

## Segmented control and outline choice

Use the Linen tray for a small set of mutually exclusive views. Its 2px inset surrounds 44px options and a raised Paper selection. The preview uses native radios so Tab enters the group and arrows change the selection. Connect the selection to the displayed content. For an independent outline choice, keep the same target and use a 2px Ink edge with a tick for the checked state.

```html
<div class="segmented" role="group" aria-label="Record detail">
  <label><input type="radio" name="detail" value="full" checked>With dates</label>
  <label><input type="radio" name="detail" value="compact">Compact</label>
</div>
```

## Cards, records and trackers

Use a Lichen edge and Paper surface. Pad records 12px vertically and 16px horizontally, with 1px Linen separators. Put the value at the trailing edge and let the name wrap first. Keep values in Ink and set tabular lining figures for aligned amounts. For interactive records, use a link for navigation or a button for an action. Give the full row a Pale pebble hover and an inset Ink focus ring.

A tracker adds a 4px Oak fill on a Linen track, an optional 2 × 10px Ink marker and a supporting line. For a static graphic with both a fill and reference marker, give it an accessible label that names both.

```html
<li class="row tracker card">
  <h3>Workshop supplies</h3>
  <span class="figure">£82.00 left</span>
  <span class="track" style="--fill: 32%; --mark: 48%" role="img"
        aria-label="Progress 32%, reference marker 48%"></span>
  <p class="supporting">£38.00 of £120.00 used</p>
</li>
```

## Assessment

Pair Fern and Ochre with matching icons and visible labels. Keep a pending or unassessed state in Ink, with its own icon and wording. Use assessment at the section level. For static status, ordinary text is enough. For an important status that changes without focus moving, use a polite live region.

| Meaning | Treatment |
| --- | --- |
| On track | Fern, check icon, visible text |
| Needs attention | Ochre, alert icon, visible text |
| Awaiting an update | Ink, clock icon, visible text |

## Navigation

Use a landmark with named destinations, and expose the current destination using `aria-current="page"` for separate pages or `aria-current="location"` for the preview’s same-page links. The wide sidebar uses Hedgerow raised behind the selected row. On phones, it backs the selected 56 × 28px icon area while labels stay visible. Use a Paper focus outline on the dark surface. Keep any counts legible and include their meaning in the destination’s accessible name.

## Sheet

Use a labelled native `dialog` opened with `showModal()`. Keep the header and actions visible while the body scrolls. Start focus on an appropriate control, support Escape and a named close button, and return focus to the opener. The preview uses `method="dialog"` buttons to close without a request. The default width is 560px, with 440px and 720px for shorter and wider content. On phones the sheet docks to the bottom with safe-area space and 12px upper corners. A quiet exit can sit beside the Ink action in a compact confirmation.

```html
<dialog class="sheet" aria-labelledby="example-title">
  <div class="sheet-head"><h2 id="example-title">Workshop supplies</h2></div>
  <div class="sheet-body"><p>Review the selected example.</p></div>
  <form class="sheet-footer" method="dialog">
    <button class="button button--quiet" value="cancel" autofocus>Cancel</button>
    <button class="button button--primary" value="done">Done</button>
  </form>
</dialog>
```
