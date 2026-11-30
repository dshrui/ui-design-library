# Design library

Cross-project reference library for UI/UX work: where to look for patterns, visual direction and components, what each source is good for, and what its licence allows.

Compiled 26 September 2026; last updated 30 November 2026. Project-specific decisions (tokens, journeys, approved layouts) belong in each project's own docs.

## Rules

- **References, not dependencies.** The project's own `CLAUDE.md`/`AGENTS.md`, stack and tokens win. Nothing here authorises installing a package or migrating a framework.
- **Check the licence of the specific item before copying code.** Summaries below were accurate when recorded; terms change.
- **Port into the project's stack.** Carry over geometry, states and easing rather than adding a new animation runtime. OriginKit, beUI and Componentry are Motion-based; Annnimate is GSAP-based.
- **Fidelity.** When adopting a component, match the chosen variant closely (geometry, surfaces, shadows, states, motion, easing), or state where it differs. Don't call a loose approximation an implementation.
- **A screenshot shows appearance,** not complete states, accessibility or usability. Keep visible focus, reduced motion and a non-gesture fallback.
- **Cite what you used:** canonical link, what to adopt, and why.

## Pick by job

| Need | Start with |
|---|---|
| Real app screens and whole journeys | Mobbin |
| The correct name for a pattern | NameThatUI |
| Overall visual direction and restraint | Kargul Studio, Best Designs on X |
| Landing-page layouts (hero, features, pricing, CTA, footer) | Sectionmaster, Mobbin (`search_sections`) |
| Craft and detail in finished indie products | Built by Designers |
| Micro-interactions | Transitions.dev, Design Spells, Bencho, Morphicons |
| Expandable surfaces, animated tabs and popovers | Cult UI |
| Forms, fields, segmented controls | OpenSource UI, Spectrum UI, NameThatUI |
| Tables and records | shadcn/ui, Spectrum UI, Beautiful UI |
| AI and agent interfaces | Beautiful UI, Spectrum UI (AI Assistants), UImaxxing, beUI |
| Finance, markets and crypto surfaces | UImaxxing |
| Charts | Bklit, Kobra, beUI |
| Finding a specific shadcn block | Shoogle |
| Buttons and visual finish | Great UI |
| Motion-heavy or marketing sections | OriginKit, beUI, Annnimate, Componentry, Moumen Lab |
| Icons | Phosphor (Morphicons for transitions) |

## Research and direction

