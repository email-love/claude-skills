---
name: figma-builder
description: Build export-ready marketing and lifecycle emails inside a Figma file for export through the Email Love plugin, either by instancing the customer's existing Email Love design system or, when they do not have one yet, by generating the structure with Email Love AI Import and transcribing it. Use this skill whenever the user wants to create, assemble, draft, or build an email or email campaign in Figma, mentions Email Love, their email design system, email components, mj-wrapper or mj-section frames, wants emails their team can review in Figma and export to an ESP (Klaviyo, Customer.io, Braze, Iterable, and so on), is starting from scratch with no email design system, or asks to base an email on how another brand does it. Trigger even when the user just says "build me a promo email in Figma", "turn this brief into emails", or shares a campaign brief alongside a Figma file link, without naming Email Love explicitly.
---

# Email Love Figma Builder

Build real, export-ready emails in the user's Figma file. The frames export to production HTML
through the Email Love plugin, so structure matters more than how the canvas looks: a frame can
look pixel perfect and still export broken.

## The one rule: you do not hand-author structure

**Never assemble `mj-section` / `mj-column` / leaf scaffolding from your own mental model of how
an email should be built.** The plugin keeps its real conventions in private plugin data that
you cannot read, so a frame built by eye looks correct and silently drops content on export.

Structure comes from exactly two places:

- **Path A: instance published components from the customer's Email Love design system.** They
  already contain the correct `mj-*` structure. You place, fill, and write copy; you do not open
  them up.
- **Path B: generate the structure with the design-converter worker (the engine behind AI
  Import), then transcribe the returned MJML JSON per the render spec.** For a customer with no
  design system yet.

If neither path can produce a section, stop and ask. Never "no component fits so I will build it
myself". The only frame you create from nothing is the root (see "Root frame"), an empty
container filled by instancing or transcription.

## Before you start

You need the Figma MCP connected to the user's file and the Email Love plugin installed in that
file (latest version). If the Figma MCP exposes a `figma-use` skill or a
`skill://figma/figma-use/SKILL.md` resource, read it before running any plugin-API code.

**Run a non-mutating setup check before promising a build.** Without writing anything, confirm:
the Figma connection includes `use_figma`, `get_metadata`, and `get_screenshot`; the target file
opens; and whether the Email Love MCP tools (`emaillove_convert_design`,
`emaillove_export_figma`, `emaillove_preview_email`) are connected. Tell the user the result in
one short list. If `use_figma` is absent the connection is read-only: say so up front, offer a
read-only plan plus an exact manual handoff instead of a build promise, and skip the campaign
interview until write access exists. If only the Email Love MCP is missing, still build;
conversion and export verification fall back per B3 and the hand-off.

**Then decide the path, by checking, not assuming.**

1. If the Email Love MCP is connected, call `list_brands`, then `list_components` for the
   relevant brand, then `list_templates` (tool names may be prefixed `emaillove_`). A brand new
   account commonly returns a single `Default` brand with zero components and zero templates.
   An empty list is a real answer: Path B.
2. Otherwise look in the Figma file: library pages holding COMPONENT / COMPONENT_SET nodes, and
   existing email frames carrying the plugin's root marker.
3. Components exist, in the plugin or in the file: Path A. Nothing exists: Path B.
   A partial library (nothing for the section you need): Path A for what fits, Path B for the
   gap, and say so.

**Scope escalation is a reroute, not a bigger build.** If the request expands into a whole
library, foundations, variables, tokens, or multiple component categories, stop the builder
workflow and route to `migration-audit` and then `eds-converter`. Do not continue one module
at a time under this skill.

## Which model to run this with

**Path B, and the migration-audit and eds-converter skills, deserve your strongest model.**
**Path A, once a design system is already synced and verified, is a smaller job** that a
faster, cheaper model handles reliably.

## How long a build takes, and telling the user first

Building an email in Figma is minutes, not seconds. **Before the first write to the canvas,
say in one line what you are building and roughly how long to expect.**

Estimate from the node count, not from how complicated the design looks: almost all the time is
round trips to Figma. A sequence multiplies by the number of emails, and Path A is faster than
transcribing. The design-converter worker is not the slow part (a few seconds to about half a
minute per design): never leave a user thinking the AI is what is slow.

Give ranges, never promises. Converting a whole design system is a different job (tens of
minutes per batch of five modules): a separate batched process with design review between
batches, never folded into a build (hello@emaillove.com).

### Report progress while it runs

The granularity is the section, not the email and not the node. Post one line at each of these
points and nowhere else:

1. **Before the first write to the canvas:** the path and why, the estimate, and the section
   plan by name, whose count is the denominator for every later line: "Path A, 9 sections:
   preheader, logo header, hero, three product cards, testimonial, CTA, footer. Roughly 8
   minutes."
2. **After each section lands:** count, percentage, section name.
3. **On Path B, either side of the design-converter call** (B3): one line before and one after.
   Say so too the moment you re-run with `recache=1` or retry an `X-Trivial-Response`, not in
   the hand-off.
4. **At the end:** what was built, what you assumed or had to ask about, and anything skipped.

How each line is written:

- **A count, a percentage and the section name, never prose.** "Section 4 of 9 done, 44
  percent: testimonial, instanced and filled. Sections are averaging about 50 seconds, so the
  remaining 5 are roughly 4 minutes. Next: section 5 of 9, CTA." In a sequence, two counters:
  "Email 2 of 4, section 3 of 7: hero".
