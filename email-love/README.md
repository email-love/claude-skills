# Email Love

Research, build and export marketing emails.

Turn a brief into an editable draft in Email Love Builder. Use your brand guide, templates and components to create a welcome email, announce a product or write a newsletter.

Looking for ideas? Search real campaigns and customer journeys in the Email Love library. Compare how brands write subject lines, introduce an offer and follow up after a purchase.

In Builder, refine the copy, translate it and preview your email in light and dark mode. Check links and merge tags, send a test email and request sign-off. Export HTML and MJML or push a template to your connected email platform.

You can also build and repair email templates in Figma, and migrate design systems.

Sign in with your Email Love account to use the library and Builder. Builder requires a linked workspace and respects your role and permissions. Figma rendering requires an eligible linked account. AI actions and exports may count toward plan limits. Web exports create a public page.

## What is inside

Five skills, namespaced `email-love:` in Claude Code:

| Skill | What it does |
| --- | --- |
| `figma-builder` | Builds export-ready campaigns in Figma from your synced Email Love design system |
| `template-repair` | Diagnoses and repairs existing Email Love templates and modules without damaging the original |
| `migration-audit` | Read-only audit of an existing design system or template library before migration |
| `eds-converter` | Converts an audited library into a working Email Love design system, in batches with design review |
| `figma-quality-gates` | Independent acceptance audit of migration batches and reusable modules before approval |

The plugin also includes the Email Love connector (`https://chat.emaillove.com/mcp`), described below.

Every skill is plain Markdown you can read before you install anything. Three of them also ship Markdown reference documents. The plugin contains no scripts, programs, or hooks.

## What you need

- The [official Figma MCP](https://help.figma.com/hc/en-us/articles/32132100833559) connected to Claude, with access to your file. Required for any canvas work.
- The Email Love Figma plugin, latest version, with a synced design system in the file. Without one, the builder takes the AI Import path and generates the structure first.
- An Email Love account, only if you want to use the connector. Claude asks you to sign in the first time it uses one of its tools. The skills still work without it. Export runs in the Email Love Figma plugin; no extra connection is needed for it.

Try it with: "Check whether Email Love is set up correctly. Don't change my Figma file." Claude reports which tools it can see and what is missing before it touches anything.

## What the plugin connects to and sends

Nothing runs in the background. Every route below fires only while Claude is working on your request.

- **Figma** (`mcp.figma.com`): reads and writes your Figma file through the official Figma MCP, under your Figma account.
- **Email Love connector** (`chat.emaillove.com`), included with this plugin, run by Email Love, and used only after you sign in. It works under your Email Love account and does three things:
  - Inspiration: searches the Email Love library of marketing emails, brands, and journeys. It sends your search terms.
  - Email Love Builder: reads, creates, and edits emails, campaigns, brand guides, and design systems in your Builder workspace, and exports them. When you ask, it can also send a test email, request sign-off, or push an email to an email platform you have connected in Builder. It sends the content of those requests.
  - Figma rendering: turns an Email Love frame from your Figma file into HTML with a preview link. It sends that frame's data and images.
- **Email Love export tools** (`mcp.emaillove.com`), not included and never required: if you have already connected this separate Email Love server yourself, the skills can use it to convert a design, compile an email to HTML, and render previews.
- **Email Love design converter** (`convert.emaillove.com`), fallback when those export tools are not connected: a PNG or JPEG render of the design region plus its text content and dimensions, sent anonymously, so Claude can transcribe a design into Email Love frames.
- **Version check** (`raw.githubusercontent.com/email-love/claude-skills`): once per conversation, each skill may fetch this plugin's public `marketplace.json` to tell you when a newer version exists. Nothing about you is sent.
- **Your own ESP or file store, during a migration audit only**: the `migration-audit` skill can read templates from a source you choose (a local folder, Google Drive, SharePoint, Klaviyo, Marketo, Customer.io, Brevo, Kit, ActiveCampaign, Iterable, Omnisend, or HubSpot) through the MCP, CLI, or API you connect and authenticate yourself. The skill never reads credentials from your environment or files; where a value is needed, it asks you in the session.

The plugin stores no credentials. It keeps no data outside your Figma file and your conversation, except what you ask Claude to save in your Email Love Builder workspace. The full route-by-route description, including what each request contains and how to avoid the optional ones, is in [SECURITY.md](https://github.com/email-love/claude-skills/blob/claude-directory/SECURITY.md).

## Support and license

Documentation: [help.emaillove.com](https://help.emaillove.com/plugin/ai/agents-in-figma). Questions: [hello@emaillove.com](mailto:hello@emaillove.com). Source and changelog: [github.com/email-love/claude-skills](https://github.com/email-love/claude-skills). MIT License.
