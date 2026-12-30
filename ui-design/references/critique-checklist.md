# Critique Checklist & Subtraction Pass

Run this 6-pass audit before finishing any designed, built, or refactored UI. Check the screen at real content density—with long strings, empty states, and dark mode if supported. When the environment supports rendering screenshots, inspect desktop and mobile screenshots rather than relying solely on code.

---

## Pass 1: Subtract First ("Critique it, then delete more")
- [ ] Every card/container holds related content that needs grouping—no box-in-a-box nesting or single-item card wrappers.
- [ ] Borders and horizontal dividers removed wherever whitespace (`20px–32px`) or a subtle surface shift already separates groups.
- [ ] Subtitles that merely paraphrase the heading above them are deleted.
- [ ] Icons that restate an obvious adjacent label are deleted.
- [ ] Redundant buttons, duplicate links, and unsolicited filler widgets/stats are removed.
- [ ] No decorative `01 / 02 / 03` numbering on non-sequential lists, and no uniform SaaS-card chopping where plain whitespace works.
- [ ] **Squint Test passes**: focal point, primary action, and 2–3 main groups remain obvious when blurred.

## Pass 2: Anti-Slop & Visual Hierarchy
- [ ] **No colored left borders** (`3px–4px` accent stripes) on cards, callouts, or rows.
- [ ] No rainbow KPI cards, gradient headlines, glow blobs, or decorative icon boxes on every list item.
- [ ] Boldness spent in at most one focal element; no single-word accented headlines, all-caps eyebrow spam, `→` appended to every link/button, or unrequested AI aesthetic presets.
- [ ] At most **one solid primary button** per operational area (header, modal footer, card).
- [ ] **Badges are for exceptions only**—normal/healthy rows use muted plain text or nothing; max 1–2 badges per row.
- [ ] Neutral-first color balance (~90/9/1); dark mode elevates via lighter surfaces + `1px` borders, not drop shadows alone.
- [ ] Typography calibrated: size-tuned unitless `line-height` and tracking, `45ch–65ch` prose measure, `text-wrap: balance`/`pretty`, inline mono `~0.9em`, no `line-height: 1` + `overflow: hidden` clipping.
- [ ] Spacing aligns to the `4px`/`8px` grid; headings sit closer to their own content than the block above; nested radii are concentric.

## Pass 3: Interactions & Overlays
- [ ] **Full row clickable** on list items, table rows, menu rows, and option cards; native Cmd/Ctrl-click, text selection, and secondary controls (`z-index`) work properly.
- [ ] **Never nest modals**—strictly one overlay layer max; lighter mechanisms (inline, popover, popconfirm, drawer/sheet, page) used where appropriate.
- [ ] Forms have visible labels, validate on `blur`, clear errors live on `input`, preserve typed values on error, and mark only the rarer required/optional state.
- [ ] Destructive actions match their blast radius (`Undo` toast / `Popconfirm` / single `Modal` / type-to-confirm).
- [ ] Motion stays fast (`100–300ms`, exits faster than entrances), animates `transform`/`opacity` only, answers user actions (no scattered scroll fade-up on every section or hover lift on static cards), and honors `prefers-reduced-motion`.

## Pass 4: Layout Stability, Loading & Edge States
- [ ] **Zero layout shift (CLS = 0)**: explicit media/chart dimensions or `aspect-ratio`, `scrollbar-gutter: stable`, `tabular-nums`, and hover/selected/loading states that never alter box width or height.
- [ ] **One calm skeleton** per loading region matching final height, delayed `150ms–250ms` (minimum `300ms` display once shown), keeping loaded shell interactive.
- [ ] All states covered: empty (first-run vs. zero filter results vs. cleared), inline/section error with retry, stale/offline if relevant, disabled, and long-text/number overflow (`min-width: 0`).
- [ ] URL preserves search, filters, sort, tab, and pagination where applicable.

## Pass 5: Plain Copy & Data Accuracy
- [ ] Plain, active, jargon-free copy; zero welcome fluff, raw HTTP codes, or blaming error messages.
- [ ] Verb + noun CTAs match destination modal/page titles (`Invite member` → `Invite member`), and keep verb continuity end-to-end (`Publish` → `Published`).
- [ ] Controls use the user's mental model over internal architecture; errors never apologize (`Oops!`/`Sorry!`); copy uses realistic domain content.
- [ ] One canonical term per concept; sentence case; no trailing periods on titles/buttons; no exclamation marks.
- [ ] Numbers, currency, dates, and counters use `tabular-nums` and are right-aligned in tables; missing values render as muted `—` (never `null`/`undefined`/`NaN`).

## Pass 6: Accessibility & Device Fit
- [ ] Native semantics first (`<button>`, `<a href>`, `<label for>`, landmarks, heading order).
- [ ] Contrast meets WCAG AA (`4.5:1` normal text, `3:1` large text & UI controls/borders); color is never the sole indicator.
- [ ] Clear `:focus-visible` rings; sticky chrome doesn't obscure focused items; full keyboard navigation (`Tab`, `Enter`/`Space`, arrows, `Escape` closing top layer and restoring focus).
- [ ] Mobile/touch ready: `44×44pt` (iOS) / `48×48dp` (Android) / `44×44px` (web) targets with `>=8px` gap, hover styles gated behind `@media (hover: hover)`, no hover-only actions, `100dvh`/`svh`, `env(safe-area-inset-*)`, virtual keyboard clearance, 200% zoom reflow.

---

## Review Output Format

When reviewing an existing UI (code, screenshots, or design spec), report findings concisely in three groups—skip minor taste debates:

```markdown
### Delete / Simplify
- **[Area / component]** — What to remove and why (e.g., nested card, normal-state `Active` badges, redundant subtitle).

### Fix (High Impact)
- **[Area / component]** — Concrete defect (CLS trigger, nested modal, missing contrast, unclickable row, broken error state) + exact fix.

### Polish
- **[Area / component]** — Tight optical, copy, or spacing improvement (tabular-nums, concentric radius, heading proximity, plain label).
```

Always end by naming the **single highest-leverage deletion or simplification** if the user can only change one thing.
