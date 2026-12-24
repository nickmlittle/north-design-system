# North components

[Open the preview](preview.html) directly in a modern browser. It bundles the styles, icons and Onest. To reuse the foundation in another project, copy [tokens.css](tokens.css) and the [fonts](fonts/) directory together, then take the relevant selectors from the preview’s `component-styles` style block. The snippets below use those selectors. Where a snippet has an `icon`, copy its symbol from the preview.

The preview’s **Overview** shows the page layout, next-thing card, trackers, timeline and section tabs. **Records**, opened from the link under its date, shows a searchable list with a supporting panel. **Components** shows everything else.

## Page header

Lead with the page’s name in title type. Beneath it, put the date in Ink and what the figures are based on in Moss, both small. That second line can end with a link to the detail, and stays on one line. Put the page’s actions at the right as outline buttons, with less frequent ones behind a ⋯ button.

A title that picks a period is a button with a chevron. It opens a menu, with the current choice at 600 and marked `aria-current`. On phones, move every action into the ⋯ menu and show the account as a 32px circle at the end of the row. A page opened from another starts with a quiet back link that names it.

```html
<header class="page-header">
  <div class="title-row"><h1>Records</h1></div>
  <div class="page-date">
    <p class="today">Thursday 12 November</p>
    <p class="basis">Recorded to 8 November</p>
  </div>
</header>
```

## Section heading

Put the section’s status or total at the right of its heading, ending on the same edge as the figures below. When they can’t share a line, the status wraps underneath. Add one sentence below only when it says something the content doesn’t.

```html
<section class="section" aria-labelledby="studio-title">
  <div class="section-head">
    <h2 class="section-title" id="studio-title">Studio</h2>
    <span class="status status--attention"><svg class="icon" aria-hidden="true"><use href="#i-alert"/></svg>Needs attention</span>
  </div>
</section>
```

## Section tabs

Below 768px, show an overview’s sections one at a time under a pinned row of their names. Names are small, 600 and Moss. The current one is Ink at 700 above a 2px Ink line. A section that needs attention or isn’t up to date carries its 14px status icon, with the words in the tab’s accessible name. The section then starts with its status, because the tab already names it.

Use `tablist`, `tab` and `tabpanel`, with arrow keys, Home and End. From 768px, remove the row and show every section.

## Buttons

Use filled Ink for the primary action, a Paper outline for a secondary action, and quiet text for low-emphasis actions. Buttons use a 44px minimum height with 6px corners. A compact outline button can use the small type role and 12px inline padding at the same height. Set native `disabled` for an unavailable action. Give an icon-only button an accessible name.

Lay buttons out by where they sit:

- In a form or card, put the primary first and the quiet way out beside it.
- In a sheet’s footer, align both to the right with the primary last. On phones the primary fills the rest of the line.
- On a page with a single step, make the primary full width and centre one quiet action beneath it.

```html
<button class="button button--primary" type="submit">Confirm</button>
<button class="button button--outline" type="button">Reset</button>
<button class="button button--quiet" type="button">Not yet</button>
```

A button that opens a list of actions gets a Paper menu with 8px corners and 44px items.

## Fields and validation

Use a visible label linked to its field. Paper, the 1px Pebble edge and 6px corners apply across inputs. Use 16px text, including on touch. An amount puts its unit inside the field in Moss, with tabular figures at 600. Search puts a Moss icon in the same box and narrows the list as someone types.

Invalid fields take a 2px Ochre edge while the message uses Ink and a supplementary Ochre icon. Say what to do. Set `aria-invalid` after validation, associate the recovery message with `aria-describedby` and return focus to the field.

```html
<div class="field">
  <label for="reference">Reference</label>
  <span class="control"><input id="reference" aria-invalid="true" aria-describedby="reference-error"></span>
  <p class="field-error" id="reference-error"><svg class="icon" aria-hidden="true"><use href="#i-alert"/></svg>Enter a reference, such as Studio.</p>
</div>
```

## Segmented control and outline choice

Use the Linen tray for two or three views of the same thing. Its 2px inset surrounds 44px options and a raised Paper selection. For a longer set of answers, use outline choices in a grid. The chosen one has a 2px Ink edge, a tick and 600 text. The preview uses native radios for both, so Tab enters the group and arrows change the selection.

```html
<fieldset class="segmented">
  <legend class="visually-hidden">Split the cost</legend>
  <label><input type="radio" name="split" checked>By amount</label>
  <label><input type="radio" name="split">By item</label>
</fieldset>
```

## Cards, records and groups

Use a Lichen edge and Paper surface. Pad records 12px vertically and 16px horizontally, with 1px Linen separators. Put the value at the trailing edge and let the name wrap first. Keep values in Ink and set tabular lining figures for aligned amounts. For interactive records, use a link for navigation or a button for an action. Give the full row a Pale pebble hover and an inset Ink focus ring.

A record has two lines: name and amount, then date and group. When its card is at least 640px wide, it becomes one line with a column for each.

A grouped list folds. Each group has a chevron, its name at 600, a small count and a total in the items’ column. Use Lichen between groups and Linen between items.

```html
<ul class="card records">
  <li><button class="row record" type="button">
    <span class="row-name">Studio brushes</span>
    <span class="supporting">7 November</span>
    <span>Supplies</span>
    <span class="figure figure--column">£21.50</span>
  </button></li>
</ul>
```

## Trackers

A tracker is a row with a 4px Oak fill on a Linen track and a supporting line. The bar shows the main figure as a share of the total. An optional 2 × 10px Ink marker shows an even pace. Give the bar an accessible label that says both in words.

