# Render spec: text and images

Part of the Email Love render spec. Section numbers run across all of its files; see
[render-spec.md](render-spec.md) for which file holds which section.

## 4. Leaf pairs

Every content leaf is TWO tagged nodes: an outer wrapper FRAME that carries
layout (paddings, alignment, container background) and an inner node that
carries content. Style the inner node, not the wrapper. Both must be tagged.
A wrapper with a fill and no child exports as an empty cell.

Every pair wrapper hugs vertically (section 0.1); `mj-spacer` in 4.5 is the one deliberate
exception.

### 4.1 mj-text: `mj-text-Frame` wrapping a TEXT node `mj-text`

Wrapper FRAME:
- Shared `name` = `mj-text-Frame`. Layer name e.g. `Text Block`.
- `layoutMode = 'HORIZONTAL'` (yes, horizontal), vertical HUG, never FIXED (section 0.1).
  `primaryAxisAlignItems = counterAxisAlignItems = 'CENTER'`.
- `padding-*` from the mj-text attrs go HERE (the exporter reads
  `node.parent.paddingTop` etc. off this frame).
- `fills = []` unless the MJML has `container-background-color`, which
  becomes this frame's SOLID fill.
- As a column child: `layoutSizingHorizontal = 'FILL'`.

Inner TEXT node (direct child):
- Shared `name` = `mj-text`.
- `layoutSizingHorizontal = 'FILL'`, `layoutSizingVertical = 'HUG'` (so
  `node.width` equals the column content width; alignment happens inside the
  text box).
- Property mapping (all read back by `extractTextJson`):

  | MJML attr | TEXT property |
  | --- | --- |
  | `align` | `textAlignHorizontal` = LEFT / CENTER / RIGHT (this is the ONLY source of the exported `align`) |
  | `color` | one SOLID fill |
  | `font-family` | `fontName.family` (first of the stack) |
  | `font-weight` + `font-style` | `fontName.style` per the table in rule 9 |
  | `font-size` | `fontSize` (px number) |
  | `line-height` | `lineHeight` PERCENT (ratio * 100), AUTO allowed for 1.2/1 |
  | `letter-spacing` | `letterSpacing` `{ unit: 'PIXELS' }` |
  | `text-transform` | `textCase`: uppercase = UPPER, lowercase = LOWER, capitalize = TITLE, none = ORIGINAL |
  | `text-decoration` | `textDecoration`: underline = UNDERLINE, line-through = STRIKETHROUGH, none = NONE |
  | `content` | `characters` after HTML conversion (rule 11); links via `setRangeHyperlink` |

- Also set `textAlignVertical = 'CENTER'`.

### 4.2 mj-image: `mj-image-Frame` wrapping a RECTANGLE `mj-image`

