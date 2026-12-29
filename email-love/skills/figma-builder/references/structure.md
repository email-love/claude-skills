# Email Love structure: ground truth

Taken from how the Email Love plugin works, not from inference. Cite this rather than guessing.

## How the plugin identifies a node

`getMetaName(node)` returns the **`name` plugin data key** if present, else the Figma layer
name. `getName()` then parses a tag from that string: a bare string is used
whole, or `Label, (mjml:mj-section)` yields tag `mj-section` with frame name `Label`.

- A layer named `mj-section Report CTA` with no `name` key **fails**: the whole string is read
  as the tag. Use `Report CTA, (mjml:mj-section)` or the shared key.
- `setSharedPluginData('emaillove', 'name', 'mj-section')` is the robust path: `getPD` reads
  private data first and falls back to the shared `emaillove` namespace.

An **email template** root is identified by `nodeType === 'mainFrame'` and carries no tag. A
**design-system module** root carries no `nodeType` and is identified by its tag, `mj-wrapper`.
The two shapes are mutually exclusive and upload through different screens: see "Promoting a
frame" below.

## Alignment: the trap

`getPrimaryAlign(node, layout)` reads **`primaryAxisAlignItems`** and maps
it to *horizontal* alignment:

| primaryAxisAlignItems | exported align |
| --- | --- |
| `MIN` | left |
| `MAX` | right |
| anything else (incl. `CENTER`) | center |

In Figma a **vertical** auto-layout centers horizontally via `counterAxisAlignItems`, so a
column that looks centered on canvas exports `align="left"`. Plugin-built nodes set **both axes
to the same value**:

| node | layoutMode | primary | counter |
| --- | --- | --- | --- |
| `mj-section` | HORIZONTAL | CENTER | CENTER |
| `mj-column` (left) | VERTICAL | MIN | MIN |
| `mj-column` (centered) | VERTICAL | CENTER | CENTER |
| `mj-text-Frame` | HORIZONTAL | CENTER | CENTER |

**Rule: set `primaryAxisAlignItems` and `counterAxisAlignItems` to the same value.** That value
is what exports. Note `mj-text-Frame` is HORIZONTAL, not vertical.

Buttons read alignment from their **parent**: `extractButtonJson` calls
`getPrimaryAlign(node.parent, 'row')`, so the exported `align` comes off the `mj-button-Frame`
wrapper, not the `mj-button` node. Mirror the same value on the containing column when all of
the column's content shares it (`render-spec.md` section 4.3); the two must not fight.

## Node types

**Containers:** `mj-body`, `mj-wrapper`, `mj-section`, `mj-group`, `mj-column`,
`mj-column-inner`

**Content block frames (outer wrappers):** `mj-text-Frame`, `mj-image-Frame`,
`mj-button-Frame`, `mj-hero-Frame`, `mj-hero-Image`, `mj-divider-Frame`

**Content blocks (inner nodes):** `mj-text`, `mj-image`, `mj-button`, `mj-button-text`,
`mj-hero`, `mj-divider`, `mj-raw`, `mj-raw-text`, `mj-spacer`

**Others:** `mj-social` / `mj-social-element`, `mj-navbar` / `mj-navbar-link` / `mj-nav-text`,
`mj-table` / `mj-table-row` / `mj-table-column` / `mj-table-text` / `mj-table-image`,
`beforeIcon-Frame` / `afterIcon-Frame`

Nothing in this list expresses z-order, overlap, or absolute position, and no plugin data key adds
them. A source photo that bleeds past its block or sits behind copy is rebuilt as a two column
row, the Two Column Swap in `render-spec.md` section 3.4.1. Do not improvise a container for it:
an unrecognized frame is flattened to an image (below).

## Every content leaf is a tagged pair

The wrapper carries layout; the inner node carries content, and **both must be tagged**:

```
mj-text-Frame   → mj-text     (the TEXT node)
mj-image-Frame  → mj-image    (a RECTANGLE with the image fill)
mj-button-Frame → mj-button   (whose own direct child is a TEXT node)
mj-divider-Frame→ mj-divider  (a line/rectangle)
```

`extractButtonJson` finds the label via `node.children?.find(c => c.type === 'TEXT')` on the
`mj-button` node, so the text must be a **direct** child of it.

Two failure modes, both silent:

1. **Untagged content is flattened, not skipped.** Anything unrecognized hits
   `renderNodeAsImage`, the path that powers editable images. A
   missing `mj-button` tag turns a live button into a PNG with no text or link.
