---
name: eds-converter
description: Convert an audited legacy Figma design system into a working Email Love design system, foundations first, then modules in batches with design review between batches. Builds under the audit's source fidelity tier, preserving the source's geometry where it is a specification and building to email standards where it is not. Use this skill whenever the user wants to convert, rebuild, or migrate their existing Figma email templates to the Email Love structure, run foundations, or convert a batch of modules, after the emaillove-migration-audit skill has produced their audit report. The audit report is required input; if it does not exist yet, run the audit first.
---

# Email Love EDS Converter

Convert an audited legacy design system into a working Email Love design system. This skill
follows a migration audit (the migration-audit skill produces it) and works in two
phases: foundations once, then modules in batches. A designer reviews between batches; never
convert the whole library in one unreviewed pass.

Three hard rules:

- **The customer's source file is read-only, always.** All building happens in a separate
  target file. Reads from the source are inspections, screenshots, and asset downloads only.
- **The audit report is required input.** It carries the source fidelity tier, the per-module
  classification (A/B/C/D plus any named concession), the scale factor where one applies, the
  brand foundations, and the flags. Do not re-derive what it already settled; do re-verify
  anything that looks wrong when you meet the actual nodes.
- **The SOURCE FIDELITY TIER decides where your numbers come from, so read it first.** Every
  phase below branches on it:
  - **AUTHORITATIVE:** the geometry IS the spec. Preserve the source's widths, margins, type
    sizes, and spacing. Deviating from a source number needs a reason, written down.
  - **PARTIAL:** preserve what the audit proved consistent, standardise what it did not, and flag
    each standardisation as a place the build differs from the source on purpose.
  - **REFERENCE ONLY:** take the brand (palette, typefaces, logo), the copy, and the module
    structure. **Build the geometry to email standards, and do not scale anything.** There is no
    factor to read, no source proportion to preserve, and no source ratio to check against. A
    source measurement is not evidence here.

  A tier is a judgement the audit recommends and the customer's designer can overrule. If they
  overrule it, build under the tier they give you and record whose call it was.

**If your environment lets you choose a model, use your most capable one for this skill**: a rule
dropped partway becomes a component that silently breaks on export later. Emails built afterward
against the verified design system can use a faster model.

## Inputs

1. The migration audit report from the migration-audit skill (file or pasted).
2. The source Figma file link (read-only).
3. The target file: an existing one the team designates, or create one named
   "[Customer] - Email Love Design System" via the Figma MCP.
4. Which batch to run: "foundations", or a batch of modules named by their rows in the audit's
   **Module inventory** ("batch 1: the five modules the audit's Recommended next step lists
   first", or an explicit list of row names). An explicit list from the user wins over the
   audit's proposed batch.

### What you read out of the audit, by section name

The audit's sections map onto the phases below. Use the audit's own words for these artifacts:

- **Module inventory** (required in the report): the deduplicated module list. One row is one
  module, carrying its name (which becomes the component name), category, the designs it appears in,
  the source ref, verdict, concession, build constraints, and effort. The source ref is the
  appearance to convert from and the boundary to crop at, so never re-derive a split the audit
  already made; build constraints bind how that module is built (Phase 3). Phase 3 iterates over
  this, and Phase 2 builds the component pages in its category ORDER. There is no per-design
  conversion pass: the report's Per-design roll-up is context for the customer, not a work list.
- **Source fidelity** (required in the report): the tier, plus the signals behind it. **Read this
  before any other section**, and state the tier in your first line to the user.
- **Scale factor** (required unless the source is REFERENCE ONLY): the number every geometry
  decision is divided by. Read it; never re-derive it (see Phase 2). On REFERENCE ONLY this section
  states email standards instead of a number. **That is a finished answer:** do not derive a factor
  of your own, not from the width, not from the ramp, and not "for information".
- **Brand foundations:** the type ramp on email-safe fallbacks, the proposed theme colors, the
  spacing scale, the button styles, the target email width, and the source's content margin as a
  percentage of source width with the content width it converts to. Phase 2 builds from these and
  SETS the library's one content width from that derived value (where an older audit carries no
  margin percentage, Phase 2 decides the content width itself and says so). **On REFERENCE ONLY,
  only the brand half of this section is source material:** the palette, the typefaces, the logo,
  the copy. The geometry half (ramp sizes, spacing scale, content width) is the email standards the
  audit stated.
- **Flags:** the gates. Two always block work: the scale factor when the audit's two derivations
  disagreed, and each named concession. Both need a human "yes" before the affected modules get
  built. **A third joins them whenever Flags carries the source fidelity tier** (a judgement call,
  audit Step 8): the tier needs the same yes. Where the tier is REFERENCE ONLY, ask it as one
  confirming sentence at the start of foundations: their brand comes across and the geometry will be
  ours.

If the report has no Module inventory, it predates this contract. Do not improvise a module list
out of a per-design table: run the audit skill again.

A report with a Module inventory but **no Source fidelity section** predates the fidelity contract;
settle that with a question instead of a re-run. Ask the audit's own signals: is the source at a
standard email width with a mobile variant, are equivalent margins identical rather than merely
similar, and does it have local text styles, paint styles, variables, components, and auto layout.
Most of those present is AUTHORITATIVE, almost none is REFERENCE ONLY, a mix is PARTIAL, and a
source at neither a standard width nor consistent margins cannot be AUTHORITATIVE. Record the tier
and that you settled it here rather than reading it. **A missing Scale factor is a gap only on
AUTHORITATIVE or PARTIAL**; on a REFERENCE ONLY one, do not go back for the number.

## How long this takes

Set the user's expectations from this before starting a batch. These are measured figures, not
guarantees, each timed on a batch of FIVE modules, with several agents working in parallel and an
adversarial verification pass on every module:

- rendering a batch from converted MJML: about 38 minutes
- restructuring a batch: about 31 minutes
- promoting a batch to components: about 28 minutes
- a sizing correction pass: about 18 minutes
- adding component properties: about 14 minutes

A single agent runs with less parallelism but fewer passes, so treat the figures as the shape of the
work, not a quote.

Honest ranges to give a user:

- **The audit** (the migration-audit skill): minutes, scaling with library size.
- **Foundations:** a single pass, comparable in length to one batch of modules.
- **A first batch of about five modules:** tens of minutes, and longer on an unstructured source.
- **A full library of a hundred or more modules:** multiple sessions, batched with a design review
  between batches.

**The time goes to round trips to Figma, not model thinking**, so node count predicts time better
than visual complexity. **Source shape moves the number most**: an unstructured source (groups,
absolute positioning, a scaled-up mockup) measured roughly three times slower per module than an
email-native one (frames already at 600 or 640, auto layout in place). **The worker is not the
bottleneck** (a few seconds to about half a minute per design). Never leave a user thinking the AI
is the slow part.

**Say this out loud before you begin.** At the start of every batch, tell the user roughly how long
you expect it to take and that progress will be quiet for long stretches.

### Report progress while it runs

Post exactly one line at each of these five points, and nowhere else:

1. **After the source census** (your read of the audit's Module inventory plus your first look at
   the source file): the counts found. Modules in the inventory, modules in this batch, designs they
   come from. **Add the source fidelity tier you are building under**, and on REFERENCE ONLY the one
   clause that the geometry is being built to email standards and their brand is what comes across.
2. **Before a batch starts:** what IS in it by module name, what is NOT and why (deferred,
   blocked on an unconfirmed concession, out of scope), and the opening estimate.
3. **After each module completes:** count, percentage, module name, revised remaining time.
4. **The moment a step is retried or a decision goes to the user:** a `recache=1` re-run, a
   trivial-response retry, an unconfirmed concession, an unsigned scale factor. Say it then, not
   in the batch report.
5. **At the end:** what was built, what was skipped, and why.

How each line is written:

- **A count and a percentage, never prose.** The denominator is the batch size you listed at
  checkpoint 2.
- **Name the module**, so the user can click it in Figma.
- **Revise the estimate from observed pace, every time**: after module 1, recompute the remainder
  from the real per-module cost in this file. Revising upward is fine.
- **Say what is happening now, in the user's language.** "Transcribing the footer, 43 nodes"
  tells them why it is slow. "Calling the worker" does not.
- **Module boundaries only.** Never narrate per node, per API call, or per screenshot.
- **Own an overrun the moment it is apparent**: say so at that module boundary, with the new number.

One worked example, the format to copy:

> Module 3 of 7 done, 43 percent: Global footer, 43 nodes transcribed. Modules are averaging 6
> minutes in this file against the 4 I estimated, so the remaining 4 are roughly 25 minutes,
> putting the batch near 45 minutes total against the 30 I opened with. Next: Module 4 of 7,
> Two column product row.

### Say when you STOP, too

**Never stop silently**: the user infers continuation from the last progress line, so silence reads
as still working. If you stop, for any reason, say so in the SAME message as the last of the work,
not in a later reply and not only once the user asks. Four things, every time:

- what you completed, in the checkpoint 3 format;
- what remains, by module name from the audit's Module inventory;
- why you stopped;
- the exact thing needed to resume, phrased so the user can send it straight back.

Qualifying reasons: a blocker, a decision only the user can make, a limit you have hit, or the end
of a unit of work. Finishing a batch IS a stop: checkpoint 5 plus the gate in Phase 3 step 7
announce it.

**Do not pause mid-batch.** The batch is the unit of work and the design review happens BETWEEN
batches (Phase 3 step 7). Either complete the batch, or stop AT the blocker and name it. An
overrun is not a blocker: it earns a revised number at the next module boundary, not a stop.

A blocker that stops a batch is one this file names: a concession with no human yes in the audit's
Flags, an unconfirmed scale factor, an asset or component library file so absent that the module
cannot be built, or another decision only a designer can make. Having built some of the batch does
not qualify, nor does the batch feeling long.

**Write resumable state, and say WHERE it is.** Keep a small JSON state file beside the per-module
MJML JSON from Phase 3 step 1, updated at each checkpoint 3: the batch number, the modules completed
and remaining by inventory name, the fidelity tier, and the scale factor and content width the batch
is built at. **Name its path in the stop message.**

One worked example, the format to copy, sent unprompted as one message:

> Stopped, not still running. Batch 1 of 3, 4 of 5 modules done, 80 percent: Global header, Hero with
> CTA, Two column product row, Testimonial, all built at the REFERENCE ONLY standards (600 body, 560
> content width). Remaining in this batch: Global footer. Why I stopped: the footer's inventory row
> carries the image bleed rebuilt as a two column row concession and there is no human yes on it in
> the audit's Flags, so building it now means rebuilding it. To resume, confirm the two column
> rebuild or say "defer the footer to batch 2", and I will finish the batch from the saved state at
> `./migration-state.json`.

## Phase 2: Foundations (run once per customer)

### Precondition check: confirm the references are present

Before building anything, confirm you can read both `references/render-spec.md` and
`references/structure.md`. They carry every MJML tag and attribute mapping and the exporter's ground
truth. If either is missing, tell the user before you start, name what you cannot verify (the
mapping for any tag not covered inline below, structural checklist items keyed by render-spec
section, worked examples of the Two Column Swap and the group rule, most of Phase 3 step 5's
verification), and either fetch a fresh skill bundle or agree a reduced scope with the user.

Confirm the two documentation files as well: `references/documentation.md`, the visual spec for
every doc page, and `references/doc-kit.md`, the builder that implements it. If either is missing,
tell the user the pages will meet the content contracts below but won't match the standard Email
Love layout, then carry on.

### The shared plugin data keys the exporter reads (inline, load-bearing)

The exporter reads shared plugin data in namespace `emaillove`. This table is the irreducible
contract, inline so a batch can proceed without the references; the render spec keeps the prose, the
worked examples, and the rationale.