- **Say what is happening now, in the user's language.** "Transcribing the footer, 43 nodes",
  not "Calling the plugin API".
- **Section boundaries only.** Never per node, per instance, per property, or per screenshot.
- **Revise the estimate when the pace disagrees with it.** If sections are landing at double
  what you opened with, give the new number at the next section boundary, not at the end,
  without apology.

### Say when you STOP, too

The user infers continuation from the last progress line, so silence reads as still working.

**Never stop silently.** If you stop, for any reason, say so in the SAME message as the last of
the work, not later and not only when asked. Give four things: what you completed (line 2
format), what remains by section name, why you stopped, and the exact thing needed to resume,
phrased so the user can send it straight back. Qualifying reasons: a blocker, a decision only
the user can make, a limit you have hit, or the end of a unit of work (the finished email,
announced by line 4).

**Do not stop between the sections of one email.** In a sequence, between emails is a boundary
and mid-email is not: finish the email you are in and report it with both counters. The two
exceptions, A5 (no component fits) and "The one rule" (neither path can produce the section),
are each a question put to the user at that section, in the shape below.

**If you wrote resumable state, name its path in that message.** Write one whenever the build is
a sequence or you expect it to cross a session boundary, alongside the converter JSON you save
on Path B. On a one-off email, name the frame instead.

One worked example, the format to copy. It is one message, sent unprompted:

> Stopped, not still building. Email 2 of 4, 5 of 7 sections done, 71 percent, in the
> `Email 2 - Winback` frame. Remaining: countdown banner and footer. Why: no component covers a
> countdown banner and the converter flattens it to one image. To resume, point me at a
> component, or say "place it as a static image with a fallback line"; I will finish from
> `./build-state.json`.

## Step 1: The brief (adaptive interview)

