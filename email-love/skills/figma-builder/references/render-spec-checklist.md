# Render spec: the post-build checklist

Part of the Email Love render spec. Section numbers run across all of its files; see
[render-spec.md](render-spec.md) for which file holds which section.

## 9. Post-build checklist (run per module before handing off)

1. **The root matches the shape you meant to build** (section 2), and only one
   of these two lines is true of it:
   - **EMAIL TEMPLATE:** shared `nodeType = mainFrame`, ALL theme color keys
     plus `lightThemeBackgroundColor` and `fallBackFontName`, no `name` key, and
     its direct children are `mj-wrapper` components.
   - **DESIGN-SYSTEM MODULE:** shared `name = mj-wrapper`, **no `nodeType` key
     anywhere in the tree**, no theme keys unless a designer asked for a
     dark-mode treatment on this block, layer name is the module name, and its
     direct children are `mj-section` frames. Read `nodeType` back off the root
     and confirm it is empty; a leftover `mainFrame` uploads as a whole email.
2. Every FRAME/RECT/LINE/TEXT you created has shared `name` set to exactly
   one known tag; zero untagged frames anywhere in the tree, except a deliberate
   editable-image region for a verdict B or C module (ground rule 3), which your
   report names. No node is relying on the layer-name fallback.
3. Every node's layer name is the display name for its tag (section 6.1), and
   no friendly string was written into the plugin data `name` key. The one
   exception is a module root, whose layer name is the module name (section 6).
4. Every leaf is a complete pair; every `mj-button` has a direct TEXT child;
   no empty wrapper frames.
5. `primaryAxisAlignItems === counterAxisAlignItems` on every auto-layout
   frame, WITH the documented multi-column exception: a section whose columns
   have unequal content heights keeps `primaryAxisAlignItems = 'MIN'`
   (vertical-align: top) alongside the content's horizontal alignment, per the
   alignment rules above. Record each such top-align exception as intentional;
   any OTHER axis mismatch fails this check.
6. All nodes `visible = true` (except a region you deliberately left off via a
   BOOLEAN default); `itemSpacing = 0` everywhere; no stray fills.
7. **Every frame in the tree has `layoutSizingVertical === 'HUG'`.** Walk the whole tree and check,
   root included. The only FIXED height allowed is on an `mj-spacer`; the only hard heights are on
   the `mj-image` rectangle and the `mj-divider` line, neither of which is a frame (section 0.1).
8. **Every FIXED width is one of the four load-bearing cases** (root, columns in a multi-column
   section, columns in a group, the image rectangle). Lone columns are FILL and groups are HUG
   (section 0.3). A button is not one of the four: HUG, FILL, and a deliberately pinned FIXED are
   all valid there (0.4, item 10).
9. **Every pinned-width column that contains text has slack, and every pinned string was
   sanity-checked against the exported font, not the canvas font** (section 3.3.1).
   `max(ceil(hug * 1.12), hug + 8)` plus horizontal padding, or 1.25 in place of 1.12 where the
   root's `fallBackFontName` is Verdana, Tahoma, or Georgia, and the inner group percentages still
   sum to 100. FILL columns are exempt.
10. **Every button's width sizing was a decision.** HUG unless the design calls
    for a full-width CTA, in which case FILL, which is also what makes it full
    width on mobile (section 0.4). Buttons are at least 44px tall, from
    `inner-padding` rather than a set height.
11. All vertical spacing is padding: no gaps produced by a taller frame, by
    `itemSpacing`, or by a manually positioned node (which exports as nothing).
12. Root width equals the mj-body width; vertical section paddings equal the worker attrs. All of
    those numbers are at email scale (section 0.6): the root is 600 or 640, body copy is a size
    email actually uses, and the audit's confirmed factor was applied on an authoritative or partial
    source while no factor exists on a reference-only one. **And the text-bearing column resolves to
    the library's ONE content width** (section 0.3.1): read the resolved width back off the column,
    compare it to the foundations number, and check that a multi-column split still sums to it.
    Full-bleed image bands and card insets are the two sanctioned exceptions.
13. If it is a module: the root is a COMPONENT tagged `mj-wrapper`, a direct
    child of its category page, not inside a COMPONENT_SET or a Figma SECTION,
    with no stray instances of it left on the page, and there is no second
    `mj-wrapper` nested inside it.
14. Every component property you added was re-read back off the node to confirm
    the binding landed, and each one has a reason you can state in the report.
15. No em dashes in any layer name, plugin data value, or text characters.
16. Compare a fresh screenshot of the frame against the source screenshot you
    converted from, for spacing, alignment, and color parity. Small color and
    font-metric differences are acceptable; missing content, zero-height
    sections, clipped text, and alignment flips are not.
17. **No gap is paid for twice.** For every pair of stacked siblings, exactly one
    of them carries the padding that separates them, and it is the one above
    (section 0.7). Any frame whose height exceeds its content by exactly a
    padding you wrote is this bug.
18. **Every image is a render of its source node, not a raw fill** (section 4.2.1), so any crop or
    z-order clipping is baked into the pixels. Each rectangle's height is the render's aspect ratio
    at the width you chose, and the width itself was a recorded decision (full bleed or the source's
    inset). **No asset was padded or stretched to fit a rectangle**: the rectangle was sized to the
    asset, per instance where one component holds photos of different shapes. Look at the edges of
    each PNG you exported for baked-in white. **Every per-instance resize was read back off the
    node** (section 0.8); an unchanged dimension is a failed write.
19. **Every overlap or edge bleed in the source became a two column row** (section 3.4.1), never an
    improvised container and never a flattened image. Per swap: both columns FIXED and summing to
    the section content box, the text column pinned with 3.3.1 slack, the image column the
    remainder, the `mj-image` height the render's natural aspect at that column's content width, no
    `mj-group`, and the gutter paid by one column only. Your report names the swap and states that
    the overlap is the whole of what was lost.
20. **No `mj-image` rectangle was left without an image fill because its asset looked missing**
    (section 4.2.2). A row of icons or badges carried as one raster was sliced out of a
    high-multiple render, with boundaries found by inspecting the image rather than by equal
    columns, crops applied to the master by rectangle name, and the per-icon resolution stated. If
    it could not be sliced, the report says so and names the ask.