- On an overview, set the main figure in heading type. Elsewhere it is body at 600.
- The supporting line adds what the figure doesn’t, such as the total and the time left.
- A forecast goes in an Ink note under it.
- When something is settled, replace the figure and bar with an Ink status such as “Covered”.
- When information is missing, write “Up to £127.00 left”, leave out the marker and say what is missing.
- Put the next step in the same card, 8px under the tracker, named so it makes sense alone.

```html
<ul class="card">
  <li><a class="row tracker" href="#records">
    <span class="row-name">Workshop supplies</span>
    <span class="figure">£82.00 left</span>
    <span class="track track--paced" style="--fill: 68%; --mark: 63%" role="img"
          aria-label="£82.00 of £120.00 left, ahead of an even pace of £76.00"></span>
    <span class="supporting">of £120.00 · 19 days left</span>
  </a></li>
</ul>
```

## Next-thing card, tasks and timeline

The next-thing card is Hedgerow with a Paper heading, a muted line and one full-width Paper button. Use one at most. When it is done, replace it with a plain line and offer Undo.

Other tasks are rows on the page itself, without a card. Each has an action-led title, a supporting line that gives the reason, and a chevron that ends on the content edge. Divide them with Lichen.

A timeline lists dated stops on a 2px Lichen line, soonest first. Each has a 10px ring in Ink. Something that needs no action is Moss at regular weight. From 1100px the next-thing card is today’s stop, with a filled dot. Use a timeline only when the order of dates matters.

## Trend chart

Show a period as a running total against one comparison. The section chart is 190 to 260px tall, and the small one in a row is 88 × 36px without labels. Hide the small one on phones.

- So far: a solid 2.5px Oak line ending in a dot, over a fine Oak hatch.
- Estimate: a dotted Oak line from the dot to the end, over a sparser hatch.
- Plan: one level line between Lichen and Pebble.
- Labels: 13px, inside the plot, naming the plan, the estimate and the last recorded day. Leave out the key and vertical axis.

Lead with a sentence that says the same thing. Draw at the measured width so text keeps its size. Give the chart `role="img"` and a label with its figures. A pointer can show a crosshair and an Ink tooltip; keep nothing there that the sentence and rows don’t cover.

## Status

Pair Fern and Ochre with matching icons and visible labels. Keep a pending or unassessed state in Ink, with its own icon and wording. Use assessment colour at the section level. For static status, ordinary text is enough. For an important status that changes without focus moving, use a polite live region.

| Meaning | Treatment |
| --- | --- |
| On track | Fern, check icon, visible text |
| Needs attention | Ochre, alert icon, visible text |
| Not up to date | Ink, clock icon, visible text and what is missing |
| An item’s own state, such as Covered | Ink, matching icon, visible text |

## Navigation

Use a landmark with named destinations, and expose the current one using `aria-current="page"`. Start with a skip link to the content.

The sidebar has 46px rows, with Hedgerow raised behind the selected one and its label at 700. Account sits at the foot under a fine line. Collapsed, it is a 68px rail of icons, with names kept for screen readers and tooltips. On phones, a bottom bar shares its width equally among the destinations. Hedgerow raised backs the selected 56 × 28px icon area while labels stay visible.

Show counts as 22px Paper pills, or an 8px dot on the rail, and include their meaning in the destination’s accessible name. Use a Paper focus outline on the dark surface.

A long page or settings area can have its own navigation from 768px: a 220px column of 44px links that stays in view, with Paper behind the current one.

## Notices and toasts

A notice is one line of news about the page as a whole, above its content: an icon, the sentence and up to two actions. Use the Critical colours when something failed and say how to recover, with `role="alert"` when it appears. Use the Warning colours for something to know about, and plain Paper for the rest.

A toast confirms what a press did. It sits at the bottom right, or above the bottom bar on phones, for 2.5 seconds. With Undo it stays for 8 seconds and waits while someone points at it or focuses it. Use one polite live region for every toast.

```html
<div class="notice notice--critical" role="alert">
  <svg class="icon" aria-hidden="true"><use href="#i-alert"/></svg>
  <p>Your changes aren’t saved. Check your connection, then try again.</p>
  <div class="actions"><button class="button button--outline" type="button">Try again</button></div>
</div>
```

## Empty and loading

An empty state takes the list’s place: what’s missing, one sentence on what to do and one action. When a search finds nothing, say so and offer to clear it.

While a page loads, show a title block and three rows in the placeholder colour, with a gentle pulse. Give the group `role="status"` and the label “Loading”.

```html
<div class="empty">
  <h3>No records yet</h3>
  <p>Add the first one to see where the month is heading.</p>
  <button class="button button--outline" type="button">Add record</button>
</div>
```

## Sheet

Use a labelled native `dialog` opened with `showModal()`. Keep the header and actions visible while the body scrolls. Start focus on an appropriate control, support Escape and a named close button, and return focus to the opener. The default width is 560px, with 440px and 720px for shorter and wider content. On phones the sheet docks to the bottom with a handle, safe-area space and 12px upper corners, and takes up to 90% of the height.

An editor opens beside its list. From 1180px it takes the supporting panel’s place without dimming the page. From 768px it slides over the right edge, up to 400px wide. On phones it is a bottom sheet.

A confirmation is 440px wide. Its title asks the question, its body says what will change, and its primary button repeats the verb. Start focus on the quiet button that keeps things as they are.

```html
<dialog class="sheet sheet--confirm" aria-labelledby="confirm-title">
  <div class="sheet-head"><h2 id="confirm-title">Remove studio insurance?</h2></div>
  <div class="sheet-body"><p>The plan drops by £14.00 a month from December.</p></div>
  <form class="sheet-foot" method="dialog">
    <button class="button button--quiet" value="cancel" autofocus>Keep item</button>
    <button class="button button--primary" value="remove">Remove item</button>
  </form>
</dialog>
```
