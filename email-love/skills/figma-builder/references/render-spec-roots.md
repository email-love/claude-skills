# Render spec: the two root shapes

Part of the Email Love render spec. Section numbers run across all of its files; see
[render-spec.md](render-spec.md) for which file holds which section.

## 2. WHICH ARE YOU BUILDING? Email template or design-system module

**Answer this before you create a single node.** There are exactly two root shapes in an Email Love
file, and they are not interchangeable. Building the wrong one produces a module that uploads as a
broken email, or an email the plugin refuses to open.

| | **EMAIL TEMPLATE** | **DESIGN-SYSTEM MODULE** |
| --- | --- | --- |
| What it is | One sendable email | One reusable block that gets dropped into many emails |
| Root node | FRAME (or COMPONENT) that carries NO `mj-*` tag | COMPONENT that **is** the `mj-wrapper` |
| `nodeType` = `mainFrame` | **REQUIRED** on the root | **FORBIDDEN.** Nothing stops the upload: the marker makes the block archive as a whole email |
| Shared `name` on the root | none (the root is untagged) | `mj-wrapper` |
| Theme color keys | all eight, on the root, alongside the `nodeType` marker (2.1) | none by default (see 2.2) |
| Root layer name | the email name | **the module name** (it becomes the saved component name and its storage path) |
| What lives directly inside | `mj-wrapper` components, stacked | `mj-section` frames |
| Component properties | rarely; a campaign email is a one-off | **yes, they live here** (section 8) |

The one-line test: **is this a whole email someone will send, or one block someone will place into
many emails?** Heroes, footers, copy blocks, 2-up product rows, banners: those are modules. A
migration builds **modules**, not emails.

**A module is not a small email.** An email template root *contains* wrapper components; a module
*is* one of them, with no wrapper inside it and no `mainFrame` above it (section 2.3).

Sections 3 through 6 apply identically to both shapes. Only the root differs.

### 2.1 EMAIL TEMPLATE root (one per MJML document)

Create a top-level FRAME on the target page. It may be a COMPONENT instead
(section 7) when the whole email is meant to be reused; nothing below changes.

- **Geometry:** `resize(W, 100)` where `W` = numeric `mj-body` `width` (usually `600`), then
  `layoutMode = 'VERTICAL'` and immediately `layoutSizingVertical = 'HUG'`, horizontal FIXED at `W`.
  `primaryAxisAlignItems = counterAxisAlignItems = 'MIN'`. `itemSpacing = 0`, all paddings 0. The
  `100` is a throwaway; the root's height must never be left FIXED (section 0.1). The width is one
  of the four load-bearing FIXED widths (0.3).
- **Layer name:** the email name (this becomes the component name and S3 path
  if the frame is later saved, so keep it clean). Do NOT put a tag in the root
  layer name, and do NOT write a `name` key on it: the root is identified by
  `nodeType`, not by a tag.
