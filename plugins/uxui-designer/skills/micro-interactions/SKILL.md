---
name: micro-interactions
description: Recipes for 13 UI micro-interactions (button press, tab indicator, number counter, expanding cards, magnetic buttons, mouse spotlight, icon morphing, expanding buttons, slide direction, animated sorting, drag and drop, interruptible animations, animated undo) built on Astryx APIs. Use when adding motion to an interface.
---

# Micro-interactions (Astryx)

Animate only to explain a change. Skip high-frequency actions (row hover, typing). Never block the next action.

## Ground rules
- **Use the shipped API first** (`npx astryx component|hook <Name>`); hand-write only the fallback. Custom motion = `stylex.create` (needs the StyleX compiler, see agent setup) with `durationVars`/`easeVars` from `@astryxdesign/core/theme/tokens.stylex`. No raw ms/px: fast `--duration-fast` (175ms), medium `--duration-medium` (410ms), exits `--duration-exit` + `--ease-exit`, moves `--ease-move`, arrivals `--ease-entrance`; distances from `--spacing-*`. In JS read tokens with `getComputedStyle`.
- **Reduced motion (Astryx rule):** with a mouse, make the change instantly. Under touch (`(prefers-reduced-motion: reduce) and (pointer: coarse)`) use an opacity-only cross-fade of 200ms or less. Nothing moves, scales or clips.
- Animate `transform`/`opacity`. Layout properties (height, grid track) are allowed only for collapse/reveal (#4, #8, #13).
- Per-element dynamic values (pointer position etc.): `ref.style.setProperty` or `useAnimator`; the JSX `style` prop is banned. Never restyle a Button's `::before` (Astryx paints its touch press there).
- RTL: multiply horizontal offsets by `dir === 'rtl' ? -1 : 1`.
- `will-change` only during the animation. Stagger max ~30ms/item, ~300ms total.

## Patterns
| # | Pattern | Do this | Rule |
|---|---|---|---|
| 1 | Button press | Astryx pressables already do it (`usePressFeedback`). Don't add a press effect to them. For custom components: `usePressFeedback` for touch, and scale 0.94-0.98 under `@media (pointer: fine)` only (not bare `:active`). | Shrinks a little, springs back on release. |
| 2 | Tab indicator | Use `TabList`; it renders `astryx-tab-indicator`, themeable via the `tab-indicator` target (`npx astryx component Tab --detail full`). Check it slides before building your own: one shared indicator moving by `transform` to the active tab rect. | Slide one highlight; never cross-fade two. |
| 3 | Number counter | rAF tween from the previous value (not 0), ease-out, `--duration-slow-min`..`--duration-slow`, `Intl.NumberFormat`, `tabular-nums`. Animating text `aria-hidden`; final value in `VisuallyHidden`; `useAnnounce` only if the change matters. | No per-frame announcements. Reduced motion: jump to the final value. |
| 4 | Expanding cards | FLIP, or `view-transition-name`: measure first, apply expanded layout, measure last, animate `transform` from the inverse. Siblings reflow smoothly. | Grows from where it sits; focus stays on the card. |
| 5 | Magnetic button | `pointermove` on a padded parent (a button only gets events while hovered) within ~`--spacing-*` radius; translate toward pointer by 20-30%, capped; spring back on leave via `useAnimator`. | `@media (pointer: fine)` only; keyboard focus unaffected. |
| 6 | Mouse spotlight | Set `--x/--y` with `setProperty` (rAF-throttled); `radial-gradient(circle at var(--x) var(--y), <color token, low alpha>, transparent 40%)` on your own wrapper's pseudo-element. | Decorative; never lowers text contrast; not on a Button's `::before`. |
| 7 | Icon morphing | Same-path-count SVGs: transition `d` (Chromium/Firefox only; Safari doesn't). Elsewhere: cross-fade plus rotate 90deg and scale, in `--duration-fast`. | Update the accessible name with the state (menu/close). |
| 8 | Expanding button | Icon-only at rest; label reveals on hover/focus-visible via `grid-template-columns: 0fr -> 1fr`. | Keep an accessible name when collapsed. Touch: label visible by default. |
| 9 | Slide direction | `dir = next > prev ? 1 : -1` (flip for RTL); enter from `+distance*dir`, exit to `-distance*dir`, with opacity. | Forward enters from the right, back from the left. |
| 10 | Animated sorting | `useAnimatedLayout` (`@astryxdesign/core/hooks`); for tables `useTableSortable`. Fallback: FLIP per row on stable keys, `--duration-medium` + `--ease-move`. | Stable keys; never animate width/height. |
| 11 | Drag and drop | `createReorderable` (`@astryxdesign/core`): pointer drag, touch long-press, keyboard reorder mode (Space/Enter/click toggles, arrows move, Escape ends) and screen-reader announcements are built in. Siblings shift at the live drop index; dragged item tracks the pointer 1:1. | Don't add dnd-kit or a custom keyboard scheme on top. |
| 12 | Interruptible | `useAnimator`: springs retarget from the current value, with momentum and a reduced-motion fade. Or CSS transitions; avoid fixed keyframe timelines. | Never lock input mid-animation; reverse at once. |
| 13 | Animated undo | `useToast({ endContent: <Button label="Undo" />, onHide })`. Item collapses out (`--ease-exit`) but stays in a pending list; Undo re-inserts at the stored index and animates in (`--ease-entrance`). Commit the delete in `onHide` and also on `pagehide`/route change. | Use `isAutoHide: false` or a long duration (WCAG 2.2.1). The toast viewport already announces; add no `role=status`. |

## Verify
Test with reduced motion on (mouse and touch), with rapid repeated input, and keyboard-only.

Sources: blog.sergioja.com/en/web-microinteractions-that-convert-what-to-animate, danishsohail.com/micro-interactions-web-design
