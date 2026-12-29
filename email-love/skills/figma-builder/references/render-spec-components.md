# Render spec: components and their properties

Part of the Email Love render spec. Section numbers run across all of its files; see
[render-spec.md](render-spec.md) for which file holds which section.

## 7. Components: when a node is a COMPONENT instead of a FRAME

**Make it a COMPONENT when it is meant to be reused**: a converted design-system module (always), a
section you built to fill a gap and intend to save into the library, a foundations button or badge
that other modules instance. Keep it a FRAME when it is a one-off campaign email that nobody will
instance.

This is safe: the export gate whitelists `FRAME`, `INSTANCE`, `COMPONENT` at the root and at every
container level (the email-root branch is `nodeType === 'mainFrame'` plus that whitelist, and the
HTML export path has no node-type check on the root); Add New Template tests plugin data only, never
`node.type`; the plugin itself creates every `mj-wrapper` as a COMPONENT (section 2.3); and an
instance surfaces the main component's plugin data, so an instance of a componentized module still
exports correctly.

The calls, either at creation or by promoting a finished frame. **Which plugin data you write
depends entirely on section 2**, and the two sets are mutually exclusive:

```js
// build it as a component from the start...
const root = figma.createComponent()          // instead of figma.createFrame()
// ...or promote the frame you already finished:
const root = figma.createComponentFromNode(frame)

// A DESIGN-SYSTEM MODULE (section 2.2): the component IS the mj-wrapper.
root.name = 'Hero, text led'                                // the saved component name
root.setSharedPluginData('emaillove', 'name', 'mj-wrapper')
// no nodeType key. Writing 'mainFrame' here breaks the module upload (2.3).

// A REUSABLE WHOLE EMAIL (section 2.1): the component is the untagged root.
root.name = 'Welcome email'
root.setSharedPluginData('emaillove', 'nodeType', 'mainFrame')
// plus the eight theme keys. No 'name' key on this node.
```

Everything else in this spec applies unchanged: a ComponentNode supports the same auto-layout,
sizing, padding, fill, resize, and plugin data calls the frame sections use.

Four rules keep a COMPONENT root working:

1. **Keep it a direct child of the page.** The plugin's template discovery enumerates DIRECT page
   children and filters on plugin data. A root pulled into a COMPONENT_SET (someone adds variants to
   it) vanishes from the plugin's template picker, so never combine template roots into a variant
   set. A Figma SECTION swallows a root the same way, FRAME roots included.
2. **Do not leave instances of a template root on the page.** Instances inherit the main component's
   plugin data, so an instance of a template root also reads as a template. To show a module in use,
   place it inside an email root, not loose on the library page.
3. **Properties go on the component that owns the node** (section 8), which is the MODULE, never the
   email root: every `mj-wrapper` is itself a COMPONENT, and Figma rejects
   `componentPropertyReferences` on an instance sublayer. That is one more reason a module must not
   be built as a `mainFrame` wrapping a wrapper.
4. **Do not write `isStandalone`.** The shipped plugin build ignores that key entirely (it is behind
   a compile-time flag that is off), so a "standalone" section or hero sitting directly under the
   root gets no wrapper-level controls in the properties sidebar and is not eligible for the Upload
   button. Keep `mj-wrapper` as the top-level block boundary and put properties on the wrapper-level
   component.

---

## 8. Component properties

Properties let a marketer use a rebuilt module without opening it. They are an agent-side layer on
top of the plugin's plugin data model: the plugin neither writes nor reads them, and they change
nothing about the export except through `visible` (see 8.2).

Three hard constraints before any code:

- `addComponentProperty` exists **only** on ComponentNode and ComponentSetNode.
  A FrameNode does not have the method. Convert first (section 7).
- The property id that comes back is **suffixed** (`Body#12:3`). Always bind and
  set with the returned id, never with the bare name.
- Figma refuses `componentPropertyReferences` on an **instance sublayer**. The
  property must be added to the component that directly contains the node you
  are binding.

There are exactly four property types: BOOLEAN, TEXT, INSTANCE_SWAP, VARIANT.
**There is no image property type**, so an `mj-image` fill cannot be exposed as
a property; image swapping stays a plugin-side fill edit.

### 8.1 TEXT, bound to `characters`, for copy that changes per send

Bind the inner TEXT node, never the wrapper: the `mj-text` node inside a
`mj-text-Frame`, or `mj-button-text`, `mj-nav-text`, `mj-table-text`.

```js
const headline = moduleRoot.addComponentProperty('Headline', 'TEXT', textNode.characters)
textNode.componentPropertyReferences = { characters: headline }
// later, on an instance:
instance.setProperties({ [headline]: 'New headline' })
```

`characters` is only valid on a TextNode. This is safe for export because the
exporter reads the live `characters` off the node at extract time.

### 8.2 BOOLEAN, bound to `visible`, for optional regions

Bind the block-level wrapper frame, never the inner leaf: the
`mj-button-Frame` for an optional CTA, the `mj-image-Frame` for an optional
image, the eyebrow's `mj-text-Frame`.

```js
const showBtn = moduleRoot.addComponentProperty('Show Button', 'BOOLEAN', true)
ctaFrame.componentPropertyReferences = { visible: showBtn }
```

This composes with the exporter, which returns early on any node where `visible` is false: flipping
the boolean off on an instance removes the block from the exported MJML and HTML rather than
shipping a hidden element.

### 8.3 INSTANCE_SWAP, bound to `mainComponent`, for style variants

Bind an INSTANCE node inside the module, in practice the button instance
pointing at a foundations button.

```js
const style = moduleRoot.addComponentProperty(
  'Button Style',
  'INSTANCE_SWAP',
  primaryButton.id,           // node id: a local component's `key` is empty
  {
    preferredValues: [
      { type: 'COMPONENT', key: primaryButton.id },
      { type: 'COMPONENT', key: inverseButton.id },
      { type: 'COMPONENT', key: textLink.id },
    ],
  },
)
buttonInstance.componentPropertyReferences = { mainComponent: style }
```

In a freshly converted library every component is local and unpublished, so its `key` is an **empty
string** and `type: 'LOCAL_COMPONENT'` is rejected outright. Use the node id and
`type: 'COMPONENT'`. Switch to published keys only once the library has been published.

### 8.4 VARIANT

Only meaningful on a ComponentSetNode, and added to the set rather than to a
member. Skip it for email modules unless you deliberately want a variant set,
and remember rule 1 in section 7: a template root inside a component set
disappears from the plugin's picker.

### 8.5 Which properties to add

**A property whose binding is wrong is worse than no property.** It looks editable in the panel and
does nothing or edits the wrong node. Bind fewer things, and verify every binding by reading
`componentPropertyReferences` back off the node after you set it.

Derive properties from evidence, not from imagination:

- A BOOLEAN needs a sibling design in the source library where that region is
  genuinely absent.
- A TEXT needs evidence that the copy actually changes between sends (different
  values across variants, a template variable in the source, a date or offer).
- Boilerplate stays unbound: mailing address, legal lines, standing disclosures.
- Two to five properties per module is the working range. Zero is a legitimate answer for a module
  with no text node and no optional region, for example a fixed logo header. Four good properties
  beat twenty.

Name properties in plain language ("Show Button", "Headline", "Body", "Button Style") and reuse the
same names across modules so the panel reads consistently system-wide.

**The known failure:** a button label that lives on a sublayer inside a nested button instance
cannot be bound from the module. Add the TEXT property to the foundations button component itself
and let it surface through the instance: put the property on the component that owns the node.
