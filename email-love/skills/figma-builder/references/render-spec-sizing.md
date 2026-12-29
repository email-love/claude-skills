# Render spec: sizing

Part of the Email Love render spec. Section numbers run across all of its files; see
[render-spec.md](render-spec.md) for which file holds which section.

## 0. Sizing: hug heights, deliberate widths (read this before you create a node)

Email Love's product docs state the rule: set the Height of each component and its child frames to
Hug contents, not Fixed, because fixed-height containers can clip content, especially in Outlook.

Every other section of this spec assumes these rules. Where a section gives you a `resize()` call,
it is getting a node onto the canvas, not setting a size.

### 0.1 Height is HUG on the root and on EVERY descendant frame

- `layoutSizingVertical = 'HUG'` on the root, and on every wrapper, section, group, column,
  column-inner, and leaf pair wrapper inside it. Never `'FIXED'`.
- **Why.** Outlook on Windows CLIPS whatever does not fit a fixed height, and a fixed frame crops
  copy that runs one line longer.
- If you call `resize(w, h)` at all, the height argument is a throwaway. Set `layoutMode`, then set
  `layoutSizingVertical = 'HUG'` immediately, before you append children.
- Order of operations: `layoutSizing*` is only accepted once the node itself has a `layoutMode`, and
  `'FILL'` only once the node is a child of an auto-layout parent. So: create, set `layoutMode`,
  append, then set sizing.
- Three node types are not frames. A TEXT node hugs vertically (section 4.1). The `mj-image`
  RECTANGLE and the `mj-divider` LINE carry intrinsic geometry from `resize()` and have no hug;
  their pair wrapper FRAMES still hug.
- `mj-spacer` is the single node that ENDS with a fixed height (0.2). A frame passes through a fixed
  vertical size in exactly one other place, the instance-resize remedy in 0.8, which puts it back;
  nothing else is ever left FIXED.

### 0.2 Vertical rhythm is auto layout padding, never a height

- Space between blocks is `paddingTop` / `paddingBottom` on the owning frame. Not a taller frame,
  not `itemSpacing` (ground rule 7), not manual positioning.
- **Manual positioning does not export at all.** The exporter reads Auto Layout padding and nothing
  else.
- Prefer padding to spacers, per the product docs. When the worker JSON returns an `mj-spacer` whose
  only job is a gap between two blocks, fold that height into the padding of the neighboring element
  and drop the spacer. Keep a spacer only where the design needs a standalone gap of its own (a
  colored band, a gap inside a bordered column).
- `mj-spacer` is the ONLY node in this spec that carries a fixed height: the exporter emits
  `height: <node.height>px` straight off the node, and a spacer has no children to clip. Set
  `layoutSizingVertical = 'FIXED'` on a spacer and nowhere else in the tree.

### 0.3 Width: FILL, HUG, and the narrow case for FIXED

Widths are generally FILL or HUG. FIXED is correct only where the pixel number
is load bearing.