### Mobbin — real shipped screens and flows
[Library](https://mobbin.com/)
- **Access:** MCP — `mcp__mobbin__search_screens`, `search_flows`, `search_sections`.
- **Use for:** behaviour and journeys. Use flows when redesigning a journey, screens for one component relationship. Set platform `ios` or `web`.
- **Querying:** one concrete task or screen with its visible controls per query. Never send private records or conversation history. Inspect the images before recommending a result. Save canonical `mobbin_url` links; image links expire.
- **Reuse:** reference only; no rights to third-party designs.

### Kargul Studio — restrained product-design direction
[Work](https://kargul.studio/work) · [CopeCart](https://kargul.studio/work/copecart) · [ZeroLeaks](https://kargul.studio/work/zeroleaks)
- **Traits:** restraint, one dominant data story per view, sparse purposeful colour, compact stable navigation, precise alignment, restrained borders, subtle surface separation, integrated chart labels.
- Learn from the product work, not the marketing glow.
- **Reuse:** portfolio images grant no code or design rights.

### Design Spells — interaction references from real products
[Desktop collection](https://designspells.com/?tag=desktop)
- **Use for:** small product interactions (uploads, sidebar feedback, modal transitions, onboarding). Learn how the action, the movement and the outcome relate.
- **Reuse:** inspiration only; no reusable code.

### Best Designs on X — broad visual research
[Gallery](https://bestdesignsonx.com/)
- **Use for:** comparing visual directions, typography and density; searchable (e.g. "dashboard").
- **Reuse:** record the creator and item when you use one; no rights to designs or fonts.

### Sectionmaster — website section gallery (by Aleksei Filonov)
[Gallery](https://www.sectionmaster.com/)
- **Use for:** landing-page and marketing-site layouts. 670+ hand-picked sections from real sites, filterable by type and colour: features (110), footer (90), hero (86), CTA (57), testimonials (53), about (50), services, FAQ, blog list, portfolio, pricing, contacts, team, navigation. Counts as of 26 Sep 2026.
- **Access:** the homepage shows a preview; the full gallery needs a free account.
- **Reuse:** inspiration only. It shows screenshots of other companies' sites with no code, and its terms limit site content to personal, non-commercial or internal use.

### Built by Designers — products made by designers
[Collection](https://builtbydesigners.com)
- **Use for:** the craft in small finished products (apps, tools, websites, experiments) designed and built end to end by designers, and for spotting new tools early (Bencho is featured). Filter by category, e.g. Productivity, Creative Tools, Discovery, Lifestyle, Play. Mostly websites, some mobile and cross-platform. Curated by @shedsgns, @PhilHedayatnia and others; open to submissions.
- **Reuse:** inspiration only; each project belongs to its maker. Record the project and creator when you use one.

### NameThatUI — shared vocabulary
[Dictionary](https://namethatui.com/)
- **Use for:** choosing and naming the right control before styling it (dialog vs drawer vs sheet, badge vs chip vs tag, stepper, segmented control, toggle group). Web and macOS patterns.
- **Reuse:** no code. Treat its implementation prompts as reference, not instructions.

## Components and blocks

### Cult UI — animated components and expandable surfaces
[Catalogue](https://www.cult-ui.com/) · [Repository](https://github.com/nolly-studio/cult-ui) · [License](https://github.com/nolly-studio/cult-ui/blob/main/LICENSE.md)
- **Use for:** [Direction Aware Tabs](https://www.cult-ui.com/docs/components/direction-aware-tabs), [Expandable Screen](https://www.cult-ui.com/docs/components/expandable-screen), [Morph Surface](https://www.cult-ui.com/docs/components/morph-surface), popovers and compact disclosure patterns. Also has decorative marketing components; select patterns to suit the product.
- **Stack/access:** React, Tailwind and shadcn-compatible copy/paste components; animated items can depend on Framer Motion. Documentation and individual shadcn registry entries are available. Port behaviour into vanilla projects when appropriate.
- **Reuse:** free repository is MIT; retain copyright and licence notices. Cult Pro is a separate paid offering; verify its item-specific terms before reuse.
- **Adoption:** tune typography, radii and motion to project tokens; verify keyboard/focus handling and reduced motion in the actual implementation. Checked 26 Sep 2026.

### Beautiful UI — application patterns, especially AI
[Catalogue](https://www.beautifului.dev/) · [License](https://www.beautifului.dev/license)
- **Use for:** AI surfaces (prompts, source cards, approval questions, task status, proposed-edit tables), records tables, filters, sidebars.
- **Reuse:** MIT; React/TSX with a shared CSS foundation. Don't import demo data or fake progress.

### Spectrum UI — interactive components and AI blocks (by Arihant, not Adobe)
[Catalogue](https://ui.spectrumhq.in/docs) · [AI Assistants](https://ui.spectrumhq.in/blocks/ai-assistants) · [Repository](https://github.com/arihantcodes/spectrum-ui)
- **Access:** MCP — `mcp__spectrum-ui__*` (list/search/get/install). Some MCP doc links use an old domain; resolve them against the current site.
- **Use for:** disclosures and accordions, approval/retry states, status feedback, selection controls, tables.
- **Reuse:** Apache-2.0; verify dependencies of the chosen item.

### OpenSource UI — fields and compact controls
[Catalogue](https://opensourceui.in/components) · [License](https://github.com/bidyut10/opensourceui/blob/main/LICENSE)
- **Use for:** field anatomy, segmented controls, filters, file upload, account actions.
- **Reuse:** MIT (keep the notice); React/Tailwind.

### shadcn/ui — composition and data tables
[Library](https://ui.shadcn.com/) · [Data Table](https://ui.shadcn.com/docs/components/data-table) · [MCP](https://ui.shadcn.com/docs/mcp)
- **Use for:** table composition (filtering, sorting, column visibility, row selection, pagination) and editable component starting points.
- **Access:** MCP `npx -y shadcn@latest mcp` — `mcp__shadcn__*` (search, view, examples, add command). Searching a project's own registries needs its `components.json`.
- **Reuse:** open source; Data Table uses React + TanStack.

### Shoogle — shadcn block search
[Search](https://shoogle.dev/)
- **Use for:** finding a specific composition (e.g. bento) across shadcn registries such as Cult UI Pro, Beste and Shadcnblocks.
- **Reuse:** a listing proves nothing about quality or licence; check the original publisher.

### Kobra — component anatomy
[Input OTP](https://kobra.systems/components/input-otp) · [Chart](https://kobra.systems/components/chart)
- **Use for:** OTP inputs, chart legends and compact data presentation.
- **Reuse:** mixed; Input OTP is free, chart source is Pro-gated (Recharts/Evil Charts). Verify per component.

### Great UI — buttons and visual finish
[Catalogue](https://www.great-ui.com/components)
- **Use for:** button hierarchy (primary/secondary/outline/ghost/destructive/loading), cards, accordion, timelines.
- **Reuse:** unclear. The component page says MIT but the repository has custom redistribution terms; resolve before copying. Sampled button code removes focus outlines; restore visible focus.

### Bencho — interactive blocks
[Bench](https://bencho.dev/) · [Licence](https://bencho.dev/licence)
- **Use for:** about 30 blocks, e.g. slide to confirm, inline confirm, assignees, selection and reorder lists, command bar, pull to refresh, checklist, range dial, progress ticks, wheel, drag stepper, liquid toggle.
- **Reuse:** the clearest licence here. MIT, no attribution on the interface, keep the copyright notice. Excluded: the site, the Bencho name and goat mark, block photos, third-party marks and the Maison Neue font. The Code pane needs a free account and the framework is unconfirmed, so plan a port, not a paste. Gestures need a plain button fallback.

### UImaxxing — dark product components (by Yogi Suria, Suria Design)
[Library](https://uimaxx.ing/) · [Design system](https://uimaxx.ing/design-system) · [Pro](https://uimaxx.ing/pro)
- **Use for:** 122 components in one consistent dark system (plus a light theme) across 16 sections: Prompt & Conversation, Agentic & Developer Tools, Markets & Finance, Protocol & Data, Prediction Markets, Product Surfaces, Settings & Account, Pricing & Plans, Commerce & Callouts, Buttons & Actions, Toggles & Controls, Loaders & Progress, Dot Matrix Loaders, Carousels & Showreels, Kinetic Type & Posters, Palettes & Pickers.
- **Install:** base stylesheet first, `npx shadcn@latest add https://uimaxx.ing/r/uimaxxing.json` (React + Tailwind v4, `clsx`, `tailwind-merge`); it defines the tokens, fills, stroke tiers and motion keyframes the components use.
- **Reuse:** 75 free; the 48 animated components are Pro ($50 once, no seats, no expiry). Free to use, modify and ship in commercial products; not for republishing as a component library or as ML training data. Code carries a copyright header and provenance mark; keep them.

## Motion

### Transitions.dev — CSS recipes for UI state changes
[Catalogue](https://transitions.dev/) · [Skill](https://transitions.dev/skill.html) · [Repository](https://github.com/Jakubantalik/transitions.dev) · [Terms](https://transitions.dev/terms.html)
- **Use for:** menu/dialog opening and closing, panel reveals, tab indicators, toasts, tooltip timing, accordion expansion and loading-to-content transitions. Useful for consistent motion in operational apps.
- **Stack/access:** copy/paste CSS with optional React examples; optional agent skill and CLI. CSS recipes use semantic variables, namespaced selectors and reduced-motion guards. Select subtle recipes and adapt to existing markup; no framework migration required.
- **Reuse:** custom terms permit modifying and shipping free or legitimately accessed Pro snippets in unlimited personal/commercial products. Republishing the collection or a substantial part as a competing library, template pack or component kit is prohibited. The CLI/Refine tooling is MIT separately; do not label transition snippets MIT. Pro requires paid access; downloaded snippets remain licensed after cancellation.
- **Adoption:** use motion to explain state changes; preserve immediate response, visible focus and reduced-motion support. Refine is optional beta tooling, not required for using snippets. Checked 26 Sep 2026.

### OriginKit — animated components, sections, templates
[Catalogue](https://www.originkit.dev/) · [Usage terms](https://www.originkit.dev/docs/licensing)
- **Access:** MCP — `mcp__originkit__search`, `list_components`, `get_component`, `fetch`. `list_components` returns about 100k characters; save it and grep, never read it whole.
- **Use for:** reveals, carousels, magnetic buttons, loaders, galleries, text effects; `pricing-01/02/03` sections. Motion-based; React/Next/Tailwind.
- **Reuse:** free and paid items; end-product use is allowed but redistributing components, templates or assets is not.

### beUI — Motion + Tailwind components (by Saurabh Chauhan)
[Library](https://beui.dev/) · [Agent guide](https://beui.dev/docs/ai-agents) · [Repository](https://github.com/starc007/ui-components) · [Pro](https://pro.beui.dev/)
- **Use for:** 125 animated components (React 19, Tailwind 4, Motion) in four groups: motion primitives (morphing modal, toast stack, dock, tabs, bottom sheet, drawer, range slider, wheel picker, View Transition theme toggle), blocks (command palette, dynamic island, OTP input, swipeable list, availability scheduler, notification stack), AI agents (message, prompt input, approval card, tool result, streaming response, citations, agent activity) and charts (funnel, bump, composition, heat calendar, order book, liquidity heatmap).
- **Install:** `npx shadcn@latest add @beui/<slug>`. Components use shadcn semantic colour classes, so they inherit the project's theme.
- **Access:** hosted MCP at `https://mcp.beui.dev/mcp` — `mcp__beui__*` (list, search, get component, get install command). Plain endpoints: `/llms.txt`, `/r`, `/r/{slug}/raw`.
- **Reuse:** the free library is MIT. Pro (premium blocks, illustrations, templates) is $129/year or $179 lifetime.

### Annnimate — GSAP animated components
[Animations](https://annnimate.com/animations)
- **Use for:** Card Fan, Curtain/Scale/Wipe sliders, morphing tabs/select/accordion, detail drawer, page transitions, shaders. React, Vue or vanilla; copy-paste, no CLI.
- **Reuse:** first component free, the rest paid. Fits projects already on GSAP.

### Componentry — Motion-based React components
[componentry.dev](https://componentry.dev/)
- **Install:** `npx shadcn@latest add @componentry/<component-name>`.
- **Use for:** magnetic dock, matrix rain, scroll velocity, magnet lines, dither and animated gradients, image ripple, wall of love.

### Moumen Lab — interactive components
[Components](https://lab.moumen.dev/components)
- **Install:** `npx moumenlab add <component>`.
- **Use for:** nested menu, OTP input, file-upload staging, schedule builder, command palette, morphing checkout, drag to reorder, mention popover, inertial wheel list.

### Morphicons — icon transitions
[Playground](https://www.morphicons.com/) · [Technical overview](https://www.morphicons.com/llms.txt)
- **Use for:** state changes that merit feedback (show/hide password, copy → done, theme toggle).
- **Reuse:** MIT engine with a vanilla JS driver and framework bindings. Needs stroke-centreline icons; filled glyphs don't morph, and not every outlined Phosphor icon will. The reduced-motion default is `never`; set it explicitly.

## Icons and charts

### Phosphor Icons — icon family
[Browser](https://phosphoricons.com/)
- Six weights (Thin to Duotone). MIT.

### Bklit — chart components
[Docs](https://bklit.com/docs) · [Studio](https://bklit.com/studio) · [Source](https://github.com/bklit/bklit-ui)
- **Use for:** time series, bar, funnel and heatmap charts with legends, tooltips, axes and brushes. Keep exact values and a readable data alternative.
- **Reuse:** chart components MIT (React/shadcn); Studio is beta with separate proprietary terms.

## Studied designs

Single designs found on social posts or live sites and studied as references. Each entry says what the pattern is good for in any product; what was proposed for a specific project stays in that project's study.

### Arbling — AI store-visibility dashboard concept (by @uiuximran)
[Threads post](https://www.threads.com/share/BATPfkvG7k)
- **What it is:** a 23-second video of a Figma concept, posted 21 Nov 2026. It is a light SaaS dashboard that shows online shops how AI assistants see them. Screens: scan report, home dashboard, plan picker, confirm step, success screen. No demo, template, source or price exists.
- **Use for:**
  - confirm steps that name the change, list the figures, say when it takes effect, and label the button after the outcome;
  - a one-row step strip with a result on each step;
  - a checklist with a pass mark on each row and one plain verdict line;
  - issue lists that carry the value at stake beside the count;
  - a reference figure beside a rate.
- **Don't copy:**
  - count-up numbers on load (it shows 0 before the data arrives);
  - a "score out of 100" ring;
  - upgrade and lock screens;
  - brand-logo chips.
  Its confirm card also says $542/year while its total says $948/year. The figures in a summary must be the ones actually submitted.
- **Reuse:** reference only; the design belongs to its maker, with no rights to its images or layout.

### Lonser — AI career-agent landing page concept (by @uisabor)
[X post](https://x.com/uisabor/status/2126605560967831902)
- **What it is:** a still image of a landing-page concept, posted 28 Nov 2026. It shows a hero and one feature section for an AI agent that matches people to jobs. The designer says in the replies that it is their original work. Lonser is not a real product; no live site, demo, source or price exists.
- **Use for:**
  - a strict two-colour palette (cobalt blue and warm sand) with one small accent;
  - one textured, hand-made-looking illustration that carries the product idea, instead of 3D shapes or glow;
  - a hero whose illustration becomes the next section's background, so the sections flow without a hard break;
  - explaining an agent by showing it: a chat card in the centre, with lines out to example questions on one side and their results on the other;
  - product mock-ups drawn in the brand's own colours;
  - emphasis in a headline by mixing two weights of one colour.
- **Don't copy:**
  - low-contrast small text on the sand background, and faded decorative pills;
  - real companies' logos as placeholder customers;
  - rough copy ("Start for Now!", a "Write down" input placeholder) and an agent name ("Fanora") that doesn't match the brand.
- **Build note:** everything except the illustration is plain HTML and CSS. The grainy spiral needs a custom illustration or a dithering effect (Componentry has dither components).
- **Reuse:** reference only; the design belongs to its maker, with no rights to its images or layout.

### Browserbase — browser infrastructure for AI agents
[Site](https://www.browserbase.com) · [Mobbin](https://mobbin.com/sites/sections/8616612a-cd9d-478e-969c-a11502c3d35b)
- **What it is:** a live landing page, checked 30 Nov 2026. A centred headline on an orange highlight bar sits above a pixel-dithered mountain range that fills the bottom of the hero, under a pale, pixel-noise sky. Found while looking for sites like Lonser; it is the closest in layout.
- **Use for:**
  - a centred headline above a wide landscape that fills the lower half of the hero;
  - dithering as the texture, a pixel version of grain;
  - one highlight colour behind the headline instead of coloured text.
- **Don't copy:** the mountains use five or more colours, so it is busier than a strict two-colour palette.
- **Reuse:** reference only; the design and imagery belong to Browserbase.

### Vizcom — AI design tool for product designers
[Site](https://www.vizcom.com) · [Mobbin](https://mobbin.com/sites/sections/ea8b50e2-1c36-4925-bf02-59d901080f1a)
- **What it is:** a live landing page, checked 30 Nov 2026. Rough pencil sketches (a jacket, a car on a grid, a chair) sit in a carousel behind an oversized "Make it real" headline on warm grey paper. Blue appears only on the main buttons.
- **Use for:**
  - illustrations in the product's own medium (sketches for a sketching tool);
  - a headline and drawings that overlap;
  - keeping colour for the main action only.
- **Don't copy:** the headline runs off the edge and behind the drawings. It only works because it is two short words.
- **Reuse:** reference only; the design and sketches belong to Vizcom.

### Greptile — AI code reviewer
[Site](https://www.greptile.com) · [Mobbin](https://mobbin.com/sites/sections/18ef51c5-a6ee-4562-925c-d57fd0f1284d)
- **What it is:** a live landing page, checked 30 Nov 2026. A halftone-printed lizard with a thin green outline bleeds off the right edge, on light grey with a faint dotted grid. A heavy dark-slate headline, monospace labels and one green accent complete it.
- **Use for:**
  - a halftone (dot-screen) image as the only illustration;
  - one accent colour carried through the announcement bar, the image outline and the main button;
  - monospace for small labels next to a heavy sans headline.
- **Reuse:** reference only; the design and imagery belong to Greptile.

### illoca (Plamo) — agentic 3D modelling workspace
[Site](https://illoca.com) · [Mobbin](https://mobbin.com/sites/sections/a89d4adb-7da0-49a9-bbd6-3afdd2242aa2)
- **What it is:** a live landing page, checked 30 Nov 2026. Cream graph paper with cobalt blue and one orange accent, the closest palette to Lonser. Sections open with folder-style tabs, features sit on numbered index-card panels, and small handwritten-style coordinates sit in the corners.
- **Use for:**
  - blue and orange on cream;
  - paper metaphors (graph paper, folder tabs, index cards) to mark sections;
  - a soft dark-grey headline instead of black.
- **Don't copy:**
  - the dark product video in the hero, which breaks the paper feel;
  - grey text on the sand panels without checking its contrast.
- **Reuse:** reference only; the design belongs to illoca.

### Hermes Agent — open-source AI agent (by Nous Research)
[Site](https://hermes-agent.nousresearch.com) · [Mobbin, earlier blue version](https://mobbin.com/sites/sections/e9c68c38-072b-403d-8888-26042d246b35)
- **What it is:** a live landing page, checked 30 Nov 2026. An engraved classical figure with many arms holds strands of lines that burst outward, beside a tall, narrow headline and an install-command box. It is dark navy with silver engraving now; Mobbin's earlier capture shows the same page in electric blue and white with a serif headline, which is closer to Lonser's two-colour feel.
- **Use for:**
  - an engraving or etching as the hero image;
  - the install command in the hero of a developer product;
  - a page in one strong blue with white line art (the earlier version).
- **Reuse:** reference only; the design and artwork belong to Nous Research.

### Heron AI — AI agent for design tools, concept (by Bearplus agency)
[Mobbin](https://mobbin.com/sites/sections/76dab96c-c33d-4d52-944b-7d32dc2274fa)
- **What it is:** a concept site, seen only in Mobbin's capture; the page itself says Bearplus made it. An etched drawing of a modernist house with bare trees sits on cream paper, framed by thin grid lines, crop marks and coordinates, with one red accent and a bold uppercase headline. No live site was found (30 Nov 2026).
- **Use for:**
  - technical-drawing details (crop marks, coordinates, thin grid lines) as decoration;
  - one red accent on cream;
  - a single detailed drawing as the whole hero.
- **Reuse:** reference only; the design belongs to its maker, with no rights to its images or layout.