- **Shared plugin data (namespace `emaillove`), all REQUIRED:**

  | key | value |
  | --- | --- |
  | `nodeType` | `mainFrame` (this is how the plugin recognizes the template; without it nothing else matters) |
  | `backgroundColor` | DARK MODE page background. Recommended `#000000` |
  | `contentColor` | DARK MODE wrapper background. Recommended `#000000` (black on black, no seams; the plugin's older default `#1F1F1F` shows the content column as a grey block) |
  | `textColor` | DARK MODE text color. Recommended `#FFFFFF` |
  | `linkColor` | DARK MODE link color. Recommended `#FFFFFF` |
  | `buttonContentColor` | DARK MODE button background. A MID-TONE brand colour, never white or light (Mac Mail forces light backgrounds to dark grey even in the dark theme) |
  | `buttonTextColor` | DARK MODE button label color. `#FFFFFF` with the mid-tone button; set both |
  | `lightThemeBackgroundColor` | the LIGHT mj-body background hex; exports as mj-body `background-color` (defaults to `#ffffff` when empty). The one light value in the set |
  | `fallBackFontName` | `Arial` |

  **The six theme keys are DARK MODE values, and filling them with the light palette ships
  light-on-light.** Those keys only fire inside the dark-mode media query, so a light
  `backgroundColor` puts light text on a light ground the moment a client flips to dark. Always set
  all of them. Where the values come from, in priority order:
  1. The audit's Palette section carries a dark-mode proposal per role with contrast ratios; use it
     on EVERY email root, identically.
  2. Where no audit proposal exists, use the house defaults above, which are the exporter's own dark
     CSS values, and flag for design review. Never substitute the light palette as a stand-in.
  3. Sanity-check the proposal's `contentColor` before writing it: in dark mode it is painted on the
     WRAPPER while section and column fills are forced to transparent, so every filled cell flattens
     into that ONE surface. A brand hex that belongs to one surface (a footer band that stays its
     color in both modes) is a per-node override on that module (section 2.2); the global key takes
     the neutral default.

  **And say in the hand-off that dark mode flattens module fills** into the one wrapper surface,
  whatever contentColor is. That is exporter behaviour, unreachable from Figma; surface it as a
  product limitation instead of building around it. An image background is NOT a workaround: images
  are not erased, so a baked card keeps its light colors under forced-white text.
- Optional: `emailSubject`, `emailPreHeader` (plain strings).
- Also give the root frame a visible SOLID fill of the body background so the
  canvas looks right.
- Children: the `mj-wrapper` components in document order (section 3.1 builds
  them). After appending each wrapper set its
  `layoutSizingHorizontal = 'FILL'`.

The `mjml`, `mj-head`, `mj-body` tags themselves produce NO Figma nodes; the
exporter reconstructs them (body width comes from the root frame's width).

### 2.2 DESIGN-SYSTEM MODULE root: the mj-wrapper IS the component

There is no separate root. Create a COMPONENT and tag it `mj-wrapper`. That component **is** the
wrapper, so section 3.1 describes this exact node, minus its "direct child of the root" line.

```js
const moduleRoot = figma.createComponent()
moduleRoot.name = 'Hero, text led'                                   // the module name
moduleRoot.setSharedPluginData('emaillove', 'name', 'mj-wrapper')    // the ONLY required key
// and NOT: setSharedPluginData('emaillove', 'nodeType', 'mainFrame')
```

- **Node:** COMPONENT (`figma.createComponent()`), a direct child of its category page. Not a FRAME:
  `addComponentProperty` does not exist on a FrameNode. Section 7 has the four rules that keep a
  COMPONENT root working.
- **Shared `name` = `mj-wrapper`.** This key makes the plugin treat the selection as a saveable
  top-level block. A module tagged `mj-section` or left untagged is not a module.
- **`nodeType`: never write it.** Not `mainFrame`, not anything else (2.3).
- **Layer name = the module name**, clean and human: it becomes both the saved component name and
  its storage path, and the save dialog has no rename field. `Hero, text led` and
  `Footer, legal + social` are good; `EmailLove_clone`, `Frame 42`, and anything containing `mj-`
  are not.
- **Geometry:** identical to an email root (2.1), horizontal FIXED at the email width.
- **Paddings, fill, radius, `fullWidth`, `stackColumns` / `reverseStack`:** all per section 3.1.
- **Children:** `mj-section` frames in order, each set to `layoutSizingHorizontal = 'FILL'` after
  append. **No `mj-wrapper` inside a module** (the exporter does not map a wrapper inside a
  wrapper), and no `mainFrame` anywhere in the subtree.
- **Component properties live here** (section 8), because this component directly owns the section,
  column, and leaf nodes.
- **Theme color keys: leave them off unless a designer asked for a dark-mode treatment on this
  specific block.** On a wrapper they are per-node dark-mode *overrides*, not the email-level theme.
  The plugin writes `backgroundColor` / `contentColor` / `textColor` / `linkColor` onto every
  wrapper component it creates, where they mean "override the enclosing email
  for this block". `buttonContentColor` and `buttonTextColor` are emitted unconditionally whenever
  they are non-empty, so a module carrying them ships its own dark-mode CSS into every email it is
  placed in. So the default for a converted module is **exactly one theme key:
  `contentColor = 'transparent'`**, in the shared namespace, on the module root: the value the
  plugin itself writes on every wrapper (private `contentColor: 'transparent'`), which lets the
  exporter clear the wrapper's light fill in dark mode so the email's black shows through with no
  seams. The email root supplies everything else. The one sanctioned deviation: a module whose
  surface keeps its brand color in BOTH modes (a footer band, an offer bar). Write `contentColor`
  with that hex on the module's MAIN component, once (instances mirror shared plugin data). When
  that kept band carries a button, also write `buttonContentColor = '#000000'` and
  `buttonTextColor = '#FFFFFF'` on the same main, or the email's dark button colour disappears into
  the band; this is the only place the unconditional pair is correct.

  **Precedence:** the plugin keeps its own PRIVATE copy of these keys and reads it first; the shared
  `emaillove` copy is consulted only when private is empty. A legacy master can store a private
  `#1f1f1f` (the plugin's old default), which no shared write can override. Check the private value
  before trusting a shared write on a pre-existing master, through Figma's REST API (ask for the
  node with the data of plugin 1387891288648822744) or by asking the user to look in the plugin; a stored hex the design did not choose is a
  one-time Appearance-tab fix by a human, not an agent task. The Email Love MCP exporter
  (`emaillove_export_figma`) reads the shared namespace only, so its render cannot confirm or deny a
  private value.

### 2.3 Why: how the plugin treats each shape

1. **Every `mj-wrapper` the plugin builds is already a COMPONENT.** Do not "fix" wrapper components into frames, and do not wrap one in something else to make it
   look like a root.
2. **The two shapes go in through two different screens, and each one rejects the other.** Custom
   Templates, Add New Template is the email-template route, and it rejects any selection *without* the
   marker, with "Please select valid email template". The module route is the **Assets sidebar
   Upload button**, which needs a selected design system. It takes several selected nodes at once,
   so a whole approved batch uploads together.
3. **The design-system upload path keys off the `mj-wrapper` tag, not the marker.** Only
   for a node tagged `mj-wrapper` does the plugin wrap a clone in its own temporary `mainFrame`
   envelope and generate the MCP companion JSON. A module root that is not tagged
   `mj-wrapper` is archived as if it were a whole email and gets **no MCP JSON at all**.
4. **Marking a node both ways is worse than either mistake.** In both serializers the `mainFrame`
   branch is tested *before* any wrapper handling. So a node carrying `name = mj-wrapper`
   **and** `nodeType = mainFrame` counts as a wrapper, gets cloned into the temp envelope,
   and then still matches the `mainFrame` branch inside that envelope, producing a nested `mjml`
   document inside `mj-body` that nothing downstream can compile.

**Strip `nodeType` from every module component. Non-negotiable.**