| Sizing | Where it belongs |
| --- | --- |
| FILL | `mj-wrapper` under the root; `mj-section` under a wrapper; a single `mj-column` in its section; `mj-column-inner`; every leaf pair wrapper as a column child; the `mj-text` TEXT node inside its frame; the `mj-divider` LINE for a full-width rule; an `mj-button` frame chosen full width (0.4) |
| HUG | `mj-group` (its width comes from the fixed columns inside it); the `mj-button` frame when it is auto-width (0.4's default); `mj-button-text`; and the transient state of any frame not yet appended and set to FILL |
| FIXED | the four cases below, and nothing else except a button deliberately pinned per 0.4 |

FIXED width is correct for:

1. **The root node**, at the numeric `mj-body` width (usually 600). It applies to an email-template
   root and to a module's own wrapper component alike (section 2).
2. **Every column in a section that holds two or more columns**, unequal columns above all. The
   exported percentage is `column.width / (section.width - section horizontal padding) * 100`, so
   the pixel number IS the percentage: a 200 + 360 split needs both pinned.
3. **Every column inside an `mj-group`** (280 + 280 in a 560 group exports 50/50; section 3.3). Do
   not use FILL to express a percentage.
4. **The `mj-image` RECTANGLE**, whose pixel width also decides whether the image stays fluid on
   mobile (section 4.2).

Anywhere else, a FIXED width is a latent bug: it stops tracking the section content box the moment a
padding value changes, and the exported percentage drifts with no visible error.

**Where a load-bearing FIXED width sits above text (cases 2 and 3, plus a FIXED button in 0.4), pin
it with slack, never at Figma's hug width** (section 3.3.1).

#### 0.3.1 CONTENT WIDTH is a foundation, decided once for the library

Content width is the width text occupies inside a module: the body width minus the side margins.
**It is a FOUNDATION, decided once for the whole library and used by every text-bearing module, not
a per-module value taken from the worker.**

**Why.** The design-converter worker sees ONE screenshot at a time, so the section and column
padding it returns is a per-module guess BY CONSTRUCTION. Accepting each guess guarantees drift.
Across the modules of one assembled email:

| Module | Content width | Side margin |
| --- | --- | --- |
| Logo header | 504 | 48 |
| Hero, text led | 560 | 20 |
| Testimonial | 520 | 40 |
| Cream section | 520 | 40 |
| Copy Block | 560 | 20 |
| Footer | 560 | 20 |

**The failure signature: the text left edge MOVES as you scroll** (20px in, then 40px, then back to
20px). Each padding (48, 40, 20) looks correct inside its own module, so it is only visible ACROSS
modules.

**The remedy: the foundations phase fixes ONE content width, and every module uses it.** Foundations
decides and records the number; every module applies it instead of the worker's. What
has to equal the library number is the TOTAL side inset, the section's horizontal padding plus the
outer column's, because the worker splits that margin across the two levels however it likes. Carry
it on the section and leave the outer column's horizontal padding at 0 unless the design needs an
inner gutter: with a 600 body and a 560 content width, every text-bearing section carries 20/20.
**This rule holds on every fidelity tier**: on a reference-only source the number is 560 on a 600
body, taken from the standards instead of derived from a source margin.

**Two sanctioned exceptions, and the invariant that covers both.** The invariant: the **outer edge
of a text-bearing block** sits at the library content width. Full-bleed image bands run to the full
body width: a 600 wide image band beside a 560 content width is correct, and a 600 wide text row is
not. A **card or inset block** has its own edge at the library content width (or at a narrower width
the audit's Spacing system named as an exception), and its card padding insets its content further:
a 540 card carrying 25px padding around 490 of content is correct (the audit's Spacing system census
role "card or inset padding"). Still forbidden: a plain text section arriving at a different total
side inset from its siblings.

When verifying, compare the **band edge**, not the innermost content box, and remember that columns
inside an `mj-group` sum to the group's width, not to the section content box (section 3.3).

For a multi-column row the content width is still the number the columns sum to (sections 3.3, 3.4,
5.4): a 560 content width takes columns plus gutters summing to 560. Widening a row from 520 to 560
means the added 40 goes to the column that has slack, normally the text column, holding the image
column and the gutter fixed. Worked: `40 + 136 + 24 + 360 + 40 = 600` becomes
`20 + 136 + 24 + 400 + 20 = 600`.

### 0.4 Button width is a mobile behavior decision

The plugin syncs a button's mobile width from how you sized it in Figma:

- **FILL** (the button stretches to fill its column): the plugin enables full width on mobile
  (`width: 100%`) and the exporter sets `applyFullWidth`.
- **HUG or FIXED**: the button keeps its width on mobile.

Choose from the source design, never from what makes the canvas look tidy. An edge to edge CTA is
FILL. An inline, auto-width button is HUG, the default for worker JSON buttons (section 4.3). FIXED
only when the design system pins a button width; it behaves like HUG on mobile. Record the choice in
your report when it is anything other than HUG.

Never set the button frame's height. It comes from the text height plus `inner-padding`, which is
also how you get a touch target of at least 44px.

### 0.5 Where padding belongs, by level

| Level | Typical values | Notes |
| --- | --- | --- |
| `mj-wrapper` | 0 to 20 | Outer breathing room around a group of rows. This is where a visible gap between content and the outer background color comes from |
| `mj-section` | 0 to 20, often 0 | Many designs keep section padding at 0 and control spacing at column and element level. Horizontal section padding defines the content box that column percentages are computed against (section 3.2), and its value comes from the library's one content width (0.3.1), not from the worker |
| `mj-column` | 0 horizontal, 10 to 20 vertical | The most commonly adjusted level for VERTICAL room around text, images, and buttons. Horizontal side padding is part of the TOTAL side inset that 0.3.1 fixes and carries on the section, so it stays 0 unless the design needs an inner gutter (a multi-column row's gutter is exactly that case) |
| Leaf pair wrapper (`mj-text-Frame`, `mj-image-Frame`, `mj-button-Frame`, `mj-divider-Frame`) | sparingly | Fine tuning one element, for example 10px above a button but not above the text over it |
| `mj-button` `inner-padding` | from the MJML, symmetric only | This is the button's touch target, not layout spacing. Asymmetric values round-trip wrong (section 4.3) |

The worker's paddings are authoritative with exactly ONE exception: **the side inset that holds copy
off the body edge comes from the library's single content width (section 0.3.1), never from the
worker.** Every other padding in the JSON, every vertical value above all, is transcribed exactly,
with no scale conversion (section 0.6). The ranges above are for gaps you have to invent, and for
judging when a converted value is obviously wrong.

Four things that keep padding honest:

- **Be consistent.** Pick a base unit (8px is a good one) and use multiples of
  it across the whole module rather than mixing 20 and 30 between rows.
- **Padding sits inside the box and eats content width.** Two 50 percent columns
  with 20px on each side lose 80px of content width in total.
- **Outlook** ignores very small values (under 5px) and handles even numbers more
  predictably.
- **Mobile padding is a separate override** (`mobileStylesPadding*`), not a
  reason to compromise the desktop value.

### 0.6 Every number here is at EMAIL scale, never source scale

Widths, type sizes, paddings, radii, and image dimensions in this spec are email pixels: a 600 or
640 body, a 16px body copy, a 20px section padding. **How you ARRIVE at those numbers depends on the
audit's SOURCE FIDELITY tier.** Read that tier first.

- **AUTHORITATIVE or PARTIAL: the source's geometry is a specification, so you divide.** A source is
  often drawn at a multiple of email scale, and the migration audit settles the factor once (its
  **Scale factor** section, a number a designer confirmed) so every module is built against the same
  one.
- **REFERENCE ONLY: the source's geometry is not a specification, so there is NO FACTOR and nothing
  to divide.** The numbers are email standards: a **600** body, **one content width for the whole
  library** at 560, a ramp with **body at 16** (12, 14, 16, 20, 24 to 30), and a **spacing scale in
  multiples of 8**. From the source you take the palette, the typefaces, the logo, the copy, and the
  module structure. You take no measurement. Skip to "REFERENCE ONLY: no factor, and no missing
  number" at the end of this section.

**The worker is scale-agnostic: its numbers do NOT arrive at the scale of the screenshot you sent.**
A 768px screenshot sent for a 600px target comes back with `mj-body` width 600 and round email-scale
values. Still send a PNG at the target email width, the input the worker was tuned for.

Three consequences:

- **Do not compute a scale conversion on the worker's returned numbers.** It invites a second factor
  into a one-factor system.
- **Where a factor exists it is for reading the SOURCE**: the authored sizes divide by it, and it
  crops and sizes images taken out of the source file (section 4.2.1). On a REFERENCE ONLY source
  the target width does that second job: an image comes across at the width of the column it lands
  in, at the crop's natural aspect, with no factor.
- **Do not assume a future worker version behaves the same way.** Sanity check ONE returned number
  against the target width before trusting the payload; the root `mj-body` width is the cheapest. If
  it is not the width you are building to, every number in the payload needs dividing.

**The rest of this section, down to the REFERENCE ONLY heading, is for an AUTHORITATIVE or PARTIAL
source.**

Divide source measurements by that factor before they become geometry here, and never carry a source
pixel across untouched. Read the factor from the audit. Never derive it from the file: a fresh
derivation overrules the decision a human already made, and on a REFERENCE ONLY source it
manufactures one nobody made.

**One factor, chosen once, applied to EVERY quantity it governs:** type sizes, line heights, the
spacing scale, paddings, spacer heights, radii, border widths. **Widths are the one thing it does
not govern (THE TWO FACTOR TENSION below):** the body width, and everything measured across it,
comes from the target email width instead. Round only to the nearest whole pixel, and only after the
division. Never pick a converted value because it looks like a size email usually uses: that is a
second factor.

**Then check the result against the source's own RATIOS.** Divide the largest converted type size by
the smallest and compare that to the same ratio in the source. Do it for the ends of the spacing
scale too. If the two ratios differ by more than a couple of percent, per-style rounding has crept
in; the symptom reads as wrong padding rather than wrong type.

**A converted size that looks wrong is evidence against the FACTOR, not licence to adjust one
style.** If a 25px headline looks small, 2.2 may be the wrong factor for this library: revisit the
factor with the audit and the designer who confirmed it, put the whole ramp through the new one, and
re-run the ratio check. Never nudge one style.

**THE TWO FACTOR TENSION: choosing a target email width AND a type factor independently reintroduces
two factors.** It is a genuine tension with no clean answer, so it has to be declared rather than
resolved: name the split, and never pick one factor and pretend it covered both quantities. The
width ratio and the type ratio only agree when the source was drawn at an exact multiple of the
target width, and usually it was not.

**The check, run once in foundations and stated in the report:** divide the source width by the
target email width, compare that ratio to the chosen type factor, and if they differ by more than a
couple of percent, SAY SO and name which factor governs which quantities. Unless a designer decides
otherwise, the type factor governs type sizes, line heights, and the spacing scale, and the target
email width governs the body width and everything measured across it (content width, column splits,
image widths): email width is a hard constraint from the clients, legibility a hard constraint on
type. Write it down as a sentence with both numbers in it.

**REFERENCE ONLY: no factor, and no missing number.** This tier preserves no proportion, so the
tension above does not arise. So:

- **Derive nothing.** Not from the width, not from the ramp, and not "for information" beside the
  real numbers. A factor recorded anywhere gets applied by whoever reads it next.
- **The numbers are the standards** listed at the top of this section, with one content width for
  every module and one section padding library-wide. Rounding onto a multiple of 8 is not a second
  factor here, it is the specification.
- **There is no ratio check**, because there is no factor. What replaces it is a read-back: the
  built ramp is the standard ramp, body at 16, each step present once.
- **A module whose margins do not match the source is CORRECT**, and the foundations report and
  every batch report have to say so in words, or the next reader corrects the library back toward
  the source.

### 0.7 DOUBLE PADDING: a gap belongs to ONE block, never to both

The space between two stacked blocks is one decision, made once, on one node. When the block above
already carries a `paddingBottom`, the block below must NOT add a `paddingTop` for the same gap, and
the reverse: the two values add (40 plus 30 renders as 70).

**Failure signature:**

- The gap looks roughly twice what the design shows, while each of the two paddings that produced it
  is individually plausible.
- A leaf frame's height exceeds its content by exactly the padding you wrote, and the module's total
  height is over by the same number (an `mj-image-Frame` measuring 362 around a 332 rectangle).
- Removing either value alone fixes the look.

**Where to put it: on the preceding block's `paddingBottom`.** Each block owns the gap that follows
it, so a block switched off (`visible = false`, or a BOOLEAN component property, section 8.2) takes
its spacing away with it.

This holds at every level: wrapper to section, section to column, column to leaf pair. Before
writing any padding, read what the sibling above it already carries. The worker JSON paddings are
already complete for vertical rhythm (section 0.5; the horizontal section padding is the one value
foundations overrides, section 0.3.1), so a vertical padding you add on top of them is almost always
this bug.

**At library level the inter-module gap has a fixed owner: the module wrapper's `paddingBottom`.**
Give every module's wrapper a `paddingBottom` from the audit's spacing ladder (32 in the measured
library) and the LAST module (the footer) 0. Then zero any section-level vertical padding that was
doing inter-module duty. Two modules touching with zero gap on the canvas is the tell that the owner
is missing.

### 0.8 A geometry write inside an INSTANCE can silently NO-OP, so read it back

`resize()` on a node nested three or more levels deep inside a component instance does nothing: no
error is thrown and the dimensions read back unchanged, even after setting
`layoutSizingVertical = 'FIXED'` on that node first. **Only the instance root accepts an explicit
resize.**

**Range writes on text share the failure mode.** A `setRangeFills` (or any `setRange*`) call can
silently not take. After writing, read back with `getStyledTextSegments` for the property you set
and confirm the segmentation is what you intended.

**The working pattern**, in this order:

1. Set `layoutSizingVertical = 'FILL'` down the whole descendant chain, from the instance's own
   child to the node you actually want to resize.
2. Set `primaryAxisSizingMode = 'FIXED'` on the top-level INSTANCE, because a frame hugging its
   primary axis absorbs the resize. This is the one sanctioned transient FIXED height in the spec
   (0.1), live only for steps 3 and 4.
3. `resize()` the INSTANCE. The height cascades to every FILL descendant.
4. Read the target node's dimensions back and confirm they moved.
5. Put the sizing back where section 0.1 wants it: once the target node carries the height, set its
   own vertical sizing to FIXED (a RECTANGLE carries its pixels and has no hug, section 4.2), then
   return the descendant frames and the instance root to HUG, and read those back too. The finished
   module still has to pass checklist item 7.

**After ANY geometry write inside an instance, READ IT BACK, and treat an unchanged value as a
FAILED WRITE.** The same holds for sizing modes and paddings written to instance internals.