2. **An untagged frame swallows its whole subtree.** An unrecognized frame between a column and
   its leaves flattens everything beneath it into one image. Every frame in the chain must
   resolve to a type.

**Style the inner node, not the wrapper.** A wrapper with an image fill and no children exports
as an empty cell. An image is `mj-image-Frame` *containing* a rectangle; a divider is
`mj-divider-Frame` *containing* a line.

## mj-group

For elements that must stay side by side on mobile (columns otherwise stack). Contains
`mj-column`s, and **must be a child of `mj-section`**, never of a column.

**In Figma, give those inner columns FIXED pixel widths.** The exporter derives the MJML
percentages from them: a 560 wide group holding two 280 columns
exports as 50% and 50%. Do not use FILL sizing or try to express a percentage in Figma.

Pinned columns that hold text need **slack**: the canvas measures text in a different font binary
from the one the email loads, and a pinned column cannot grow, so a label that fits exactly on
canvas wraps in Preview. Rule and numbers in `render-spec.md` section 3.3.1.

To stop a whole section stacking without a group, set `stackColumns` = `'false'` on the section.
Wrapper-level `stackColumns`/`reverseStack` propagate down to child sections that lack their own.

**A group is not the vehicle for the Two Column Swap** (`render-spec.md` section 3.4.1). That
pattern wants the stacking a group suppresses, so it uses a plain `mj-section` holding two
`mj-column`s. Use a group only when the design must stay side by side at 390px.

## mj-raw

A frame named `mj-raw` containing **exactly one TEXT child** (conventionally `mj-raw-text`)
whose characters are emitted verbatim. `extractRawJson` reads `node.children[0]` unguarded, so
an empty `mj-raw` frame **breaks the export**. Raw content is **skipped in the plugin preview
but included in the export**, so a raw section absent from Preview is usually fine.

## Writable plugin data keys

All read through `getPD`, so agents can set them in the shared `emaillove` namespace. A value
already set in **private** data always wins; agent values apply only where nothing was set.

| Key | On | Purpose |
| --- | --- | --- |
| `nodeType` = `mainFrame` | **email template root only** | marks an email template. **Never write it on a design-system module root**: the upload still runs and archives the block as a whole email |
| `name` | any node, **including a module root** (`mj-wrapper`) | the MJML tag |
| `backgroundColor`, `contentColor`, `textColor`, `linkColor`, `buttonTextColor`, `buttonContentColor` | email template root | theme colors. On a **child** node, including a module's own `mj-wrapper` component, the same keys are per-node **dark mode** overrides, not theme, and `buttonContentColor` / `buttonTextColor` export unconditionally rather than only when they differ from the enclosing email. Leave them off a module unless a designer asked for a dark-mode treatment on that block |
| `lightThemeBackgroundColor` | email template root | the `mj-body` background hex; defaults to `#ffffff` when empty |
| `fallBackFontName` | email template root | the font the exported stack falls back to, `Arial` unless set. Also decides how much slack a pinned column needs (`render-spec.md` 3.3.1) |
| `href` | the tagged INNER node, never its `-Frame` wrapper: the `mj-button` frame, the `mj-image` rectangle, the hero | link. Each extractor calls `getPD(node, 'href')` on the inner node |
| `altText` | the `mj-image` RECTANGLE, same as `href` | alt text |
| `emailSubject`, `emailPreHeader` | root | subject and preheader |
| `mobileStylesPaddingTop/Right/Bottom/Left` (+ `Inner*`) | wrapper, section, column, or element frame | mobile padding. **Inert without `isPaddingActive`** |
| `isPaddingActive` = `'true'` | same node as the padding | switches the padding override on. Omitting it is silent: values store, read back, and do nothing |
| `fontSize` + `fontSize_mode` = `'override'` | the `mj-text` / `mj-button-text` TEXT node | mobile font size. Bare property name + `_mode` switch, a different convention from the padding keys |
| `lineHeight` + `lineHeight_mode`, `letterSpacing` + `letterSpacing_mode` | the TEXT node | same pattern |
| `mobileStylesHideInMobileDevice` / `HideInDesktopDevice` = `'true'` | any node | per-device visibility |
| `mobileStylesTextAlign`, `mobileStylesAlign` | element frame | mobile alignment |
| `stackColumns`, `reverseStack` | section/wrapper | mobile stacking |
| `breakpoint` | root | when mobile styles switch on (defaults to frame width) |