Wrapper FRAME:
- Shared `name` = `mj-image-Frame`. Layer name e.g. `Image Block`.
- `layoutMode = 'HORIZONTAL'`, both sizing HUG (FILL width as column child,
  height stays HUG so it takes the rectangle's height).
- `primaryAxisAlignItems` from `align`: left = MIN, right = MAX, center or
  absent = CENTER. Set `counterAxisAlignItems` to the SAME value.
- `padding-*` from the mj-image attrs go HERE.
- `fills = []` ALWAYS.
- Never copy the rectangle's height onto this frame. The wrapper hugs; the
  rectangle carries the pixels.

Inner RECTANGLE (direct child):
- Shared `name` = `mj-image`.
- `resize(width, height)` from the MJML `width`/`height` attrs (numeric px). Keep
  `layoutSizingHorizontal = 'FIXED'` so the rectangle keeps its size. A RECTANGLE is not a frame: it
  has no hug, and its pixel size is one of the four load-bearing FIXED widths in section 0.3. A hard
  height is expected here, and safe because a rectangle has no children to clip.
- Fill: an IMAGE fill, `scaleMode: 'FILL'`, from an image that is already in the target file.
  `figma.createImageAsync(src)` is NOT available to an external agent, so a worker `src` URL cannot
  become a fill directly; section 4.2.1 has the route for anything coming from the customer's source
  file. If `src` is `"placeholder"` or unavailable, substitute the matching asset already
  round-tripped into the target file's foundations pages when one exists (logos especially);
  otherwise use one SOLID light gray fill (`#E8E8E8`). The exporter re-exports the node's own pixels
  to S3, so a gray rect exports as a gray image.
- `cornerRadius` from `border-radius` (exporter emits the max of wrapper and
  rectangle radius; setting it on the rectangle is sufficient).
- Shared plugin data ON THE RECTANGLE (not the wrapper):

  | key | from |
  | --- | --- |
  | `href` | MJML `href` (omit when absent; never write `#`) |
  | `altText` | MJML `alt` |

- Sizing note: if the rectangle width is LESS than the column content width the exporter drops
  `fluid-on-mobile` (class `lf`); if equal it keeps it (`nf`). So measure against the column content
  width you actually built, which is the library's (section 0.3.1) rather than the worker's side
  margin: an image meant to fill its column takes that number and stays fluid, a 134 logo does not.

### 4.2.1 Bringing an image across from the source file: RENDER the node, never the raw fill

Two things sit between an image's raw bytes and what you see on the canvas, and neither travels with
the raw asset:

- **A crop transform.** An image fill with `scaleMode: 'CROP'` carries an `imageTransform` matrix:
  which part of the photograph is showing, and at what zoom. Export the raw fill and you get the
  full frame back with that transform discarded. The symptom is dead space around the subject,
  misreported as a spacing bug.
- **Clipping by overlapping siblings.** Unstructured sources clip by z-order and not by masks: a
  shape, a band of background, or another image sits on top and hides part of the picture. Those
  pixels exist in no single node. Only a render captures it.

So, for every image you bring across: **render the node as it appears and use the render.** Never
the raw fill, never the asset behind `fills[0].imageHash`. If the audit's row for a module says its
images are clipped by z-order rather than by masks, or that they carry a crop, that is this rule and
it is not optional.

The route, since `figma.createImageAsync` is unavailable to an agent:

1. Export the NODE in the source file as a PNG at 2x, with the Figma connection's asset export tool
   (`get_screenshot` on the node, or `node.exportAsync`, do the same job).
2. **Open the exported PNG before you upload it, and look at it.** Three failure modes each present
   as a layout bug rather than an asset bug:
   1. **Baked-in white.** A node whose own background is white exports opaque, and dropped onto a
      colored band it reads as a white box. For line art, key the white to transparency and set the
      color explicitly; for a photographic cutout, flood-fill the surround from the border to the
      band color (preserves white highlights inside the product). **But before either: when the
      source node's own geometry defines the silhouette, rebuild that geometry as a mask instead of
      keying by color.** A `cornerRadius` at or above half the node's shorter side is a circle (for
      example `cornerRadius: 369.4`); an ELLIPSE node, a vector mask, or a clipping parent are the
      same case. Composite the render through that mask, 4x supersampled, onto the band color. This
      is exact, needs no tolerance, and is the only approach that works when subject and background
      are within roughly 10 units per channel, which is the normal case for a white product on a
      cream ground. Reach for color keying only when the silhouette is not recoverable from node
      geometry.
   2. **The neighbour's content.** When slicing out of a rendered parent frame (render once, crop
      locally), **check the crop's far edge against where the adjacent column starts**, not against
      the source node's declared width. A node can be wider than its visible content, and the
      difference will be somebody else's text (`Lor`, `L`, `con`, and a button edge baked into a
      photo while the geometry reads correct).
   3. **A fused row that is not missing.** Section 4.2.2 covers this.

   For a sliced icon set, composite each one onto its real band color and look at the result before
   uploading.
3. Use the Figma connection's asset upload tool to place that PNG onto the `mj-image` rectangle in the target file. The crop is
   baked into the pixels now, so the fill is a plain `scaleMode: 'FILL'` with an identity transform.
4. Verify against a screenshot of the SOURCE NODE, never against the source's raw asset.