Before touching the canvas, ask what is missing from these four, in one batch (do not re-ask
what the user's message already answers):

1. **What email or emails?** One-off promo, announcement, newsletter, or a sequence (welcome,
   onboarding, winback). If a sequence, how many emails and what does each one do?
2. **The goal and the one CTA.** What should the reader do? Push for one primary call to action
   per email.
3. **Key content.** The offer, dates, product names, proof points, links to source material.
   Actual facts, not vibes.
4. **The Figma file link**, if not already shared.

Where an interactive question tool exists (for example AskUserQuestion in Claude Code), put the
choice-shaped questions in a single call and ask the free-text items (file link, key content)
plainly. Otherwise give each choice question lettered options.

Go deeper only when needed: a vague answer ("make it good") needs one example email they like or
the landing page the email supports; a sequence needs timing per email and how the story
escalates; a multi-brand file needs the brand; a lifecycle email needs what the recipient just
did (signed up, purchased, went quiet).

Two rounds of questions maximum, then build with sensible assumptions and say what you assumed.

## Step 2: Inspiration (shapes the brief, never the build)

Email Love's Inspiration MCP exposes a curated library of 500,000+ real marketing emails. Look
for tools named like `search_emails`, `fetch_email`, `get_brand_insights`, `list_journeys`, and
search for on-demand connector tools before concluding they are absent. Use them when the user
names a brand, when the brief is thin on direction, or to see how real brands pace a sequence
(`list_journeys` / `get_journey` return lifecycle sequences by type).

Mine those emails for structure rhythm, subject line patterns, offer framing, and tone. Tell
the user which emails informed your choices.

Three hard rules:

- Inspiration informs the brief. The build still comes from Path A or Path B.
- Never copy another brand's copy verbatim. Adapt the pattern, write original words.
- **Never send a library email's preview image to the design-converter worker.** What comes
  back is that brand's email with the pictures removed. Path B input must be the customer's own
  material or a comp you designed for them.

If the inspiration tools are not connected and the user explicitly asked for brand inspiration,
say so up front, link the setup guide (help.emaillove.com/plugin/ai/email-inspiration-mcp), and
offer to wait or proceed on general best practice. If they did not ask, continue and mention it
once at hand-off.

---

# PATH A: the customer has an Email Love design system

Instance-only discipline. The components are the ground truth; your job is selection, copy, and
imagery.

## A1: Inventory the library properly

1. **Enumerate the components.** From `list_components` if the Email Love MCP is connected
   (reuse its category names everywhere), otherwise by searching every page in the file for
   COMPONENT and COMPONENT_SET nodes. Libraries usually sit on dedicated pages (Heroes, Cards,
   Lists, Copy Blocks, Data, Footer) separate from the campaigns page.
2. **Study 2 or 3 of their past emails.** Screenshot and read the frames the user named as their
   best, or the most recent. Learn voice, copy length, section rhythm, imagery habits, and
   footer conventions. These are also your donor candidates for the root frame.
3. **Report the palette** to the user in one compact list.

## A2: Ask who picks the components

Every build, unless the Step 1 survey already answered it or the brief already dictates the
exact sections (then confirm that list in one line). If they defer, pick by content fit and say
what you chose and why. Use the strongest picker your environment supports:

- **Clickable card gallery**, where a widget tool can render inline HTML with a chat bridge
  (a `sendPrompt`-style function): one card per candidate with its screenshot as a data URI, a
  one-line note on fit, and a Recommended badge on your pick. One section at a time, 3 or 4
  candidates, stable order.
- **Previews inside the question**, where the question tool supports per-option preview
  content: one question per section, screenshot per option.
- **Pick in Figma**: lay out a temporary frame ("Component menu, delete me") of labeled
  instances next to the build area, ask them to click their choice and say "picked", read the
  selection through the Figma MCP, confirm, and delete the menu at the end.
- **Contact sheet fallback:** one numbered screenshot plus a matching lettered list, only for
  the section types this email needs.

Past emails teach voice and polish; the palette plus the content decides structure. Statistics
want a stats card, steps a list component, social proof a testimonial card, a single
announcement a hero plus copy block. If your section stack is identical to an existing
campaign's, you matched the donor rather than the content.

## A3: Root frame from a donor, then vet what you inherited

**Duplicate an existing Email Love email frame.** It carries every plugin setting (marker, theme
colors, subject and preheader slots); its value is those root settings, not its body:

- Keep inherited sections only if they are component instances (or a raw footer block).
- **A hand-built section inside the donor** (a plain frame that is not an instance) is invisible
  to the exporter and must be replaced with a library instance or removed.
- Delete inherited sections you do not need and instantiate fresh ones from the palette.

If no donor exists in the file, build the root per "Root frame" below and append the instances
straight into it, in order. Never wrap an instance in a frame of your own: an untagged frame
between the root and an instance flattens everything below it into one image.

## A4: Assemble by instancing

The complete list of edits you may make to an instance:

- **Text content.** Load the node's current fonts, await, then mutate. Read the fonts off the
  node rather than assuming.
- **Image fills** on the component's image blocks, at their existing dimensions, 2x resolution,
  watching crop and focal point. The plugin hosts image fills at export. If a geometry write
  inside the instance is unavoidable (an image band whose height has to match a photo's
  aspect), `resize()` on a nested node silently does nothing: FILL the descendant chain then
  resize the INSTANCE (render spec section 0.8). Read every geometry write back and treat an
  unchanged value as a failed write.
- **Component properties**: toggle booleans to hide optional regions (hidden regions are not
  exported), swap instance-swap slots, set text properties.
- **Plugin data**: `href`, `altText`, mobile style keys, per the shared section below.

Everything else is forbidden: never detach, never add, delete, or reparent layers inside an
instance, never retag anything inside it, never change its internal auto-layout, never apply a
fill to a structural frame inside it.

**Naming inside an instance is not your problem, so leave it alone.** Do not rename layers
inside an instance or write plugin data onto instance internals. The render spec naming rules
(section 6) are for nodes you create, and on Path A that is only the root. If a component's
internals look wrong, fix the source component, not each instance.

Also: **one visible CTA button per email** unless the user asks otherwise (hide competing
buttons via component properties); **leave final CTA URLs to the plugin** unless the user gave
you real URLs; **placeholder missing imagery** as flat gray fills at the existing dimensions and
say so in the report; **lay multiple emails side by side**, each in its own frame.

## A5: When no component fits, stop

In order:

1. Reconsider. Most "no component fits" moments are a copy problem. Fit the content to the
   closest component and check with the user.
2. Ask the user directly, showing what you have and what the section needs.
3. Only if they confirm nothing exists: build that one section through Path B (generate and
   transcribe, not freehand), then offer to save it into their design system (see B6). A
   gap-fill section is a module, not a tiny email: an `mj-wrapper` COMPONENT with no
   `nodeType = 'mainFrame'` marker, friendly layer names inside, the module name on the
   component itself, and properties for the parts that will change (render spec section 2.2).

Never assemble the section by hand, and never flatten it to an image. An image in place of a
section is the customer's decision, not yours.

---

# PATH B: the customer has no design system yet

Structure comes from the design-converter worker; styling comes from the brand foundations and
is applied on top. Say at the start that you are generating a first email and that it doubles as
the first piece of their design system.

## B1: A short brand interview

Four questions, one batch, on top of the Step 1 brief:

1. **Brand basics:** logo file, primary and secondary colors as hex, and the brand fonts. Ask
   for an email-safe fallback for any font that is not web-safe (Arial, Georgia, Helvetica,
   Times, Verdana, Tahoma, Trebuchet, Courier). Never invent a substitution silently.
2. **Email width:** 600 or 640.
3. **Footer requirements:** postal address, unsubscribe mechanism, and whether their ESP injects
   the footer with a merge token (see "The footer token block" below).
4. **Do they have anything to start from?** This decides B2.

## B2: Where the design comes from, best first

- **Their own past email.** Accept an HTML file from their ESP, an `.eml`, or a screenshot.
  Render HTML headlessly to PNG at the email width with `--force-device-scale-factor=2`. Use a
  screenshot as is.
- **Their own non-Email-Love Figma design.** Screenshot the frame via the Figma MCP
  (`get_screenshot`) and convert that. Their file stays read-only.
- **A comp you design for them.** When they have nothing. Write the layout as a single HTML file
  at the email width using their real colors, fonts, and copy, render it headless at 2x, and
  convert that render. Step 2 inspiration decides the section order and pacing; the brand
  interview decides every color and typeface.

**First judge whether the design you were handed is AUTHORITATIVE about geometry, because only then
are its proportions worth preserving.** Their own past email, or a comp you wrote at the email
width, is authoritative by construction; an old mockup drawn to present usually is not. Four
signals: a standard email width, real text styles rather than sizes typed per layer, auto layout
rather than absolute positioning, and equivalent margins that are identical rather than merely
similar.

- **Mostly yes: the geometry is a specification.** Derive the scale factor as below, carry the
  source's margins, ramp, and spacing across, and tell the user what you preserved. Convert its
  side margin ONCE, through the target email width, and use that one content width in every
  section (render spec 0.3.1), not the side margin the worker returns per screenshot.
- **Mostly no: take the brand and build to email standards.** Keep the palette, the typefaces,
  the logo, the copy, and the block order. **Do not derive a scale factor at all**, and do not
  preserve a source proportion: build a 600 wide email with body copy at 16 on a conventional
  ramp (12, 14, 16, 20, 24 to 30), spacing in multiples of 8, and one content width for every
  section, normally 560 with 20/20 padding. Still scale the screenshot to 600 before you send
  it; that is not a factor entering the email. Tell the user in a sentence.

**The rest of this section is for a design you judged authoritative.**

**Check that the source is at email scale before you convert it.** A presentation or web-first
Figma design is often some multiple of the email width, and every size in it, including anything
you hand the worker in `promptInputs`, carries that multiple until you divide it out. Derive it
two ways: frame width over the email width from B1, and authored type sizes over the sizes email
uses (a 35px body over 16, a 53px headline over 24). Near 1 means email scale; any other number
is your scale factor. If the two disagree by more than a few percent, trust the type ramp. Then
scale the screenshot down to the email width before you send it (the worker returns email
numbers at any resolution, so its payload will not carry the factor: render spec section 0.6),
and pin `emailWidth` in `promptInputs` (B3), which fixes the body width. Tell the user the
factor you derived.

**A factor you derive here is ONE number, applied to EVERY quantity it governs**: type sizes, line
heights, the spacing scale, paddings, and spacer heights. Round only to the nearest whole pixel,
after the division. Never pick a converted value because it looks like a usual email size.

**Widths are the exception, and the render spec's two factor tension (0.6) is why.** The source
width over the target email width equals the type factor only when the source was drawn at an
exact multiple of the email width: a 1092 wide source at a 600px body is 1.82 against a 2.2 type
factor. When they differ by more than a couple of percent, tell the user and name the split: the
type factor governs type sizes, line heights, and the spacing scale; the target email width
governs the body width and everything measured across it (content width, column splits, image
widths).

**Check it against the source's own ratios.** Divide your largest type size by your smallest, do
the same in the source, and compare. More than a couple of percent apart means something was
rounded toward a pleasant number instead of divided: a source 55 headline and 35 body (ratio 1.57)
coming out as 30 and 16 (ratio 1.88) used 1.83 on the headline and 2.19 on the body. If a converted
size looks wrong, suspect the factor, not the style: re-derive it, re-divide everything, re-run
the check.

Rendering, whichever HTML you start from: headless Chrome with
`--headless=new --screenshot --window-size=<email width>,<tall enough for the whole email>
--force-device-scale-factor=2`. It saves a PNG in the current folder under the same name every
time, so run it in a temporary folder and rename each render before the next. Then trim any
trailing blank space before sending, or the worker invents spacers.

Never convert a competitor's email or an Email Love library preview: a clone stays a clone.

## B3: Convert the source

**Prefer `emaillove_convert_design` (the Email Love MCP) when it is connected.** Pass the source
file's `fileKey` and the selected frame's `nodeId`. Follow the tool schema: use its `outline`
and then `section` response modes when the full tree would be too large for one tool response,
and preserve every returned section before transcription. Use its `screenshotUrl` input only
when the customer owns the image and no Figma source node exists. If the tool is unavailable,
unauthorized, or cannot read the source file, say so in one line and use the direct worker
route below.

**Direct worker route (fallback).** POST to `https://convert.emaillove.com`:

- **Headers:** `Content-Type: application/json` and
  `User-Agent: emaillove-skills/1.9.1 (+https://github.com/email-love/claude-skills)`. Send no
  `Authorization` header and no credentials: the worker serves anonymous requests on the Free
  tier. If a request comes back `403` with the body `error code: 1010`, the HTTP client's
  default User-Agent is blocked (Python's urllib is): set the one above and retry.
- **Body:** `{ "screenshot": "<raw base64, no data: prefix>", "screenshotMime": "image/png" }`.
  **Set the mime correctly.** It defaults to PNG; a JPEG declared as PNG silently loses quality.
- **`promptInputs` (optional, and worth it whenever you know the design).** The worker treats
  these as truth and the screenshot as a lossy reference, so unpinned values drift. Supported
  fields: `emailWidth` (number), `textNodes` (per text run: `content`, `fontFamily`, `color`,
  `fontSize`, `fontWeight`, `lineHeight`, `letterSpacing`, `textAlign`, `textCase`,
  `textDecoration`, `hyperlink`), `imageNodes` (`{ width, height, name }`), `bgColors` (array of
  hex strings), `layoutText` (a plain-text frame tree with paddings and gaps). When you authored
  the comp yourself in B2 you know all of this: send it.
- **Query params:** `nocache=1` skips the cache, read and write (results otherwise cache for 24h
  on the screenshot hash); `recache=1` skips the read but still writes, overwriting a bad cached
  result; `decomposeRasterized=1` has the worker OCR flat image-only regions into live text and
  buttons, for a source that is a single baked screenshot.
- **Response:** the MJML JSON. `X-Cache` says HIT or MISS. `X-Trivial-Response: true` means the
  result collapsed to a single image; re-run with `recache=1` and usually
  `decomposeRasterized=1`. A full-length email takes 20 to 40 seconds.

Save the JSON to disk before transcribing.

**If your Figma MCP is read-only**, B4 cannot run: have the user paste the render into their
Figma file, select it, and hit Convert on the plugin's AI Import screen (the same worker, and it
writes the frame). Pick up at B5 and B6 by reading the frame back and telling them precisely
what to fix. Say up front that this is the route and why.

## B4: Transcribe per the render spec

Follow the render spec exactly (see "References" at the end). It maps every MJML tag and
attribute to the Figma node, auto-layout, fill, and shared plugin data the exporter reads back.
Do not improvise a mapping. Run its post-build checklist per email before moving on.

**Name every node twice** (render spec, section 6, full table). The MJML tag goes in the `name`
shared plugin data key; the layer name gets the plugin's friendly display name for that tag
("Text Block"), not `mj-` strings. Never rely on the layer-name fallback: a node with no plugin
data tag can have the friendly label baked in as its tag, and it stops exporting.

What it maps: `mj-wrapper`, `mj-section`, `mj-group`, `mj-column`, `mj-column-inner`, and the
text, image, button, divider, and spacer leaves. **When the worker returns a tag the spec does
not map**, in practice a social icon row coming back as `mj-social` with `mj-social-element`
children, do not invent a node for it and do not silently drop it. Rebuild that row from tags
the spec does map: for social icons, an `mj-group` of one-column `mj-image` pairs, each with its
own `href`. List every row you rebuilt this way in your report.

## B5: Repair what the worker gets wrong (every time, these are known)

The worker returns structure, not a finished email. Five known gaps:

1. **Pills and badges come back as `mj-text`** with an inline-styled `<div>` carrying a
   background color and a border radius. Rebuild every one as an `mj-button` (see the standing
   corrections below). A pill needs no link to be a button.
2. **The worker never emits `mj-group`.** Its whole vocabulary is `mj-wrapper`, `mj-section`,
   `mj-column`, `mj-text`, `mj-image`, `mj-button`, `mj-divider`, `mj-spacer`, and `mj-social`
   with `mj-social-element` children. Anything that must stay side by side on mobile comes back
   as plain sibling columns, which will stack. Decide which rows must not stack (badge rows, icon
   rows, two-up cards) and rebuild those as an `mj-group` per section 3.3 of the render spec.
   Pin the columns inside that group with slack rather than at the width Figma hugged to
   (section 3.3.1: a pinned column cannot grow).
3. **Every `src` is `"placeholder"`.** Place the customer's real logo and imagery yourself; use
   flat gray fills at the correct dimensions everywhere else and list them in your report.
4. **Unpinned colors, radii, and fonts drift** by a few units between runs, and unpinned fonts
   flatten to Arial. Correct them against the brand foundations.
5. **A photo that overlaps or bleeds past its band comes back as neither of the two things it
   could be**: one image, or text over an image that would have to extend past its column. Email
   has no z-order and no absolute positioning. **Rebuild it as a two column row per render spec
   3.4.1, the Two Column Swap**: one `mj-section`, two `mj-column`s, image in one and text in
   the other in source order, both columns FIXED with their widths summing to the section
   content box, the image a rendered crop at its column's content width, no `mj-group` (it must
   stack, image above text on mobile). Do not attempt the overlap or leave the band as a
   flattened image. With their own Figma design as source, confirm the case before converting:
   compare the image node's absolute box against the band's box, and look for a
   background-colored sibling clipping the photo by z-order rather than a mask. Report that the
   overlap was traded for the two column row.

