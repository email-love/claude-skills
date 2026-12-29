# Render spec: layer names

Part of the Email Love render spec. Section numbers run across all of its files; see
[render-spec.md](render-spec.md) for which file holds which section.

## 6. Layer names: friendly on the canvas, the tag in plugin data

Every node carries two names: `node.name`, the Figma layer name, is for the human who opens the
file; the plugin data key `name` (shared namespace `emaillove`) is the MJML tag. **The exporter
never reads the layer name for dispatch**: it resolves the tag through `getMetaName(node)` (ground
rule 1), falling back to `node.name` only when plugin data `name` is empty, so a friendly layer name
cannot break the export as long as the plugin data tag is there.

Name every node you create twice:

```js
const section = figma.createFrame()
section.name = 'Row (Contains columns that sit side by side)'   // for humans
section.setSharedPluginData('emaillove', 'name', 'mj-section')  // for the plugin
```

Use the display names in 6.1, the plugin's own strings.

Three ways this goes wrong:

1. **Skipping the plugin data write and relying on the fallback.** The plugin's
   `enableVariableNaming` helper copies `node.name` into plugin data `name` for any node where it is
   empty. Once that runs, the friendly label IS the tag, permanently, and the node matches no branch
   in the exporter. Write the tag at creation time on every node.
2. **Putting the friendly name in plugin data.** The plugin data value must be either the bare tag
   (`mj-section`) or the parsed form `Friendly, (mjml:mj-section)`. A friendly-only value is read
   whole as the tag, matches nothing, and the node is dropped with no error. Extra props ride in the
   same string when needed: `, (type:link)`, `, (group:Button)`.
3. **Button icon frames are the one exception.** The library-save and template-upload path finds a
   button's icon frames by a RAW layer-name substring check (`c.name.includes('beforeIcon-Frame')`),
   not through `getMetaName`, so a button whose icon frames carry only the friendly names loses its
   icons when the component is saved to the library. If you build button icons at all, keep the
   literal substring `beforeIcon-Frame` / `afterIcon-Frame` in the layer name; they are out of scope
   for this spec's leaf set (section 4.3), so the safe move is not to build them here.

The root is the one node whose naming depends on which shape you are building (section 2): an EMAIL
TEMPLATE root gets no tag at all (it is identified by `nodeType = mainFrame`) and its layer name is
the email name; a DESIGN-SYSTEM MODULE root is tagged `mj-wrapper` and its layer name is **the
module name**, not the display string
`Wrapper (Groups rows and sets the background for this section )`. Either way never put a tag in the
root layer name.

### 6.1 Display names by tag

| tag (plugin data `name`) | Figma layer name (`node.name`) |
| --- | --- |
| `mj-body` | Email Canvas |
| `mj-wrapper` | Wrapper (Groups rows and sets the background for this section ) |
| `mj-section` | Row (Contains columns that sit side by side) |
| `mj-column` | Column (Your images, text, buttons, and other content go in here) |
| `mj-column-inner` | Inner Column |
| `mj-group` | Group (Groups columns together for responsive stacking) |
| `mj-text-Frame` | Text Block |
| `mj-text` | Text |
| `mj-image-Frame` | Image Block |
| `mj-image` | Image |
| `mj-button-Frame` | Button Block |
| `mj-button` | Button |
| `mj-button-text` | Button Text |
| `mj-hero-Frame` | Hero Block |
| `mj-hero` | Hero |
| `mj-hero-Image` | Hero Image |
| `mj-divider-Frame` | Divider |
| `mj-divider` | Divider Line |
| `mj-raw` | Code Block |
| `mj-raw-text` | Code Text |
| `mj-spacer` | Spacer |
| `mj-social` | Social Bar |
| `mj-social-element` | Social Icon |
| `mj-navbar` | Nav Bar |
| `mj-navbar-link` | Nav Link |
| `mj-nav-text` | Nav Text |
| `mj-table` | Table |
| `mj-table-row` | Table Row |
| `mj-table-column` | Table Cell |
| `mj-table-text` | Table Text |
| `mj-table-image` | Table Image |
| `beforeIcon-Frame` | Before Icon (but see failure 3 above) |
| `afterIcon-Frame` | After Icon (but see failure 3 above) |

Reproduce these strings verbatim, including the stray space before the closing paren in the wrapper
string; that is what the plugin writes. Any tag not listed uses the tag itself as the layer name.

**Finding these nodes again later: `query()` does not match a layer name that contains a space.**
`query('FRAME[name*=Text Block]')` returns nothing against frames named `Text Block`, and every
display name in the table above contains a space. Traverse `children`, or use `findAllWithCriteria`
and filter on `node.name` yourself.

You may append a short human qualifier when a module holds several of the same block ("Text Block /
eyebrow"). Avoid the comma form, since `Label, (mjml:mj-text)` is the parsed tag syntax. Never
prepend anything that looks like a tag, and never let the qualifier replace the display name.

**The tags below the transcription set.** `mj-hero`, `mj-social`, `mj-navbar`, `mj-table`, and their
children are real plugin node types, but this spec's detailed attribute mapping covers the core set
only (sections 3 and 4). When the worker returns one of the others, compose the row from mapped
primitives instead, and reserve
`mj-hero` for the case where a design genuinely needs live text over a full-bleed background image.

**A band with decorative art needs neither `mj-hero` nor a baked bitmap.** `mj-section` has no
background-image mapping in this spec, and baking band and art into one image trades live text for a
picture of text. Build it as a full-bleed `mj-group` instead: the copy column carries the band fill
and any rounded edge, and a narrow decorative column carries the art, marked
`mobileStylesHideInMobileDevice` so it drops below the breakpoint (one of 0.3.1's sanctioned
full-bleed exceptions; the copy inside still starts at the content margin).

`mj-column` has no background-image mapping either, so art BEHIND live text inside a card has no
supported construction. When the art is an overlapping glyph or ornament, place it as an in-flow
`mj-image` inside the card above the content (the loss is the overhang only) and bind its visibility
to a BOOLEAN when the source itself ships variants without it. Do not bake the card into an image to
keep the overlap (section 2.1).

**Specifically for `mj-navbar`, do not invent a mapping. Rebuild as one `mj-text` with per-label
hyperlinks.** The worker returns `mj-navbar` for any row of links, and this spec has no mapping for
it: left in the tree the plugin rejects the node, and an improvised group fails section 3.3.2 at
phone width. The construction:

- One `mj-text` node whose characters carry every label in one string.
- One `setRangeHyperlink` per label pointing at that label's href.
- Between labels, a normal space plus one or more non-breaking spaces
  so the visible gap survives HTML whitespace collapsing while the line can
  still break between labels but never inside one.
- Type styling from the audit's Nav Link ramp entry, aligned per the design
  (centre for a nav strip, left for an inline row).

It reflows, which a group of pinned columns cannot (section 3.3.2), and it satisfies audit
constraints of the form "split the single text run into N separately linked items" without a
per-item column.