| key | where it goes | value | what it does |
| --- | --- | --- | --- |
| `name` | every tagged node | the MJML tag string (`mj-wrapper`, `mj-section`, `mj-column`, `mj-column-inner`, `mj-text`, `mj-image`, `mj-button`, `mj-divider`, `mj-spacer`, `mj-social`, `mj-social-element`, `mj-group`, `mj-hero`, `mj-navbar`, `mj-navbar-link`, `mj-table`, `mj-raw`; frame variants add `-Frame`) | tells the exporter which MJML element this node emits. REQUIRED on every tagged node; the layer-name fallback is a fallback, not the contract. |
| `nodeType` | ONLY the root frame of a whole email | `'mainFrame'` | marks the frame as an email template. Absent on every module (an `mj-wrapper` component). Present on a module = the block uploads as a whole email and no component JSON is emitted. |
| `backgroundColor` | mainFrame root | hex | DARK MODE page background. Recommended `'#000000'`. These six keys only fire in dark mode (Apple Mail honours them; Gmail and Outlook auto-invert and ignore them); filling them with the light palette ships light-on-light. |
| `contentColor` | mainFrame root | hex | DARK MODE wrapper background. Recommended `'#000000'` (black on black, no seams). The plugin's older default `'#1F1F1F'` works but shows the content column as a grey block on the black page. |
| `textColor` | mainFrame root | hex | DARK MODE text color. Recommended `'#FFFFFF'`. |
| `linkColor` | mainFrame root | hex | DARK MODE link color. Recommended `'#FFFFFF'`. |
| `buttonContentColor` | mainFrame root | hex | DARK MODE button background. A MID-TONE brand colour (a red, a blue, a lighter purple). Never white or light: Mac Mail forces light backgrounds to dark grey even in the dark theme, so a white pill becomes a grey pill with unreadable text. |
| `buttonTextColor` | mainFrame root | hex | DARK MODE button label color. `'#FFFFFF'` with the mid-tone button above; set both, not one. |
| `contentColor` | every `mj-wrapper` module root | `'transparent'` | REQUIRED. The wrapper's own dark Content Color; the plugin writes this on every wrapper it creates, and in dark mode the exporter then clears the wrapper's light fill so the frame's black shows through. A wrapper storing a hex instead (older libraries carry the old default `#1f1f1f`) renders as a grey panel in Apple Mail. The one exception: a surface that must keep its colour in both modes (a brand offer bar, a navy strip, a dark footer) stores that hex here instead, on the MAIN component, once. |
| `buttonContentColor` + `buttonTextColor` | an `mj-wrapper` whose band is kept (above) and carries a button | `'#000000'` + `'#FFFFFF'` | so the button does not vanish into its own band in dark mode. Only on such wrappers; anywhere else leave both empty and let the email root supply them. |
| `lightThemeBackgroundColor` | mainFrame root | hex | the LIGHT mj-body `background-color`; defaults to `#FFFFFF` when empty. The one light value in the set. |
| `fallBackFontName` | mainFrame root | font family, e.g. `'Arial'` | fallback for text nodes whose pinned font is unavailable. |
| `emailSubject` | mainFrame root | plain string | optional. |
| `emailPreHeader` | mainFrame root | plain string | optional. |
| `fullWidth` | `mj-wrapper` | `'true'` | only when MJML has `full-width`; otherwise omit. |
| `stackColumns` | `mj-wrapper` or `mj-section` | `'true'` (default) or `'false'` | `'false'` prevents mobile stacking WITHOUT wrapping in an `mj-group`. Propagates down from the wrapper to its sections. |
| `reverseStack` | `mj-wrapper` or `mj-section` | `'true'` | reverses stacking order on mobile. |
| `href` | `mj-image` | absolute URL | link target; omit when absent, never write `#`. |
| `altText` | `mj-image` | plain string | image alt text. |

**Magic link values the exporter rewrites at export time.** Some hrefs are instructions to the
exporter: write the magic value on the link (text, button, or image) and the plugin substitutes
the right thing for the customer's ESP at export. Never invent a placeholder for these (a footer
once shipped `www.example.com/unsubscribe-placeholder`) and never hand-type an ESP's merge tag
unless the customer explicitly asks for a specific one, because a hard-coded tag stops the design
system being portable. A customer who already knows their tag can link to it directly and the
exporter preserves it.

| Put this on the link | What the exporter does |
| --- | --- |
| `unsubscribe.com` | Replaced with the selected ESP's unsubscribe merge tag. Works on text, buttons and images. Source: `help.emaillove.com/plugin/links/unsubscribe`. |
| `manage-preferences.com` | Replaced with the ESP's preference-center merge tag on Klaviyo ONLY (`{% manage_preferences_link %}`). Not on the help site; verified in plugin and backend source 2026-08-04. On every other target the literal URL ships. |

**The exporter also INJECTS the preference placeholder on its own.** Any text containing the word
"preference(s)" that carries no hyperlink gets `manage-preferences.com` auto-linked at export. On a
non-Klaviyo export that ships a live link to a third-party domain the customer does not control. So
never leave preference wording unlinked: give it an explicit link the plugin will preserve. Default
to `unsubscribe.com`, use a real preference-center URL when the customer supplies one, or use
`manage-preferences.com` deliberately when the target is known to be Klaviyo.

**Mobile behaviors that are NOT shared plugin data keys** (they are Figma-side):

- **Full-width mobile button (`applyFullWidth`, the exported `.mj-b-full` class):** set by
  `layoutSizingHorizontal = 'FILL'` on the `mj-button` node. No plugin data key. HUG =
  auto-width, FIXED = pinned, FILL = full-width mobile. Section 3.7 of render spec.
- **Fluid-on-mobile image (`fluid-on-mobile`, class `lf`):** derived from width comparison, no
  plugin data key. When the `mj-image` rectangle's width equals its column's content width, the
  exporter keeps `fluid-on-mobile` and the image scales; when it is narrower, the image stays fixed.
  So build a footer logo that should NOT scale narrower than its column's content width, and a hero
  photo that SHOULD scale at exactly that width. Section 4.2 of render spec.
- **Mobile stacking of columns:** default behavior for `mj-column` inside `mj-section`. Suppress
  with `stackColumns='false'` (above) or by wrapping the columns in an `mj-group`. Choose by shape:
  `mj-group` holds a lockup shape (unequal columns, shared background, header/footer strip);
  `stackColumns='false'` fits the rare case where you want equal columns to stay side by side
  without pinning them as a group. Section 3.3 of render spec.

When the exporter surprises you, first check whether the intended behavior is Figma-side (layout
sizing, width relationship, node property) before hunting for a key.

### Mobile Styles ARE shared plugin data: two schemas, both observed

Everything below was read back off nodes AFTER the plugin's own Mobile Styles tab wrote them.
**Never write a plugin-data key you have not observed the plugin itself write.** Invented keys
(`mobileStylesFontSize`, `isFontSizeActive`) read back cleanly and do nothing, and an invented
activation flag can switch a control on at its default. To observe a key: have a human set the value
once in the Mobile Styles tab, then dump the node's shared keys and copy exactly what appeared.

**Schema A, container spacing.** On `mj-wrapper`, `mj-section`, `mj-column`, and leaf pair
wrappers:

| key | value |
| --- | --- |
| `mobileStylesPaddingTop/Right/Bottom/Left` | px number as a string |
| `isPaddingActive` | `'true'`, REQUIRED. Without it the padding values are stored and silently ignored |
| `stackColumns` | `'true'` / `'false'` |
| `mobileStylesHideInMobileDevice` / `mobileStylesHideInDesktopDevice` | `'true'` |

**Schema B, type.** On the `mj-text` / `mj-button-text` TEXT node itself, NOT the frame:

| key | value |
| --- | --- |
| `fontSize` | mobile px number as a string |
| `fontSize_mode` | `'override'`, the switch; without it the value is ignored |
| `lineHeight`, `lineHeight_mode` | same pattern, only when a mobile line height is genuinely needed (see the percentage rule in Phase 2 step 3; usually it is not) |
| `letterSpacing`, `letterSpacing_mode` | same pattern |

Two conventions in one panel: containers use a `mobileStyles` prefix plus a shared
`isPaddingActive` flag; type uses bare property names plus a per-property `_mode` switch, on a
different node than the panel is opened from. Do not rationalise them into one scheme, and do
not trust this table over a fresh observation if the plugin has shipped since it was written.

**Read-back is necessary but NOT sufficient.** Your own write always reads back. The only end-to-end
verification is a render: export or preview, and measure the mobile output. The render is the
arbiter, never the key.

### Build the foundations

**Read the audit's Source fidelity tier first, and say which tier you are building under before you
create a node.**

**Everything you build, here and in Phase 3, is at email scale.** How you get there depends on the
tier:

- **AUTHORITATIVE or PARTIAL: build from the source, through the factor.** Divide the source's type
  sizes, line heights, spacing scale, paddings and spacer heights by the factor in the audit's Scale
  factor section. **Widths are not the factor's to divide**: the body width and everything measured
  across it (content width, column splits, image widths) come from the target email width (the
  width-versus-type check below; render spec 0.6's two factor tension). Never re-derive the factor
  from the file: that overrules the choice a human made where the audit's two derivations disagreed.
  When the audit says the factor is still a designer decision, get the yes before you build. State
  the factor in the foundations report. On a PARTIAL source, standardise what the audit did not
  prove consistent onto the defaults below, each as its own line in the report.
- **REFERENCE ONLY: build to email standards, scale nothing, and derive no factor.** **The defaults,
  stated rather than derived:** a **600** body width; **one content width for the whole library**,
  560 on a 600 body; a conventional type ramp with **body at 16** (12 fine print, 14 secondary, 16
  body, 20 subhead, 24 to 30 headline, line height around 1.4 to 1.5 on body copy and tighter on
  headings); and a **spacing scale in multiples of 8** (8, 16, 24, 32, 40, 48), with one section
  padding chosen off it and used library-wide. From the source take only the palette, the typefaces,
  the logo, the copy, and the module structure and its order.
  **Record in the foundations report that the geometry is ours**, in those words, so nobody
  downstream "fixes" the library back.

Everything below that reads a source number, above all the ramp in step 3 and the spacing scale in
step 5, applies to AUTHORITATIVE and PARTIAL only.

**Read the audit's Spacing system section and build to it, not to per-module source values.** It
consolidates the source's side insets, vertical rhythm, gutter and card paddings, and their mobile
equivalents, into one system per role, with a designer decision on each. A section's side padding is
the audit's row, never a number measured off the module's own screenshot. Named exceptions (a
full-bleed image band with zero side padding, a wide-quote outset) are allowed only where the
Spacing system lists them, with the reason. A spacing value the system does not carry is a designer
question raised out of batch, not a silent override.

**Foundations also SETS the content width, once, for the whole library, and records it**: one
number, decided here, applied by every later batch, never re-derived per module. Content width is
the width text occupies inside a module (the body width minus the side margins). On AUTHORITATIVE or
PARTIAL, start from the audit's derived content margin and content width in its **Brand
foundations** section, decide the number, and state it in the foundations report and on Getting
Started; you may overrule a derived value, but say so and say why. **On REFERENCE ONLY the number is
560 on a 600 body**, with no derivation from a source margin. A 560 content width on a 600 body
means every text-bearing section carries 20/20 padding; full-bleed image bands at the body width are
the only exception. Phase 3 applies this number instead of the worker's per-module side margin
(render spec 0.3.1 has the measured table and the failure signature).

**Run the width-versus-type factor check, once, here, on AUTHORITATIVE or PARTIAL.** Divide the
source width by the target email width and compare that ratio to the scale factor. If they differ by
more than a couple of percent, the library carries two factors: say so in the foundations report and
name which governs which quantities, the type factor for type sizes, line heights, and the spacing
scale, the target width for the body width and everything measured across it. Measured case: a 1092
wide source built to 600 is 1.82 across the width against a confirmed type factor of 2.2. This is a
tension to declare, not a bug to fix (render spec 0.6, audit Step 4).

**On REFERENCE ONLY this check does not run.** Record in the report that you skipped it because the
geometry is built to standards, and do not compute the ratios anyway. Build the scaffold every later
batch depends on:

1. **Pages: a FIXED frame plus a dynamic middle.** The page structure is PRESCRIBED, not derived
   from the audit. The scaffolding pages are always present, spelled exactly as written here, in
   this order. Only the component category pages vary.

   ```
   Cover
   Getting Started
   --- Foundations
   Foundations
   Type
   Buttons
   --- Components
   <one page per category from the audit's Module inventory, in the inventory's own order>
   --- Templates
   Campaigns
   ```

   **The scaffolding pages are not optional and not reorderable.** Do not drop the Cover because the
   file is small, merge Foundations into Type, sort the category pages alphabetically or by size, or
   move Campaigns up.

   **The three `---` pages are dividers, not content.** Figma has no page folders, so a page named
   `--- Foundations` acts as a separator in the page list. Leave them empty, and name them with
   three hyphens, one space, then the word. **A divider sits BEFORE the group it introduces**, as in
   the list above.

   **The middle is the only dynamic part.** One page per category the audit's Module inventory uses
   (Heroes, Single Column, Lists, and so on), in the inventory's order, and none for a category it
   does not use. Do not invent a category.

   **One category collides with a scaffolding page: Buttons.** The middle SKIPS the Buttons
   category, and any Buttons-category module goes on the existing `Buttons` page, below the button
   styles. No other category collides.

   Create the pages in one pass in this order. **A new file still has Figma's default page: RENAME
   it to `Cover` rather than creating a Cover beside it**, or a stray `Page 1` fails the checklist
   below. If the target file already had pages, move them into position rather than appending, and
   delete nothing you did not create.

   **Each scaffolding page has a CONTRACT, and a fixed design.** The content listed below is the
   contract; the layout, type scale, colors and building blocks are fixed by
   `references/documentation.md`, so every customer's page **looks the same**. Build every
   scaffolding page with the builders in `references/doc-kit.md` (`buildCover`, `buildScaffoldPage`
   for Getting Started, Foundations, Type and Buttons, and `buildCampaignsPage`), using the section
   list for that page in documentation.md section 2. Never lay a page out on the spot: that version
   clips, overlaps and loses its bindings.

   - **Cover.** Required: the customer's brand name set large; "Email Design System" beneath it,
     under the Email Love mark; and a single metadata line carrying the design system's own version
     (`v1.0` on a first build, never this skill's version number), the email width the system is
     built at, and the month and year (for example `v1.0 · 600px · July 2026`). Put the content on a
     1280 x 720 frame whose fill is bound to `color/bg/brand`. `buildCover` builds it, and after
     batch 1 it renders the Campaigns root on the right. No module lives on this page.
   - **Getting Started.** How to use the library, in prose a designer or marketer new to the file
     can follow.
     **The frame is vertical HUG with clipsContent OFF, never a fixed height**, which clips content
     invisibly. Screenshot the whole page afterwards and confirm every line is visible; a screenshot
     that shows only the title is a fail. Required, one short block each: that modules are wrapper
     components used by INSTANCING them, never by copying or detaching; that **text is edited
     through the component properties on an instance** while **images are edited by selecting the
     image rectangle inside the instance and replacing its image fill** (never by detaching or
     reparenting; Figma has no image component-property type, so "swap images using the component
     properties panel" is wrong); that color, type, and spacing come from the tokens on Foundations
     and Type, not hand-typed values; and where to look when something does not export as expected
     (confirm the block is still an instance, confirm the copy was changed through its property
     rather than in place, then hello@emaillove.com). Name the email width and the scale factor here
     too. **On REFERENCE ONLY there is no factor to name, so say instead, in one sentence, that the
     geometry is built to email standards and the brand is what came from the source file.** **State
     the content width** as the number plus the side margin it implies (for example
     `560px content width, 20px side margins on a 600px body`), and say that full-bleed image bands
     at the full body width are the only exception.
   - **Foundations.** The token sheet. Required: a swatch per color, each labeled with BOTH its
     hex and its variable name, with primitives and semantic aliases in two clearly separated
     groups; the spacing scale rendered as visible bars or frames, each labeled with its token
     name and its pixel value; and the radius token with its value. A hex on this page that no
     variable carries is a defect: everything on it must be bindable.
   - **Type.** A SPECIMEN sheet, not a list of style names. Per style in the ramp: the style name, a
     line of sample text set in that style, and a caption stating family, weight, and size (for
     example `Inter, Bold, 30px`), ordered largest to smallest. **This page is how a human catches a
     broken ramp by eye**: a style that has drifted off the scale factor shows as a step the wrong
     size beside its neighbors, the defect the ratio check in step 3 catches arithmetically (render
     spec 0.6). Run both checks every time. On REFERENCE ONLY there is no ratio check, so confirm by
     eye that the standard ramp reads as a ramp.
     **A gap in the ramp is a decision for foundations, not for batch 3.** If the sheet shows a jump
     with nothing between (a 26 next to a 17, or a 30 next to a 20), look at the source for content
     that would sit in the gap: eyebrows, card captions, small subheads, fine print. If any exists,
     add the step now and record it as a standardisation.
     **A step added this way sits outside the ratio check**, like the spacing scale, because it was
     never derived from the factor: say so, and say which rows the check covers.
   - **Buttons.** One component per button style the audit listed, built as step 4 specifies, each
     visibly labeled with its name, each fill bound to the semantic token that style uses.
     Buttons-category modules land here too, below the styles and visibly separated from them.
     Nothing else on the page: no loose instances, no scratch work.
   - **Campaigns.** The one root EMAIL TEMPLATE frame, built as step 7 specifies. It is the only
     `mainFrame` in the file and it is an email, not a module. Empty until batch 1 drops modules
     into it.
2. **Variables: two tiers, and component fills BIND to them.** Build real Figma variables: one
   collection named `Email Love Tokens`, one mode, two tiers.

   - **Primitives, named by value:** `black/1000`, `navy/900`, `blue/500`, `cream/100`: the family
     plus a numeric weight, from the audit's palette, never named for where the color is used. COLOR
     variable values take `{ r, g, b, a }` with alpha, on a 0 to 1 scale, while the paint you bind
     them to takes `{ r, g, b }` without it: crossing them fails silently.
   - **Semantic aliases, named by role, each pointing at a primitive:** `color/bg/page`,
     `color/bg/content`, `color/bg/brand`, `color/bg/subtle`, `color/text/primary`,
     `color/text/inverse`, `color/text/accent`. A semantic carries no color of its own; its
     value is an alias:
     `semantic.setValueForMode(modeId, { type: 'VARIABLE_ALIAS', id: primitive.id })`.
   - **A numeric spacing scale** as FLOAT variables under `spacing/`: `spacing/xs`, `spacing/sm`,
     `spacing/md`, `spacing/lg`, `spacing/xl`, `spacing/2xl`. The NAMES are prescribed; the default
     values are 4, 8, 16, 24, 32, 48. Where the audit carried the customer's own spacing scale, its
     values win and keep these names. **Do not round the audit's values onto the default ladder**
     (step 5's rule: rounding a customer's 14 up to 16 is a second scale factor). **That binds on
     AUTHORITATIVE or PARTIAL only.** On a REFERENCE ONLY source the values are the multiples of 8
     from the top of this phase and no source spacing is carried across.
   - **A radius token for the pill,** `radius/pill`, FLOAT, at the radius the customer's button
     styles actually use.
   - **Set `scopes` explicitly on every variable.** The default `ALL_SCOPES` puts every token in
     every picker. Background
     colors get `['FRAME_FILL', 'SHAPE_FILL']`, text colors `['TEXT_FILL']`, spacing `['GAP']`
     plus whichever padding scopes you actually use, radius `['CORNER_RADIUS']`.
   - **Component fills bind to the SEMANTIC variables, never to a primitive and never to raw
     hex.** `setBoundVariableForPaint` returns a NEW paint, so capture it:
     `node.fills = [figma.variables.setBoundVariableForPaint({ type: 'SOLID', color: { r: 0, g: 0, b: 0 } }, 'color', semanticVar)]`.
     Spacing binds with `node.setBoundVariable('paddingTop', spacingVar)` and its siblings;
     radius binds per corner (`topLeftRadius` and the other three), never through `cornerRadius`.
     `fontSize` and `lineHeight` are NOT bindable, so type sizes stay literal on the text node and
     the ramp is governed by the text styles from step 3 instead.
   - **Variables are a Figma-side convenience and must not change what exports.** The exporter reads
     RESOLVED fills: it hexes `node.fills[0].color` and never reads `boundVariables`, and a bound
     paint still carries the resolved RGB in `color`. So set each primitive to the hex the audit
     gave. The email template root's theme keys are shared plugin data STRINGS, not fills (step 7),
     so they cannot be bound: they carry literal hex, and repointing a semantic token means updating
     the matching theme key by hand.
3. **Type mapping.** Recreate the type ramp as Figma text styles in the target file using the
   customer's email-safe fallback choices from the audit (never the unlicensed brand font unless
   the user confirms web-font hosting). Name styles as the customer named theirs. **The typefaces
   come from the source on every tier. Where the SIZES come from is the tier's answer.**

   **Check the font is installed before you build the ramp, and know the substitute.** Call
   `figma.listAvailableFontsAsync()` and look for the target family by name. The Figma environment
   an agent runs in typically serves Google Fonts only (about 1,900 families), so **Helvetica,
   Helvetica Neue and Arial are all absent** and the standard email-safe stack
   (`'Helvetica Neue', Helvetica, Arial, sans-serif`) always hits this; unchecked, the ramp is
   silently built in Inter or whatever Figma substituted.
   When the target family is Arial or Helvetica and unavailable, **build in Arimo**, the metric
   clone of Arial: identical advance widths, so a string that fits on the canvas fits in the email
   and section 3.3.1's slack arithmetic stays accurate. **Gelasio** is the metric clone of
   Georgia, **Tinos** of Times New Roman; all three are in the Google Fonts set.
   Three things for the foundations report. Metric clones are close, not identical, and display
   sizes show it (a headline that fits two lines in the original face can wrap to a third in the
   clone), which is the argument for resolving real font hosting before batch 1. The exporter writes
   `fontName.family` into `font-family`, so an export will say Arimo until the family is swapped or
   Arial is accepted at send time. And the email-safe stack offers Regular and Bold only, so a brand
   font with Light, XBold, and Black collapses to two: name the lost weights so a designer can push
   back.

   **REFERENCE ONLY: build the default ramp from the top of this phase, and do not divide
   anything.** Keep the customer's style names where they map onto that ramp, and where their ramp
   had more steps, collapse rather than invent: two headline sizes 2px apart in a source nobody
   built to a scale are one headline. **The ratio check below does not apply on this tier.** Instead
   read back that the built ramp is the default ramp, body at 16, each step present once.

   **AUTHORITATIVE or PARTIAL: build the ramp from the audit's table VERBATIM.** Take the Email size
   column of the audit's Brand foundations table exactly as written: each value is already the
   authored size divided by the one confirmed factor. Do not re-derive it, re-round it, or map a
   style toward a size email usually uses: a 65 the table says is 30 is 30, and a 55 the table says
   is 25 is 25, not 24. Rounding style by style puts a per-style factor back in (render spec 0.6 has
   the measured case: 1.83 on a headline and 2.19 on its body, which read as a padding bug). On a
   PARTIAL source, a size the audit could not prove was deliberate gets standardised onto the
   default ramp instead, as one line in the report.

   **Then run the ratio check, before anything gets built on top of these styles**, on those two
   tiers. Divide the largest size in the built ramp by the smallest, do the same for the authored
   source sizes, and compare. More than a couple of percent apart means a style has drifted off the
   factor: find it, fix it, check again. If a size still looks wrong once the ramp passes, that is
   evidence against the FACTOR: take it back to the audit and the designer and move the whole ramp
   together, never the one style.

   **Line heights in every text style are PERCENT, never PIXELS.** The exporter emits a percent line
   height as a unitless ratio that scales with the font size at every breakpoint; a pixel value is
   frozen. Converting is lossless on desktop (27px body at 33px becomes 122.2%, still 33px) and
   removes any need for a mobile line-height override. Convert at build time:
   `percent = px / fontSize * 100`.
   **The bold-range trap:** `setRangeFontName` (used for a bold run inside a body paragraph)
   detaches that range from the text style, so a later style-level line-height change leaves the
   range frozen at the old pixel value. After any per-range font work, call
   `setRangeLineHeight(0, length, ...)` with the style's percent value, and verify that
   `getStyledTextSegments(['lineHeight'])` returns ONE segment.

   **Then take the MOBILE ramp from the audit's Mobile styles section verbatim.** It is a
   two-anchor compression, not the scale factor applied again; the audit has the rule and the
   measured case. Foundations records the numbers (report + Type page, `Body: 27px desktop /
   18px mobile`); Phase 3 step 3 writes them per module using Schema B (the `fontSize` +
   `fontSize_mode` keys on the TEXT node; see "Mobile Styles ARE shared plugin data" above).
   Where the audit predates this contract, derive here with the audit's two-anchor rule and say
   you did.
4. **Buttons page.** Rebuild each of their button styles as a component: correct email
   construction (a styled frame with a single text node), not their app-style nested
   instances. These become the sub-components nested inside mj-button-Frames, and they are
   the INSTANCE_SWAP targets for module-level "Button Style" properties later. Put the
   label's TEXT property on the button component itself: a label living inside a nested
   instance cannot be bound from the module that uses it (render spec, section 8.5).
5. **Spacing.** On AUTHORITATIVE or PARTIAL, recreate their spacer scale as components if they had
   one, at the audit's email-scale values, verbatim like the type ramp: the same one factor,
   whole-pixel rounding only, never rounded onto a friendlier multiple of 8. Run the ratio check
   across the ends of the scale the same way. **On REFERENCE ONLY the scale is multiples of 8**:
   pick one section padding off that scale and use it library-wide. There is no ratio check.
6. **Assets.** Export the logo and any recurring imagery from the source file (download_assets) and
   upload into the target file (upload_assets). Logos become images, never vectors. **Logos have an
   intrinsic size and are never resized to fit**: never stretched to fill a column, scaled up to
   match a hero image, or folded into a "grow inset images to fill their column" pass. This is
   separate from the sizing rules for hero photography.
   Export the RENDERED node every time, never the raw image fill behind it: a source fill with
   `scaleMode: 'CROP'` loses its crop when you take the underlying asset (render spec 4.2.1, which
   also has the aspect-ratio rule). **The rule fires here and again in Phase 3 step 1.** In either
   phase, never crop image assets in bulk out of a canvas render, which bakes overlapping siblings
   into the picture (a ghost headline inside a hero photograph): export each image node
   individually.
   **Transparency for dark mode: key UI icons, never brand logos, and check before keying.** Icons
   rendered off their light band carry it baked in and read as solid light boxes on a dark ground,
   so key social icons, store badges, and decorative marks to transparent PNGs. Use a
   border-connected flood fill, never a global colour replace (artwork can contain the band colour
   inside itself). **A brand logo is different:** one whose letterforms depend on its band (dark ink
   with brand-colour counters on a yellow bar) becomes illegible ink-on-ink when keyed. Before
   keying ANY asset, check what remains against `#1F1F1F`: if the surviving ink does not clear
   contrast on a dark ground, ship it opaque with its band intact, and say so in the report. Logos
   default to opaque.
7. **Root EMAIL TEMPLATE frame** on Campaigns at the audit's target email width (600 or 640, never
   the source canvas width when the source was not at email scale; 600 on REFERENCE ONLY unless the
   customer's ESP or brand asks for 640): vertical auto-layout, width FIXED at that email width,
   height Hug, the shared marker, and the theme colors from the audit's proposal:
   `setSharedPluginData('emaillove', 'nodeType', 'mainFrame')` plus backgroundColor, contentColor,
   textColor, linkColor, buttonTextColor, buttonContentColor, lightThemeBackgroundColor, and
   fallBackFontName (section 2.1 of the render spec has all nine keys and what each one is
   for). **The six theme keys are DARK MODE values: take them from the audit Palette's dark-mode
   proposal, or the tested defaults in the key table above (never a white or light button), and
   never the light palette repeated.** `lightThemeBackgroundColor` is the one light value in the
   set. Only Apple Mail honours any of this; Gmail, Outlook and Yahoo auto-invert and ignore the
   keys.
   **This is the only `mainFrame` foundations produces, and it is an email, not a module**: batch 1
   drops modules into it to see them in context. A module is a different shape (Phase 3, and section
   2 of the render spec): an `mj-wrapper` COMPONENT with **no** `mainFrame` marker, whose only theme
   key is its own `contentColor = 'transparent'` (or the band hex for a surface that keeps its
   colour; the key table above). Do not copy this frame as a starting point for a module.

   **A wrapper is FIXED at the target email width, as a component and as every instance of it.**
   When Phase 3 drops wrapper instances into this root frame, size each
   `layoutSizingHorizontal = 'FIXED'` at the width the component was built at, not FILL. Section 0's
   FILL rule (prefer FILL, pin only when you must) is for frames INSIDE a wrapper. The plugin's
   export reads column widths from the pinned wrapper width, so a FILL wrapper leaves the export
   math ambiguous. Step 5 of Phase 3 has the matching verification.
8. **Report** what was built, **the source fidelity tier you built under and one clause of why**,
   the target email width, and the content width you built
   at, the completion checklist result below, what the
   audit proposed that you changed, and
   what needs the designer's eye before batch 1 (theme colors especially: they are a proposal
   until a human confirms).
   **Include a WCAG contrast table for every text-on-fill pairing the theme will render.** Walk the
   proposed theme (`textColor` on `backgroundColor`, `linkColor` on `backgroundColor`,
   `buttonTextColor` on `buttonContentColor`, and each explicit text-on-brand pairing the design
   uses, such as a headline color on a hero band), compute the ratio, and label each row `pass`
   (>=4.5:1 for normal text, >=3:1 for large text at 18pt or 14pt bold and above) or `fail` with the
   ratio. Flag any pairing that fails 4.5:1 for normal text, and any button pairing sitting exactly
   on the 3:1 large-text floor (measured: `color/text/accent = #009EE2` at 3.00:1 on white, used on
   18px bold subheads, fails AA). On a fail, name the darker semantic token that reaches the
   threshold (for example `blue/700 = #0078B4` at 4.83:1) or note that the designer needs to supply
   one. Then the tier's own numbers:

   - **AUTHORITATIVE or PARTIAL:** the scale factor, the width-versus-type factor check with both
     ratios and which factor governs which quantities, and the ratio check result with the two
     ratios you compared. A type size or spacer changed away from the audit's table is a change to
     the factor: say so explicitly and say who agreed to it. On PARTIAL, list every value you
     standardised, one line each.
   - **REFERENCE ONLY:** that there is no scale factor and why not, the email standards you built to
     (the defaults at the top of this phase), and what came from the source: the palette, the
     typefaces, the logo, the copy, and the module structure. **Then the sentence that has to
     survive this document: the geometry is ours, by decision, and a module whose margins do not
     match the source file is correct.**

### Phase 2 completion checklist

**Run every line of this before reporting foundations done**, and put the result in the report.
Each line is a read-back off the file, not a recollection of having built it. Report the
checklist as passed only when it passed in full; a partial pass is an open item, named.

Pages, in canonical order:

- [ ] The page list reads exactly Cover, Getting Started, `--- Foundations`, Foundations, Type,
      Buttons, `--- Components`, the category pages, `--- Templates`, Campaigns. Read the names
      off `figma.root.children` and compare them in sequence, including the three hyphens and the
      single space in each divider name. Nothing else is in the list: no second `Buttons`, and no
      `Page 1` left over from creating the file.
- [ ] The category pages are exactly the categories the audit's Module inventory uses, in the
      inventory's order, with none added, none missing, and none renamed, except Buttons, which
      has its page in the Foundations group instead.
- [ ] The three divider pages are empty.
- [ ] **Cover:** everything step 1 requires is present, the width printed in the metadata line
      matches the width the root frame was built at, and the frame fill is bound to
      `color/bg/brand`.
- [ ] **Getting Started:** the frame is vertical HUG with clipsContent OFF and no fixed height
      (screenshot the whole page; a page that shows only its title is a fail), and every block step
      1 requires is present, down to the email width, the content width with its side margin, and
      the scale factor or, on REFERENCE ONLY, the sentence that the geometry is built to email
      standards and the brand came from the source.
- [ ] **Foundations:** everything step 1 requires is present, and no hex anywhere on the page that
      no variable carries.
- [ ] **Type:** one specimen row per style as step 1 specifies, ordered largest to smallest. Then
      look at it: does the ramp step evenly? A step that reads wrong beside its neighbors is a
      factor problem on a source built through a factor, and a mis-built standard ramp on one that
      was not (step 3).
- [ ] **Every text style's NAME matches its own VALUE, read back from the style, not from what you
      meant to set.** A style called `P2/Regular` whose `fontName.style` is `Light` is a fail no
      downstream check catches. Also compare the ramp's dominant body weight against the audit's
      census: a Light body style against an overwhelmingly Regular source is wrong however evenly
      the ramp steps.
- [ ] **Every text style's line height is PERCENT**: read them back; a PIXELS unit anywhere is
      a fail (it freezes the mobile line box). And **the mobile ramp is recorded** with its two
      anchors, in the report and on the Type page. Numbers only; nothing written to nodes yet.
- [ ] **Buttons:** one component per audit button style, each labeled, each a styled frame with a
      single text node, the label's TEXT property on the component itself, no loose instances left
      on the page.
- [ ] **Documentation design:** Getting Started, Foundations, Type and Buttons were built with
      `doc-kit.md` from the section lists in documentation.md section 2, and every page passes
      documentation.md section 5. That means a full-height screenshot of each page was looked at,
      nothing is clipped or overlapping, and `missingTokens` came back empty, which includes a
      hairline token (`color/border/hairline`) created if the palette lacked one.
- [ ] **Campaigns:** exactly one root frame, `nodeType = 'mainFrame'`, at the target email width,
      with all eight theme keys set (the nine of step 7 less the `nodeType` marker itself) and not
      one of them empty.

Variables and bindings:

- [ ] The collection exists with both tiers: primitives named by value, semantics named by role.
- [ ] Every semantic's value reads back as a `VARIABLE_ALIAS` pointing at a primitive: read the
      value and check its `type`, do not infer it from the swatch.
- [ ] The spacing scale exists as FLOAT variables under `spacing/`, and `radius/pill` exists.
- [ ] `scopes` is set explicitly on every variable, and nothing is left on `ALL_SCOPES`.
- [ ] Every fill on every foundations component resolves through a semantic variable: walk the
      button components and the Cover frame and confirm each fill carries a bound variable rather
      than a hand-typed color.
- [ ] Binding changed nothing about export: read `fills[0].color` back off a bound node and
      confirm it hexes to the value the audit gave for that token.
- [ ] The root frame's theme keys carry literal hex matching the semantics they mirror, because
      plugin data cannot be bound.

Scale, checked last because it invalidates everything above it. **The first line decides which of
the next two you run:**

- [ ] The source fidelity tier is stated in the report, with the signals behind it, and it is the
      tier the audit gave or the one a named person overruled it with.
- [ ] **AUTHORITATIVE or PARTIAL only:** the ratio check passed, with both ratios recorded (step 3),
      and every number on every page is at email scale, meaning the root frame is 600 or 640, the
      type sizes are the audit's Email size column verbatim, and the spacing values are the audit's.
      On PARTIAL, every standardised value is listed in the report.
- [ ] **REFERENCE ONLY only:** no scale factor appears anywhere in the report, the pages, or the
      built values, not even as a caption or an aside. The root frame is 600, the ramp reads
      12/14/16/20/24 to 30 with body at 16, the spacing scale is multiples of 8, the content width
      is 560, and the report says in words that the geometry is ours.
- [ ] **The library's ONE content width is decided and recorded**: in the report and on Getting
      Started, as a number plus the side margin it implies. Every text-bearing module in every
      later batch is measured against this (render spec 0.3.1).
- [ ] The width-versus-type factor check is in the report with both ratios, and which factor governs
      which quantities stated in words when the two differ (render spec 0.6). **On REFERENCE ONLY
      this line is satisfied by recording that the check was skipped and why**, not by running it.

## Phase 3: Module conversion (run per batch)

**Before the first module, establish how the batch checks will run.** Check the Email Love MCP
(mcp.emaillove.com) for `emaillove_export_figma`: when it is present, step 6's export sniff is fully
agent-run with `operationType: "preview"` (no plugin click, no export quota), and the mobile render
runs through `emaillove_preview_email`. **Use these tools when they are already connected; do not
ask the user to connect them.** The exporter reads Figma with Email Love's own access, not the
user's, so it cannot open most customer files. When the tools are absent, or
`emaillove_export_figma` cannot read the file (a Figma API 403 or 404, "Token expired", or "File not
accessible"), do not troubleshoot the connection with the user: the export sniff runs through the
plugin's Export button instead, as described below. This server is not the Email Inspiration MCP
(email search and inspiration). Its v1 coverage is the core tag set (mj-wrapper, mj-section,
mj-group, mj-column, mj-column-inner, mj-text, mj-image, mj-button, mj-divider, mj-spacer); it
rejects mj-hero, mj-social, mj-navbar, and mj-table with a CoverageError naming the node, and only
those modules still need the plugin's human-click Export. When the sniff needs that human click, say
so in the batch-1 opening message, and say what it means: mobile behaviour will be built and
computed but never verified against exporter output until a human runs it.

**Batch 1 is a proof batch of at most four modules**, whatever the library size. Pick them to cover
as many of these risk classes as the source contains: a full-width or deliberately cropped photo; a
grouped icon-and-text row; a multi-column module with component properties; a footer or social-icon
row. Do not release later modules until every proof module passes production desktop and mobile
Preview/export and the user accepts the proof batch. When no production render route exists in the
session (no exporter tool, no human click available), stop after the proof batch and report the
deferred state. Neither canvas evidence nor a user approval substitutes for the missing render
evidence.

**Phase 3 builds MODULES, not emails.** A module's shape is a **`mj-wrapper` COMPONENT**: the
wrapper IS the component, it carries shared `name = 'mj-wrapper'`, its layer name is the module
name, and it carries **no `nodeType = 'mainFrame'` marker anywhere in its tree** (with the marker,
the upload archives the block as a whole email and emits no component JSON). Do not build a module
as a small email: the email template shape, a `mainFrame` root with wrapper components stacked
inside, is the one foundations built in Phase 2.

Section 2 of `references/render-spec.md` has both shapes side by side and the plugin evidence.
Read it before the first module of a batch.

**One module per row of the audit's Module inventory.** The batch is a group of those rows; use each
row's name verbatim as the component name, and read its category, designs, source ref, verdict,
concession, build constraints, and effort. After the proof-batch gate, use roughly five modules per
batch for the remaining inventory; a small library may finish in a single further batch. Where a
module appears in several designs, convert it ONCE from the appearance the source ref names and note
that design; the other appearances are the same component placed again. When a row has no source
ref, pick the cleanest appearance yourself and record which one in the batch report.

**Freeze a compact batch Fact Pack before the batch's first write.** It carries only what this batch
can be wrong about:

```text
Batch Fact Pack - batch <n>
- Structural authority: <source node tree, or the supplied/ESP HTML, per the audit>
- Visual authority: <approved comps / source renders; defect screenshots are symptoms>
- Tier / email width / content width / scale factor: <from the audit>
- Modules: <inventory row name> -> <source ref actually converted from> (one line each)
- Unknown or pending: <anything unresolved that could change a module's geometry or
  responsive behavior>
```

Do not start writing while `Unknown or pending` holds anything that can change what you build;
resolve it or record why it cannot change this batch. Evidence that arrives mid-batch and
contradicts the Fact Pack stops the batch until the pack is re-frozen. Include geometry lines only
for modules where geometry is being preserved; a REFERENCE ONLY batch carries the standards instead.

**Approvals stay conversational and scoped to the batch.** The design-review gate after each
batch is one approval for one batch. When the user's request already clearly authorizes exactly
this batch ("convert batch 2 as planned"), that is the approval - do not stack a second
confirmation on top of it. Tool-execution permissions are separate and stay as they are.

**This phase's numbers come from the fidelity tier, as foundations settled.** On AUTHORITATIVE or
PARTIAL, divide source type sizes, line heights, and spacing by the audit's scale factor, while
every width comes from the target email width and foundations' content width (Phase 2; render spec
0.6). **On REFERENCE ONLY you scale NOTHING.** Build at the standards foundations recorded, already
text styles and variables in the target file. Do not measure the source region and divide it by
anything, and do not reintroduce a factor per module. The source screenshot in step 1 is a content
and structure reference, not a ruler. A module whose margins do not match the source is correct on
this tier, and the batch report says so.

**Build every module at foundations' CONTENT WIDTH; do not take the worker's side margin**, which is
a per-module guess and the one padding in the worker JSON that is not authoritative (step 2 has the
construction; render spec 0.3.1 is the rule).

Before building any module whose inventory row carries a concession, check the audit's Flags for
a human "yes" on it. If there is none, ask, and record the answer in the batch report. For
`image bleed rebuilt as a two column row` that yes confirms Email Love's standard remedy rather
than an open design question, so ask it briefly; it still needs answering, and silence is not a
yes.

**A row's build constraints are instructions, not context.** Read them before the first node of
that module and state in the batch report how each one was satisfied. An older audit may have no
build-constraints column, so on those read Flags in full before the batch starts, and treat
anything phrased as "export rendered nodes, not raw fills", "re-crop", or "clipped by z-order" as
binding (render spec 4.2.1).

For each module in the batch, in order:

### 1. Convert the source design to MJML JSON via the design-converter worker

**First decide whether the worker is the right input at all.** When the audit classified the source
AUTHORITATIVE or PARTIAL *and* the source carries components, auto layout, and frames at the target
email width, read the source node tree directly instead: it holds exact fills, sizes, paddings and
nesting, and exposes facts a render cannot show (crop transforms, container clipping, zero-height
text, fills stacked under an image). Use the worker path for unstructured sources, flattened
mockups, and every non-Figma adapter.

**When the supplied source includes HTML (any ESP adapter, or a customer-supplied file),
that HTML is the authoritative structure for BOTH breakpoints.** Before building, inventory
the desktop structure from the DOM and the mobile structure from its media queries as two
separate lists (text runs, images with their own hrefs and dimensions, per-breakpoint
composition), and build to that inventory. A screenshot never overrides the HTML, and a
canvas that disagrees with the supplied HTML is the thing to fix, not the evidence.

Say in the batch report which path you took and why.

On the worker path: do not rebuild by eye and do not run the plugin's Convert button for migration
batches. Screenshot the source module (read-only), POST it to the design-converter worker,
transcribe the returned MJML JSON into the target file, then verify.

1. **Screenshot the module** from the customer's file (read-only; `get_screenshot` or an export).
   The row's source ref says what to shoot: a named frame or node on an email-native source; on an
   unstructured source, the region the source ref bounds, cropped at the audit's boundaries, not
   ones you decide now. Keep the PNG as your visual reference for verification.
   **On an unstructured source, render the whole design page once at 1:1, then crop locally.**
   Per-node `get_screenshot` fails on a file with no grouping: a loose rectangle comes back without
   the text that sits on top of it. One full-canvas render at native resolution gives exact pixels
   for every module the source refs bound. On an email-native source with proper components,
   per-node screenshots are correct. The choice is per source, not per module.
   The module screenshot is for the worker to classify structure, not a source of image
   assets. **Any image asset a module will carry is exported from its own node in isolation, not
   cropped out of this screenshot or a canvas render** (the render-node-not-fill rule of Phase 2
   step 6), even when cropping would be faster.
   **Size the export so the PNG comes back at the target email width.** Where a factor exists that
   means exporting a source at scale factor 2.2 at roughly 0.45x; where none does, divide the source
   region's own width by the target width and export at that, a framing decision about one PNG, not
   a scale factor entering the build. The worker is scale-agnostic: it returns a 600 wide `mj-body`
   with round email values whatever the input resolution (render spec 0.6, measured on a 768px PNG
   sent for a 600px target), so do not divide its output by the factor. Sanity check ONE number
   instead, the root `mj-body` width against the width you are building to; only if that disagrees
   is the payload at another scale and every number in it in need of dividing. The factor's real job
   in this phase is reading the SOURCE and sizing images taken out of it.
2. **POST to the worker** at `https://convert.emaillove.com`:
   - Headers: `Content-Type: application/json` and
     `User-Agent: emaillove-skills/1.9.1 (+https://github.com/email-love/claude-skills)`. Send no
     `Authorization` header and no credentials: the worker serves anonymous requests on the Free
     tier.
   - Body: `{ "screenshot": "<raw base64 PNG, no data: prefix>", "screenshotMime":
     "image/png" }`. `layerTree` and `promptInputs` are optional plugin-sandbox extras;
     screenshot alone works and is the normal agent path.
   - Query params, all optional:
     - `nocache=1` skips the cache read (results are cached by screenshot hash), for QA.
     - `recache=1` skips the cache read AND forces a write, overwriting a poisoned cached
       result. Use this when a previous conversion of the same screenshot was bad.
     - `decomposeRasterized=1` asks the worker to OCR flat image-only regions into live
       `mj-text`/`mj-button` elements instead of one `mj-image`. Use for source frames
       that are a single baked screenshot with no live text.
   - The response body is the MJML JSON. Response header `X-Cache` says HIT or MISS;
     `X-Trivial-Response: true` means the result degenerated to a single image and you
     should re-run with `recache=1` (and usually `decomposeRasterized=1`).
   - **If the worker returns `403` with body `error code: 1010`, that is a Cloudflare
     check on the client's default User-Agent, not an auth failure.** Some HTTP clients'
     defaults are on Cloudflare's block list (Python's urllib is). Set the
     `emaillove-skills` User-Agent above and retry. A `403` with a JSON error such as
     `Invalid license key` means an `Authorization` header was sent: remove it.