Mobile keys are FLAT on the node. The exporter's serialised JSON groups them into
`mobileStylesCommonProperties` objects; that is the payload view, and writing objects back onto
nodes does not work. Every key above was observed by having the plugin's Mobile Styles tab write
it and reading the node back; treat any key NOT in this table as unverified until observed the
same way.

There is **no** plugin data key that saves a component into a plugin section. Do not write
`saveName` or `saveCategory`; the plugin reads neither. See "Promoting a frame" below.

Empty theme colors on the root are **not neutral**: the exporter substitutes dark-theme
defaults, so a light email exports with dark globals.

## Promoting a frame: an EMAIL TEMPLATE and a MODULE are different shapes

Saving into a design system is an upload driven through the plugin UI, not a "save me" plugin
data key. **What** you may select depends on which of two things you built, and each
goes in through its own screen. Decide which before you build, not at
save time.

| | **EMAIL TEMPLATE** | **DESIGN-SYSTEM MODULE** |
| --- | --- | --- |
| What it is | one sendable email | one reusable block placed into many emails |
| Root node | FRAME or COMPONENT carrying no `mj-*` tag | COMPONENT that **is** the `mj-wrapper` |
| `nodeType` = `mainFrame` | **required** on the root | **must be absent.** With it the upload archives the block as a whole email |
| Shared `name` on the root | none | `mj-wrapper` |
| Theme color keys | all of them, on the root | per-node dark-mode overrides only; usually none |
| Directly inside it | `mj-wrapper` components | `mj-section` frames |
| Root layer name | the email name | the module name (becomes the component name) |

**A module is not a small email.** An email root *contains* wrapper components; a module *is* one
of them. The plugin creates every `mj-wrapper` it renders as a COMPONENT, not a FRAME, so a
wrapper-as-component is the plugin's own shape.

### The two save screens

Each shape has its own screen, and they check different things:

- **Email template** (Custom Templates, Add New Template): rejects any selection **without**
  `nodeType = 'mainFrame'`, with "Please select valid email template".
- **Module** (the **Assets sidebar Upload button**): keys off the tag, not the marker. Only a
  wrapper tagged `mj-wrapper` gets the temporary `mainFrame` envelope and the MCP companion JSON. A
  module root not tagged `mj-wrapper` is archived as a whole email and produces no MCP JSON. The
  route also refuses to start without a selected design system ("Please select a design system
  first!") and takes a **multi selection**, uploading every selected wrapper in one batch.

Marking a node **both** ways is worse than either mistake: both serializers test the `mainFrame`
branch before any wrapper handling, so the output is a nested `mjml` document inside
`mj-body` that nothing downstream can compile.

### Saving an email template through the UI

1. Select the top-level frame. It must carry `nodeType = 'mainFrame'` or the sandbox rejects it
   with "Please select valid email template".
2. A design system must already be selected, or you get "Please select a design system first!"
3. In the Custom Templates panel, click **Add New Template**, pick a category, confirm.

The upload is stored under **the raw Figma frame name**.

Two consequences, which apply equally to a module's component name:

- **Rename the frame before saving.** The frame name becomes the component name,
  so saving straight after an AI Import produces a component named `EmailLove_clone`.
  There is no rename field in the dialog.
- **A promoted component carries no on-node record of where it went.** Keep
  your own note of the category and name you saved it under.

### Saving a module through the UI

A different screen, the one a conversion or a gap-fill block uses:

1. Select the design system in the plugin, or the upload refuses to start.
2. Open the Assets sidebar section the module belongs to. That section is the category it uploads
   into; there is no category picker at confirm time. The 13 predefined sections are Pre-Header,
   Header, Heroes, Single Column, Two Column, Three Column, Four Column, Buttons, Reviews, Images,
   Lists, Order Tables, Footer.
3. Select the `mj-wrapper` component (or several of them) on the canvas, click **Upload**, and
   confirm. A multi selection uploads as one batch.

Do NOT send a module through Custom Templates, Add New Template: that path rejects anything
without `nodeType = 'mainFrame'`, which is every correctly built module.

## Frames created by AI Import

`createFrameInFigma` presets every new frame to a **dark palette**:
background `#000000`, content `#1f1f1f`, text and link `#ffffff`, whatever the imported design.
Correct a light-brand import's Appearance before export or it exports with dark globals.

Position is hardcoded to `viewport.center.x - 640`, `viewport.center.y - 100` with **no per-frame
offset**, so a multi-frame batch import stacks every result at the same coordinates.
