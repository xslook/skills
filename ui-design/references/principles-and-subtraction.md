# Principles & Subtraction

Modern software looks quiet because someone deleted half the chrome. Before designing a screen, study real shipped products, ban common clutter patterns, and finish with a deliberate subtraction pass.

---

## 1. Study Real Apps

Never draw inspiration from Dribbble shots, landing-page mockups, or generic generated templates. They optimize for screenshots—not daily use, edge cases, long strings, or empty states. Study products people actually live in:

| Product | What to Study |
| :--- | :--- |
| **Linear** | Keyboard-first flows, quiet list rows, dense hierarchy via weight/color instead of borders, restraint in status indicators |
| **Stripe Dashboard** | Crisp financial tables, `tabular-nums` alignment, calm filter bars, clear empty/error states, restrained semantic color |
| **Apple iOS / macOS Settings** | Grouped inset rows, spacing over clutter, plain toggle descriptions, predictable back navigation, native sheet ergonomics |
| **GitHub** | Dense information architecture, URL-synced filters, practical mobile adaptation, accessible keyboard shortcuts |
| **Notion** | Invisible chrome until hover/focus, progressive disclosure, inline editing, low visual noise around user content |
| **Vercel** | Clean deployment logs, exception-driven status display, crisp monochrome palette, sharp alignment and monospace discipline |
| **Raycast** | Instant feedback, single focal input, crisp keycap hints, zero decorative padding, predictable keyboard escape/return |
| **Slack** | Clear unread/mention hierarchy (counts as exceptions), responsive multi-pane transitions, direct inline reactions/actions |

**How to study**: Don't copy brand colors or logos. Inspect how the app solves *one concrete problem*: row height, how many actions are visible before hover, how missing values render, where a form puts validation errors, and what gets omitted on mobile.

---

## 2. Visual Clutter & AI-Slop Ban List

Generic UIs share unmistakable tells. Avoid all of them:

| Pattern to Ban | Why It Hurts | Use Instead |
| :--- | :--- | :--- |
| **Colored left borders** (`border-left: 3px/4px solid <accent>`) on cards, callouts, or list rows | Loud stripe cliché that flattens hierarchy and fights real status cues | `1px` neutral border, subtle surface tint, small inline icon, or a `6px–8px` dot for actual status |
| **Card inside a card** | Nested borders double padding, create box soup, and shrink usable width | One outer container; separate inner groups with whitespace (`20px–32px`) or a single subtle hairline |
| **Rainbow KPI tiles** | Saturated fills on every stat scream equally so nothing stands out | Neutral surface, strong `tabular-nums` figure, quiet delta text; reserve color for true anomalies |
| **Gradient headlines & glow blobs** | Distracts from content and ages immediately outside narrow launch moments | Solid high-contrast primary text on a calm canvas |
| **Divider spam** | Horizontal rules after every row turn lists into spreadsheets | Proximity spacing (`4px–8px` inside a group, `20px–32px` between groups); keep dividers for dense tables or major region splits |
| **Decorative icon boxes** | Wrapping every list item's icon in a colored rounded square adds visual noise | Bare `16px–20px` single-weight icon in muted color, or drop the icon when the label is already clear |
| **Unsolicited filler widgets** | Fake sparklines, welcome banners, or "quick stats" invented to fill space | Empty calm space or a focused single prompt when no real data earns a card |
| **Badge walls** | Stamping `Active`, `Published`, `OK`, `Verified` pills on every healthy row | Exception-only badges (see [components-and-states.md](./components-and-states.md#1-badges-are-for-exceptions)) |
| **Decorative numbered markers** (`01 / 02 / 03`) on non-sequential lists | Visual structure encodes information; fake numbering pretends unrelated items are steps | Reserve numbers strictly for real sequences (steps, timelines, rankings) |
| **Identical SaaS-card kit** | Chopping unrelated content into identical rounded boxes with one uniform radius and `rgba(0,0,0,.1)` shadows | Vary grouping by hierarchy—plain layout, whitespace, and subtle surface shifts over identical card grids |
| **Template chrome & typography tics** | Tracked-out `ALL-CAPS` eyebrows above every heading, single-word colored/italicized headline gimmicks, `→` on every link/button, monospace on small non-code labels, and reflexive `A · B · C` dot chains | Sentence-case headings without filler eyebrows, plain links/buttons, proportional `tabular-nums` for numbers, and clean spacing |

---

## 3. Ground in the Subject & Spend Boldness Once

- **Use real domain substance**: Ground palette, hierarchy, and copy in the product's actual subject, audience, and real content—never filler metrics or invented placeholder fluff.
- **Avoid unrequested AI presets**: Follow explicit user/brief direction when given (always wins). Where an axis is open, make a deliberate choice instead of defaulting to recurring templates—such as warm cream (`#F4F1EA`) + high-contrast serif + terracotta (`#D97757`), or near-black + single neon acid-green/vermilion.
- **Spend boldness in one place**: Let one focal element carry visual weight and keep everything around it quiet and disciplined.
- **One primary action per operational region**: A header, modal footer, or card gets at most one solid primary CTA. Secondary actions use outline, subtle fill, or ghost/text styles.
- **One or two hierarchy levers at a time**: You have four levers—size, weight, color, and space. Never pull all four on the same element. A `14px` section heading separated by `24px` above and `6px` below with `font-weight: 600` beats a huge bold colored underlined header.
- **Earn every pixel**: Before adding a border, icon, subtitle, shadow, or badge, name the user question it answers. If it repeats adjacent text or "just makes it look designed," cut it.

---

## 4. The 5-Layer Subtraction Pass ("Critique it, then delete more")

Do not stop when a screen "looks complete." Run this exact order from coarsest to finest and delete aggressively:

1. **Containers & wrappers**: Remove outer cards that wrap a single element. Flatten nested cards into whitespace-separated sections on one surface.
2. **Borders, dividers & shadows**: Drop borders wherever spacing or a subtle surface shift already separates groups. Delete redundant hairlines between rows that have clear vertical rhythm.
3. **Badges, icons & pills**: Strip normal-state badges (`Active`, `Success`, `Default`). Remove icons that merely restate an obvious word (e.g., a mail icon next to a column titled "Email").
4. **Words & subtitles**: Delete intro sentences that paraphrase the page heading ("Manage your team members and permissions here" beneath **Team**). Shorten multi-word labels to 1–3 crisp words.
5. **Redundant controls**: Collapse duplicate buttons, move rare actions into a `...` menu or popover, and hide advanced filters until requested.

### Two Quick Verification Tests
- **The Squint Test**: Blur your eyes until text becomes gray bars. You should instantly see the focal point, the primary CTA, and 2–3 clear groups—not a uniform grid of competing boxes and pills.
- **Content-to-Chrome Check**: Compare pixels spent on user data/actions versus boxes, borders, icons, labels, and empty chrome. If chrome dominates, run another subtraction pass.
