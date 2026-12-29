# Render spec: buttons, dividers and spacers

Part of the Email Love render spec. Section numbers run across all of its files; see
[render-spec.md](render-spec.md) for which file holds which section.

### 4.3 mj-button: `mj-button-Frame` wrapping FRAME `mj-button` whose DIRECT child is a TEXT node

Three levels. The TEXT node MUST be a direct child of the `mj-button` frame:
`extractButtonJson` locates it via `node.children.find(c => c.type === 'TEXT')`.

Level 1, wrapper FRAME:
- Shared `name` = `mj-button-Frame`. Layer name e.g. `Button Block`.
- `layoutMode = 'HORIZONTAL'`, both sizing HUG (FILL width as column child,
  height stays HUG).
- `primaryAxisAlignItems` from the mj-button `align` (left = MIN,
  right = MAX, else CENTER); `counterAxisAlignItems` = SAME value.
  The exporter reads the button's alignment from this frame, the button's
  direct parent (`getPrimaryAlign(node.parent, 'row')`). Also mirror the
  same alignment on the containing column's axes when all of the column's
  content shares it (see 3.4); the two must not fight.
- `padding-*` from the mj-button attrs go HERE.
- `fills = []` unless `container-background-color` is set.

Level 2, FRAME `mj-button`:
- Shared `name` = `mj-button`.
- `layoutMode = 'HORIZONTAL'`, `layoutSizingVertical = 'HUG'` always (the height is text height plus
  `inner-padding`, never a number you set), and `layoutSizingHorizontal` per section 0.4, because
  **width here is a mobile behavior decision**:
  - `'HUG'` (the default; worker buttons are auto width) exports an auto-width button that keeps its
    width on mobile.
  - `'FILL'` exports a full-width button and sets `applyFullWidth`; say so in your report.
  - `'FIXED'` exports an explicit `width`, kept on mobile. Only when the design system pins a button
    width, with label slack per section 3.3.1.
- `primaryAxisAlignItems` from `text-align` (default CENTER);
  `counterAxisAlignItems = 'CENTER'`.
- `background-color` to one SOLID fill (a missing fill exports
  `background-color: transparent`).
- `border-radius` to `cornerRadius` (e.g. 25).
- `border` shorthand (e.g. `2px solid #1A1A4B`) to strokes:
  `strokes = [SOLID color]`, `strokeWeight = weight`. `border: 0px` means no
  strokes.
- `inner-padding` `"T R B L"` to paddings: `paddingTop = T`, `paddingRight = R`,
  `paddingBottom = B`, `paddingLeft = L` (e.g. `15px 25px 15px 25px` gives 15/25/15/25). Avoid
  asymmetric inner padding: the plugin's own re-import swaps left/right. This padding is the
  button's touch target and the only thing that sets its height, so check the result is at least 44px
  tall rather than reaching for a fixed height.
- Shared plugin data ON THIS FRAME:

  | key | from |
  | --- | --- |
  | `href` | MJML `href` (omit when absent) |

Level 3, TEXT node (direct child of the `mj-button` frame):
- Shared `name` = `mj-button-text`. Layer name e.g. `Button Text`.
- `characters` = the button `content` (plain text, rule 11).
- Font family/style/size/line-height/text-transform/text-decoration mapped
  exactly as in 4.1, from the mj-button attrs.
- `color` attr to the TEXT fill (this exports as the button label color).
- `textAlignHorizontal = 'CENTER'`, `textAlignVertical = 'CENTER'`.
- `layoutSizingHorizontal = 'HUG'`, `layoutSizingVertical = 'HUG'`.

The exported button `height` is read from the `mj-button` frame's height
(auto: text height + vertical inner padding) and the font attributes are read
from the TEXT child. Do not add any other children (no icons in this spec's
scope; icon frames have their own `beforeIcon-Frame`/`afterIcon-Frame` tags
and are out of scope).

### 4.4 mj-divider: `mj-divider-Frame` wrapping a LINE `mj-divider`

Wrapper FRAME:
- Shared `name` = `mj-divider-Frame`. Layer name e.g. `Divider`.
- `layoutMode = 'HORIZONTAL'`, vertical HUG, FILL width as column child. Space
  above and below a rule is this frame's padding, never its height.
- `primaryAxisAlignItems` from `align` (default CENTER);
  `counterAxisAlignItems` = SAME value... the exporter reads divider `align`
  from this wrapper via `getPrimaryAlign(node.parent, 'row')`, same pattern
  as buttons and images.
- `padding-*` from the mj-divider attrs go HERE.
- `fills = []` unless `container-background-color`.

Inner LINE node (use `figma.createLine()`, not a rectangle: the exporter
reads `strokes`, `strokeWeight`, and `dashPattern`):
- Shared `name` = `mj-divider`.
- `strokes = [SOLID <border-color>]` (default `#000000`).
- `strokeWeight` = numeric `border-width` (default 1).
- `dashPattern`: `[]` for solid, `[4, 4]` for dashed, `[1, 2]` for dotted.
- `resize(W, 0)` where W = numeric `width` if given in px, else the column
  content width; then `layoutSizingHorizontal = 'FILL'` for a full-width
  divider. The exporter emits `width: <node.width>px`. A LINE is not a frame
  and has no hug; its zero height is the geometry of a line, not a sizing
  choice.

### 4.5 mj-spacer: single FRAME (no pair), and the one fixed height in the spec

**Try not to need one**: fold a gap-only spacer into padding per section 0.2. Build one only when
the design needs a standalone gap of its own, for example a colored band or a gap inside a bordered
column.

When you do build one:

- Node: FRAME, direct child of the column.
- Shared `name` = `mj-spacer`. Layer name e.g. `Spacer`.
- `layoutMode = 'HORIZONTAL'`. Fills: `[]` for a plain gap; a single bound SOLID fill where the
  spacer IS a colored band, which exports as `container-background-color` and is the intended
  mechanism for that case.
- `resize(width, H)` with H = numeric `height` attr, then `layoutSizingVertical = 'FIXED'` and
  `layoutSizingHorizontal = 'FILL'` as a column child. The exporter emits `height: <node.height>px`.
- **This is the only FIXED vertical sizing anywhere in this spec** (0.2). It is not a precedent for
  any other node.
- `padding-*` attrs map to the frame's paddings.
- No children.