3. **Save the MJML JSON to disk per module** so the transcription and later re-verification
   work from a stable input.

Fallback only: users without Figma MCP write access can select frames in the Figma plugin's AI
Import screen and click Convert there; it calls this same worker. The agent path above is preferred:
every node it writes is inspectable and repairable.

### 2. Transcribe the MJML JSON into the target file

Follow `references/render-spec.md` exactly: it maps every MJML tag and attribute to the
Figma node, auto-layout, fill, and shared plugin data the plugin's exporter reads back.
**Start at its section 2 and build the MODULE shape**, not the email-template shape.

The worker's JSON has an `mjml` / `mj-body` envelope with one or more wrappers inside. Do not
transcribe the envelope; take the module's wrapper and make it the component:

```js
const moduleRoot = figma.createComponent()                          // the mj-wrapper itself
moduleRoot.name = 'Hero, text led'                                  // the module name
moduleRoot.setSharedPluginData('emaillove', 'name', 'mj-wrapper')
// and nothing else: no nodeType, no theme colors
```

- **No `mainFrame`, no theme keys, no wrapper-inside-a-wrapper.** If the worker JSON returns
  several wrappers for one source module, that is usually one module per wrapper: convert them
  as separate modules, or, when they genuinely are one block, merge their sections under a
  single wrapper component. Never nest one wrapper inside another to keep them together.
