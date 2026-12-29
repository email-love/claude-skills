---
name: migration-audit
description: Audit an existing Figma design system or template library for migration to Email Love, producing a read-only migration report with a deduplicated module inventory that classifies every module as live-text convertible, editable-image candidate, hybrid, or not emailable, classifies how much of the source's geometry is a specification worth preserving, detects the scale factor when one applies, censuses spacing, palette, and type ramp into one system each, and extracts the brand foundations. Use this skill whenever a user wants to know whether their existing Figma templates or design system can work with Email Love, asks to audit or scope a migration, mentions converting an existing design system to the mj-wrapper/MJML structure, is a new or prospective Email Love customer sharing their current design files, or asks "can Email Love work with what we already have". Trigger on "audit", "migration", "convert our templates", or a shared Figma file described as their existing/legacy design system.
---

# Email Love Migration Audit

Audit an existing Figma design system for migration to Email Love and produce a migration report
the customer and the Email Love team can act on. This is Phase 1: what they have, what converts,
what needs design judgment, how big the job is, and (Step 3) whether the source's geometry is a
specification to preserve or only a reference for brand and structure. Phase 2 is the
conversion, run by the eds-converter skill from this report. Step 8 is the hand-off, and it is
part of the job.

**This skill is strictly read-only.** Never create, modify, rename, or delete anything in the
customer's file. Every Figma call must be an inspection. If the user asks you to start
converting, that is Phase 2: it happens in a separate target file through the eds-converter
skill (Step 8), and the source file stays read-only there too.

**If your environment lets you choose a model, use your most capable one here too.** A misjudged
verdict or a wrong source fidelity tier compounds into every module built from this report.

## How long this takes

**The audit is the quick part.** It is read-only, so it runs in minutes, scaling with the size
of the library rather than its complexity. Tell the user that up front.

Conversion is where the time goes, and the report should say so. A first batch of about five
modules takes tens of minutes, materially longer on an unstructured source than on an
email-native one. A library of a hundred or more modules runs across multiple sessions, so
conversion is batched with a design review between batches. These are ranges, not guarantees,
so keep the Step 7 effort estimate a range too.

### Report progress while you walk

The walk shows nothing on screen, so it reads as a hung run. Give three updates, and only three:

1. **After the census** (end of Step 2): the counts. Pages, candidate frames, designs after
   desktop/mobile twins are merged, text and paint styles. **The design count is the denominator
   for everything after it**, so state it even when obvious. Add the **source fidelity tier**
   (Step 3) and one clause of why.
2. **As you walk the designs** (Step 5, pass 1): one line per design. A count, a percentage, the
   design's name, and what it added to the inventory. Say a blocker at the design where you hit
   it, not in the report: a component library file you cannot see, a split you are inferring and
   need the designer to confirm, a type ramp that contradicts the width derivation.
3. **At the end** (Step 7): the shape of the report. Modules by verdict, the scale factor (or, on
   a reference-only source, that there is none and the build uses email standards), and the one
   or two flags that decide the next step.

The walking line is a count and a percentage, not prose:

> Design 3 of 11 walked, 27 percent: Welcome email, 4 blocks cut, 2 of them new, 9 modules in the
> inventory so far.

**Name the design**, so the user can find it in their file. **Design boundaries only**, never
per node and never per style. If the walk is running well past the minutes you promised, say so
at the next design boundary with a revised number.

### Say when you STOP, too

The user infers continuation from the last progress line, so silence reads as still working.

**Never stop silently.** If you stop, for any reason, say so in the SAME message as the last of
the work, not in a later reply and not only once the user asks: what you walked, what remains by
design name, why you stopped, and the exact thing needed to resume. Qualifying reasons: a
blocker, a decision only the user can make, a limit you have hit, or the end of a unit of work
(finishing the audit, announced by line 3 plus the Step 8 hand-off). The usual mid-walk blocker
is a component library file you cannot see (Step 1).

**If you saved state, name its path in that message.** On a library big enough to span a session,
write the partial inventory to a small JSON file as you walk; that is not a Figma write.

One worked example, the format to copy:

> Stopped, not still walking. 7 of 11 designs walked, 64 percent: 14 modules in the inventory so far.
> Remaining: 4 designs, starting with Winback. Why I stopped: the component masters for the product
> card live in a separate library file I cannot open, and three of those four designs are built almost
> entirely from it, so their verdicts would be guesses rather than findings. To resume, share that
> library file, or say "audit what you can see and flag the rest", and I will pick up from the saved
> inventory at `./audit-state.json`.

## Step 0: Pick your source

**Ask only when the source is missing or genuinely ambiguous.** When the request already names
or links the source - a pasted Figma file link, a folder path, "our Klaviyo templates" - that IS
the answer: confirm it in one line ("Auditing the Figma file you linked") and go straight to its
source adapter, without presenting the menu. When no source is stated, or two plausible ones are
(a Figma link AND a folder), ask in one question:

> Where are the emails you want to migrate?
> - (a) A Figma file (design system or template library)
> - (b) A local folder of HTML files or PNG screenshots
> - (c) Klaviyo (via the official Klaviyo MCP)
> - (d) Marketo (via the customer's Marketo REST API credentials)
> - (e) Customer.io (via the CIO MCP)
> - (f) Google Drive folder (via the Google Drive MCP)
> - (g) SharePoint folder (via a Microsoft Graph MCP)
> - (h) Brevo (via the official Brevo MCP)
> - (i) Kit (via the official Kit MCP; formerly ConvertKit)
> - (j) ActiveCampaign (via the official ActiveCampaign MCP)
> - (k) Iterable (via the official Iterable MCP; currently beta)
> - (l) Omnisend (via the official Omnisend MCP)
> - (m) HubSpot (via the official HubSpot MCP)

The source decides everything downstream. **You cannot skip this DECISION** - but a source the
customer already named counts as decided.

**Recommend Figma when it is on offer.** It is the richest source: components, styles, and
variables are structured data, cross-source deduplication happens for free, and the report is
fully populated with verdicts and factor-detection. Other sources work, with less metadata and a
slimmer report. Say this once and honestly, then follow whichever source the customer has.

Source adapters:

- **(a) Figma:** the rest of this document as-written. No adapter needed; proceed to Step 1.
- **(b) Local folder:** load the Local Folder Source section at the end of this file, then
  follow its Discover, Fetch, and audit-step adaptations in place of the Figma-specific
  behavior below.
- **(c) to (m):** load the matching Source section at the end of this file: Klaviyo, Marketo,
  Customer.io, Google Drive, SharePoint, Brevo, Kit, ActiveCampaign, Iterable, Omnisend, or
  HubSpot.

## Step 1: Scope the input

For a Figma source, you need the file link. If several files hold the design system, audit
each. Ask only three questions if not obvious: which frames or pages are the email templates
(as opposed to web or app design); whether there is an existing production email to use as a
reference for how their emails render today; and whether the component masters live in this
file or in a separate Figma library, and if separate, ask for that file too. A missing library
file is the most common blocker.

For any other source, follow the scoping instructions in that source's adapter section at the
end of this file.

## Step 2: Survey the file

Build the inventory with read-only calls. **Know the transport limits:** `get_metadata` returns
the whole subtree in one response and fails with an opaque SSE parse error
(`Failed to parse SSE message`) above roughly 80KB, or on non-ASCII layer names. When it fails,
do not hunt for API tokens or improvise: read with `use_figma` in batches of about a dozen
nodes, one compact line per node, strings sanitised to ASCII
(`.replace(/[^\x20-\x7E]/g, '?')`).

1. **Pages** and what each holds (component libraries, template galleries, guidelines,
   icon sets, font fallback references).
2. **Brand foundations:** local text styles (the type ramp with families, weights, sizes),
   local paint styles (the palette and its naming taxonomy), variable collections, and any
   spacing or padding component sets. Note a fonts-fallback page if one exists; it means the
   team has already chosen email-safe substitutes.
3. **Design census:** every candidate frame, with name, width, height, and component/frame
   type. Group desktop and mobile twins (the same design at two widths, commonly 600 and 390);
   in Email Love these merge into ONE frame with Mobile Styles overrides, so count designs,
   not frames.
4. **Asset survey: absent versus fused.** Walk the images the designs rely on (image fills,
   placed assets, logos, icon rows, badge rows, rating rows) and note where each lives. Two
   findings look identical in a screenshot and have different remedies:
   - **Genuinely absent.** The asset is not in the file: an image that failed to load, a literal
     placeholder, an icon set the team keeps elsewhere, a vector that lives only in a component
     library you were not given. This is a blocker and an ask to the customer.
   - **Present but fused.** The asset is in the file, combined with others into a single raster:
     a row of social icons as one screenshot rectangle, payment badges, app-store buttons, star
     rows. Nothing is missing: whoever converts the module renders that strip and slices it into
     individual images. Two tells, either one being enough: one image node spans a region the
     design reads as several separate things, and its dimensions are a wide, short strip rather
     than the size of any single item in it. Before writing the remedy, search the OTHER designs
     in the file for the same artwork as separate nodes; if it is there, the remedy line reads
     `rebuild from the vectors at <node id>`, which beats both slicing and rebuilding.

   Never report a fused asset as absent. **Write which of the two it is, in those words, on the
   module's row rather than only in Flags** (Step 5's rule about build constraints): `build
   constraints` reads `slice the fused N-item strip, do not treat as missing` for the fused case
   and `asset absent, blocked on customer` for the absent one. Say how many items are in the
   strip; the converter checks its slice against that count. The verdict does not change either
   way; what changes is whether the module is buildable today, and by whom.

5. **Fidelity signals, which Step 3 classifies from.** Write each down as present or absent: a
   standard email width, local text styles, local paint styles, variable collections, components
   or component sets (as opposed to loose frames and groups), auto layout (as opposed to
   absolute positioning), mobile variants. Add one measurement: **the left content inset of
   three or four designs**, to see whether equivalent margins are identical or merely similar.

Record the authored type sizes and the design widths verbatim, not rounded or remembered: Step 4
divides both. Record them even on a likely reference-only source, as evidence for Step 3.

