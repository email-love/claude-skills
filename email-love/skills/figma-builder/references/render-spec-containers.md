# Render spec: containers

Part of the Email Love render spec. Section numbers run across all of its files; see
[render-spec.md](render-spec.md) for which file holds which section.

## 3. Containers

### 3.1 mj-wrapper

**In an email template** this is a node inside the root. **In a design-system module this node IS
the root** (section 2.2), created as a COMPONENT with no `mainFrame` above it or on it. Everything
below applies to both.

- Node: FRAME as a direct child of an email root; COMPONENT as a module root. A COMPONENT is normal
  in either shape (2.3).
- Shared `name` = `mj-wrapper`.
- Auto-layout: `layoutMode = 'VERTICAL'`, vertical HUG (never FIXED, section 0.1), horizontal FILL
  under an email root or FIXED at the email width as a module root (section 2.2, and 0.3 case 1),
  `primaryAxisAlignItems = counterAxisAlignItems = 'MIN'`.
- Attribute mapping:

  | MJML attr | Figma property |
  | --- | --- |
  | `padding-top/right/bottom/left` | `paddingTop/Right/Bottom/Left` (parseFloat px) |
  | `background-color` | one SOLID fill; absent means `fills = []` |
  | `border-radius` | `cornerRadius` (or the four per-corner radii for a 4-value string) |
  | `full-width` | shared plugin data `fullWidth` = `'true'` (only if present) |

- Optional shared keys: `stackColumns` (`'true'` default), `reverseStack`.
  They propagate down to child sections that lack their own value.
- Children: `mj-section` frames in order; each gets
  `layoutSizingHorizontal = 'FILL'` after append.
- The exporter reads paddings, fill, radius, and strokes straight off this
  frame and emits them as wrapper attributes.

### 3.2 mj-section

- Node: FRAME, child of a wrapper (or of the root if the MJML has no wrapper).
- Shared `name` = `mj-section`.
- Auto-layout: `layoutMode = 'HORIZONTAL'`, both sizing HUG, then FILL width
  as a child of the wrapper (height stays HUG),
  `primaryAxisAlignItems = counterAxisAlignItems = 'CENTER'`
  (the plugin's own sections are CENTER/CENTER; primary exports as the
  section `text-align`, MIN = left, MAX = right, else center).
- Attribute mapping: same table as wrapper (`padding-*` to paddings,
  `background-color` to fill, `border-radius` to radius). Borders map to
  strokes (see 5.6).
- Geometry matters: exported column widths are computed as
  `columnWidth / (section.width - section.paddingLeft - section.paddingRight) * 100%`. Make the
  section 600 wide (FILL under the wrapper), set its horizontal padding from the library's content
  width, not the worker's (section 0.3.1: a 560 content width on a 600 body is 20/20), keep its
  vertical padding as the worker gave it, and make the column pixel widths sum to that content
  width.
- Children: `mj-column` frames (or a single `mj-group`) left to right.
  Every child gets `layoutSizingHorizontal` per section 3.4 below.
- Optional shared keys: `stackColumns` = `'false'` to prevent mobile
  stacking without a group; `reverseStack` = `'true'` to reverse stacking
  order on mobile.

### 3.3 mj-group