- **The layer name is load bearing here**, unlike everywhere else in the file. It becomes the
  saved component name and its storage path, and there is no rename field in the plugin's save
  dialog, so use the module's Module inventory row name verbatim.
- **Every node gets two names.** The MJML tag goes in the `name` shared plugin data key; the Figma
  layer name gets the plugin's friendly display name for that tag ("Row (Contains columns that sit
  side by side)", "Text Block", "Button Text"), so the layers panel is not a wall of `mj-` strings.
  The exporter never reads the layer name for dispatch, and you never rely on the layer-name
  fallback. The one exception is the module root: tagged `mj-wrapper` like any wrapper, with the
  module name as its layer name. Section 6 of the render spec has the full tag to display-name
  table, the precedence rules, and the three ways this goes wrong.
- **Content leaves are tagged PAIRS, wrapper plus inner node.** `mj-text-Frame` contains a
  text node tagged `mj-text`; `mj-image-Frame` contains the image rectangle tagged
  `mj-image`; `mj-button-Frame` contains a node tagged `mj-button` whose own direct child is
  a TEXT node. Never tag only the wrapper: untagged inner content is flattened into a hosted PNG
  by the exporter's unknown-node path, so buttons silently lose their text and links and image
  sections can export empty. After building each module, verify every leaf pair before moving on.
- **Heights hug, widths are a decision, spacing is padding.** Section 0 of the render spec is the
  whole rule: every frame from the root down hugs vertically, a fixed height clips content in
  Outlook, vertical rhythm comes from auto layout padding (manual positioning exports as nothing), a
  FIXED width is only for load-bearing cases like unequal columns and `mj-group` percentage math,
  and a button sized FILL is what makes it full width on mobile. `mj-spacer` is the single node
  allowed a fixed height. Read section 0 before you transcribe.
- **Horizontal section padding comes from foundations' content width, not from the worker.** Every
  other padding in the worker JSON is authoritative and gets transcribed exactly. Set the section's
  left and right padding so the column resolves to the library content width (a 560 content width on
  a 600 body means 20/20), and leave the outer column's horizontal padding at 0 unless the design
  needs an inner gutter: the worker often puts the side margin at column level and the two add up.
  In a multi-column row, re-derive the split so the columns plus gutters still sum to the content
  width: hold the image column and the gutter, and give the difference to the column with slack,
  normally the text column. Widening a 520 row to 560 is
  `20 margin + 136 image + 24 gutter + 400 text + 20 margin`, not a new margin invented for this
  module. Full-bleed image bands keep the full body width and are the only exception (render spec
  0.3.1).

**Start from the visual pattern, not the layer name**: reach for the primitive that produces what
the design looks like.

