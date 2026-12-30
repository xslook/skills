# Foundations: Type, Color, Space & Icons

Consistent visual foundations eliminate guesswork and keep UIs sharp across light/dark modes, desktop/mobile viewports, and any framework.

---

## 1. Typography

- **Font stack**: Default to native OS system fonts (`ui-sans-serif, system-ui, -apple-system, ...`) and system monospace (`ui-monospace, SFMono-Regular, ...`) for instant paint, zero layout shift, and native feel. If a brand requires web fonts, use **1 family** (or at most **2 clearly distinct families**—never 3+ or arbitrary swaps).
- **Scalable units**: Use `rem` on the web (never lock root font size below `16px`), Dynamic Type text styles on iOS, and `sp` on Android.

### Type Scale & Size-Tuned Metrics

Use unitless `line-height` and optical `letter-spacing` matched to font size—never a flat `1.5` and `0em` everywhere:

| Role | Size | Line Height | Tracking | Weight | Typical Use |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Display** | `2rem–3rem` (`32px–48px`) | `1.08–1.15` | `-0.025em` to `-0.03em` | `600–700` | Marketing hero, executive total |
| **Page Title (H1)** | `1.5rem–1.875rem` (`24px–30px`) | `1.2` | `-0.02em` | `600` | Top-level view title |
| **Section Title (H2)** | `1.125rem–1.25rem` (`18px–20px`) | `1.25–1.3` | `-0.015em` | `600` | Card header, modal/drawer title |
| **Body / Default UI** | `0.875rem–1rem` (`14px–16px`) | `1.45–1.55` | `0em` | `400` | Inputs, tables, lists (`14px` dense apps, `16px` reading/mobile web) |
| **Secondary / Meta** | `0.75rem–0.8125rem` (`12px–13px`) | `1.35–1.45` | `0em` | `400–500` | Captions, helper text, timestamps, compact controls |
| **Micro / Kicker** | `0.6875rem–0.75rem` (`11px–12px`) | `1.3` | `+0.06em` to `+0.08em` | `500–600` | Rare uppercase group headers, `kbd` hints |

### Typographic Craft Rules
- **Weight discipline**: Use `400` for body/values, `500` for interactive labels and column headers, `600` for headings and emphasis. Reserve `700` strictly for display figures or marketing headlines.
- **Tabular numerals**: Apply `font-variant-numeric: tabular-nums` on every number in tables, KPIs, prices, counters, timers, and pagination so digits align vertically and never jitter when values change.
- **Prose measure**: Constrain readable UI prose to `45ch–65ch` (descriptions, empty states, alerts); keep `<80ch` as the outer ceiling for editorial/serif reading blocks. Full width is only for tables, charts, and canvases.
- **Serif calibration**: When using a serif body face, give it slightly looser `line-height` than sans-serif (e.g., `1.55–1.65`); serif strokes carry readers comfortably across slightly wider lines.
- **Typographic restraint**: Avoid all-caps labels as a default, avoid accenting a single word inside a headline with italic or a second color, and reserve monospace for code, IDs, and hashes (use proportional UI fonts with `tabular-nums` for ordinary numbers).
- **Line wrapping**: Apply `text-wrap: balance` to headings and short titles, and `text-wrap: pretty` to body paragraphs. Keep UI copy left-aligned (avoid `text-align: justify` in narrow containers).
- **Inline monospace**: Size inline code slightly smaller (`~0.9em`) so wide monospace glyphs match surrounding proportional x-height.
- **Descender safety**: Never combine `line-height: 1` with `overflow: hidden` on buttons, tabs, inputs, or badges—`g`, `p`, `q`, and `y` will clip. Use `line-height >= 1.2` or explicit vertical padding.

---

## 2. Color & Surface Hierarchy

Follow a **90 / 9 / 1** visual budget: ~90% quiet neutral surfaces and text, ~9% secondary borders/tints/muted metadata, ~1% saturated accent or status color.

### Semantic Token Roles

