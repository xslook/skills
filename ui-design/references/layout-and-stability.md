# Layout & Stability

Good layout disappears. Content reads in one clear path, containers match their job, and nothing jumps while loading, hovering, or switching states.

---

## 1. Zero Layout Shift

Every unexpected jump breaks reading focus and causes misclicks. Engineer stability from the start:

| Cause of Shift | Fix |
| :--- | :--- |
| Images, videos, embeds, charts loading without height | Set explicit `width`/`height` or `aspect-ratio` before content arrives |
| Hover/active state changing `font-weight` (`400` → `600`) | Keep weight stable on hover/active tabs, or reserve bold width via a hidden `::before` pseudo-element (`content: attr(data-text); font-weight: 600; height: 0; visibility: hidden; overflow: hidden`) |
| Selected state swapping `border-width` (`1px` → `2px`) | Keep border width constant and change color only, or draw the extra ring with `box-shadow` / `outline` |
| Live counters, prices, timers, pagination shifting | Apply `font-variant-numeric: tabular-nums` and right-align numeric columns |
| Page jumping horizontally when a modal locks scroll or content height toggles | Set `scrollbar-gutter: stable` on the primary scroll container |
| Loading spinners replacing button labels of different width | Keep button label in flow with `visibility: hidden` (or `opacity: 0`) and center the spinner via `position: absolute` |
| Async validation messages jumping submit buttons down | Reserve a single-line error slot below inputs where tight, or expand downward cleanly without shifting controls above the cursor |
| Skeleton placeholder shorter/taller than real data | Size the single skeleton container to match the final component's height/aspect ratio |
| Web font swap reflow | Default to system fonts; for custom self-hosted fonts, match fallback metrics with `size-adjust`, `ascent-override`, and `descent-override` |

```css
/* Minimal layout-stability baseline */
html {
  scrollbar-gutter: stable;
}

.media-frame {
  aspect-ratio: 16 / 9;
  width: 100%;
  object-fit: cover;
}

.numeric {
  font-variant-numeric: tabular-nums;
}

/* Sticky header target clearance (WCAG 2.2 Focus Not Obscured) */
[id] {
  scroll-margin-top: calc(var(--header-height, 56px) + 16px);
}
```

---

## 2. Width & Alignment Discipline

Match container width to the content's cognitive task—never stretch everything to `100%` of a 27" monitor:

| Content Type | Max Width | Why |
| :--- | :--- | :--- |
| **Readable prose / help text / docs** | `45ch–65ch` | Prevents eye fatigue tracking back to the left margin |
| **Single-column forms & settings** | `560px–640px` | Keeps label, input, and helper hint in one glance |
| **Focused modal** | `400px–560px` | Keeps blocking decisions tight and scannable |
| **Standard app workspace** | `1200px–1440px` | Balances breathing room with information density |
| **Data tables, boards, maps, canvases** | Fluid (`100%` with sane page padding) | Uses horizontal space to reduce scrolling/truncation |

- **Align to shared vertical edges**: Keep page title, section headers, and primary content edge aligned along one clean left axis. Minimize random indentation steps.
- **Prevent flex/grid blowout**: Set `min-width: 0` on flex and grid children that contain truncating text, code blocks, or scrollable tables.
- **CSS specificity hygiene**: Keep selector specificity flat and predictable (e.g., `@layer` or single-class component selectors) so competing section vs. element rules don't silently cancel spacing or padding.

---

## 3. Common Surface Archetypes

Pick the simplest archetype that matches the task:

- **App Shell (Sidebar + Workspace)**: Use a fixed/collapsible sidebar (`220px–260px`) when an app has ≥5 top-level sections or nested navigation. On mobile, collapse to bottom tabs or a drawer. Keep header controls focused (title, 1–2 filters/search, at most one primary button).
- **Top-Bar Shell**: Best for focused tools with ≤5 top-level links or content-heavy products where full horizontal width helps.
- **Master-Detail / Split View**: Use for high-frequency triage (inbox, issues, logs, orders) so users keep list context while inspecting an item. Ensure keyboard up/down navigation and collapse gracefully to stacked navigation on mobile.
- **Settings Page**: Group related options under plain headings separated by `24px–32px` whitespace (skip horizontal dividers between every row). Be explicit about the save model—either instant toggle with quiet saved feedback, or a single sticky/bottom Save bar for batched edits. Never mix instant and batched saves unpredictably in the same card.
- **Clean Marketing / Content Page**: Open the hero with the most characteristic artifact of the subject (plain headline, real product UI, image, or focused interactive moment)—not a default "big stat + gradient accent" template. Follow with calm generous spacing, a crisp 2–3 column feature layout without decorative bloat, and a scannable footer. Skip fake social-proof counters, looping gimmicks, and floating badge confetti.

---

## 4. Navigation Discipline

- **Sidebar vs. Top Bar vs. Bottom Tabs**: Choose one primary navigation pattern per viewport. Don't stack a dense sidebar, a multi-row top bar, *and* secondary tabs all competing at once.
- **Breadcrumbs**: Show only when hierarchy depth is ≥3 levels (e.g., `Workspace / Billing / Invoices`). Don't add a breadcrumb to a flat top-level page.
- **URL as state**: Persist filters, search query, sort order, active tab, and pagination in the URL query string so reloads, shares, and browser Back/Forward behave reliably.
- **Current location cue**: Indicate the active item clearly with subtle surface tint + primary text weight/color—avoid thick colored left bars or oversized pill outlines.