**Aspect ratio: preserve the render's, never stretch to fit a chosen width.** Measure the ratio on
the rendered PNG and derive the height from the width you picked:
`height = round(targetWidth * renderH / renderW)`. A 995 x 550 render placed at 600 wide is 332
tall; never round it to something tidier. If a height decided earlier, or already on the rectangle,
disagrees with the render, the render wins and the rectangle changes.

**NEVER PAD AN ASSET TO FIT A CONTAINER.** Size the container to the asset, never the asset to the
container: the `mj-image` rectangle has exactly one correct height, the asset's natural aspect at
the width you chose. Nothing is ever added to an asset or taken off one to make a number work. Both
ways of forcing a different height are defects:

- **Padding the export.** Adding white, or any background, to the exported PNG so its ratio matches
  a rectangle you already have. The padding is now part of the asset and renders in every client.
- **Stretching the asset.** Keeping the rectangle's ratio and letting the fill distort to cover it,
  or letting `scaleMode: 'FILL'` crop a second time.

**Both read as a spacing bug, not an image bug.** When a reported gap cannot be found in the
padding, inspect the pixels of the asset.

**Corollary for design systems: a height that has to vary cannot live on the component.** When a
module is meant to hold photographs of different shapes, the width belongs to the component and
**the height belongs to the instance**: build the master at the natural aspect of one representative
photo, and resize the `mj-image` rectangle on each instance to that instance's own photo. Note it on
the module so the next builder reads the master's height as a starting point, not a constraint.

Resizing that rectangle per instance needs the pattern in section 0.8 (FILL the descendant chain,
resize the INSTANCE, read the rectangle's dimensions back).

**Width is a decision, so make it deliberately and state it.** A source image narrower than its
canvas (995 in a 1089 wide design, so about 91 percent) is inset by design, not full bleed. Either
reproduce the inset as horizontal padding on the `mj-image-Frame`, at email scale and snapped to the
spacing scale the foundations already use, or take it full bleed at the body width. Pick against the
design system's established patterns, and record which you chose and why in the batch report.

### 4.2.2 Recovering assets from a combined raster

A source design often carries a row of small things as ONE image: social icons, payment badges,
store badges, rating stars. The email needs them apart, because each icon is its own `mj-image`
with its own `href`.

**Slice the raster. Do not conclude the assets are missing**, ask the customer for them, or ship
empty rectangles: they exist in fused form and have to be cut out of a render.

The route:

1. **Render the strip large.** Use the Figma connection's asset export tool on the strip node, at 3x
   or 4x. A plain screenshot is capped at the node's own pixel size, which leaves too few pixels per icon to crop from.
2. **Find the boundaries by inspecting the image, never by dividing the width into equal columns.**
   Profile the render: sum brightness, or alpha, per column, then read off the runs of ink separated
   by runs of background and take one cluster per icon. That also counts the icons, which catches a
   strip holding five when the structure expects six.
3. **Crop each cluster on a shared vertical band**, centered on that icon's own horizontal ink
   center, with the same padding on every crop. Cropping each one tight to its own bounds throws
   away the shared baseline and scale: the wide ones come out small and the narrow ones large.
4. **Apply by name, on the master.** Name the crops in reading order, confirm the order visually
   before you apply anything, and match each crop to its rectangle by the rectangle's name rather
   than by child index. Put the fills on the COMPONENT, so every existing instance inherits them.

**Resolution check, and state the answer either way.** Before slicing, divide the render's width by
the number of icons and compare that against the width they will be placed at. A crop smaller than
its `mj-image` width will be visibly soft, and rendering a small strip larger does not add pixels.
When the raster is too small to slice, ask for the individual assets or a vector source; never ship
blurry crops. The report says either "sliced at N px per icon for a 24px placement" or "the strip is
too low-resolution to slice, individual assets needed".

**The inverse rule: never CREATE a combined raster.** When assets are independently linked or
independently positioned in the source (brand logos, social icons, nav items), build one `mj-image`
per asset at its intended display dimensions and natural aspect ratio. Combining them into one strip
costs the per-item hrefs, softens every mark, and forecloses mobile recomposition.