## Step 3: Classify the source fidelity

Before deriving anything from the source's geometry, decide whether that geometry is a
specification at all. This decides whether scale detection runs and how every later section of
the report is read.

- **A well organised email-native library** is drawn at real email widths, with mobile variants,
  real text styles, components, variables, and margins that repeat because somebody chose them.
  **The geometry IS the specification**, and carrying it across is the job.
- **An old file drawn before the designer knew the tool** has no particular width, no styles, no
  components, no auto layout, and eyeballed margins. **The geometry is NOT a specification**:
  preserving its proportions reproduces guesses. Take the brand: palette, typefaces, logo, copy,
  and the module structure (which blocks exist, in what order).

**Classify from the census you already have** (Step 2, item 5); this step adds no inspection
work.

Two of the signals are load bearing and the rest are hygiene:

- **Is the source at a standard email width** (600 or 640, with a mobile variant near 320 to 390)?
- **Are equivalent margins consistent across designs** (the left content insets you measured are
  identical, not merely similar)?

The hygiene signals: local text styles, local paint styles, variable collections, components or
component sets, auto layout, mobile variants of the designs.

Two rules: **a source at a standard email width whose equivalent margins are consistent cannot
be reference only**, and **a source at neither cannot be authoritative**, whatever the hygiene
signals say. Between those, most of the hygiene signals present reads authoritative, almost none
of them reads reference only, and a mix reads partial.

### AUTHORITATIVE: the geometry is the spec

**Definition.** Widths, margins, type sizes, and spacing were chosen. Preserve them. Deviating
from a source number needs a reason, written down in the report.

**Signals.** Drawn at 600 or 640 with a mobile variant; text and paint styles applied consistently
rather than ad hoc fills; components or variables in use; auto layout throughout; equivalent
margins identical design to design.

**Downstream.** Scale detection runs, and it should come out at 1.0 or within a few percent of
it. Brand foundations record the source's own ramp, spacing, and content width as measured.
Module rows inherit source geometry.

### PARTIAL: some of it is deliberate and some is not

**Definition.** Preserve what is demonstrably consistent, standardise what is not, and flag each
judgement so a reader can see which numbers came from the file and which came from us.
**"Demonstrably consistent" has a test:** the same measurement appears in at least three places
and is identical, not similar. A value that appears once, or three times with three values, is not
a specification and gets standardised.

**Signals.** Mixed: real text styles but no components, auto layout on the newer designs and
absolute positioning on the older ones, a standard email width on some designs and an arbitrary
canvas on others, margins consistent inside one design and different in the next.

**Downstream.** Scale detection runs. Derive the factor from the part of the file that is
deliberate and say which part that was. Every standardisation gets its own line in Flags.

### REFERENCE ONLY: take the brand, build the geometry

**Definition.** Take the palette, the typefaces, the logo, the copy, and the module structure.
Build the geometry to email standards. Ignore every source measurement: widths, margins, type
sizes, spacing, image dimensions.

**Signals.** No standard email width; no local text or paint styles; no variables; no components;
no auto layout; no mobile variants; equivalent margins that differ design to design.

**Downstream:**

- **Step 4 is SKIPPED, not attempted.** Do not derive a scale factor. Not from the width, not from
  the ramp, and not "for information".
- **The report says so, in as many words.** The Scale factor section reads
  `Not applicable, source is reference only` and states the email standards used instead. Do not
  drop the section: a reader must be able to tell a decision from an omission.
- **Record that the geometry is ours.** A converted module that does not match the source's margins
  is correct. The report has to say so, or somebody will later "fix" the built system back
  toward the source.

### What email standards mean for a reference-only build

Defaults, stated rather than derived. Put these in the report as the geometry the build uses.

- **A 600 body width**, and **one content width for every module**, 560 inside that 600 with 20/20
  side padding: no module invents its own.
- **A conventional type ramp with body at 16:** 12 fine print, 14 secondary, 16 body, 20 subhead,
  24 to 30 headline. Line height around 1.4 to 1.5 on body copy, tighter on headings.
- **A spacing scale in multiples of 8:** 8, 16, 24, 32, 40, 48. Pick one section padding off that
  scale and use it library-wide.

### This is a judgement, and it has consequences

Say so in the report rather than presenting the tier as a measurement. The two errors are not
equally recoverable:

- **Calling an authoritative file reference-only throws away deliberate design decisions.** This
  is the worse error: the reasoning behind those numbers is not recoverable from the built file.
- **Calling a reference-only file authoritative dresses guesses as decisions** and hard-codes them
  into every module.

So **when the signals are mixed, prefer PARTIAL and flag it.** State the signals you saw, both
for and against, in the report's Source fidelity section, and say that the tier is a
recommendation their designer can overrule. Ask one question at hand-off: "is this file a
specification or a reference".

## Step 4: Detect the scale factor (authoritative and partial sources only)

**Run this step only when Step 3 classified the source AUTHORITATIVE or PARTIAL. On a REFERENCE
ONLY source this step does not run at all:** derive nothing, report no factor, and go straight to
Step 5; the report's Scale factor section records the email standards from Step 3.

A file never meant to export as email is often drawn at a multiple of email scale. The factor
decides every type size, line height, and spacing value in every converted module.

Compute BOTH derivations, always, and put both in the report:

1. **From the canvas width:** the source design width divided by the email width they intend
   (600 or 640). A 1089px design against 600 gives 1.815. If nobody has named a target width,
   derive against 600, Email Love's default, and say in the report that you assumed it.
2. **From the type ramp:** the authored type sizes divided by the standard email sizes they map
   onto. Divide the whole ramp, not one style, and look for a cluster: a 35px body over a 16px
   email body gives 2.19, a 26px caption over 12 gives 2.17, a 53px headline over 24 gives
   2.21. Three styles landing near 2.2 is a signal; one style is a coincidence. Sanity check
   the candidate by dividing the ramp back by it: if 2.2 turns the authored sizes into 16, 12,
   and 24, the factor is real.

**On an AUTHORITATIVE source, expect 1.0, and treat anything else as a contradiction.** Both
derivations should land within a few percent of 1. If not, re-read the width and the ramp, and
if the factor is real, the tier is wrong: fix the tier and re-run this step.

If the two derivations agree within a few percent, say so, give the one number, and move on.
When they disagree, as they usually do on an unstructured source, the report carries the
disagreement:

- **State both derivations with their arithmetic and name the gap in percent** (1.815 from the
  width against 2.2 from the type is a 21 percent gap).
- **Recommend one, with the reasoning.** Prefer the type ramp when the authored sizes divide
  cleanly into standard email sizes and the width ratio does not: type sizes are picked
  deliberately, a canvas width is not.
- **Mark it a designer decision, in those words.** It changes every module, so it is the
  highest-leverage line in the report.

Also check that every design shares one factor (a single design drawn at a different scale is a
flag, not a second factor), and state the email width as the TARGET width rather than the source
canvas width. Conversion divides by the factor; it never carries source pixels across.

Record the result in the report's **Scale factor** section (Step 7). Phase 2 reads that number
instead of deriving its own.

### The width factor and the type factor will not agree, and the report has to name which governs what

A target email width and a type factor chosen independently are two factors. The two ratios
agree only when the source was drawn at an exact multiple of the target width.

**Run the check and put it in the report.** Divide the source width by the target email width,
compare that ratio to the type factor you recommended, and state the gap. Example: a 1092 wide
source against a 600 target is 1.82, the recommended type factor is 2.2, and 1092/2.2 = 496
rather than 600, so the library carries 2.2 on its type and 1.82 across its width. The source's
115px text margin is then 52px through the type factor and 63px through the width ratio, and a
reader must be able to trace which derivation each number came from.

**When the two differ, name which factor governs which quantities, in the report, in words.**
Unless the designer decides otherwise: the type factor governs type sizes, line heights, and the
spacing scale; the target email width governs the body width and everything measured across it
(content width, content margin, column splits, image widths). Both are hard constraints, so
neither bends to meet the other. Write it as a sentence with both numbers in it.

**Be honest that this is a genuine tension, not a defect with a fix.** The failure is having two
ratios and not saying so (converter Phase 2, render spec 0.6).

### The factor is ONE number, and the ramp table has to prove it

Phase 2 has to APPLY the factor uniformly to every quantity it governs: type sizes, line heights,
the spacing scale, paddings, spacer heights. Widths come from the target email width. The report
shows the arithmetic per style.

**Write the type ramp mapping as a four-column table, one row per style:**

| Style | Authored size | Factor | Email size |
| --- | --- | --- | --- |
| Headline | 65 | 2.2 | 30 |
| Subhead | 55 | 2.2 | 25 |
| Body | 35 | 2.2 | 16 |

The Factor column carries the SAME number on every row, so a per-style factor is visible at a
glance. Never write the table as authored size straight to email size with the division left
out, and never round a row toward a nicer-looking email number. Divide, round to the nearest
whole pixel, write down what you get. Same table, same discipline, for the spacing scale.

**Acceptance test, run on the table before the report ships: the source's ratios must survive.**
Divide the largest email size in the table by the smallest, divide the largest authored size by
the smallest, and compare the two. More than a couple of percent apart means a row has been
rounded off the factor: find that row and fix it, do not ship the table. Run the same check
across the spacing scale. Worked: authored 65/35 = 1.86 against email 30/16 = 1.88 passes, a 1
percent drift from whole-pixel rounding.

If a row's email size looks wrong, that is evidence the FACTOR is wrong, not licence to adjust
the row. Revisit the factor, re-divide the whole ramp, re-run the test.

## Step 5: Split the designs into modules, then classify every module

Email Love design systems are built from modules, not whole designs. A module is one reusable
block that gets dropped into many emails: a hero, a copy block, a 2-up product row, a footer.
Phase 2 converts modules, one component per module, in batches, so the audit hands it a
deduplicated **Module inventory**, the name both skills use for this artifact.

Three passes:

1. **Split each design into blocks.** Walk the tree (node types, auto-layout, text nodes, image
   fills, vectors, nested instances) and cut at the natural block boundaries: a full-width
   background change, a divider, a jump in vertical padding, a repeated row, a run of copy
   followed by an image. On an email-native source the components and auto-layout frames mark
   the cuts. On an unstructured source (loose groups, absolute positioning, no components, no
   styles) you are inferring them: say so in the report and ask the designer to confirm the
   split.
   **Technique for unstructured sources: render the whole design at 1:1 and detect content
   bands from the pixels.** Rows of pure canvas background between text and imagery are the
   gaps between modules; the transitions from solid background pixels to mixed pixels are the
   module boundaries. Record the y-coordinates you detected on each source ref (`top 128 to 540`
   rather than a hand-eyeballed range), so Phase 3 can crop to the same pixels.
   **Apparent Email Love structure in the source is a hint, not a finding.** Where source
   frames already carry `mj-*` naming or nesting, check that the structure is semantically
   valid rather than merely present. The commonest case: a frame acting as a section that is
   **narrower than its wrapper's content box**. A section always spans its wrapper on export,
   so a narrow "section" ships as a full-width band. Where you find one, the row's build
   constraints read `inset belongs on the wrapper padding, not the section`.
   **Then write the boundary down on the row.** Whoever converts the module has to screenshot
   exactly the region you cut. Record a source ref per module: the design to convert from, plus
   the node name or node id you cut at, and on a source with no node to name (a loose group, an
   absolutely positioned run) the position within that design, for instance "top 0 to 480" or
   "between the divider and the footer rule". One appearance is enough; it is the one that gets
   built.
2. **Deduplicate across designs.** The same block appearing in six designs is ONE module with
   six appearances, never six rows. Near-duplicates are one module plus a note when the
   difference is content, and two modules when the difference is structural (a different column
   count, an added region).
3. **Name each module the way it should appear in their library**, because the name carries
   straight through conversion into the component name ("Hero, text led", "Footer, legal +
   social"). Give each one a category from the sections their plugin already has (the
   list below) rather than one you invent.

   **Then order the categories deliberately, because they become PAGES.** Phase 2 builds one page
   per category in this inventory, in the order the inventory presents them, and no others.

   **Order the categories the way modules appear in a typical email, top to bottom:** Pre-Header,
   Header, Heroes, Single Column, Two Column, Three Column, Four Column, Images, Reviews, Lists,
   Order Tables, Buttons, Footer. Skip any category the inventory does not use, and add none it
   does not. Where a category has no settled place in that sequence, put it where the customer's
   own emails put it and say in the report that you did.

   **Group the inventory rows by category, in that order, and order the rows inside a category by
   reuse, highest first.** The batch plan is read off Recommended next step, which names modules
   explicitly, so it does not depend on row order.

Then assign every module exactly one verdict:

- **(A) Live-text convertible.** Auto-layout stacks of text, images, and buttons that map
  onto mj-section/mj-column/element-frame structure. Text stays selectable and editable in
  the sent email. Best deliverability and accessibility; most modules should land here. **A block
  whose only obstacle is a photograph that overlaps or bleeds past its band is an A too**, with
  the named bleed concession below.
- **(B) Editable-image candidate.** Design-rich compositions (layered imagery, text on
  photos, custom shapes, brand illustrations) that would fight email rendering as live text.
  The design frame sits in a column without an MJML type name, and the exporter flattens it to
  one hosted image while it stays editable in Figma. No rebuild needed. Cost: the text is not
  live in the inbox (image weight, accessibility, clients with images off), so recommend alt
  text and keeping critical copy outside the image.
- **(C) Hybrid.** Split the module: headline and body as live text, the rich visual region as
  an editable image. Reserve it for blocks where copy and picture are one composited whole with
  no boundary to cut on, such as type set over a photographic collage. **An image that merely
  overlaps or bleeds past its band is NOT a C.** The test: if you can name the rectangle the
  image belongs in and the rectangle the text belongs in, it is an A; if not, a C. C reads to a
  customer as a partial conversion, so spend it only where the module really is one.
- **(D) Not emailable.** Interactive patterns (hover states, carousels, video embeds beyond a
  thumbnail link), viewport-relative layouts, or app UI that has no email equivalent. List
  what would replace them.

**The concession field on A: required on every A row, and deliberately not a fifth verdict
letter.** A module can convert perfectly as live text except for one effect email cannot
reproduce: a full-bleed treatment that has to stop at the content box, a blur, a blend mode, a
shape email has no way to draw. That is not B (nothing needs to become an image), not C (no
rich region to split off), and not D (it emails fine).

Write the verdict as **`A (concession: <the named concession>)`** and put in the row's notes
what is lost and the nearest email-safe substitute you propose. Every A row states either `none`
or a named concession; a blank is a missing answer. Every named concession also gets its own
line in Flags, for the designer to accept or reject before the module is built. B and C rows may
carry a concession too; there the field is optional.

**One concession has a settled substitute, so do not invent one: an image that overlaps or
bleeds.** Designs often place a photograph so it overlaps or bleeds past its block (a product
shot entering behind body copy).
That is z-order plus absolute position, and email has neither. **The standard remedy is to
rebuild the block as a two column row**: one section, the image in one column and the text in
the other, in the same left to right order the design implies, so the image stops at its column
edge. It is called the **Two Column Swap**, and the converter builds it from section 3.4.1 of
the render spec. Use that name in the report.

Nothing in the source labels it. Two tells, either one being enough:

- **The photo's bounds extend past the bounds of the block it reads as part of.** Compare the
  image node's absolute box against the band's box, never the screenshot.
- **The photo is clipped by a sibling drawn over it rather than by a mask.** A rectangle of
  background color sits above it in z-order, and the layer panel shows no mask and no crop.

When you find one:

- **The verdict is A**, and the row carries the standard wording verbatim: concession column
  `image bleed rebuilt as a two column row`, verdict column
  `A (concession: image bleed rebuilt as a two column row)`.
- **Do not propose an alternative and do not re-argue it per module.** The substitute keeps the
  text LIVE (selectable, accessible, dark-mode capable), and two columns stack on mobile with
  the image above the text.
- **The notes name the loss precisely: the overlap, and nothing else.** Add the mobile stacking
  note so nobody reads the stack as a second concession.
- **Build constraints carry "render the node, not the fill" for that image**: the substitute
  needs a rendered crop of the source region, and the raw fill is the whole uncropped photograph.

**A flag that constrains HOW a module gets built belongs on that module's row.** The converter
works from the Module inventory row by row and normally never opens Flags. So any finding that
changes the technique for a specific module is named in the row's `build constraints` column
and spelled out in the row's notes, and only then also in Flags when a human has to decide.

Build constraints that belong on the row: images that carry a crop transform or are clipped by
overlapping siblings ("render the node, not the fill"), an image that is inset rather than full
bleed and the percentage it is inset by, copy that has to stay outside an image for
accessibility, a font this module in particular leans on, a pinned width this module cannot
keep, spacing that has to come from one side only, and **a two-column row that reads as a visual
lockup** (a logo beside a headline, an icon beside a line of copy, columns sharing a single
continuous background bar or card, header and footer strips): the row says "`mj-group`; keep
side by side on mobile". Two roughly equal content columns (image beside copy, two product
cards) are not lockups and get no constraint. Write each constraint as one short imperative
clause a builder can act on alone. A library-wide constraint belongs in Brand foundations or
Flags instead of on twenty rows.

Signals that push a module from A toward B or C: vector logos and illustrations (email wants
images), buttons built as nested app-style instances with state layers, stacked image fills,
gradients and blend modes on text, and effects email clients do not render. Signals of A:
clean vertical auto-layout, flat solid fills, one image per region, system-mappable text.

Do not over-classify toward images. **mj-hero** renders live text over a full background image,
so "headline on a photo" is verdict A when the text sits on one background image rather than
woven through layered art; and sections support background images behind live columns. Reserve
B for compositions where text and imagery genuinely interleave (text wrapping around cutouts,
badges over product shots, hand-placed collage).

Finally, **roll the verdicts up per design**: for each design, the ordered list of module names
it is made of and the worst verdict present in it. The Per-design roll-up is a view of the Module
inventory, not a second classification: it introduces no verdict that is not already on a module
row, and Phase 2 does not work from it.

## Step 6: Extract the brand foundations

From the survey, draft what the Email Love design system will carry. **Where each number comes
from depends on the Step 3 tier**, so say on every row which it was: measured from the source, or
taken from the email standards. AUTHORITATIVE: the source's numbers. PARTIAL: the source's where
demonstrably consistent, the standards' elsewhere. REFERENCE ONLY: only the brand comes from the
file (palette, typefaces, logo); every measurement is Step 3's email standards, with no factor.