## B6: Apply the design system on top, then make it reusable

AI Import produces structure, not styling. Once the tree is correct, apply the brand colors and
type from B1 across every text node, button, and section fill, and set the root frame's theme
keys to the real brand values.

Then offer to make it reusable. Saving into the plugin's design system is an authenticated
plugin action on the user's selection: you cannot do it, but you can make it one click.

**First decide what they are saving, because the two are different shapes and they go in
through different screens** (render spec section 2):

- **The whole email, as a starting template.** That is the `mainFrame` root you already built.
  It stays exactly as it is; the marker is required.
- **One block, as a reusable module.** That is the `mj-wrapper` inside the email, not the email
  root. A `mainFrame` uploaded as a module archives as a whole email, so do not "promote the
  email frame". Copy the wrapper out to a library page, make that copy a COMPONENT tagged
  `mj-wrapper`, and make sure it carries no `nodeType` key. Section 2.2 has the exact calls
  and 2.3 the plugin evidence.

Then, either way:

- **Rename it first.** The raw Figma layer name becomes both the component name and its storage
  path, and the save dialog has no rename field. A frame left at its import name saves as a
  component literally called `EmailLove_clone`.
- **Add properties to anything meant for reuse.** A one-off campaign email can stay a frame with
  no properties. A module gets the two to five properties a marketer will actually change, added
  to the wrapper component itself. Sections 7 and 8 of the render spec have the rules and the
  exact per-element bindings. Re-read each binding back off the node before you present.