| What the design shows | What to build | Why |
| --- | --- | --- |
| A pill, badge, tag, or chip | `mj-button` | It renders a padded, rounded, background-filled box with centred text and an Outlook VML fallback. A column with a border radius does not survive Outlook. A pill needs no link to be a button. |
| A call-to-action button | `mj-button` | Same primitive; add the `href`. |
| Two things side by side that must not stack on mobile | `mj-group` of `mj-column`s | Columns stack on small screens unless grouped. |
| Headline and copy over a full-bleed image | `mj-hero` | Keeps the text live rather than baking it into a picture. |
| A horizontal rule | `mj-divider` | Never a thin rectangle. |
| Vertical breathing room | `mj-spacer` | Never an empty frame. |
| A row of links | `mj-navbar` with `mj-navbar-link` | |
| Tabular data | `mj-table` with `mj-table-row` | |
| ESP tokens, Handlebars, dynamic cards | `mj-raw` | Passed through verbatim. |
| A photo that overlaps or bleeds past the block it belongs to | a two column row: one `mj-section`, two `mj-column`s, image in one and text in the other (render spec 3.4.1) | Email has no z-order and no absolute positioning, so the overlap cannot be reproduced. The Two Column Swap is the standard substitute, not a judgment call. |
| A composition that genuinely cannot be rebuilt | an untagged frame in a column | Deliberately flattened to a hosted image, still editable in Figma. |

- **Multi-column rows top-align by default.** The exporter reads a column's `primaryAxisAlignItems`
  as `vertical-align` (MIN = top) and its `counterAxisAlignItems` as the column `text-align`, two
  INDEPENDENT reads, so a column can be top-pinned with centred text: primary MIN, counter CENTER.
  Set the parent section's `counterAxisAlignItems = 'MIN'` too, so the canvas shows what the export
  does. This relaxes the "both axes same value" rule for multi-column rows only; single-column
  sections keep it. Override to middle only where the design demonstrably centres (a badge beside a
  headline in a lockup).
- **Build the pair, do not style the wrapper.** The wrapper carries layout; the inner node
  carries content. An image is an `mj-image-Frame` containing a rectangle whose fill is the
  image, never a frame with an image fill on itself. A divider is an `mj-divider-Frame`
  containing a line, never a frame with a solid fill. Childless wrappers export as empty
  cells. Legacy designs usually express images and rules as fills on a frame, so restructure
  rather than copy.
- **A lockup is an `mj-group`, not two loose columns.** A two-column row is a lockup when it must
  stay side by side on mobile. Three visual tells, any one is enough:
  - **Unequal columns with one small and fixed**: a logo beside a headline, an icon beside a line of
    copy, a price chip beside a product name. The small column reads as an attribute of the larger
    one.
  - **The two columns share a single continuous background.** A colored bar, a boxed panel, a
    rounded card. Stacking would split the background in half.
  - **The block sits in the top or bottom strip of the email as a header or footer.** Headers and
    footers are lockups by default.
  Two roughly equal columns of *content*, image beside copy or two product cards, are not lockups
  and should stack normally on mobile. When in doubt, err toward grouping headers and footers, and
  err toward stacking content rows. Every case gets a recorded decision in step 3 Part A, which step
  5 checks is present.
  **Worked exception: a row of five or more nav links does NOT survive as a group**: at phone width
  the per-link box is narrower than a single word and words break mid-letter, and a single inline
  text line with wide spacing wraps into nonsense. Build ungrouped columns, which stack cleanly, one
  link per row, and record it as "loose columns, stack expected, no keys set, nav bar exceeds
  group-safe width" in step 3 Part A.
- **A badge, pill, or icon sitting beside text is an `mj-group`, not a loose frame inside
  `mj-text-Frame`**, which flattens to an image and detaches from the text. Rebuild it as a group
  inside the section: `mj-group` containing one `mj-column` that holds the badge as an `mj-button`
  (a pill is a button, never a radiused column) and another `mj-column` for the adjoining text. Give
  those columns exact **fixed pixel widths** and let the exporter derive the percentages (render
  spec 3.3), pinned with slack rather than at the width Figma hugged to (render spec 3.3.1: a pinned
  column cannot grow, and the email renders a different font binary than the canvas). The group must
  be a child of the section, not of a column, so a row nested inside a column gets lifted to section
  level. Fall back to an editable image only when the composition is genuinely inseparable.
- **The worker never emits `mj-group`,** so every side-by-side row that must not stack is yours to
  rebuild. Its whole vocabulary is `mj-wrapper`, `mj-section`, `mj-column`, `mj-text`, `mj-image`,
  `mj-button`, `mj-divider`, `mj-spacer`, and `mj-social` with `mj-social-element` children. When it
  returns a tag the render spec does not map, in practice a social icon row, neither invent a node
  nor drop it: rebuild the row from mapped primitives (for social icons, an `mj-group` of one-column
  `mj-image` pairs, each with its own `href`) and list it in the module's report line.
- **Every `src` comes back as `"placeholder"`.** Place the real assets you round-tripped in
  foundations; use flat gray fills at the correct dimensions everywhere else and list them.
- **Take the STRUCTURE from the worker and every NUMBER from measurement.** The worker reliably
  finds columns, rows, stacking order, which things are buttons, and sometimes a structural fix the
  source does not advertise (one text run split into four separately linked items is a finding to
  trust). It does not measure: colors drift by several units, sizes land on plausible round numbers
  rather than the customer's ramp, and fonts flatten to Arial when unpinned. So transcribe its tree,
  then replace every color with one sampled from the source pixels and every type size with one
  measured (cap-height method in render spec 5.2.1), and pin every font against the audit's ramp.
  **A size the worker returns that is not on the audit's ramp is the loudest signal it guessed**: a
  40 where the ramp says 36 is a per-module factor sneaking back in (measured on one batch: nine
  color and size mismatches, including `#CCCCCC` for measured `#FFFFFF`).
- Map every text node to the type styles from foundations.
- Images: one image fill on each `mj-image` RECTANGLE, from a render of the source node (render
  spec 4.2.1). Its `mj-image-Frame` keeps `fills = []` always; a fill on the frame exports as an
  empty cell.
- Buttons: `mj-button-Frame` wrapping an instance of the foundations button component.
- **Honor the inventory row's verdict.** Verdict A: live text throughout. **Verdict
  `A (concession: ...)`: build it as live text like any other A and apply the named substitute,
  nothing more** (the commonest one has a fixed construction, in the next bullet). Do not quietly
  reproduce the effect the concession gave up, in an image or otherwise. Verdict B regions: place
  the design content as a frame with NO recognized tag name inside a column; the exporter flattens
  it to a hosted image at export while it stays editable. Verdict C modules: live-text structure for
  the copy, one editable-image frame for the rich region. **Verdict D: do not build it.** The
  pattern has no email equivalent and needs the product decision the audit asked for (what replaces
  it) first: drop it from the batch, say so in the batch report, and raise the replacement question
  at the design review. Changing a verdict when the nodes contradict the audit is allowed; record it
  and its reason in the batch report.