Define semantic tokens—not raw hex values in components—so light/dark modes and brand themes swap cleanly:

| Layer | Tokens | Purpose |
| :--- | :--- | :--- |
| **Surfaces** | `--canvas`, `--surface`, `--surface-raised`, `--surface-sunken` | Page background, cards/panels, popovers/modals, recessed wells/inputs |
| **Text** | `--text-primary`, `--text-secondary`, `--text-muted`, `--text-disabled` | Core content, descriptions/labels, placeholders/missing `—`, inactive states |
| **Borders** | `--border-subtle`, `--border-default`, `--border-strong` | Hairlines/table rows, cards/inputs, active/focus boundaries |
| **Accent** | `--accent`, `--accent-hover`, `--accent-foreground`, `--accent-subtle` | Single primary action, active indicator, selection tint |
| **Status** | `--danger`, `--warning`, `--success`, `--info` (+ `*-subtle`, `*-border`) | Real state exceptions only—never decoration |

Prefer **OKLCH** when defining custom palettes so lightness steps remain perceptually uniform across hues.

### Dark Mode Principles
- **Elevation via lightness, not shadows**: Drop shadows disappear on near-black canvases. Step surfaces slightly lighter as elevation rises (`canvas` darkest → `surface` → `surface-raised` → `popover/modal` lightest) paired with crisp low-opacity `1px` borders.
- **Avoid pure `#000` + `#fff` glare** on desktop dashboards unless intentionally matching OLED mobile UI; soft off-white text (`~92%–96%` lightness) reduces halation.
- **Tame saturation**: Slightly desaturate accent and status fills on dark surfaces so they remain readable without vibrating.

### Contrast & Non-Color Redundancy
- **WCAG 2.1 AA minimum**: `4.5:1` for normal text, `3:1` for large text (`>=24px` regular or `>=18.66px` bold) and interactive UI boundaries/icons/focus rings.
- **Never use color alone**: Always pair status color with text, shape, or icon (e.g., error icon + `"Failed"`, chart series dashed vs. solid line or direct label).

---

## 3. Spacing, Radius & Elevation

- **4px / 8px spatial grid**: Stick to predictable steps (`4, 8, 12, 16, 20, 24, 32, 40, 48, 64px`). Eliminate arbitrary off-grid nudges like `7px`, `11px`, or `19px` unless fixing a concrete optical glitch.
- **Law of Proximity**:
  - Intra-group spacing (label ↔ input, title ↔ description): `4px–8px`.
  - Inter-group spacing (field ↔ field, settings group ↔ group): `20px–32px`.
  - **Heading proximity**: Place headings closer to the content they introduce than to the content above (e.g., `24px` above, `6px–8px` below).
- **Concentric corner radii**: Match nested radii mathematically so corners curve in parallel:
  `innerRadius = max(0, outerRadius - padding)`.
  Example: a `12px` card with `8px` padding holds `4px` inner buttons/thumbnails—never `12px` inside `12px` with fat uneven corners.
- **Elevation restraint**: In light mode, use subtle multi-part shadows (tiny contact shadow + soft ambient shadow) only on elements that truly float (menus, popovers, dialogs, sticky bars). Keep flat cards bordered with a `1px` subtle hairline or separated by background shift alone.

---

## 4. Iconography & Media

- **One icon set, one stroke weight**: Pick a single crisp family (e.g., Lucide, SF Symbols, Material Symbols) and stay consistent (`1.5px` or `1.75px` stroke at `16px–20px`). Never mix filled, duotone, and thin-outline icons in the same toolbar.
- **Optical alignment**: Vertically center icons with the first line's cap-height/x-height—not the middle of a multi-line paragraph. Add `flex-shrink: 0` so icons never squash.
- **Explicit sizing**: Always set `width`/`height` or `aspect-ratio` on images, videos, and media slots (see [layout-and-stability.md](./layout-and-stability.md#1-zero-layout-shift)). Use `object-fit: cover` for cropped photography and clean neutral initials for missing avatars.