- **The upload route depends on which of the two shapes it is.** A whole email template goes in
  through Custom Templates: select the `mainFrame` root, make sure a design system is
  selected in the plugin, click Add New Template, pick a category. It refuses a module with
  "Please select valid email template", because it requires the `mainFrame` marker. A module
  goes in through the Assets sidebar: pick the design system, open the section it belongs to
  (Header, Heroes, Single Column, Footer, and so on), select the `mj-wrapper` component on the
  canvas, click Upload, confirm. Several selected wrappers upload as a single batch. **That
  Upload button does not appear on every plan** (`AssetsComponent.tsx` gates it on the
  account's plan), so if the user does not see it, say so.
- Do not write `saveCategory` or `saveName` plugin data: the plugin reads neither.

A whole legacy library is a migration: route to `migration-audit` and then `eds-converter`
instead of converting template after template here.

When reusable modules were created or repaired during a build and the `figma-quality-gates`
skill is installed, offer it as an independent acceptance pass before the user relies on them.

---

# What always applies, on both paths

## The standing corrections

Check every build against all six. On Path A they apply to the root and to anything you build
outside an instance, never to an instance's internals.

- **A pill, badge, tag, or chip is an `mj-button`, never a radiused column.** Only the button
  carries the Outlook VML fallback; a radiused column does not survive Outlook.
- **Elements that must stay side by side on mobile go in an `mj-group`.** The group is a child of
  `mj-section` and never of a column. MJML requires the columns inside a group to be sized in
  percentages: give each inner column an exact fixed pixel width in Figma and the exporter
  divides it by the group's content box (280 + 280 in a 560 group exports 50/50). Do not use
  FILL sizing to express the percentage. To stop a whole section stacking without a group, set
  `stackColumns` to `'false'` on the section instead.
- **An image is an `mj-image-Frame` containing a tagged `mj-image` rectangle**, as a pair. Never
  a frame with an image fill on itself: a childless wrapper exports as an empty cell. The same
  pairing applies to text, buttons, and dividers.
- **Alignment: set both axes to the same value, with one documented exception.** The exporter
  reads `primaryAxisAlignItems` for horizontal alignment, so a vertical column that looks
  centered on canvas exports as left. Every auto-layout frame you create must have
  `primaryAxisAlignItems === counterAxisAlignItems`, EXCEPT a multi-column row whose columns
  have unequal content heights: it keeps `primaryAxisAlignItems = 'MIN'` (exports
  vertical-align: top) alongside the content's horizontal alignment, per the render spec's
  multi-column rule. Do not "fix" that case to make the axes match.
- **Sizing is not cosmetic: heights hug, widths are a decision.** Every frame you create, from
  the root down, is vertical HUG: a fixed height clips content in Outlook. Vertical rhythm is
  auto layout padding, never a taller frame and never manual positioning, which does not export.
  Widths are FILL or HUG except where a pixel number is load bearing (the root width, columns in
  a multi-column section or a group, the image rectangle). A button sized **FILL** is full width
  on mobile, while HUG or FIXED keeps its width there, so size buttons from the design, not to
  tidy the canvas. **Section 0 of the render spec** has the full rule, the padding levels, and
  the one exception (`mj-spacer`).
- **Colors and type come from the design system and are applied on top of the structure.**

**Untagged content does not fail loudly, it gets flattened into a picture**, and an unrecognized
frame takes its entire subtree with it. If your export shows images where you expected live
text, check that first.

## Root frame

**This skill builds EMAILS, so everything here is the email-template shape**: a `mainFrame` root
with `mj-wrapper` components stacked inside it. The module shape (the wrapper IS the component,
no `mainFrame` marker) only comes up in B6 or A5; do not mix them (render spec section 2).

Preferred: duplicate an existing Email Love email frame, which carries all of this already. A
root created from scratch is a top-level vertical auto-layout frame with its width FIXED at the
email width (600 or 640), its height Hug (render spec section 0.1: never a fixed height, on
the root or on anything inside it), and all nine keys set. Empty theme keys are not neutral:
the exporter substitutes dark defaults.

```js
frame.setSharedPluginData('emaillove', 'nodeType', 'mainFrame')
frame.setSharedPluginData('emaillove', 'backgroundColor', '#000000')        // DARK MODE page bg
frame.setSharedPluginData('emaillove', 'contentColor', '#000000')           // DARK MODE wrapper bg
frame.setSharedPluginData('emaillove', 'textColor', '#FFFFFF')              // DARK MODE text
frame.setSharedPluginData('emaillove', 'linkColor', '#FFFFFF')              // DARK MODE links
frame.setSharedPluginData('emaillove', 'buttonContentColor', '#EF3E5D')     // DARK MODE button: a MID-TONE brand colour
frame.setSharedPluginData('emaillove', 'buttonTextColor', '#FFFFFF')        // DARK MODE button label
frame.setSharedPluginData('emaillove', 'lightThemeBackgroundColor', '#ffffff') // exports as mj-body bg (LIGHT)
frame.setSharedPluginData('emaillove', 'fallBackFontName', 'Arial')         // one family name, never a stack
```

**The six theme keys are DARK MODE values. Never mirror the light palette into them.** They only
fire inside the dark-mode media query, and only Apple Mail honours them, so a white
`contentColor` ships light-on-light there. Use the tested setup above (Mac Mail, iPhone Mail,
Gmail on Android, Outlook 2019/2021/365, both modes; help.emaillove.com, "Dark mode"): black
page and content, white text and links, and a MID-TONE brand colour button with a white label.
Never a white or light button: Mac Mail forces light backgrounds to dark grey. Do not add head
CSS or color-scheme meta of your own: the exporter already writes it.

**Wrappers have their own dark Content Color, and it must be `transparent`.** On Path A read the
masters you are instancing before you build (see "Dark mode overrides" below); on Path B write
`contentColor = transparent` on every wrapper you create, in the shared namespace, exactly as
you write the `name` tag.

## Links, alt text, subject, and preheader

These live in plugin data, so set them as you build. **Node placement matters:**

```js
imageRect.setSharedPluginData('emaillove', 'href', 'https://example.com/pricing')  // the mj-image RECTANGLE
imageRect.setSharedPluginData('emaillove', 'altText', 'Spring collection lookbook')
buttonFrame.setSharedPluginData('emaillove', 'href', 'https://example.com/pricing') // the mj-button frame
root.setSharedPluginData('emaillove', 'emailSubject', '20% off Premium ends Sunday')
root.setSharedPluginData('emaillove', 'emailPreHeader', 'Use code SPRING20 at checkout')
```

`href` goes on the `mj-image` rectangle and on the `mj-button` frame (the inner one, not the
`-Frame` wrapper). `altText` goes on the `mj-image` rectangle. Subject and preheader go on the
root.

**Existing values win, and you cannot change them.** The plugin reads its own private data,
which you can neither read nor overwrite, before the shared namespace, so changing an existing
value appears to succeed and does nothing. Treat every link you set as provisional and list them
in your report; when a user asks you to change an existing link, tell them to change it in the
plugin.

## Mobile styles

Same pattern, on the element frame, same private-data caveat: `mobileStylesPaddingTop` /
`Right` / `Bottom` / `Left` (and `mobileStylesInnerPadding*`), `mobileStylesHideInMobileDevice` /
`mobileStylesHideInDesktopDevice` set to `'true'` (a desktop-only and mobile-only variant of a
region is two sibling nodes, one hidden each way), `mobileStylesTextAlign` / `mobileStylesAlign`,
and `stackColumns` on sections and wrappers. Use them when the brief calls for mobile-specific
behavior, and list every key you set so the user can check the plugin's mobile preview.

## The footer token block

If any email in the file carries a small frame holding ESP tokens like `{{Footer}}`, that is an
`mj-raw` block, which injects the ESP footer. **Copy that existing block into every email you
build.** Three things to know:

- An `mj-raw` frame must contain its text child. An empty one breaks the export.
- Raw content is **skipped in the plugin's preview but present in the export**. Tell the user.
- **If the file has no such block yet** (the normal Path B case) and the customer told you in B1
  that their ESP injects the footer with a token, this is the one structure you may create by
  hand: a frame tagged `mj-raw` whose single child is a TEXT node tagged `mj-raw-text` holding
  exactly the token string they gave you, and nothing else. The rest of the footer (address,
  unsubscribe wording, social icons) is ordinary structure and comes from Path A or Path B. If
  they do not use a token, skip the raw block entirely.

Keep raw blocks small: they skip the plugin's structure handling, mobile styles, and dark mode.
Say in your report that any raw block needs a real inbox test.

## Foundations you do not change

The email width, the breakpoint, and the fonts already in use are brand decisions, not defaults
to improve on. If a font will not load in your environment, do not substitute one to get the
edit through. Report it and leave the layer as you found it.

**Dark mode overrides: the plugin's own value wins, so read before you write.** Per-wrapper
`contentColor`, `textColor`, `linkColor`, `buttonContentColor`, `buttonTextColor` live in TWO
places, private first as with links: the plugin's PRIVATE plugin data (what the Appearance tab
shows) and the shared `emaillove` namespace (what you can write). The Figma MCP cannot reach the
private copy, but the REST API can read it:
`GET /v1/files/<key>/nodes?ids=<ids>&plugin_data=1387891288648822744,shared` (that number is the
Email Love plugin id). Do that once for every master you instance, and act on what comes back:

- Private `contentColor` is `transparent` or empty: correct. Writing shared `transparent` on the
  master is harmless.
- Private `contentColor` is a hex the design did not choose (`#1f1f1f`, `#1e1e1e`, `#000000` on
  a plain light module): that master will render as a grey panel in Apple Mail dark mode. You
  cannot fix it from outside; tell the user which masters, so they set Content Color to
  Transparent once in the Appearance tab (instances follow).
- A deliberate band colour (a red offer bar, a dark footer) is the one sanctioned per-wrapper
  override: keep it, and if that band carries a button, give the wrapper
  `buttonContentColor = #000000` and `buttonTextColor = #FFFFFF` so the button does not vanish
  into the band. Write both on the MAIN component, never per instance.

Never clear or overwrite a value the user set deliberately, and do not strip overrides when you
duplicate a donor. Name the wrappers that carry overrides in your report. **And do not use the
Email Love MCP exporter as evidence about private keys: it reads shared data only.** Its render
checks structure and the shared keys you wrote; for private values the proof is the REST read
above or an export from the plugin itself.

## Writing the content

Write like a person, not a template. Front-load the value in the first section, keep one primary
CTA, make everything scannable. In a sequence each email must escalate or advance the story: if
two repeat the same theme, rewrite the later one. Match the brand voice from existing copy in
the file, informed by any Step 2 inspiration.

