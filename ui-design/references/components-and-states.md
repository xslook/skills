# Components & States

Most mediocre UIs only design the happy path with 5 clean rows. Great UIs feel calm under load, quiet when everything is normal, and honest when empty or broken.

---

## 1. Badges Are for Exceptions

When every row displays a bright colored pill (`Active`, `Healthy`, `Published`, `OK`, `Verified`), badges become wallpaper and real problems hide in the noise.

| State | Render As | Example |
| :--- | :--- | :--- |
| **Normal / Expected / Default** | Plain muted text or **nothing at all** | `Active`, `Paid`, `Online`, `Standard` |
| **Exception / Needs Attention** | Quiet badge or status dot + label | `Failed`, `Overdue`, `Degraded`, `Blocked`, `Conflict` |
| **Actionable Count** | Small compact count badge (`tabular-nums`) | `3` unread reviews, `12` failing checks |
| **Explicit Non-Default Flag** | Subtle neutral/outline badge | `Beta`, `Deprecated`, `Draft`, `Admin` |

### Visual Restraint Rules
- Use quiet tinted surfaces with high-contrast text (or a `6px–8px` semantic dot next to plain neutral text). Never fill every pill with neon solid color.
- Maximum **1–2 badges per row/card**. If an item has 4 pills, promote the key fact to a column or drop the rest.
- Avoid all-caps screaming text inside pills; sentence case reads faster at small sizes.

---

## 2. Use One Skeleton & Honest Loading

Twelve shimmering micro-rectangles pretending to be every avatar, timestamp, badge, and link create visual anxiety—and usually fail to match the real layout anyway.

- **One calm skeleton per loading region**: Render a single cohesive placeholder block (or one quiet surface box per major card/section) matching the final content's outer height/aspect ratio so layout never shifts when data arrives.
- **Timing discipline**:
  - **Delay `150ms–250ms`** before showing any skeleton or spinner so fast cached responses render cleanly with zero flash.
  - **Minimum display `300ms`** once shown so slow-ish responses don't strobe on screen for 20ms.
- **Calm animation**: Use a subtle low-contrast opacity pulse (`0.5 ↔ 1.0`, ~`1.5s–2s` ease-in-out). Avoid harsh diagonal shimmer streaks, and disable motion under `prefers-reduced-motion`.
- **Keep shell interactive**: Never blank the whole app behind a full-screen spinner for a section reload. Keep navigation, header, and unrelated regions interactive.
- **No width-shifting button loaders**: When submitting, keep the button's label box intact (visually hidden) and overlay the spinner centered inside so the button doesn't shrink or jump.
- **When to use a spinner vs. skeleton**: Use one region skeleton for initial structural loads; use a compact inline spinner only for discrete user-triggered mutations (`Saving...`, `Exporting...`).

---

## 3. Complete State Matrix

Design every interactive surface against this checklist before calling it done:

| State | Requirement |
| :--- | :--- |
| **Default** | Calm hierarchy, scannable primary fact first, no excess chrome |
| **Hover** *(pointer devices)* | Subtle background/border lift; cursor matches behavior (`pointer` for links/actions) |
| **Active / Pressed** | Immediate visual/tactile confirmation (`scale(0.98)` or darker fill) |
| **Focus-visible** | Clear `2px` ring with offset (`>=3:1` contrast); never stripped |
| **Selected** | Persistent tonal fill or crisp border + `aria-selected`/`aria-checked` |
| **Disabled** | Muted contrast, `not-allowed`/disabled trait, no hover lift; explain *why* when blocking a key action |
| **Loading** | Delayed `150ms–250ms`, one calm skeleton matching final height, non-blocking shell |
| **Empty (First-run)** | Plain 1-line explanation + 1 direct CTA to create/import the first item |
| **Empty (Zero filter/search results)** | State which query/filter matched nothing + `Clear filters` button |
| **Empty (Cleared inbox)** | Quiet confirmation (`All caught up`)—no loud illustration or forced upsell |
| **Error (Inline / Section)** | Plain-language cause + actionable retry button inside the affected region |
| **Error (Full page)** | Clear recovery action (`Reload`, `Go back`); never raw stack traces or bare `500` |
| **Stale / Offline** | Quiet banner keeping cached data readable with last-updated time and retry |
| **Overflow / Long content** | Handle 80-char names, 0-char names, and huge numbers: `min-width: 0`, ellipsis + full text on hover/detail (or intentional multi-line wrap), never clip buttons or descenders |

---

## 4. Control Selection Guide

Choose the native control whose mental model matches the user's expectation:

| Need | Use | Avoid |
| :--- | :--- | :--- |
| Perform an action (`Save`, `Delete`, `Open menu`) | `<button>` | `<div onclick>` or `<a href="#">` |
| Navigate to a URL / route | `<a href>` | `<button>` swallowing Cmd/Ctrl-click |
| Instant on/off setting (applies immediately) | **Switch** | Checkbox requiring a hidden Save click |
| Choice submitted with a form or multi-select | **Checkbox** | Switch inside a batched form |
| 2–4 mutually exclusive view modes / short choices | **Segmented control** or **Radio group** | Dropdown hiding 2 options |
| Switching content panels at the same hierarchy level | **Tabs** | Using tabs for wizard steps or global nav |
| Selecting 1 from 5–20 options | **Select / Dropdown** | Long vertical radio wall |
| Selecting 1 from >20 options | **Searchable Combobox** | Unsearchable native select with 200 items |
| Brief non-critical confirmation (+ optional `Undo`) | **Toast** (auto-dismiss `4s–6s`, pause on hover) | Hiding critical errors that users need to read or copy |
| Persistent warning or required recovery | **Inline banner / alert** (stays visible) | Auto-dismissing toast |
