# Render spec: design-converter MJML JSON to plugin-valid Figma frames

Use this to turn the MJML JSON returned by the design-converter worker
(SKILL.md, step B3) into Figma frames that the Email Love plugin will preview
and export correctly. You may ONLY use what can be written from outside the
plugin: layer names, geometry, auto-layout, fills/strokes/radii, TEXT node properties,
`setSharedPluginData('emaillove', key, value)`, and, for reusable modules,
component creation plus component properties (sections 7 and 8).

[structure.md](structure.md) is the source of truth for the plugin's own conventions. If
the two ever disagree, follow it.

The customer's SOURCE Figma file is STRICTLY READ ONLY. All writes go to the
target file only. Never use em dashes in any layer name, plugin data value,
or text characters.

**Read section 2 before you create anything.** This spec describes two different
things: an EMAIL TEMPLATE and a DESIGN-SYSTEM MODULE. They share every rule
except the root, and the root is where the difference is fatal. A migration
batch builds modules.

## Where each section is

The spec is split by topic. **Read every file below before you build**; the rules depend on each
other.

| Sections | File |
| --- | --- |
| Ground rules (1) | this file |
| Sizing: heights, widths, padding levels, scale, double padding (0 to 0.8) | [render-spec-sizing.md](render-spec-sizing.md) |
| The two root shapes: email template or design-system module (2 to 2.3) | [render-spec-roots.md](render-spec-roots.md) |
| Containers: wrapper, section, group, column (3 to 3.5) | [render-spec-containers.md](render-spec-containers.md) |
| Leaf pairs, text and images (4 to 4.2.2) | [render-spec-content.md](render-spec-content.md) |
| Buttons, dividers and spacers (4.3 to 4.5) | [render-spec-buttons.md](render-spec-buttons.md) |
| Padding, colors, alignment, links and borders (5 to 5.6) | [render-spec-attributes.md](render-spec-attributes.md) |
| Layer names and display names (6 to 6.1) | [render-spec-names.md](render-spec-names.md) |
| Components and component properties (7 to 8.5) | [render-spec-components.md](render-spec-components.md) |
| Post-build checklist (9) | [render-spec-checklist.md](render-spec-checklist.md) |

## 1. Non-negotiable ground rules

1. **Tag every node via shared plugin data.** The plugin identifies a node with `getMetaName(node)`:
   it reads the plugin data key `name` first (private, then the shared `emaillove` namespace), else
   the Figma layer name. Always write
   `node.setSharedPluginData('emaillove', 'name', '<exact tag>')`. The layer name is then free for a
   human label: the plugin's own display name for that tag (section 6). Never rely on the layer-name
   fallback. Without the shared key, the layer name itself would have to be either the bare tag
   (`mj-section`) or the parsed form `Label, (mjml:mj-section)`; a layer named
   `mj-section - Report CTA` with no shared key FAILS, because the whole string is read as the tag.
2. **Exact tag strings.** Matching is exact string equality against:
   `mj-wrapper`, `mj-section`, `mj-group`, `mj-column`, `mj-column-inner`,
   `mj-text-Frame`, `mj-text`, `mj-image-Frame`, `mj-image`,
   `mj-button-Frame`, `mj-button`, `mj-button-text`, `mj-divider-Frame`,
   `mj-divider`, `mj-spacer`. Case sensitive, `-Frame` suffix capitalized
   exactly as shown.
3. **Every frame in the chain must resolve to a known tag.** The exporter's fallback for anything
   unrecognized is `renderNodeAsImage`: it silently flattens the node AND its entire subtree into a
   hosted PNG. Never insert helper/group frames that are not one of the tags above. **The one
   sanctioned untagged frame is an editable-image region**, where a migration's inventory row
   carries verdict B or C and the design content is placed in a column deliberately untagged so the
   exporter flattens exactly that region. Record that decision in the report. Everywhere else, and
   in every email built outside a migration, untagged means broken.
4. **Visibility.** `extractNodeJson` returns early on `!node.visible`. Every
   node you create must end `visible = true`.
5. **Both axes, same value.** For horizontal alignment the exporter reads
   `primaryAxisAlignItems` and maps MIN to left, MAX to right, anything else
   (including CENTER) to center. On a VERTICAL frame that mapping is wrong for
   what you see on canvas, so the plugin's own components always set
   `primaryAxisAlignItems` and `counterAxisAlignItems` to the SAME value.
   Do the same on every auto-layout frame you create. The shared value is what
   exports.
6. **Fills discipline.** The exporter treats `fills[0]` as a background signal:
   - leaf wrapper frames (`mj-text-Frame`, `mj-button-Frame`,
     `mj-divider-Frame`, `mj-spacer`) with any visible fill export
     `container-background-color`
   - `mj-image-Frame` must always have `fills = []`
   - columns/sections/wrappers with a fill export `background-color`
   So: set `fills = []` on every frame that has no background in the MJML,
   and one SOLID fill of the exact hex when the MJML sets a background.
7. **itemSpacing = 0 everywhere.** Nonzero itemSpacing makes the exporter emit extra `c-gap` raw
   divs and half-padding CSS. All vertical rhythm in the worker JSON is expressed as padding; keep
   it that way. Not a taller frame either (section 0).
8. **Ignore `css-class` in the worker JSON.** The exporter regenerates classes
   (UUIDs plus `mj-s`, `mj-c`, `mj-t`, `mj-b` etc.). Never copy them anywhere.
9. **Fonts.** Load every font before setting characters. Map
   `font-family: "Arial, sans-serif"` to Figma family `Arial` (first entry of
   the stack, trimmed). Weight+style map to the Figma style name:

   | font-weight | style (normal) | style (italic) |
   | --- | --- | --- |
   | 100 | Thin | Thin Italic |
   | 200 | Extra Light | Extra Light Italic |
   | 300 | Light | Light Italic |
   | 400 | Regular | Italic |
   | 500 | Medium | Medium Italic |
   | 600 | Semi Bold | Semi Bold Italic |
   | 700 | Bold | Bold Italic |
   | 800 | Extra Bold | Extra Bold Italic |
   | 900 | Black | Black Italic |

   If a family lacks the style, fall back to Regular of the same family, then
   Inter Regular, and note it in your run report.
10. **Line-height.** Worker values are unitless ratios ("1.5"). Set Figma
    `lineHeight = { unit: 'PERCENT', value: ratio * 100 }` (1.5 becomes 150%).
    Exception: a ratio of exactly 1.2 or 1 may be left as `{ unit: 'AUTO' }`;
    the exporter emits AUTO as `1.2`.
11. **Content HTML.** Worker `content` strings may contain inline HTML.
    Convert: `<br>`/`<br/>` to `\n`; `<a href="...">text</a>` to a
    `setRangeHyperlink` on that character range; `<b>`/`<strong>` to the Bold
    style on that range (`setRangeFontName`); strip any other tags. Characters
    must contain no leftover markup.