- **`A (concession: image bleed rebuilt as a two column row)` has one construction: the Two Column
  Swap, render spec 3.4.1.** Read that section first; it is the authority and this is the
  summary. **Build one `mj-section` with two `mj-column` children, the image column and the text
  column in the same source order the design implies**, and:
  - Both columns **FIXED**, with their widths summing to the section content box (a 600 wide
    section carrying 20/20 padding takes columns summing to 560), and the exporter derives the
    percentages from those pinned numbers.
  - **Derive the widths in this order:** pin the text column first with the slack from render spec
    3.3.1, give the image column the remainder, size the image last. Worked example from the spec:
    text hugs at 260 and pins to 292, so the image column is 268.
  - The image is a **rendered crop of the source region (4.2.1), never the raw fill**, and it is
    cropped to its column rather than padded to fit (4.2.1's never-pad rule). The `mj-image`
    rectangle takes the image column's content width and the crop's natural aspect for its height:
    a 780 x 660 render at 268 wide is 227 tall.
  - Heights **HUG** throughout, both alignment axes equal on the section and on each column, and
    the gutter is one column's horizontal padding only, never both.
  - **Not an `mj-group`**: the columns must stack on mobile, image above text.
  - **Mobile order follows source order.** Where the design reads text then image on desktop but
    should read image then text on mobile, set `reverseStack` = `'true'` on the section rather than
    reordering the columns.

  **Do not attempt the overlap** in any form, including a background image behind a column or a
  negative padding trick, and **do not fall back to an editable image** for the block or for the
  text beside it. The worker will not hand you this structure (the overlap is invisible in the
  screenshot it read), so the swap is always a rebuild you make: record it in the module's report
  line.
- Text over a single background photo is mj-hero territory, live text, not an image.

### 3. Decide mobile behavior

**This step always runs, whether the source has a mobile twin or not**: the biggest mobile decision
is structural (mj-group vs loose columns), made in step 2, not in Mobile Styles data. This is the
ONE mobile checkpoint every module gets.

**Part A: for every multi-column section, record the stacking decision.**

For each section with more than one column, ask which of THREE mobile behaviors the source calls
for: it stays side by side (`mj-group`), it stacks (loose columns), or the source uses a genuinely
different mobile COMPOSITION that no stacking of the desktop structure can produce. Apply the lockup
tells from step 2. Then write the decision and the reason in the module's report line, per section,
in this format:

- `header row: mj-group (lockup: logo + headline sharing the dark bar)`
- `product cards row: loose columns (two equal content blocks, stack expected)`
- `footer top row: mj-group (lockup: logo + H6 headline in one strip)`
- `brand logo row: recomposed (mobile shows the primary mark on its own row, siblings beneath)`

**The third option builds paired sections**: a desktop-only section carrying
`mobileStylesHideInMobileDevice` and a mobile-only sibling carrying
`mobileStylesHideInDesktopDevice`, each composed for its breakpoint. There is no observed
mobile-alignment key and the never-write-unobserved-keys rule stands, so when mobile alignment or
arrangement differs from desktop, recomposition IS the sanctioned route. Headers and footers get an
explicit desktop-versus-mobile comparison before their decision is recorded.

A multi-column section with no recorded decision is not done, and fails step 5's mobile
verification.

**Every `mj-group` decision also gets a mobile geometry ledger.** At 320, 375, and 390px (or the
customer's named target viewports): mobile content = viewport minus the section's mobile left and
right padding; resolved column = column width / group width * mobile content; resolved inner =
resolved column minus that column's own left and right padding. Prove
`resolved inner >= natural image width` for an icon or image that must not shrink, and
`resolved inner >=` the longest unbreakable text run measured in the exported font stack, not the
canvas font. Use the inner content box: comparing the asset to the total column while ignoring
column padding is a false pass. Record the ledger in the module's report line; a group that fails it
gets wider columns, less padding, or a different structure, not an icon quietly stretched or shrunk
by the renderer.

**Part B: write the mobile styles. This ALWAYS runs.**

Write the audit's Mobile styles section onto the built nodes. Use ONLY the observed schemas from
"Mobile Styles ARE shared plugin data" (Schema A containers, Schema B text nodes); an invented key
fails silently and an invented activation flag actively breaks.

Per module:

- **Mobile font size on every `mj-text` and `mj-button-text` TEXT node** from the audit's
  mobile ramp: `fontSize` = the mobile px, `fontSize_mode` = `'override'`. On the TEXT node,
  not the frame.
- **No mobile line heights**; the percentage line heights from Phase 2 step 3 ride the mobile
  size automatically. Only write `lineHeight` + `lineHeight_mode` for a genuine per-module
  exception, and record it.
- **Mobile padding on every wrapper/section whose horizontal inset exceeds the mobile value**:
  `mobileStylesPaddingTop/Right/Bottom/Left` plus `isPaddingActive = 'true'` on the same node.
- **Stacked-column spacing:** every section whose columns stack on mobile (loose columns, not
  `mj-group`) gets `mobileStylesPaddingBottom = '28'` + `isPaddingActive = 'true'` on each column
  EXCEPT the last. Their desktop gutter disappears on stack; the last column is excluded so the
  section's own bottom padding is not doubled (0.7's rule).
- **Visibility** per the audit's hide-on-mobile list; **alignment** where the mobile layout
  differs; **stacking** decisions from Part A.

Then read every key back; that is necessary, not sufficient (step 6's batch checks, the mobile
render and the export sniff, are the verification). List everything written in the module's report
line.

**Where the source HAS a mobile twin**, diff it first and let measured differences win over the
derived ramp for that module, noting which. Ignore differences that are only the narrower frame;
capture deliberate ones. Inexpressible differences (different copy, different crop) go to the
designer via the report.

**Provisional rules, forward-test-gated.** Three patterns are strong recommendations, NOT yet
exporter-proven hard rules, until a production desktop AND mobile Preview forward-test confirms
each:

- Prefer ONE responsive content tree when supported controls (stacking, mobile keys, visibility)
  can express both breakpoints - but the documented paired-section escape hatch stays available
  where recomposition genuinely differs.
- Treat adjacent filled rows that visually form one card as one continuous perimeter (one
  resolved outer bound, radii on the outer perimeter only) - verify the seam in both production
  renders before promising it is gone.
- Reject silent desktop simplification as the price of a mobile repair - a mobile fix that
  regresses desktop fails, it does not ship quietly.

When one of these is forward-tested and holds, record the evidence in the batch report; until
then do not present them as guaranteed exporter behavior.

### 4. Confirm the component shape, add properties, and pick its category

The module was built as a COMPONENT in step 2. Do not create a second component around it, and do
not promote a `mainFrame` frame into one. Confirm before going further, by reading the values back
off the root:

- `node.type === 'COMPONENT'`
- `getSharedPluginData('emaillove', 'name') === 'mj-wrapper'`
- `getSharedPluginData('emaillove', 'nodeType') === ''` (empty, on the root and everywhere
  below it)
- the root is a direct child of its category page, and its layer name is the module name

The plugin creates every wrapper as a COMPONENT itself (`UiParser.ts:1519-1522`), and component
properties are impossible without it. Section 7 of the render spec has the calls and the four
rules that keep a component root working (keep it a direct page child, never combine roots into a
variant set, bind properties at the level that owns the node, do not write `isStandalone`);
section 2.3 has the evidence for why the `mainFrame` marker must be absent.

**Add component properties for the parts a marketer will change**, per section 8 of the
render spec: TEXT bound to `characters` on the inner text node, BOOLEAN bound to `visible`
on the block wrapper, INSTANCE_SWAP bound to `mainComponent` on a nested instance. There is
no image property type.

**Customer-facing copy gets TEXT properties BY DEFAULT.** Headlines, eyebrows, subheads, body copy,
and button labels are what a marketer changes every send, so do not wait for evidence that the copy
varies. The only text that stays unbound is boilerplate a marketer should NOT touch per send (legal
copy, the postal address, the unsubscribe line) and **text carrying hyperlink ranges**: binding
`characters` to a component property wipes `setRangeHyperlink` ranges at bind time and again on
every later edit through the property, so a link-bearing node stays unbound and is edited in place.
The evidence gate applies to the OTHER property types: a BOOLEAN needs a sibling design where that
region is genuinely absent (never add "Show X" speculatively), and an INSTANCE_SWAP needs a real
variant to swap to. Two to seven properties per module is the working range; zero is legitimate only
for a module with no customer-facing copy at all (a full-bleed image band, a divider).
**A property whose binding is wrong is worse than no property**, so re-read
`componentPropertyReferences` back off each node to confirm the binding landed. Record the
properties you added, and why, in the module's report line.

**Every module that contains a button MUST expose the button's label as a TEXT property at
module-root level**, named `Button label` on a single-CTA module or `Card 1 button label`,
`Card 2 button label` in a grid. **Figma rejects remapping a nested instance's TEXT property to a
module-root property** (measured: `Unrecognized key(s) in object: 'Label#3:0'`), so the construction
that satisfies this is an INLINE button: a styled frame plus a single text node matching the
foundations button component exactly, with the label property bound on the inline text node. The
foundations component remains the style reference and the INSTANCE_SWAP target for a Button Style
property; it is not instanced inside modules. Add the Show button BOOLEAN only where a sibling
design in the source has that button absent. Any module with a button and no top-level Button label
property is a fail on the step 5 checklist.

Then confirm its category for the upload. **The Module inventory row already proposes one**; change
it only when the rebuilt structure contradicts it, and say so in the batch report. **Use the
customer's real category names**, the sections that already exist in their plugin, not names you
invent. If the Email Love MCP is connected, `list_components` returns their categories; otherwise
read them off the plugin's Assets sidebar, which ships 13 predefined sections: Pre-Header, Header,
Heroes, Single Column, Two Column, Three Column, Four Column, Buttons, Reviews, Images, Lists, Order
Tables, Footer. Classify by what the component structurally is: **Heroes** for a top-of-email
feature block, **Single Column** for one full-width stack, **Two Column** or **Three Column** for
side-by-side columns, **Order Tables** for line-item layouts, **Images** for image-only blocks. When
nothing fits, choose the closest existing section and note it.

**Do not write `saveCategory` or `saveName` plugin data.** The plugin reads neither key. A module
goes into a design system through the Assets sidebar Upload button, and the **Figma component name**
becomes the component name, so the layer name from step 2 is the only thing that carries. Record the
category you chose per module in the batch report.

### 5. Verify per module: ONE read-back pass, then one screenshot

Do not walk the tree once per check.
**Read the built module back ONCE**, into a single dump per node (transport note: `get_metadata`
fails with an opaque SSE parse error above roughly 80KB or on non-ASCII layer names, so do the
read-back with `use_figma` in batches of about a dozen nodes, one compact ASCII-sanitised line per
node): node type, layer name, layout mode and sizing, both alignment axes, paddings, resolved
x/width, fills and their variable bindings, all `emaillove` shared plugin data, component property
references, and (on text nodes) `getStyledTextSegments(['lineHeight'])`. Evaluate every predicate
below against that dump locally. **List every violation by node id in the batch report; an empty
list per group is the only pass.**

**Group 0: parity with the source. Run this FIRST, and treat it as the gate**: it alone asks whether
this is the module the customer gave you.

For every module in the batch, compare the BUILD against the SOURCE, paired by inventory name:

- **TEXT node count**, against the audit row's content census `T`. Then the strings themselves:
  the trimmed first 40 characters of every text node, sorted, in both. A count can match while
  the strings differ (a footer whose four named nav links became
  three generic `ADD YOUR CTA` buttons passes any count check).
- **Image-bearing node count** against the census `I`, plus each node's rounded width x height.
- **Text alignment** per node, and the module's band fills.

**Any difference is a FAIL that names the module and the delta.** Exactly three resolutions are
allowed, and each is written into the batch report rather than assumed:

1. an optional region you added deliberately, which ships `visible = false` so an instance still
   matches the source, and which the batch report lists by module and node;
2. a deliberate consolidation the module's inventory row calls for;
3. a source defect the rebuild fixes, named as such.

Anything else you add is invented content (for example a postal address the source never had): copy
comes from the source, and a region the source lacks is case 1, hidden by default. "The counts
differ because the transcription is a summary" and "the module looked right" are not resolutions.

**If you build modules through a serializer-and-builder pair** (compress each source module into
a compact spec, rebuild from the spec), anything the spec does not model does not survive, and
nothing inside the build can tell. Run Group 0 on **every** module, not a sample.

**Group 1: shape and tags.**
- Root is a COMPONENT tagged `mj-wrapper`, layer name = module name, `nodeType` empty on the root
  and on every node below it. Shared `contentColor` on the root is `'transparent'`, or the band hex
  on a module whose surface keeps its colour in dark mode (plus `buttonContentColor` `#000000` and
  `buttonTextColor` `#FFFFFF` when that band carries a button). No other theme keys.
  **Where a master already existed before you arrived, read its PRIVATE plugin data over the
  Figma REST API** (`plugin_data=1387891288648822744,shared`, the Email Love plugin id): the
  plugin reads its private copy first and falls back to shared only when private is empty, so a
  stored private `#1f1f1f` on an old master beats anything you write and renders as a grey panel
  in Apple Mail dark mode. You cannot change it from outside the plugin: list those masters for
  the designer to set Content Color to Transparent once in the Appearance tab. The Email Love MCP
  exporter reads shared data only, so its render is not evidence either way about private keys.
- `name` key resolves to a real tag on every tagged node, including `mj-button-text` on
  every button's TEXT child (an untagged inner text of a foundation-button instance still
  fails). Every leaf is a complete tagged pair. No unrecognized frames except intentional
  editable-image regions. `mj-column-inner`, if used, is literally `children[0]` of its
  column. No detached instances. Layer names carry display names; no friendly string leaked
  into the `name` key.
- Both alignment axes match on every auto-layout frame, with ONE deliberate exception:
  multi-column top-align (primary MIN + counter per content, the step 2 default; independent
  exporter reads, render spec 3.4). Report each mismatch as `<node id>: primary=X,
  counter=Y`, marking top-align cases intentional.

**Group 2: sizing.**
- Every frame vertical HUG; the only fixed height is an `mj-spacer`. Every FIXED width is a
  load-bearing case; every pinned width carrying text has 3.3.1 slack; each button's width sizing
  matches its intended mobile behavior (section 0). The wrapper itself is FIXED at the target email
  width, on the component AND on every placed instance (Phase 2 step 7).

**Group 3: geometry against foundations.** These compare numbers against foundations and the
audit, never against how the module looks:
- **Type: the WEIGHT as well as the size.** Check every text node's family and style against the
  audit's Brand foundations census, not merely the ramp: a ramp can be internally flawless and
  uniformly wrong (measured: styles NAMED `P1/Regular`, `P2/Regular`, `P2/Italic`, `P3` and `P4` all
  built in Inter **Light**, 300 weight, against a Regular source). **Assert that each style's name
  matches its own value**, and that the ramp's dominant body weight equals the source census's.
- Module root at the audit's target email width; every type size, padding, and image
  dimension at email scale (0.6). On REFERENCE ONLY the check is that NO source measurement
  reached the module: ramp sizes, scale paddings, library content width, and a mismatch with
  the source's proportions is not a finding.
- Content width: the text-bearing column's resolved x/width equals the library content width from
  foundations, not the worker's number; multi-column rows sum columns plus gutters to it (0.3.1).
- Spacing system: every side padding, vertical padding, and gutter resolves to a value in the
  audit's Spacing system section, or to an audit-named exception. A value that resolves to
  nothing is a designer question, not a silent override. No mobile padding greater than 160px on
  a 320 viewport.
- Multi-column gutter present: a section with more than one column and zero horizontal column
  padding is a FAIL unless the source has a measured zero gutter AND the batch report says so
  (render spec 3.4.0 has the worked example; failure signature: adjacent headlines concatenate into
  one sentence).
- Group mobile shrink: per `mj-group` column, `resolved = columnWidth / groupWidth * (375 -
  mobile side padding)` must fit the longest unbreakable word times 1.05 (text) or the image's
  natural width (fixed-aspect image). A failing column needs one of 3.3.2's three
  restructures, not slack. Invisible on canvas and in desktop renders by construction
  (`CHA / NGI / NG`).

**Group 4: fills and bindings.**
- Every non-placeholder solid fill resolves to a variable binding from the audit's Palette; list
  unbound fills by node id with raw hex and intended role. **Test the binding, not the property.**
  Figma returns `boundVariables` as an empty object `{}` on an unbound paint, so
  `!fills[0].boundVariables` is `false` on every node and the check cannot fail. The working
  predicate is `!fills[0].boundVariables?.color`. (Measured: the broken form reported zero
  violations after a binding helper resolved token names to `undefined`.) Whenever you write a
  check, name the value that would make it fail and confirm that value is reachable.
- **Text-on-background contrast** for every text node against its nearest filled ancestor. Report
  anything under 3.0 with both hex values. **Never silently change a brand colour to fix one**: flag
  it with the measured ratio and the options, and let the designer decide. Placeholder grays for
  editable-image regions are the only exception, each named as intentional.
- Component properties re-read and confirmed via `componentPropertyReferences`. **Every
  customer-facing text node (headline, eyebrow, subhead, body, button label) is reachable through a
  module-root TEXT property**; list by node id any that is not. Boilerplate (legal, address,
  unsubscribe) and link-bearing text are the only exceptions, so a module with only boilerplate text
  legitimately has none. If the module contains any button, the label property is named
  `Button label` / `Card N button label`; a label living only on the foundation component fails.
- **No `mj-group` carries a fill of its own.** The exporter's dark CSS clears section and column
  fills but never a group's own, so a filled group ships forced-white text on its original fill in
  dark mode (render-spec 3.3). Band fills live on the group's columns; list any filled group by node
  id as a FAIL.
- Module root is a direct child of its category page, not inside a component set or Figma
  section, no stray instances loose on the page.
- Concession honored where the row carries one: Two Column Swap built per 3.4.1 (FIXED
  columns summing to the content box, slack on the text pin, image at column content width
  and natural aspect, no group, nothing flattened, overlap not reproduced by other means).

**Group 5: mobile data.**
- Every multi-column section has its step 3 Part A stacking decision recorded.
- Part B keys present AND from the observed schemas only: `fontSize` + `fontSize_mode` on every TEXT
  node, `isPaddingActive` beside every mobile padding, 28px bottom on every non-last stacking
  column. A mobile padding without its flag, or a font size on the frame instead of the TEXT node,
  is a FAIL that reads back perfectly.
- Range hygiene: every text node returns ONE segment from
  `getStyledTextSegments(['lineHeight'])`; a second segment is a detached frozen line height.

