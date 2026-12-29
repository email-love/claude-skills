# Render spec: attribute rules

Part of the Email Love render spec. Section numbers run across all of its files; see
[render-spec.md](render-spec.md) for which file holds which section.

## 5. Cross-cutting attribute rules

### 5.1 Padding

Worker `padding-top/right/bottom/left` are always explicit px strings.
`parseFloat` them onto the OWNING frame per the tables above. Rules of thumb:
container tags (wrapper/section/column/group/column-inner) carry their own
paddings; leaf tags carry theirs on the PAIR WRAPPER frame (the exporter
reads `node.parent.padding*` for text, button, image, divider). A shorthand
`padding` attr, if ever present, expands CSS-style before mapping.

Padding is also the only mechanism for vertical rhythm, and section 0.5 has the level-by-level table
with typical ranges for any gap the worker JSON does not already specify. Never pay again for a gap
the block above already pays for (section 0.7).

### 5.2 Colors

All colors are hex strings. One SOLID fill per background; TEXT fills for
text color. `transparent` or absent means `fills = []`. The exporter converts
`fills[0].color` back to hex and ignores opacity everywhere except the
text/button/spacer container checks, so never leave a "hidden" 0-opacity
fill lying around.

#### 5.2.1 Measuring a type size off a screenshot

When the worker returns a size and the ramp says a different one, or when two plausible sizes
disagree by 4 pixels, do not guess. Measure ink height off a screenshot of the source:

1. Crop tightly to one line of text in the source screenshot.
2. Threshold to isolate the glyphs from the background.
3. Measure the pixel height of the ink; call it `measuredCapHeight`.
4. Pick a reference line elsewhere in the source whose size you already know
   from the audit's ramp, in the same casing (all-caps for all-caps, mixed-case
   for mixed-case), and measure its ink height too; call these `knownSize` and
   `knownCapHeight`.
5. Solve:

   ```
   size = knownSize * (measuredCapHeight / knownCapHeight)
   ```

**Same casing only.** Ascenders and descenders change the cap-to-em ratio, so mixing casings shifts
the answer by two or three px. Two measured references: an all-caps line at 28px measured 20px of
ink; a mixed-case line at 36px measured 33px.

**Round the result onto the audit's ramp, never to the nearest round number.** Measuring chooses
between ramp steps; it never invents one. A computed 39.2 does not become a new 40 step: it lands on
36 or 44, whichever ramp step is correct. A step the audit is missing is a foundations decision, not
this step's discovery.

### 5.3 Alignment master table

| Node | Property read by exporter | Exported as |
| --- | --- | --- |
| `mj-section` | `primaryAxisAlignItems` ('row' map) | section `text-align` |
| `mj-group` | `primaryAxisAlignItems` ('row'), `counterAxisAlignItems` ('row') | group left/right class, `vertical-align` |
| `mj-column` | `primaryAxisAlignItems` ('col' map: MIN top, MAX bottom, else middle) | column `vertical-align` |
| `mj-column` | `counterAxisAlignItems` ('col' map: MIN left, MAX right, else center) | column-level `text-align !important` CSS |
| TEXT `mj-text` | `textAlignHorizontal` | text `align` |
| `mj-image-Frame` | `primaryAxisAlignItems` ('row') | image `align` |
| `mj-button-Frame` | `primaryAxisAlignItems` ('row') | button `align` |
| `mj-button` | `primaryAxisAlignItems` ('row') | button `text-align` |
| `mj-divider-Frame` | `primaryAxisAlignItems` ('row') | divider `align` |

'row' map: MIN = left, MAX = right, anything else = center. Always set the
counter axis to the same value as the primary on every one of these frames.

### 5.4 Column width handling

- Single column: section 600 wide with `padding-left/right: 20px` and a FILL column (which resolves
  to 560) exports `width: 100%`. A lone column is FILL, never a pinned pixel (section 0.3).
- Multi column: widths export as percentages of the section content box.
  280 + 280 in a 560 content box gives 50% + 50%. The worker may bake gutters
  as column paddings (e.g. `padding-right: 10px` on the left column); keep
  those as paddings, do NOT convert them to itemSpacing.
- Inside `mj-group`: same math against the group's content box; MJML gets the
  required percentage widths automatically.
- **The content box itself is a library decision, not a per-module one** (section 0.3.1). It is the
  one padding you override from the worker; full-bleed image bands and card insets are the two
  sanctioned exceptions.

### 5.5 href and alt

`href` and `alt` NEVER live in layer names or geometry; they are shared
plugin data: `href` on the `mj-image` rectangle and on the `mj-button` frame;
`altText` on the `mj-image` rectangle. Omit the key entirely when the worker
value is empty or `#`.

### 5.6 Borders

Per-side `border-top/right/bottom/left` ("Wpx style #hex"): set
`strokes = [SOLID hex]` plus `strokeTopWeight` etc. per side (0 for absent
sides). Uniform `border` shorthand: `strokes` + `strokeWeight`. Dashed and
dotted map to `dashPattern` `[4,4]` / `[1,2]`. The exporter reads stroke
color from `strokes[0]` and per-side weights.