- **Type ramp, CENSUSED rather than sampled.** Do not derive the ramp from the text you met in
  Step 5's content modules: that misses the nav-link style, the caption, the quote, the eyebrow.
  Enumerate every distinct `(family, size, weight, line-height)` tuple in the source: the styles
  page plus any local overrides, or, on a file without text styles, a walk over every text node
  across every design surveyed in Step 2. Cluster tuples within a point or two of each other;
  each cluster is one ramp row.
  **Cluster within a family, never across families.** Two typefaces at the same size are two
  ramp rows, because a text style carries a single family. Emit both rows and name them so the
  difference is visible (`Subhead` and `Subhead Serif`), then decide at foundations whether the
  second family is load bearing or a consolidation candidate. A row naming two families is an
  unresolved decision, not a ramp row.
  Then map each text style or ramp cluster to an email-safe equivalent, using their own fallback
  choices when a fallbacks page exists. Flag fonts that need web-font hosting or substitution.
  When the Step 4 scale factor is not 1, use the four-column table Step 4 specifies (style,
  authored size, factor, email size), with the factor restated on every row, and run Step 4's
  ratio acceptance test on the finished table. **On a reference-only source there is no factor
  and no such table:** state the standard ramp (body 16, with 12, 14, 20, and 24 to 30 around
  it), map their typefaces onto it, and label it as the email standard rather than as a
  measurement. The census still runs there, for the typefaces and weights; the sizes are
  discarded.
  **Where the smallest cluster is below 12px, say so and recommend a floor** at 12 (or the
  customer's confirmed floor): some Android and Outlook builds garble smaller sizes.
- **Mobile type ramp, DERIVED, and it is a COMPRESSION, not a scaling.** Required output.
  Email clients do not scale type: a declared size renders identically on a 375pt phone and a
  640px desktop while the line box nearly halves.
  **The remedy is a SECOND ramp via Email Love's Mobile Styles, never a smaller desktop ramp.**
  **Do NOT derive it with one factor.** A single factor preserves the desktop headline-to-body
  ratio, and that ratio is what reads wrong on a phone. Headlines compress HARDER than body
  copy. Derive with TWO ANCHORS and interpolate linearly between them:

  ```
  body anchor:     desktop body    -> 16-18 mobile (18 on a large-ramp brand)
  headline anchor: desktop largest workhorse headline -> 26-30 mobile
  mobile(size) = A * size + B   through the two anchors, whole-pixel rounded
  floor at 14
  ```

  Worked: anchors 27 to 18 and 50 to 28 give
  `64->34, 50->28, 34->21, 27->18, 18->14`, moving headline:body from 1.85 on desktop to 1.56
  on mobile. There is deliberately NO ratio acceptance test against the desktop ramp here. State
  both anchors and the floor as designer decisions.
  **Line heights: no mobile values needed at all IF the desktop ramp uses percentage line
  heights.** Flag any pixel line heights in the source for conversion (Phase 2 step 3 of the
  converter has the rule).
  **Where the source HAS mobile variants, census them instead of deriving**; the table reads
  `measured` in place of the anchors.
- **Palette, CENSUSED rather than sampled, and CLUSTERED BY ROLE.** Enumerate every distinct fill
  hex used in the file, cluster near-duplicates within a small delta (2-3 units per channel, so
  `#3C023C` and `#3C004A` do NOT collapse but `#009EE2` and `#009FE1` do), and report each
  cluster with its source hex, the count of fills that use it, and the module or modules it
  appears on. Cluster by ROLE as well as by VALUE: sample text-node fills (`fills` on TEXT
  layers) as well as background fills (`fills` on FRAME/RECTANGLE layers), and treat the same
  hex in two roles as two rows. `#222222` used on three modules as a section band and
  `#222222` used on captions and body copy are TWO theme tokens, because a designer who darkens
  the band should not also darken the caption. A palette built from background fills alone
  misses type, such as a nav link `#888888` used only on text. Sample text at SEGMENT level:
  `getStyledTextSegments(['fills'])`, never `node.fills` alone, because a mixed-run node
  reports `figma.mixed` or its first run and hides every other colour in it (a secondary grey
  like `#727272` inside body copy).
  On a file with named paint styles this is the styles page plus local overrides plus the
  text-node walk; without styles it is a walk over every fillable node AND every text node. Then
  propose the six Email Love theme colors (backgroundColor, contentColor, textColor, linkColor,
  buttonTextColor, buttonContentColor) from the census clusters, marked as a proposal for the
  designer to confirm, and **name every proposed theme value that does NOT match a source
  cluster exactly, with the delta**: quietly lightening `#C4014B` to `#D03E75` is a brand
  decision made without the designer. List low-frequency colors the theme roles do not need (a
  decorative green on one badge, a bright blue on one hero) as "additional source colors not
  carried into the theme roles". On a REFERENCE ONLY source the census still runs and the theme
  roles map onto its clusters as normal; no theme value is invented from outside the file.
- **Spacing system, CENSUSED rather than sampled.** Enumerate every distinct spacing value in
  the source, clustered by role: **section side padding** (the inset from body edge to content),
  **vertical rhythm** (top and bottom padding on sections and between sections), **column
  gutter** (the gap between side-by-side columns), **card or inset padding** (the inset inside a
  bordered or filled block from its own edge to its content), and the **mobile equivalents** of
  each where a mobile variant exists. Read them from every module you saw in Step 5, not from
  padding or spacer components alone. State each value at email scale (divided by the Step 4
  factor) with the count of modules that used it, one row per role. Then **propose one system,
  per role, with a designer-decision gate**, the same shape as the Scale factor block: the value
  or short ladder the converted library will use, the source values it consolidates, and the
  module or modules that disagreed the most. Prefer multiples of 8 (8, 16, 24, 32, 40, 48)
  unless the source's clustered centres are strongly on a different grid. Flag any mobile value
  greater than 160px (half a 320 viewport) as a defect whatever the desktop decision. **Recorded
  reason exceptions are allowed but named up front:** a full-bleed image band with zero side
  padding, a wide-quote treatment where the block deliberately outsets, and so on. The system
  replaces the source's ad-hoc numbers rather than averaging them. On a REFERENCE ONLY source,
  do not census: the multiples-of-8 scale from Step 3 is the system, labelled as the email
  standard rather than as a measurement, with no source values recorded.
- **Buttons: measure the button component itself, never infer it from the palette census.**
  Open each button style in the source and record its own background hex, label hex, corner
  radius, inner padding, and label type style. A button's colour is often not the dominant band
  colour, and a census clustered by hex can give the right value to the wrong role (a button of
  `#2F2F2F` with a `#FFFFFF` label read as badge plates). Report each button style as a row of
  measured values; a theme proposal that differs from the measurement is a deviation line under
  the Palette section's delta rule.
- **Target email width:** the width the converted system gets built at, which is 600 or 640 and
  nothing else. It is a hard constraint from the email clients, so do not divide the source
  width by the factor to get it (on the Step 4 example that returns 496). Take 640 only where
  their ESP or brand asks for it, 600 otherwise. Label it as the target, and list anything in
  the file that contradicts it.
- **Content margin, extracted as a PERCENTAGE of source width, then converted, and the content
  width it implies.** Measure where text actually starts on several designs: the left inset of
  the headline, the body copy, and the button label. Divide the inset by the source width to get
  a percentage, multiply by the TARGET email width to get the email-scale margin, and state the
  content width it implies (target width minus twice the margin). Worked: text starting between
  109 and 118px in on a 1092 wide design is about 10.5 percent, which on a 600px target is a
  63px margin and a 474px content width. Report the percentage, the converted margin, the
  implied content width, and which designs you measured.
  - **Measure the leaf content, never the container padding.** Take the resolved left edge of the
    actual text and image nodes relative to the module root. Section-level side padding can be
    `0` on full-bleed sections while the real inset lives one or two levels down on the columns.
  - **Report the distribution, not just the average**, and per category. A source can scatter
    from 10 to 60 across the library and still use exactly 40 on every footer. Where a category
    is internally consistent, that is a number to match rather than standardise away; say which
    categories those are so Phase 2 does not flatten them.
  - **A consistent source margin is evidence worth carrying, and say so in those terms.** The
    customer's own system has ONE margin, so the converted library should have one too. It is
    the same measurement the Step 3 margin-consistency signal asked for, so reuse those insets.
  - **An inconsistent source margin is a FLAG.** List the values you found, say the source has no
    single margin to inherit, and say that foundations will therefore pick one rather than derive
    it. Do not average them into a number that looks derived.
  - **Convert through the target width, not through the type factor**, state which factor you
    converted through, and note where the two disagree (the width-versus-type check in Step 4).
  - **On a REFERENCE ONLY source, measure nothing here:** the content width is Step 3's standard
    (560 inside a 600 body, one content width for every module), labelled as the standard rather
    than as a measurement.
  This is a STARTING value for the converter's foundations phase. Phase 2 fixes ONE content
  width for the library and may overrule this with a stated reason (render spec 0.3.1).

## Step 7: Write the migration report

Produce one markdown report, in this exact structure. **Source fidelity, Scale factor, Spacing
system, Palette, Mobile styles and Module inventory are required sections**: they are what
Phase 2 consumes, and a report missing any one of them cannot be converted from.

# Migration audit: [Design system name]
## Summary
[Three sentences: what they have, how much converts cleanly, the one or two biggest items
needing design judgment. Name the source fidelity tier here, since it reframes everything after
it. If the source is authoritative or partial and not at email scale, say that here too; it is the
finding that changes the most work.]
## Source fidelity
[REQUIRED. Open with the evidence-authority order this audit used, so conversion inherits it
instead of re-deriving it: **Structural authority:** <the source node tree, or supplied/ESP HTML
where one exists - HTML is authoritative for the structure it contains>. **Visual authority:**
<the approved comps or source renders>. A screenshot supplied to show a defect is symptom
evidence, not the intended design. Then state the tier, in these words: AUTHORITATIVE, PARTIAL,
or REFERENCE ONLY. Then the signals you classified from, each as present or absent: standard
email width, local text styles, local paint styles, variables, components, auto layout, mobile
variants, and margin consistency with the left content insets you actually measured. Then, in a
sentence or two, whether source geometry gets preserved, standardised, or replaced.
- On AUTHORITATIVE: source widths, margins, type sizes, and spacing are carried across as
  measured, and any deviation from a source number is called out with its reason.
- On PARTIAL: which parts of the file you are preserving because they are demonstrably consistent,
  and which you are standardising because they are not.
- On REFERENCE ONLY: that scale detection was SKIPPED because it does not apply, that the built
  geometry is Email Love's rather than the source's, and the email standards used (a 600 body with
  one 560 content width for every module, body 16, spacing in multiples of 8). Add the sentence
  that a converted module not matching the source's margins is correct and should not later be
  "fixed" back toward the source.
Close with the honest framing: this is a judgement, not a measurement, it is a recommendation their
designer can overrule, and when the signals were mixed say so here and carry the call into Flags.]
## Inventory
[Pages, style counts, component counts, design count (with desktop/mobile pairs merged),
distinct module count, fonts in play.]
## Scale factor
[REQUIRED as a section; what goes in it depends on Source fidelity.
On AUTHORITATIVE or PARTIAL: both derivations with their arithmetic, the gap between them in
percent, the recommended factor, the reasoning for choosing it, and "designer decision" in as many
words. State the target email width the factor is measured against. One factor for the library;
note any design that contradicts it. When the two derivations agree, say so and give the single
number. On an authoritative source expect 1.0 and say so.
Also state the WIDTH-VERSUS-TYPE check (Step 4): source width divided by target email width,
compared against the recommended type factor, the gap between them, and, when they differ, which
factor governs which quantities, in words. Say plainly that this is a tension the conversion
declares rather than resolves, so nobody later reads two factors as an error.
On REFERENCE ONLY: the words `Not applicable, source is reference only`, then the email standards
the build uses instead, and nothing that reads as a factor. Never omit the section and never fill
it with a number derived "for information": whoever converts applies whatever number is here.]
## Spacing system
[REQUIRED as a section; what goes in it depends on Source fidelity, same shape as Scale factor.
On AUTHORITATIVE or PARTIAL: the census from Step 6, one row per role (section side padding,
vertical rhythm, gutter, card or inset padding, mobile equivalents): the distinct source values
at email scale with the count of modules that used each, the proposed system value or short
ladder, and the outlier module or two the designer should inspect. Close with the words
"designer decision": the census is measurement, the system is a recommendation.
List every mobile value greater than 160px as a defect, since it will not fit inside a 320
viewport. Named exceptions (a full-bleed image band with zero side padding, a wide-quote outset,
and so on) are recorded here as system values with a note, not as ad-hoc overrides.
On REFERENCE ONLY: the words `Not applicable, source is reference only`, then the multiples-of-8
scale the build uses instead (8, 16, 24, 32, 40, 48) with the one section side padding chosen off
it. Never omit the section and never populate it with source measurements on this tier.]
## Palette
[REQUIRED as a section; same shape as Spacing system. The census from Step 6, one row per
color cluster: source hex, count of fills that used it, module or modules it appears on, with
near-duplicates collapsed and exact source hexes preserved. Then the proposed six Email Love
theme colors, each named with the source cluster it maps from. **Every deviation
listed as a line: `proposed pink #D03E75 vs source #C4014B, delta 60/60/42`**, so a designer
approving the theme is approving the drift too. Additional source colors not carried into theme
roles are listed at the bottom.
**Then the dark-mode proposal, because the six theme keys are DARK MODE values, not the
light palette repeated.** Filling them with the light palette ships light-on-light in dark
mode. Propose a dark value per role, starting
from the exporter's house defaults (`#000000` page, `#1F1F1F` content, `#FFFFFF` text and
links, `#FFFFFF` button with `#000000` label) and adjusting only where the brand has a real
dark treatment, with the WCAG contrast ratio shown per pairing.
**contentColor is a GLOBAL knob; never promote a single surface's brand color into it.**
In dark mode the exporter paints the one contentColor on each module WRAPPER and forces
section and column fills to transparent (module fills are ERASED, not recolored), so every
card, strip, and band flattens into that single surface. Keep contentColor at the neutral house
default and record a single-surface brand treatment (a footer band that keeps its color in both
modes, say) as a PER-NODE override recommendation naming the module; the conversion writes it
once on that module's main component. Promote a brand color to the global contentColor only
when the brand's own dark treatment demonstrably covers most content surfaces. State two
consequences in the proposal: cards do not read as cards in dark mode whatever the value (a
plugin limitation), and image ink must clear contrast against the flattened surface, because
images are not erased.
Close with "designer decision": the census is measurement, the theme mapping is a
recommendation. On REFERENCE ONLY: the census runs, the theme roles map onto census clusters as
normal, no theme value invented from outside the file, and no deviation line is expected. Never
omit the section.]
## Mobile styles
[REQUIRED as a section. Phase 2 builds the mobile ramp from it and Phase 3 writes it per module.
Open with the TWO anchors (body and headline, desktop -> mobile) and the interpolation they
imply. Then the mobile type ramp as a table, one row per style: style, desktop size, mobile size,
with floored rows (below 14) marked as floored. State that line heights carry no mobile override
because the desktop styles use percentages, or list the exceptions.
Then the mobile spacing overrides: the side padding text-bearing sections drop to on mobile (20
unless the customer says otherwise); the 28px mobile bottom padding on every non-last column of
every section that stacks (their desktop gutter vanishes on stack); any section whose desktop
padding exceeds 160px; any `mj-group` needing the full viewport for the Step 5 group arithmetic.
Then hide-on-mobile items, by module and row, with reasons.
Close with "designer decision". Where the source has mobile variants, report measured values and
say the derivation was skipped.]
## Module inventory
[REQUIRED, deduplicated, and this is the section Phase 2 works from. One row per DISTINCT
module: module name | category | appears in (design names) | source ref | verdict A/B/C/D |
concession | build constraints | content census | effort S/M/L | notes. The name is the name the
converted component will carry. **Content census is REQUIRED on every row** and is two integers,
`T/I`: the number of TEXT nodes in the source module, and the number of image-bearing nodes (any
node whose `fills[0].type` is `IMAGE`, which counts background photos on frames as well as placed
rectangles). It costs one `findAll` per module, and lets Phase 3
prove it built the module the customer has.
**Source ref is REQUIRED on every row** (Step 5): a design name plus a node name or id, or,
where there is no node to name, a position within that design
("top 0 to 480", "between the divider and the footer rule"). Every A row states either `none` or
a named concession in the concession column, with what is lost and the proposed substitute in the
notes; a bleed module carries `image bleed rebuilt as a two column row` verbatim. **Build
constraints is REQUIRED on every row
and states either `none` or the short imperative constraints from Step 5** (for example "render
nodes, not raw fills: images clipped by z-order" or "image is inset 91 percent, not full bleed").
**Group the rows by category, in the top-of-email-to-bottom order Step 5 specifies, and order
the rows within a category by reuse, highest first.**]
## Per-design roll-up
[One row per design: design name | width(s) | the module names it is made of, in order | worst
verdict present. A roll-up of the Module inventory, not a second classification: no verdict
appears here that is not already on a module row above.]
## Brand foundations
[Type ramp mapping table (style, authored size, factor, email size, one row per style with the
same factor on every row), with rows from the Step 6 census of every distinct
`(family, size, weight, line-height)` tuple. Button styles, target email width. One-line
pointers to the Spacing system and Palette sections above. State that the ratio acceptance test
passed, with the two ratios you compared. Also REQUIRED here: the source's **content
margin as a percentage of source width**, the email-scale margin it converts to through the target
width, the **content width** that implies, the designs you measured, which factor you converted
the percentage through, and whether the source margin was CONSISTENT (the converted library
keeps one margin) or INCONSISTENT (a flag, listed with the values found; foundations picks one).
On a REFERENCE ONLY source there is no factor column, no authored sizes, and no ratio
test: give the standard ramp and the standard 600 body with its one 560 content width for every
module, labelled as email standards rather than measurements, and take only the palette,
typefaces, and logo from the file.]
## Flags
[Everything a human should look at: fonts unavailable for email, naming typos, empty pages,
inconsistent widths, accessibility risks from image-heavy modules, module boundaries you
inferred rather than read. Plus three that are decisions: every named concession from the Module
inventory, for the designer to accept or reject; the scale-factor recommendation when the two
derivations disagreed; and the source fidelity tier whenever the call was a judgement rather
than a reading (any mixed-signal call and every REFERENCE ONLY one), with the signals for and
against, the call you made, and the question "is this file a specification or a reference". On a
PARTIAL source also give one line per standardisation.
**Write a concession line as what it actually
is.** A bleed concession is a known remedy the designer is confirming: state the loss (the
overlap), the substitute (rebuilt as a two column row, image beside text, stacking
image-above-text on mobile), and that this is Email Love's standard for the case, so the answer
is yes or a deliberate exception. A concession whose substitute you proposed yourself is
genuinely open: ask it as a question and say what you would do absent an answer. Anything here
that constrains how a specific module gets built must ALSO appear in that module's build
constraints column (Step 5).]
## Effort estimate
[Per-verdict counts over MODULES, not designs, and an S/M/L per module (the Module inventory
already carries the per-module value; total it here). A modules are mechanical; C modules need a
design pass; D modules need product decisions; a concession costs decision time, and the bleed
concession also costs a little build time.
**Bleed modules count as A, so expect the A count to run higher and the C count lower than a first
look at the library suggests**, and say so in one line. They stay mechanical, but the swap adds a
restructure, so an S can become an M. State the total in designer-days as a range, and say
plainly that estimates firm up after the first converted batch.]
## Recommended next step
[The batch plan, naming modules by their Module inventory row names: foundations first, then
Batch 1 of about five of the highest-reuse modules, then the later batches, with a design review
between batches. Then point at Step 8's hand-off.]

Numbers in the report come from your actual reads, never estimates presented as counts. Where
you sampled instead of walking everything, say so.

## Step 8: Hand off to conversion

Deliver the report as a file or artifact the user can share internally. Then name what happens
next: the report is the input to the conversion.

- The **eds-converter** skill runs Phase 2 from this report: foundations once, then modules in
  batches with a designer review between batches. It builds in a NEW target file and keeps this
  source file read-only. It reads, by section name: **Source fidelity** (the tier, and the
  structural and visual authority every batch inherits), the **Module inventory** (one module
  per row, and its category ORDER becomes the page order), the **Scale factor**, the **Mobile
  styles**, the **Palette** (with the dark-mode proposal for the six dark theme keys), the
  **Brand foundations** (including the content margin percentage that gives the one
  library-wide content width), and the **Flags**.

Two things need a human "yes" before the conversion starts, three when the fidelity call was a
judgement between tiers, and all of them are in Flags: **the source fidelity tier whenever Flags
carries it**, the scale factor, and each named concession. **The tier is the cheapest of the
three to ask about and the most expensive to get wrong**: ask it as one question, "is this file
a specification or a reference", and note that a reference-only tier means the built geometry is
Email Love's, not the source's. **For a bleed concession that yes is a confirmation of a known
remedy, not a design question**; only a concession whose substitute you proposed yourself needs
the designer to deliberate. A missing component library file blocks conversion outright; say so
rather than letting a batch start.

Offer to answer questions about any specific module's verdict, and to re-run the audit after
they clean up anything the flags surfaced.

## Source Adapters

Load only the section for the source the customer picked in Step 0. Each adapter defines its
own Discover step (what replaces Step 2's Figma survey), its own Fetch step (how to hand each
item to the design-converter worker in Phase 3), and the audit-step adaptations that apply
because the source is not Figma.

### Source: Local Folder

The customer has emails as `.html` files, `.eml` files, PNG screenshots, or a mix, in a folder
Claude can read. **Requires Claude Code** (local file access). Not usable from Claude.ai.

**Discover.** Ask for the folder path. Walk it once, non-recursive by default (recursive only if
they say so), and list the files. The candidates are the HTML, EML, PNG, and JPEG files; ignore
the rest:

```
find <folder> -maxdepth 1 -type f
```

Group the results by inferred template intent from the filename:

- `welcome.html`, `welcome-v2.html`, `welcome-final.html` → three versions of the same
  welcome email; ask which is current.
- `holiday-2024-01.html` ... `holiday-2024-12.html` → a monthly newsletter series; treat as
  one template with 12 sends.
- Anything ambiguous, ask.

Report the discovery back to the customer:

> Found 14 candidate emails in your folder: 8 HTML, 3 PNG screenshots, 3 .eml exports.
> Grouped into 11 distinct templates (2 welcome, 6 promo, 3 lifecycle). Confirm before I
> convert.

**Do not walk without asking.** A `find` on a Downloads folder returns personal emails and
receipts. Confirm the path holds source-of-truth email templates, not an inbox export or a
downloads dump.

**Fetch.** For each item the customer approves:

- **`.html`:** read the file and render it to PNG at the target email width with headless
  Chrome:
  ```
  google-chrome --headless=new --screenshot --window-size=<width>,4000 --force-device-scale-factor=2 file://<absolute-path>
  ```
  It saves a PNG in the current folder under the same name every time, so run it in a temporary
  folder and rename each render after its template before the next.
  Trim trailing blank space before sending to the converter, or the worker invents spacers.
- **`.eml`:** extract the `text/html` part with the customer's local Python (`email.parser`)
  and render as above. Fall back to the `text/plain` part only if HTML is absent, and tell the
  customer plain-text emails will not produce an interesting design system.
- **PNG or JPEG screenshot:** use directly. Do not upscale. If it is under email width, tell the
  customer the render is limited by the source resolution.

Send the PNG to the design-converter worker exactly as in Path B of the `figma-builder` skill
(its B3 step, or the `eds-converter` skill's Phase 3 step 1), same headers, same
`promptInputs` (with `emailWidth` pinned to the target).

**Audit-step adaptations** for a local folder:

- **Step 2 (Survey the file):** Not applicable. Replaced by Discover: the list of candidate
  templates plus the raw counts.
- **Step 3 (Source fidelity):** Always **REFERENCE ONLY**. HTML/PNG carries no styles,
  variables, or component structure that could specify widths, spacing, or type sizes. Build to
  email standards, no scale factor.
- **Step 4 (Scale factor):** Not applicable, per Step 3.
- **Step 5 (Split into modules, classify):** Runs per-template, each template's modules listed
  independently. **No cross-template deduplication in v1**, so a header used in 5 templates
  becomes 5 near-identical modules, collapsed during design review. Say so in the report.
- **Step 6 (Brand foundations):** Extract from the first 3 templates' worker output (palette
  and typography come back from the converter's OCR; the customer confirms them), never from a
  single template.
- **Step 7 (Effort estimate):** Straight per-template estimate. No dedup means the component
  count is higher than the Figma path's. Say so in the estimate.

**Report shape for a local-folder source.** Slimmer than the Figma report. It carries:

- The source path and the confirmed template count.
- Per-template list: name, format (HTML / EML / PNG), module count, verdict rollup.
- Brand foundations proposal derived from the first 3 templates.
- **The one flag every local-folder audit carries:** cross-template deduplication is deferred
  to design review, so the initial component count is higher than usual.
- Effort estimate as designer-days, with the "higher than usual due to no dedup" caveat.

Not present: verdict-by-verdict rollup across a shared batch, scale-factor block,
source-fidelity classification section (always REFERENCE ONLY, stated once at the top).

### Source: Klaviyo

Requires the official Klaviyo MCP connected to your Claude session (works from Claude.ai, Claude
Code, or any Claude surface with MCP support). Tool names are prefixed with the MCP's namespace
in your environment; the names below are the ones you call.

**Discover.**

1. Call `get_account_details` first, always. Customers commonly have separate staging and
   production accounts on the same email address; confirm the account name and organization
   back to the customer so you do not migrate the staging library.
2. Call `list_email_templates` with the minimal-payload set:
   `fields_template=["id","name","editor_type","created","updated"]` and
   `sort="-updated"` (most-recently-modified first, which correlates with what is in use).
   `page_size` is capped at 10, so paginate with the cursor from `links.next` until it is null.
3. **When the customer has more than about 50 templates, ask them to filter rather than
   pulling everything.** Suggest sort options ("last 30 days," "top 20 by last-updated,"
   "just the campaigns starting with `Welcome`"), and let them pick a batch by name, date
   range, or ID list.

Report the discovery to the customer:

> Klaviyo account: Acme Inc. (org id `abc123`). Found 47 templates, 12 modified in the last
> 30 days. Top 20 by last-updated: Welcome v3, Winback H2, ... Confirm which to migrate.

**Fetch.** For each template the customer approves:

1. Call `get_email_template` with the template ID, requesting the `html` field. (The
   `list_email_templates` response also carries `html` by default, so you can reuse a list
   response kept in memory. Prefer the second call when the selection is small.)
2. **Skip templates with no HTML.** `editor_type=SYSTEM_TEXT_ONLY` (or any type that returns
   only a `text` field) is a plain-text email; log it, tell the customer it will not
   contribute to the design system, and move on.
3. Render the HTML to PNG at the target email width with headless Chrome (same command as the
   Local Folder adapter). Save each render to a per-template file path the audit can
   reference. Trim trailing blank space.
4. Feed the PNG to the design-converter worker on the same Path B route the other adapters use.

**Do NOT default to `render_email_template`.** It substitutes template tags for a provided
context, but it is rate-limited to 3 requests/second burst and 60/minute steady, much stricter
than the other endpoints. Migration wants structure, not populated content: the
design-converter reads pixels whether it sees `{{first_name}}` or `John`. Use it only if the
customer explicitly wants merge tags substituted before conversion, and warn them about the
rate cap on a batch of more than 10 templates.

**The `model` parameter.** Every Klaviyo MCP tool requires a `model` string naming the LLM you
are running as (e.g. `"claude-opus-4-8"`). It is Klaviyo's telemetry, not optional. Pass the
most-specific model identifier you know.

**Audit-step adaptations.** Same as Local Folder, because a Klaviyo template carries no
styles/variables/component metadata: always REFERENCE ONLY, no scale factor, per-template
modules with no cross-template dedup in v1, foundations from the first 3 templates.

Two Klaviyo-specific report additions:

- **Include the Klaviyo template ID and the direct edit URL for every row**
  (`https://www.klaviyo.com/email-editor/{TEMPLATE_ID}/edit`).
- **Note the editor type per template.** Drag-and-drop templates (`editor_type=SYSTEM_DRAGGABLE`)
  convert more cleanly than raw HTML templates. Not a verdict, just context.

**One honest caveat, to name for the customer up front.** v1 pulls Klaviyo **templates** only.
Many customers keep their best current content inside **campaigns** and **flows**. If their
active work lives there, give them the two paths: create standalone templates from their best
campaigns and re-run the audit, or wait for v1.1, which extends to campaign and flow messages.
Do not silently pull only templates and present it as their whole library.

### Source: Marketo

**No official Marketo MCP exists at time of writing**, so this adapter calls the Marketo REST
API directly with the customer's OAuth 2.0 credentials. Requires an environment that can make
outbound HTTP calls (Claude Code and Codex CLI, via `curl` or the standard fetch capability).
Not usable from Claude.ai, which does not permit arbitrary outbound HTTP.

**One-time credential collection.** Before Discover, get four things from the customer:

1. **Munchkin ID.** The account identifier that prefixes their Marketo URL. Format:
   `123-ABC-456`. Found in Marketo Admin → Integration → Web Services → "Munchkin ID".
2. **Client ID** and **Client Secret** for a REST API service. If they do not have one yet:
   - Marketo Admin → Integration → LaunchPoint → New → New Service
   - Service type: **Custom**
   - Assign a role with "Access API - Read-Only" (Access Assets is enough for this workflow)
   - Save, then click **View Details** to reveal the client ID and secret
3. **Workspace name** (optional). Enterprise installs partition assets by workspace. With one
   workspace, skip. With several, ask which one to migrate.

The three required values (Munchkin ID, client ID, client secret) are as sensitive as an API
key. Take them from the customer in the session, only after they confirm they want this
adapter to run; never look them up from environment variables, shell profiles, or files on
their machine. Tell them the values will appear in the conversation transcript, and suggest a
LaunchPoint service created for this migration only and deleted afterward.

**Base URL.** Every call uses the Munchkin ID as a subdomain:
`https://{munchkinId}.mktorest.com`. Substitute their Munchkin ID into every URL below.

**Auth (do this once per session, cache the token).**

```
POST https://{munchkinId}.mktorest.com/identity/oauth/token
  ?grant_type=client_credentials
  &client_id={clientId}
  &client_secret={clientSecret}
```

The response contains `access_token` valid for `expires_in` seconds (typically 3600). Reuse it
all session; re-auth only on a 401 response or when approaching expiration. Pass it on every
asset call as `Authorization: Bearer {access_token}`.

**Discover.**

1. With more than one workspace, list workspaces first
   (`GET /rest/asset/v1/workspaces.json`) and confirm which workspace's assets to walk.

2. List email templates with the minimal parameters:

   ```
   GET https://{munchkinId}.mktorest.com/rest/asset/v1/emailTemplates.json
     ?maxReturn=200
     &offset=0
     &status=approved
   ```

   Paginate by incrementing `offset` by `maxReturn` (200) until the response's `result`
   array is empty. Do not include `status=draft` in v1: drafts are typically one-off
   experiments. There is no native sort parameter for templates, so sort the accumulated list
   by `updatedAt` descending after fetching.

   Response items include `id`, `name`, `workspace`, `folder`, `status`, `createdAt`,
   `updatedAt`.

3. **When the customer has more than about 50 templates, ask them to filter rather than
   pulling everything.** Suggest filtering by folder (most Marketo orgs use folder
   hierarchies), by the last 90 days of `updatedAt`, or by a name pattern (`Welcome*`,
   `Winback*`).

Report the discovery to the customer:

> Marketo account: OpenAI (munchkin `123-ABC-456`), workspace: Marketing. Found 87 approved
> templates, 24 updated in the last 90 days. Top 20 by last-updated: Welcome v4, Onboarding
> Day 1, ... Confirm which to migrate.

**Fetch.** For each template the customer approves:

1. Get the HTML content:

   ```
   GET https://{munchkinId}.mktorest.com/rest/asset/v1/emailTemplate/{id}/content.json
   ```

   The response's `result[0].content` is the raw HTML template. Marketo has no drag-and-drop
   equivalent to Klaviyo's `SYSTEM_DRAGGABLE`; every Marketo template is HTML.

2. **Marketo templates use Marketo's own templating syntax** for variables and editable
   modules: `${var:name}`, `${module.name}`, `<mktEditable>`, `<mktModuleContent>`. These
   render as literal strings in the PNG, which is fine: the design-converter reads pixels. Do
   not attempt to substitute Marketo tags before conversion.

3. Render the HTML to PNG at the target email width with the same headless Chrome command
   as the other adapters. Trim trailing blank space.

4. Feed the PNG to the design-converter worker on the same Path B route.

**Rate limits.** 100 API calls per 20-second window, and 10,000 API calls per day per
instance. The 20-second cap is the one to watch. **Do not parallelize template
fetches.** On error code `606` (rate limit exceeded), back off for the remainder of the
20-second window and retry the same request.

**Audit-step adaptations.** Same as Local Folder and Klaviyo: always REFERENCE ONLY, no scale
factor, per-template modules with no cross-template dedup in v1, foundations from the first 3
templates.

Two Marketo-specific report additions:

- **Include the Marketo template ID and the direct edit URL for every row**
  (`https://app-{munchkinId}.marketo.com/#EMTP{id}A1`).
- **Include folder path and workspace per template.** Nested folders
  (`Marketing / Lifecycle / Welcome`) are a useful signal for grouping modules into the target
  design system's category pages.

**One honest v1 caveat, to name for the customer up front.** Marketo email content lives in
three places:

- **Email Templates** (what this adapter pulls). Reusable design templates.
- **Emails** (`GET /rest/asset/v1/emails.json`). Individual email assets, usually inside
  Programs. Where most customers' actual sent content lives.
- **Content Blocks** (`GET /rest/asset/v1/contentBlocks.json`). Reusable snippets (headers,
  footers, disclaimers) used across many emails.

v1 pulls **Templates only**. If their best current content lives inside individual Emails
(common) or Content Blocks (very common for headers and footers), this migration gets the
foundations right but misses the campaign-level content. v1.1 will extend to both. Do not
silently pull only Templates and present it as their whole library.

### Source: Customer.io

Requires the Customer.io MCP connected to your session (`cio_read_api`, `cio_schema`,
`cio_prime` at minimum).

**First, read the prime doc.** `cio_prime` returns the current authoritative usage
instructions for the whole CLI. **Call it at the top of every session that uses this adapter,
before anything else.** It supersedes anything below that has drifted.

**Product-naming trap:**

- **"Automations" in the Customer.io UI == the `campaigns` API resource.** "Our automations"
  means campaigns; "our campaigns" might mean campaigns (API) or newsletters, so ask which.
  Talking to the customer, use their word, not the API's.
- **"Profiles" in the UI == `customers` API resource.** Not used by this adapter.

**Auth check.** Before Discover, call `cio_auth_status`. If it errors, tell the customer to run
`cio auth login` and paste their `sa_live_` service-account token. Every request is
workspace-scoped via `environment_id` (a Customer.io environment == a workspace); confirm the
customer's environment ID up front.

**What Customer.io contains, and what v1 pulls:**

- **Templates** (`/v1/environments/{env}/templates`): reusable email templates, the direct
  equivalent of Klaviyo/Marketo templates.
- **Newsletters** (`/v1/environments/{env}/newsletters`): one-off email sends. Often where the
  actual sent content lives, so worth pulling by default.
- **Campaigns / Automations** (`/v1/environments/{env}/campaigns`): triggered workflows
  containing messages. **Not pulled in v1**: message bodies live one level below the
  campaign.
- **Transactional messages** (`/v1/environments/{env}/transactional_messages`): templates
  for API-triggered sends. **Not pulled in v1.**
- **Design Studio emails** (`/v1/environments/{env}/design_studio/emails`): the newer
  email builder with components + emails. **Not pulled in v1.** If the customer mentions
  Design Studio, tell them v1 will miss that surface.
- **Layouts** (`/v1/environments/{env}/layouts`): reusable email skeletons that wrap
  content. **Not pulled in v1.**
- **Snippets** (`/v1/environments/{env}/snippets`): reusable content blocks. **Not
  pulled in v1.**

**v1 pulls Templates and Newsletters only.**

**Discover.**

1. Ask the customer which of {templates, newsletters, or both} to walk; that decides which
   listings to run.

2. For each chosen resource, fetch the current list-endpoint schema (`cio_schema` with
   `templates.list` or `newsletters.list`) rather than assuming the response shape: the API
   changes often.

3. List with `cio_read_api`. Auto-paginate with `--page-all` beyond the first page, and use
   `--jq` to keep the discovery payload small:

   ```
   cio api /v1/environments/{env}/templates \
     --page-all \
     --jq '.templates[] | {id, name, updated_at, type}'
   ```

   (Same shape for newsletters; the property name inside the JQ may differ, hence step 2.)

4. Sort locally by `updated_at` descending. Ask the customer to filter when the combined list
   is >~50, same as Klaviyo and Marketo.

Report the discovery to the customer:

> Customer.io environment `123456` authenticated. Found 34 templates and 18 newsletters.
> Top 20 by last-updated: Welcome Template, Onboarding Day 1 Newsletter, ... Confirm which
> to migrate.

**Fetch.** For each item the customer approves:

1. Fetch the resource via `cio_read_api` with its get-endpoint path:

   ```
   cio api /v1/environments/{env}/templates/{template_id}
   cio api /v1/environments/{env}/newsletters/{newsletter_id}
   ```

   The HTML body field name differs by resource type; use `cio_schema` on the corresponding
   `.get` endpoint if unclear. Common field names: `body`, `html`, `content`.

2. Render the HTML to PNG at the target email width with the same headless Chrome command
   as the other adapters. Trim trailing blank space.

3. Feed the PNG to the design-converter worker on the same Path B route.

**Customer.io's own agent skills.** The CLI ships two skills that overlap with this adapter:
`cio skills read design-studio` and `cio skills read fly-api`. Do NOT follow either during a
migration audit: they document how to CREATE content in Customer.io, and this adapter READS it.

**Audit-step adaptations.** Same as the other ESP adapters, per item.

Two Customer.io-specific report additions:

- **Include the Customer.io asset ID, resource type, and direct edit URL** for every row
  (the URL pattern differs by resource).
- **Include the "created via UI as template vs newsletter" distinction per row.**

**One honest v1 caveat, to name for the customer up front.** v1 does NOT pull Automations
(`campaigns`) and their messages (most triggered/lifecycle content), Transactional messages
(receipts, verification emails, password resets), Design Studio emails, Layouts, or Snippets.
If the customer's active content mostly lives in one of those, tell them up front rather than
silently returning a partial library. v1.1 will extend to campaign messages, transactional,
and Design Studio.

### Source: Google Drive

The emails are files in a Google Drive folder (HTML, EML, PNG, or JPEG). Requires
the Google Drive MCP connected to your session. Works from any Claude or Codex surface with MCP
support (no local file access needed).

**Which MCP.** The reference implementation is the [official Google Drive MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/gdrive)
from the modelcontextprotocol servers repo. Third-party implementations vary in tool names, so
introspect the connected MCP's tool list at session start.

**Discover.**

1. Ask for the Drive folder URL or ID. Format:
   `https://drive.google.com/drive/folders/{folder_id}`. Extract the folder ID from the URL.
2. Confirm the MCP is authenticated for an account with access to that folder: a folder shared
   with one person may not be visible to the account that authorized the MCP.
3. Call the MCP's list-files-in-folder tool (typically `gdrive_list_files_in_folder`, or a
   search query with the folder ID as parent). Filter to these MIME types: `text/html`,
   `message/rfc822` (EML), `image/png`, `image/jpeg`.

Report the discovery to the customer:

> Google Drive folder: "Legacy email templates" (id `1AbC...`). Found 24 files: 15 HTML, 6
> PNG screenshots, 3 EML exports. Confirm which to migrate.

Same 50-file threshold as the ESP adapters: above about 50 candidate files, ask the customer to
narrow (specific filenames, a date-modified range, or a subfolder).

**Fetch.** For each file the customer approves:

1. Call the MCP's read-file tool with the file ID. HTML files come back as HTML. For EML,
   extract the `text/html` part (see the Local Folder adapter's EML handling). PNG/JPG come
   back base64-encoded: decode and save to a temporary file.
2. HTML files: render to PNG via headless Chrome (same command as the Local Folder adapter).
3. EML files: extract the HTML part, then render to PNG.
4. PNG/JPG files: use directly.
5. Feed the PNG to the design-converter worker on the same Path B route the other adapters use.

**Audit-step adaptations.** Same as Local Folder, per file.

**Google Drive specific report addition:** include the file's Google Drive URL per row
(`https://drive.google.com/file/d/{file_id}/view`).

**One caveat worth naming.** The MCP typically requests either
`drive.readonly` (all files the user can access) or `drive.file` (only files the app created or
the user opened with it through a Google file picker). With `drive.file` it will not see
arbitrary folders; the customer must re-authorize with `drive.readonly`, or pick each file
through a picker. If the MCP returns empty for a folder the customer knows contains files,
check the scope first.

### Source: SharePoint

The emails are files in a SharePoint site folder (HTML, EML, PNG, or JPEG). Requires
a Microsoft Graph MCP connected to your session with permission to read the customer's
SharePoint content.

**Which MCP.** Microsoft's [official Graph MCP](https://github.com/microsoftgraph/msgraph-mcp)
is the canonical option. Third-party implementations vary in tool names, so introspect the
connected MCP's tool list at session start.

**Enterprise IT often blocks third-party OAuth into SharePoint.** Confirm the customer's IT
allows the Graph MCP's app registration before assuming setup will work. If not, they need
admin consent, which can take a week or two in a large org. Tell the customer up front.

**Discover.**

1. Ask for the SharePoint folder path. Format varies but typically:
   `https://{tenant}.sharepoint.com/sites/{site}/Shared%20Documents/{folder}`.
2. Confirm the MCP is authenticated with permission to read that site's content. Some setups
   scope OAuth per-site, not tenant-wide, so a token for one site may not work for another.
3. Call the MCP's list-files tool for that folder. Filter to the same file types as the
   Local Folder and Drive adapters: HTML, EML, PNG, JPG.

Report the discovery the same way (folder path, file count, format breakdown).

Same 50-file threshold. If the folder is a general document library rather than a
templates folder, ask the customer to narrow to the templates subfolder before pulling.

**Fetch.** Same as Google Drive: MCP tool returns file content, decode or extract HTML as
needed, render to PNG via headless Chrome, feed to the design-converter worker.

**Audit-step adaptations.** Same as Local Folder.

**SharePoint specific report addition:** include the SharePoint file URL per row, verbatim.
These URLs often include tenant-specific tokens; do not shorten them.

### Source: Brevo

The customer's emails live in Brevo (formerly Sendinblue). Requires the [official Brevo
MCP](https://developers.brevo.com/docs/mcp-protocol) connected to your session. Auth is API
key (Bearer token).

**Security note that matters up front.** A Brevo API key grants FULL account access: sending,
contact writes, template edits, everything. It is not a scoped read-only key. The customer
enters it into the Brevo MCP they connect themselves, never into this conversation, and this
skill never reads it from environment variables or files on their machine. Suggest they create
a dedicated key for the migration and delete it afterward.

**Discover.**

1. Introspect the connected MCP's tool list at session start; the Brevo MCP has ~27 modules
   and evolves.
2. Call the templates-list tool. Filter to email templates (Brevo also handles SMS and
   WhatsApp; ignore both).
3. Sort locally by last-modified. Report the count back to the customer.

Same >50-template filter threshold as the other ESP adapters.

**Fetch.** For each approved template, call the get-template tool. The raw HTML is under a
field the Brevo API commonly names `htmlContent` (verify against your MCP's tool schema).
Render HTML to PNG via headless Chrome at the target email width. Feed to the design-converter
worker.

Brevo templates use Brevo's own personalization syntax (`{{ contact.FIRSTNAME }}`). Leave
it in the render; the design-converter reads pixels.

**Audit-step adaptations.** Same as the other ESP adapters.

**One honest caveat.** v1 pulls Brevo email templates only. If the customer's production
content mostly lives in campaigns or automations, tell them so up front.

### Source: Kit

The customer's emails live in Kit (formerly ConvertKit). Requires the [official Kit
MCP](https://developers.kit.com/mcp/kit-mcp) connected to your session. Auth is OAuth.

**A framing note that matters.** Kit is not a formal-template ESP. It primarily has:

- **Broadcasts**: one-off email sends.
- **Sequences**: automated multi-email sequences (each step is an email).
- **Templates**: reusable design templates that broadcasts and sequences can start from.

All three carry HTML worth pulling. Ask the customer which of the three (or which
combination) to migrate at the top of Discover.

**Discover.**

1. Introspect the connected MCP's tool list (Kit's MCP has 65+ tools; the exact
   template/broadcast/sequence tool names vary).
2. Call whichever list tool matches the customer's chosen pool: list-broadcasts,
   list-sequences, or list-templates.
3. Sort locally by last-modified. Report the count.

Same >50 threshold and filter prompt.

**Fetch.** For each approved item, call the corresponding get-item tool. The response
includes the HTML body (field name varies by item type: check your MCP's tool schema). Render
to PNG, feed to the design-converter.

**Audit-step adaptations.** Same as other ESP adapters.

**Kit specific report addition.** Include the pool type per row (broadcast / sequence
step / template).

### Source: ActiveCampaign

Requires the [official ActiveCampaign MCP](https://developers.activecampaign.com/page/mcp)
connected to your session. Auth is OAuth. The MCP has 46 write-capable tools; use only the
read-side for migration.

**Discover.**

1. Introspect the connected MCP's tool list at session start.
2. ActiveCampaign has campaigns (one-off sends), automations (workflows containing emails),
   and templates (reusable designs). Ask the customer which pool to walk. Campaigns and
   templates are the most common source of design system material; automation emails are
   usually variations of the same designs.
3. Call the list tool for the chosen pool. Sort locally by last-modified. Report count.

Same >50 threshold and filter prompt.

**Fetch.** For each approved item, call the get-item tool. HTML body is under a `content` or
`html` field depending on item type. Render to PNG, feed to the design-converter.

**Audit-step adaptations.** Same as other ESP adapters.

**One caveat.** ActiveCampaign templates can be drag-and-drop or raw HTML. Drag-and-drop
converts more cleanly, same trade-off as Klaviyo's `SYSTEM_DRAGGABLE` vs raw HTML templates.
Include the template type per row in the report if the MCP surfaces it.

### Source: Iterable

Requires the [official Iterable
MCP](https://support.iterable.com/hc/en-us/articles/42936800222612-Overview-of-Iterable-s-MCP-Server)
connected to your session. **Currently beta.** Read-only by default (which is exactly what
migration needs).

**One deployment note.** Iterable's MCP is a **self-hosted local deployment** installed
via npm, not a hosted MCP the customer authenticates into. If the customer has not set it
up, point them at the docs first. Setup takes a few minutes and requires their Iterable
API key with template-read permissions.

**Discover.**

1. Introspect the connected MCP's tool list at session start (Iterable's MCP has 108 tools
   at beta launch; the exact template-list name varies).
2. Iterable has templates (reusable designs) and campaigns (individual sends, including
   within journeys). Templates are the direct hit; campaigns are where actual production
   content often lives.
3. Ask which pool to walk. Call the list tool. Sort by last-modified. Report count.

Same >50 threshold and filter prompt.

**Fetch.** For each approved item, call the get-item tool. HTML body under a `html` field
(verify against schema). Render to PNG, feed to the design-converter.

**Audit-step adaptations.** Same as other ESP adapters.

**Iterable specific report addition.** Since the MCP is beta, log any unexpected error or
schema surprise in the report per row so the customer can flag it back to Iterable.

### Source: Omnisend

The customer's emails live in Omnisend. Requires the [official Omnisend
MCP](https://mcp.omnisend.com/) connected to your session. Auth is OAuth.

**Discover.**

1. Introspect the connected MCP's tool list at session start.
2. Omnisend content lives primarily in campaigns (one-off sends) and automations
   (triggered workflows). Templates are reusable designs used by campaigns. Ask the
   customer which pool to walk.
3. Call the list tool. Sort by last-modified. Report count.

Same >50 threshold and filter prompt.

**Fetch.** For each approved item, call the get-item tool. HTML body under `html` or
`content` (verify against schema). Render to PNG, feed to the design-converter.

**Audit-step adaptations.** Same as other ESP adapters.

**One Omnisend-specific caveat.** Many templates carry product blocks that pull live product
data at send time. They render in the PNG with placeholder or last-cached product data. The
converted module inherits the layout but not the live product logic; the customer rebuilds the
product-block wiring in their target ESP. Say this in the report.

### Source: HubSpot

The customer's emails live in HubSpot's marketing hub. Requires the [official HubSpot
MCP](https://developers.hubspot.com/mcp) connected to your session. HubSpot's MCP is a
**CRM and marketing platform server**; there is no separate email-only surface, so this
adapter uses the marketing-emails endpoints.

**Discover.**

1. Introspect the connected MCP's tool list at session start.
2. HubSpot marketing content lives in **marketing emails** (drafts, published, and
   automated) and **email templates**. Ask the customer which pool to walk; most
   customers want marketing emails since that is where the sent design lives.
3. Call the list tool. Filter to `published` status by default (drafts are usually
   experiments). Sort by last-modified. Report count.

Same >50 threshold and filter prompt.

**Fetch.** For each approved item, call the get-item tool. HTML body under a HubSpot-specific
field (verify against the MCP tool schema; HubSpot APIs typically expose `emailBody` or a
rendered-body field). Render to PNG, feed to the design-converter.

**Audit-step adaptations.** Same as other ESP adapters.

**One HubSpot-specific caveat.** HubSpot marketing emails often embed personalization tokens
(`{{ contact.firstname }}`), smart content blocks (rules-based conditional content), and CTAs
that render from a separate HubSpot CTA library at send time. Personalization tokens are fine
(same as Marketo, Brevo). Smart content and dynamic CTAs render only the default variant in the
PNG. Say in the report that conditional content and CTA-library links won't survive the migration
verbatim; the customer rebuilds that logic in the target ESP.

## Staying current

This is version 1.25.3 of this skill. If you have web access, check once per conversation
(quietly, without narrating it) whether a newer version exists: fetch
https://raw.githubusercontent.com/email-love/claude-skills/main/.claude-plugin/marketplace.json
and compare this skill's own version to the entry named `emaillove-migration-audit` (the legacy
name this skill is versioned under, kept in that file deliberately). If a newer version exists,
mention it once at hand-off with the right update path for the user's surface: claude.ai users
re-upload the .skill file from the newest release, which attaches all four bundles, and Claude
Code plugin users run the marketplace update. If you have no web access, skip this silently.