## Verify before you present

Screenshot every email and inspect it: no clipped text, no overlapping elements, spacing
consistent with the file's real campaigns. Then check structure:

- Root frame is a duplicated Email Love frame, or carries `nodeType = mainFrame` plus the eight
  theme keys. Only reusable modules you split out in A5 or B6 must NOT carry the marker.
- **Path A:** every section is a component instance (raw footer excepted), including inherited
  ones. No detached instances. No hand-built frames survived the donor vetting. No instance
  internals were restructured.
- **Path B:** the render spec's post-build checklist passes (every node tagged, every leaf a
  complete pair, every `mj-button` with a direct TEXT child, alignment axes equal except the
  documented top-aligned multi-column rows, all nodes visible, column widths summing to the
  email's one content width per render spec 0.3.1), the five B5 repairs are done, and any tag
  the spec does not map is rebuilt from mapped primitives per B4.
- **Sizing, on both paths, for every frame you created:** vertical HUG everywhere, no fixed
  height except an `mj-spacer`, no FIXED width outside the load-bearing cases, slack on every
  pinned width that carries text (render spec section 3.3.1), all spacing as padding, and every
  button's width chosen for mobile (render spec section 0).
- **Path B naming and components:** every node carries the display name for its tag and a real
  tag in plugin data (no friendly string in the key). Anything built for reuse is an
  `mj-wrapper` COMPONENT with no `nodeType` key, named for the module, a direct child of its
  page, with every property binding re-read.