- Node: FRAME, MUST be a direct child of `mj-section`, never of a column.
- Shared `name` = `mj-group`.
- Auto-layout: `layoutMode = 'HORIZONTAL'`, both sizing HUG (the group's width comes from the fixed
  columns inside it, section 0.3), `primaryAxisAlignItems = counterAxisAlignItems = 'CENTER'`
  (primary exports as the group's horizontal alignment; counter exports as `vertical-align`).
- `background-color` to fill, `padding-*` to paddings, `border-radius` to radius, borders to
  strokes.
- **Never fill the group itself: a filled `mj-group` goes white-on-white in dark mode.** The
  exporter's dark CSS forces every text span to `#FFFFFF`, paints `contentColor` on the WRAPPER, and
  forces section and column backgrounds to `transparent`, but it has no group selector, so a group's
  fill survives while its text turns white. Put the band fill on the group's columns instead. A
  filled `mj-group` is a verification FAIL.
- Children: two or more `mj-column` frames with FIXED pixel widths.
- Width math: the exporter emits the group width as
  `group.width / (section.width - section horizontal padding) * 100%`, and each inner column as
  `column.width / (group.width - group horizontal padding) * 100%`. MJML requires percentage columns
  inside a group; set exact pixel widths and the exporter divides.
- Columns inside a group keep their elements side by side on mobile.
- **A group may be NARROWER than the section content box** (a centred social row at 372 inside a 540
  content box exports at 68.9 percent). Its columns sum to the GROUP's width, never to the section
  content box; never verify group columns against the section content width.
- **A group whose columns carry borders needs headroom.** Exported column percentages are computed
  from widths alone, so columns summing to exactly the group width plus 1px borders push the total
  past 100 percent and the last column wraps to a second row. The fix, and a deliberate deviation
  from the group-is-HUG rule above: pin the group FIXED at its intended width and make the columns
  sum to LESS than it by at least the total border width (192 + 126 + 192 = 510 in the 520 group,
  10px of headroom, percentages summing to 98.08).
- **On mobile a group expands to the full viewport width** and its columns take their percentages OF
  THE VIEWPORT, so a tight icon cluster spreads across the full width on phones. That is exporter
  behavior, not reachable from the Figma side. If clustered mobile icons are a hard requirement, the
  only route is one combined image with a single href, which costs the per-icon links; say so in the
  batch report and let the designer choose.

#### 3.3.1 Pinned widths that carry text need slack

**Never pin a text-bearing column at the width Figma hugged to.** The pixel was measured in the font
Figma rendered on canvas, the email declares a different one, and a pinned column cannot grow.

Three independent sources of drift stack up:

1. **Same family name, different font file.** Figma renders its own copy of Inter; the exporter writes
   `font-family: Inter, Arial` and emits an `mj-font` link to
   `fonts.googleapis.com/css2?family=Inter`, so the email renders Google's build. A fraction of a
   pixel of difference is enough to wrap a row.
2. **The webfont may not load at all.** A client that blocks the `mj-font` link falls back to
   `fallBackFontName`, default `Arial`: drift up to +11.5 percent, in either direction.
3. **The whole family was substituted at foundations** (Theinhardt to the Arial clone Arimo, say). A
   column boundary measured in the SOURCE file was taken in a font the email will never use, and the
   clone matches ARIAL, not the face it replaced. Re-measure the hug width in the substituted face
   and feed THAT number to the formula below.

So take the text node's natural hug width in Figma, then pin the column at:

```
column width = max( ceil(hugWidth * 1.12), hugWidth + 8 ) + the column's horizontal padding
```

The 12 percent covers the worst measured fallback drift **for Arial and Helvetica**, the default
`fallBackFontName`. The `+ 8px` floor keeps short strings ("Sale", "New", "Just In") from ending up
with one or two pixels of slack.

**Use 25 percent instead when the fallback is a wide face.** `fallBackFontName` is a writable key,
so a brand can set it to Verdana, Tahoma or Georgia, which set much wider than Arial at the same
size (measured: Verdana +24.9 percent, Georgia +11.5 percent, Tahoma +9.8 percent). Read the root's
`fallBackFontName` before you pin anything, and if it names one of those three, widen by 1.25 rather
than 1.12.

Applying it: widen the FIXED columns only. Leave the group HUG and let Figma recompute its width,
and leave every FILL child alone. Then re-derive the exported percentages by hand and confirm the
inner ones still sum to 100. Worked example: a 66px badge column plus a 151px label column in a
217px group became 74 + 169 in a 243px group, exporting 30.4527% + 69.5473%.

**Failure signature:** it looks right on the Figma canvas and wraps in the plugin Preview. When a
reviewer reports a line breaking that does not break on canvas, suspect a pinned width first, and
measure the string against the **exported** font stack.

**Where else this bites.** Anywhere a FIXED width sits above text:

- Columns in a group (this section) and columns in a multi-column section (0.3 case 2). Group
  columns are the worse of the two, because they never stack on mobile.
- An `mj-button` pinned to FIXED (0.4) with a label inside it.

It does NOT apply to FILL columns or FILL buttons, which resolve against the content box at render
time and adapt. Do not pad those.

#### 3.3.2 Group columns shrink on mobile, and section 3.3.1 does not protect them

Section 3.3.1 protects a pinned column against font drift at the width you pinned it. The other risk
only exists for group columns: **a group never stacks, so its columns shrink proportionally at every
smaller viewport.** A group column that passed the 3.3.1 slack check with 12 or 25 percent headroom
will still break at 375 wide if the arithmetic below fails.

Before pinning any `mj-group` column, compute what it resolves to at phone width:

```
resolved = columnWidth / groupWidth * (mobileViewport - section horizontal padding at mobile)
```

At a 375px viewport with 20/20 mobile side padding, that denominator is 335. So a 137px column
inside a 560px group resolves to `137 / 560 * 335 = 82px`.

Then require, per column:

- **Carrying text:** `resolved >= widthOf(longest unbreakable word) * 1.05`. The longest **word**,
  not the longest string: the string can wrap, a word cannot. Measure the word in the exported font
  (section 3.3.1).
- **Carrying a fixed-aspect image:** `resolved >= image natural width`. Below that the image is
  compressed on one axis and the aspect ratio visibly breaks.

**When a column fails this, the group is the wrong container.** Three remedies, in order of
preference:

1. **Collapse the contents into one reflowing `mj-text` with per-range hyperlinks**: one
   `setRangeHyperlink` per label, built as section 6.1 describes for `mj-navbar`.
2. **Drop the group so the columns stack**, one item per row on mobile. Correct for card grids; less
   good for a header nav where the intent is one strip.
3. **Hide the column below the breakpoint with `mobileStylesHideInMobileDevice`.** Reserved for
   decorative content the mobile view can lose: an icon beside a label where the label already
   carries the meaning.

Widening the column is not usually available, because the widths have to sum to the content box, and
moving pixels from a neighbour column may make that one fail the check.

**Failure signature.** Words break character by character on a phone that read fine on the Figma
canvas and in the desktop preview: `CHA / NGI / NG`, `G / E / A / R`, `CLO / THIN / G`,
`GI / F / T / S`. Measured: a nav in a 560 group rendered as `CHA NGI NG`, `G E A R`, `CLO THIN G`,
`GI F T S` at 375px, its 86px column resolving to `86 / 560 * 335 = 51px`. That is this rule, not a
font issue and not a padding issue.

**Also check an announcement bar or hero copy row**, not just navs: any group whose contents include
a word longer than a few characters against a column that hugs its content.

### 3.4 mj-column

- Node: FRAME, child of `mj-section` or `mj-group`.
- Shared `name` = `mj-column`.
- Auto-layout: `layoutMode = 'VERTICAL'`, vertical HUG, never FIXED (section 0.1).
- Horizontal sizing, per section 0.3:
  - **Single column in its section: FILL.** It resolves to the section content box (the LIBRARY's
    content width, section 0.3.1) and exports `width: 100%`. Never HUG, which collapses the column
    to its content, and never FIXED, which drifts silently the moment a padding changes (0.3).
  - **Two or more columns in one section, or any column inside an `mj-group`: FIXED (e.g. 280,
    200).** The exported percentage is derived from the pixel number. Start from the worker's
    `width` attrs for the RATIO between the columns, then re-derive the actual numbers so they sum
    to the library content width rather than to the worker's (0.3.1). When you are deriving a number
    from a Figma measurement, and the column contains text, add slack per section 3.3.1 before you
    pin it.
- **Axis alignment rule (the trap):** set BOTH axes to the dominant horizontal alignment of the
  column's content:
  - content `align="left"` (or mixed/default): `MIN` / `MIN`
  - content `align="center"`: `CENTER` / `CENTER`
  - content `align="right"`: `MAX` / `MAX`

  Why: `counterAxisAlignItems` drives the column-level `text-align: <value> !important` CSS the
  exporter writes, and `primaryAxisAlignItems` exports as the column `vertical-align` (MIN = top,
  MAX = bottom, else middle). A centered column therefore exports `vertical-align: middle`, which is
  visually irrelevant for hug-height columns. Do NOT try to honor the worker's `vertical-align: top`
  on a centered column; horizontal fidelity wins.

  **Exception, multi-column rows:** when a section holds two or more columns whose content heights
  differ, set `primaryAxisAlignItems = 'MIN'` (exports vertical-align: top) while keeping
  `counterAxisAlignItems` on the content's horizontal alignment. Top is the default for multi-column
  rows; matched axes remain the rule for single-column sections.
- Attribute mapping:

  | MJML attr | Figma property |
  | --- | --- |
  | `width` | frame width in px: FILL for a lone column, FIXED at this number for multi-column and group columns (above) |
  | `padding-*` | paddings |
  | `background-color` | SOLID fill; absent means `fills = []` (any fill at all exports as background-color, even at opacity 0, so leave fills truly empty) |
  | `border-radius` | cornerRadius |
  | `border` / `border-*` | strokes (see 5.6) |

- Children: leaf PAIR wrapper frames (`mj-text-Frame`, `mj-image-Frame`,
  `mj-button-Frame`, `mj-divider-Frame`) and `mj-spacer`, top to bottom.
  After appending, set each child's `layoutSizingHorizontal = 'FILL'`.

#### 3.4.0 Multi-column gutters: a section with more than one column needs one

The rules above let a multi-column section sum to the library content width with zero gutter: three
186.67 columns in a 560 content box add to 560 while adjacent cards touch. The arithmetic gate
cannot see it.

**A section with more than one column and zero horizontal column padding is a FAIL unless the source
design has a measured zero gutter and the batch report says so.** Record the source gutter as a
distinct measurement (the audit's Spacing system census already carries it as a role), and express
it in the built module as horizontal padding on the `mj-column` frames rather than as Figma
`itemSpacing`, an absolute position, or a visual gap.

Each internal column boundary carries the source's measured gutter, on ONE side of the boundary,
expressed as column padding. Section 3.4.1 (Two Column Swap) states the same rule for the
image-beside-text case.

Worked example, three equal cards in a 560 content box with a 16px source gutter:

```
card content = (560 - 32) / 3 = 176px
column box   = 186.67px, with 8px horizontal padding on each side
adjacent boundary  = 8 + 8 = 16px between adjacent card content
```

Do not infer card width by dividing content width by column count (`560 / 3 = 186.67`) unless the
measured source gutter is zero.

To verify a batch, list the horizontal padding on each column, confirm at least one side of each internal
boundary carries the source gutter, and reject the module if not.

#### 3.4.1 THE TWO COLUMN SWAP: the standard rebuild for an overlapping or bleeding image

**The failure it replaces.** Source designs routinely place a photograph so it overlaps or bleeds
past the block it belongs to. In Figma that is z-order plus absolute position. Email has neither.
**The standard remedy is to rebuild the block as a two column row: one `mj-section`, two
`mj-column`s, the image in one and the text in the other, in the same left to right order the design
implies.** This is a settled decision: do not re-argue it per module and do not go hunting for a
cleverer reproduction of the overlap.

**How to recognize it**, as its own step, since nothing in the source labels it. Two tells, either
one of which is enough:

- **The photo's bounds extend past the bounds of the block it reads as part of.** Compare the image
  node's absolute box against the band's box; do not judge it from the screenshot, where the
  overflow is invisible.
- **The photo is clipped by a sibling drawn over it rather than by a mask.** A rectangle of
  background color sits above it in z-order and hides one edge. The layer panel shows no mask and no
  crop.

**The construction:**

- Both columns FIXED (0.3 case 2, 3.4), with their widths summing to the section content box: a 600
  wide section carrying 20/20 padding takes columns summing to 560.
- **Derive the widths in this order.** Pin the text column first, with the slack from 3.3.1, then
  give the image column the remainder, then size the image last. Worked: text hugs at 260 and pins
  to 292, so the image column is 268.
- **The image is a rendered crop of the source region (4.2.1), never the raw fill**, and it is
  cropped to its column rather than padded to fit, per 4.2.1's never-pad rule. The `mj-image`
  rectangle is the image column's content width, and its height is the render's natural aspect at
  that width: a 780 x 660 render at 268 wide is 227 tall.
- Heights HUG throughout (0.1). Both alignment axes equal on the section and on each column (3.4,
  structure.md "Alignment: the trap").
- Spacing on one side of each boundary only (0.7). The gutter between the two columns is one
  column's horizontal padding, never both.
- **Not an `mj-group`.** A group keeps columns side by side on mobile (3.3), which is the opposite
  of what this pattern wants.

**Mobile.** Two columns stack, so the image lands above the text. Stacking follows column order, and
column order is the design's desktop order, not yours to choose: when the design reads text then
image on desktop but should read image then text on mobile, set `reverseStack` = `'true'` on the
section (3.2) rather than reordering the columns.

**What this does to the verdict.** A block whose only obstacle is an overlap or an edge bleed is
**verdict A**, carrying `A (concession: image bleed rebuilt as a two column row)`, and it is not a
C. Build it as live text like any other A, apply this substitute, and add nothing further.

**What stays verdict C.** Blocks that genuinely need splitting into live text plus an editable image
region: type set over a photographic collage where the lettering is part of the artwork, or any
treatment where copy and picture are one composited whole with no boundary to cut on. The test: if
you can name the rectangle the image belongs in and the rectangle the text belongs in, it is this
pattern and it is an A. If you cannot, it is a C.

### 3.5 mj-column-inner (rarely needed)

Use ONLY when a column needs a second, inner background/border box distinct from its own (card
inside a colored column). Prefer to avoid it: most card-in-column designs put the card fill, radius,
and paddings directly on the `mj-column` and the outer color on the section. The second genuine case
is a FILLED card that needs a gutter beside it: a column's fill covers its own padding, so build the
outer column fill-less with the gutter as its padding (271 wide with 22 `paddingRight`) and the
inner column at FILL carrying the card's fill, radius, and inner paddings (resolving to 249).

If you must use it:

- Node: FRAME, the FIRST (and only) child of an `mj-column`; the leaves move inside it. The exporter
  checks `column.children[0]` and ONLY there. In any other position the node renders fine on canvas
  but its fill, radius, borders, and paddings are silently discarded on export and its children
  flatten into the parent. If a card sits below other content in a column, split the section so the
  card gets its own dedicated column with the `mj-column-inner` as sole first child.
- Shared `name` = `mj-column-inner`.
- Auto-layout: `layoutMode = 'VERTICAL'`, vertical HUG (never FIXED, even when
  the card looks like a fixed box in the source), horizontal FILL,
  `primaryAxisAlignItems = counterAxisAlignItems = 'CENTER'`.
- Inner background color to fill, inner radius to cornerRadius, inner
  borders to strokes, inner paddings to paddings.
- The exporter detects it by checking the column's `children[0]` tag and
  emits `inner-background-color`, `inner-border-radius`, `inner-border-*`,
  merging inner paddings into per-child CSS.