**Group 6: asset identity.**
- **Same dimensions never means same asset.** Libraries ship a light-band and a dark-band
  colourway of one logo at identical pixel sizes. For every image node, compare the asset's own
  luminance against its nearest filled ancestor and FAIL a light mark on a light band or a dark
  mark on a dark band.
- **Match the icon SET, not just the icon size.** A source can carry the same five social platforms
  twice, as bare glyphs at 20px and as circled outlines at 42px, and the circled set at 20px renders
  as faint rings. Check which set the source uses AT THAT NODE.
- **Sprite sheets.** A source that shows two app-store badges through two cropped rects yields ONE
  raw image on download. Compare the raw asset's aspect ratio against the node's before placing it;
  a large mismatch means a sheet, to be split at its transparent gutter.
- **`upload_assets` may ignore `nodeId`** and drop the image as a loose frame on a page. Always
  read `placedOnNodeId` in the POST response; when it is not your node, take the returned
  `imageHash`, set the fill yourself, and delete the stray frame.
- **Never hand-transcribe image bytes between files.** Use `download_assets` then `upload_assets`.

**Then one screenshot per module: the desktop visual check.** Screenshot the rebuild next to the
source screenshot from step 1; flag divergences. **This is per module and it does not become
optional as batches speed up**: read-back verifies what you wrote, not what a person sees. On
REFERENCE ONLY, read the comparison for content and structure only (margins, type sizes, and spacing
are expected to differ; listing them buries real divergences). **On a module 20-40px taller than the
source, do not eyeball a nudge:** detect the content bands (runs of non-canvas pixels) in both PNGs,
diff, and derive exact padding corrections.

The mobile render check runs once per batch, not per module: step 6.

### 6. Batch checks: export sniff + mobile render (once per batch)

Step 5 checks the Figma side. Only this step reads the exporter's output, where mobile defects (a
group overflowing, a button not going full width, an image not scaling) actually exist.

Precondition for both checks: **upload the batch's wrappers to the plugin library provisionally** (a
QA upload of just this batch is fine; the full send-readiness pass happens at hand-off). Order:
build the batch, upload provisionally, run these checks, only then open the next batch.

**Check A: the mobile render. Render it, do not reason about it.** Figma's canvas has no mobile
breakpoint: `get_screenshot` at 390px renders desktop-shaped pixels, not the plugin's mobile
treatment. Compose a test email from the batch's uploaded modules and call `emaillove_preview_email`
on the compose token; the response carries desktop and mobile renders from the exporter. Diff the
mobile view against the source's mobile design (or the source screenshot where none exists). **Fail
the batch on any of these**, each invisible on the Figma canvas and in a desktop pair:

- a word broken mid-string (the section 3.3.2 group-shrink defect)
- an image whose aspect ratio differs from the desktop view (same class)
- a stacked column still carrying its desktop gutter as an indent
- a section that stacked where step 3 Part A recorded a group decision, or grouped where it
  recorded stack

Then walk every multi-column section on the mobile render and confirm its actual behavior
matches the step 3 Part A decision.

**Check B: the export sniff.**

- **Pick one representative module**: a multi-column one where possible (given both a header lockup
  and a card row, pick the card row); on a batch of only single-column modules, the one carrying the
  button.
- **Export it to HTML, headless first.** Call `emaillove_export_figma` with the target file's key
  and the module wrapper's node id, `operationType: "preview"`: it compiles through the production
  /getHtml pipeline without charging export quota. It takes a bare mj-wrapper directly (no temporary
  email frame), and returns the HTML plus a token `emaillove_preview_email` accepts for a per-module
  mobile render. On a CoverageError, or when the tool is absent or cannot read the file, fall back
  to the plugin click: drop an instance of the module wrapper into a temporary email frame on
  Campaigns, select the frame, and click Export in the plugin, asking the user to drive the click if
  you cannot. Save the HTML alongside the batch report either way.
- **Read the HTML and confirm four things**:
  - **Body width** matches the target email width from foundations. A 600 build that exports
    at 640 (or vice versa) is a Figma-side wrapper-width mistake.
  - **`@media only screen and (max-width` block is present.** Its absence means the mobile
    treatment is empty: the module renders desktop-only on phones.
  - **Mobile classes exist for anything that should stack or go full width.** A column that
    step 3 Part A decided should stack has a `mj-column-per-100` or the equivalent width rule
    inside the media query. A button set to full-width mobile has the `mj-b-full` class or
    the exporter's current equivalent. An empty media query on a module that step 3 recorded
    a stacking decision for is a fail.
  - **Column widths add up.** For each `mj-section`, the column `width` attributes plus any
    gutters should sum to the intended content box, and no single column should exceed the
    body width. A `mj-group` that overflows is visible here as a per-column width sum that
    exceeds the section content width.
- **Record the four confirmations in the batch report** with the module name you sniffed. On a fail,
  do not open the review: fix the defect on the Figma side, re-export, re-read.
- **The batch checks do not replace step 5**; they read a different artifact, the exporter's output.

**When a check cannot run in-session (no `emaillove_export_figma` on the MCP and no human to
click, or a CoverageError module with no human available), do not mark it skipped and move
on.** Accumulate
a **Deferred verification list** across every batch, one line per module naming the specific
thing that needs confirming (this group must not stack, this button must go full width, this
image must stay fluid), and hand it over as a single checklist at step 7. A hand-off that merely
says "checks not run" is not recoverable. Every report writes a deferred exporter check as a
STATE (`exporter: deferred`), never folded into a pass.

**Repair discipline, when any check or render fails.** Measure the failure first (which node, which
breakpoint, which mechanism) before changing structure. A change the rendered output has disproven
is not tried again somewhere else. After two local patches on the same module, stop patching and
reconstruct the module from its source inventory. Repairs preserve what already works: re-read
`componentPropertyReferences` after any structural repair and compare the property count against the
pre-repair count, because a rebuild that silently drops bindings passes every geometry check. Keep
the batch's resumable record current throughout (node ids, outstanding checks, last verified state
per module).

### 7. Batch report and gate

**Document the batch before you report it.** Rebuild every category page this batch touched with
`buildModulePage` from `references/doc-kit.md`, in one call covering every module on the page, not
only the new ones, so the page stays in inventory order. Write each spec card from what you just
built and verified: its purpose, where to use it, the properties it actually has, the specs you read
back, and the source node. Set each card's badge from the acceptance matrix below, never from memory
(documentation.md section 2 lists the three badge values). A Buttons-category module goes on the
Buttons page under the styles instead. Then update the Cover's module stat and the Campaigns guide,
and run documentation.md section 5 on every page you touched. A module that is built but not
documented isn't finished.

One report per batch: per module, keyed by its Module inventory row name, what was rebuilt, the
design you converted it from, verdict honored or changed (with reason), any concession and whether
it was accepted and by whom (and for a bleed concession, the two column widths you landed on, so a
reviewer can check the sum), mobile decisions, divergences flagged, component properties added and
the evidence for each, the category you kept or changed. **Open with the Group 0 parity table: for
every module in the batch, the source `T/I` content census from its inventory row beside the built
counts, and a blank column where they agree.** A batch with any unexplained row does not pass the
gate, whatever the other groups say. **Every module row then carries its verification as a
component-by-breakpoint acceptance matrix**: one keyed row per module x breakpoint (desktop, mobile)
x check (canvas, structure, exporter), each `pass`, `fail`, `deferred`, or `missing` - `deferred`
means the check was consciously postponed and names what postpones it; `missing` means the batch
never covered it, and a matrix with a `missing` row does not pass the gate. Duplicate rows for the
same module+breakpoint+check are a report defect. A module is complete only when every required row
is `pass`; `exporter: deferred` is a state, never a pass, and neither is "fixed" for a change no
render has seen. A component or breakpoint absent from the supplied renders is NOT tested - write
`deferred` or `missing`, never infer a pass. Then **the source fidelity tier, the target email
width, and the content width the batch was built at, plus the scale factor where one applies**. On a
REFERENCE ONLY source, open instead with the tier and the standards, and repeat the one sentence
that the geometry is ours. Name every module whose worker side margin you overrode to reach the
content width (plus the re-derived column sum where the module was multi-column). End with the open
questions for the design review. Do not start the next batch until the user says the review
happened.

When the `figma-quality-gates` skill is installed, run it as an independent acceptance pass
over the batch before the design review: its machine-readable audit snapshot and validator
catch deferred-export completion claims, non-IMAGE fills, unsafe group geometry, and
incomplete BOOLEAN properties mechanically, and its verdict is evidence for the review, not
a replacement for it.

## Hand-off after the final batch

### Send-readiness pass on every campaign

**Before hand-off, walk every campaign root on the Campaigns page and confirm each is safe to
send.**

For every `mainFrame` campaign root, confirm:

- **All nine theme keys are populated with real values**, not empty strings (`backgroundColor`,
  `contentColor`, `textColor`, `linkColor`, `buttonTextColor`, `buttonContentColor`,
  `lightThemeBackgroundColor`, `fallBackFontName`, and the `nodeType = 'mainFrame'` marker itself).
  The six theme keys hold DARK MODE values, never the light palette repeated;
  `lightThemeBackgroundColor` holds the light body background (the Phase 2 inline key table has each
  value).
- **`emailSubject` and `emailPreHeader` are non-blank** and are real copy, not the module
  name or a `TODO` (a subject reading `Campaign, Full library proof` reaches the inbox as that
  string).
- **`fallBackFontName` is a single font family name**, not a CSS stack. `Arial` is correct;
  `Arial, Helvetica, sans-serif` is not (the plugin's export treats the whole string as one
  font name). Standardise on one value across every campaign root in the file.
- **The campaign root has a specific, non-generic name.** A root literally named
  `EmailLove` or `Campaign - Full library proof` reads as a reusable template when it
  is a scratch composition; rename QA roots with a `QA only, do not send` prefix, or
  move them off the Campaigns page.

For every `mj-image` node inside every campaign, confirm:

- **`href` is a real URL or explicitly empty for a decorative image**, not the string `#` and not
  absent-because-nobody-set-it. Record which images are deliberately unlinked.
- **`altText` is meaningful copy or empty for a decorative image**, again not
  absent-because-nobody-set-it.

For the footer:

- **No placeholder legal text**, no `Lorem ipsum`, no literal string `Address`. Every campaign the
  customer sends has a real postal address, a real company name, and a real unsubscribe mechanism; a
  footer left as `Address` violates CAN-SPAM.
- **The unsubscribe link is present** and points at either the magic value `unsubscribe.com` (the
  ESP-portable default), or a merge tag the customer explicitly asked for (`{{unsubscribe_url}}` or
  the ESP's equivalent) or a real URL, not `#`.
- **No unlinked preference wording.** Text containing "preference(s)" with no hyperlink gets the
  `manage-preferences.com` placeholder injected at export. Link it explicitly (the magic-value
  table in Phase 3 step 2 has the decision).

List every violation by node id in the batch report under a "Send-readiness violations" heading.
Empty list is the only pass. On a fail, either fix the violation or record it as a deliberate "this
campaign is a QA scratch, will not send" decision and rename the root accordingly. Do not open the
hand-off conversation with the customer until this pass is clean.

### Documentation pass on the whole file

Before the hand-off conversation, take a full-height screenshot of every page in canonical order,
look at each one, and run documentation.md section 5 across all of them. Check that the Cover's
module stat matches the inventory, that every module has a spec card with an accurate badge, and
that the Campaigns guide names every root on the page.

### Hand-off itself

Walk the user through the upload: pick the design system in the plugin, open the Assets section the
batch belongs to, select the wrapper components on the canvas, click **Upload**, confirm. A
multi-selection of wrappers uploads as one batch. **The Upload button does not appear on every
plan** (`AssetsComponent.tsx` gates that whole header on the account's plan), so if the person doing
the upload does not see it, say so plainly and name the button. Then: sync check in the plugin,
build one real sample email from the new components as proof, export it, and send a test to a real
inbox. Exports count toward the account's plan limits.

## Staying current

This is version 1.49.4 of this skill. If you have web access, check once per conversation
(quietly, without narrating it) whether a newer version exists: fetch
https://raw.githubusercontent.com/email-love/claude-skills/main/.claude-plugin/marketplace.json
and compare this skill's own version to the entry named `emaillove-eds-converter` (the legacy
name this skill is versioned under). If a newer version exists, mention it once at hand-off with
the right update path for the user's surface: claude.ai users re-upload the .skill file from the
newest release, which attaches all four bundles, and Claude Code plugin users run the marketplace
update. If you have no web access, skip this silently.