- Dark mode: the six theme keys are the dark setup of "Root frame"; every wrapper you created
  carries `contentColor = transparent`; every master you instanced was read over REST, with any
  stored grey default named for the user to fix in the plugin.
- Every `mj-raw` frame contains its text child. Dark mode overrides intact. Exactly one visible
  CTA button per email unless the user asked otherwise.

Fix what fails before presenting.

**Then verify through the production exporter when you can, and state completion honestly.**
Probe for `emaillove_export_figma` before delegating verification to the user: when connected,
run it on the root with operationType `preview` (desktop), run `emaillove_preview_email` for the
mobile render, fix anything either disproves, and include the preview link in your report. When
the tools are absent, or `emaillove_export_figma` cannot read the file (a Figma API 403 or 404,
"Token expired", or "File not accessible": it reads Figma with Email Love's own access, not the
user's), do not troubleshoot and do not ask the user to connect or reconnect anything: report
the pending state and hand off to the user selecting the email frame in Figma and clicking
Preview or Export in the Email Love plugin. End every build with exactly one completion state:

- `desktop and mobile export verified` - only when both production renders exist and pass;
  desktop success never substitutes for untested mobile output.
- `built in Figma, export verification pending` - the canvas and structure checks passed but no
  production render has been seen.
- `blocked` - plus the exact action needed to continue.

Reserve "export-ready", "fixed", and "verified" for the evidence those words imply; a
client-specific inbox test (Outlook, Gmail) is a separate claim from a production Preview pass.
Then report: what you built, which path and why, which components you chose or what the
converter returned and what you repaired, what you assumed, which inspiration emails informed
the work, everything left as a placeholder, and what was verified versus what remains.

## Hand off

1. Review the emails in Figma and comment or edit like any design work.
2. Select a finished frame, open the Email Love plugin, and set subject line and preheader in the
   settings panel. Propose copy for both: subject under 45 characters, preheader that extends it
   rather than repeating it.
3. Export through the plugin to their ESP. Exports count toward the account's plan limit.

If the plugin says "Please select valid email template" on a frame you built, the root is
missing its marker (see "Root frame") or the plugin predates shared-marker support: ask the user
to update the plugin.

## References

Two reference files carry the ground truth this skill does not restate:

- **`render-spec.md`**, the complete MJML JSON to Figma mapping: sizing (section 0), the two
  root shapes (section 2: an EMAIL TEMPLATE, which this skill produces, versus a DESIGN-SYSTEM
  MODULE, which a saved block must be), every tag and attribute, the Two Column Swap (section
  3.4.1), layer naming (section 6), components and their properties (sections 7 and 8), and the
  post-build checklist. Path B transcription follows it exactly.
- **`structure.md`**, the plugin's own conventions read out of its source: how a node is
  identified, the full node type list, the leaf pair rules, and every writable plugin data key.

**Path B does not work without them.** Look for them in this order and use the first that exists:

1. `references/render-spec.md` and `references/structure.md`, in this skill's standalone bundle;
2. `../eds-converter/references/render-spec.md` and `../eds-converter/references/structure.md`,
   in the installed email-love plugin;
3. the copies in this repository's `eds-converter` skill on GitHub, pinned to this skill's release
   tag, never `main`.

If you cannot reach them and cannot install that skill, say so and stop rather than transcribing
from memory.

One framing note: the render spec was written for migrations (a read-only legacy source, a
separate target file). Here the target is the user's build file and the read-only source is the
design you converted in B2. Its section 0.3.1, the single content width, says a migration's
foundations phase fixes that number: on Path A the design system already fixed it, so read it
off the components you instance; on Path B you fix it in B2. Every other rule applies unchanged.

## Staying current

This is version 2.13.4 of this skill. If you have web access, check once per conversation
(quietly, without narrating it) whether a newer version exists: fetch
https://raw.githubusercontent.com/email-love/claude-skills/main/.claude-plugin/marketplace.json
and compare this skill's own version to the entry named `emaillove-figma-builder` (the legacy
name this skill is versioned under). If a newer version exists, mention it once at hand-off with
the update path for the user's surface: claude.ai users re-upload the .skill file from the
newest release, which attaches all four bundles; Claude Code plugin users run the marketplace
update. With no web access, skip this silently.
