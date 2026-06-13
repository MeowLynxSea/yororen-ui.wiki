# Accessibility (a11y)

Yororen UI commits to accessibility for enterprise apps. v0.3
delivers a foundation in the `a11y` module — focus management,
keyboard navigation, click-outside detection, scroll lock — and
intentionally defers the screen-reader bridge until gpui-ce ships
its public AccessKit integration. This page documents what's
actually in `crates/yororen-ui-core/src/a11y/`.

## The four a11y modules

| Module | Source | When to use |
|---|---|---|
| `a11y::focus_trap` | `focus_trap.rs` | Modal-style overlays that must contain keyboard focus. |
| `a11y::click_outside` | `click_outside.rs` | Popovers, dropdowns, context menus that should close on outside click. |
| `a11y::scroll_lock` | `scroll_lock.rs` | Nested modals — prevent body scroll while a modal is open. |
| `a11y::keyboard_nav` | `keyboard_nav.rs` | `FocusableList` + `cycle_focus` for Tab / arrow-key navigation across rows. |

All four are **opt-in per element**. There is no global "a11y mode"
— you compose the pieces you need on each element.

```text
crates/yororen-ui-core/src/a11y/
├── click_outside.rs   → ClickOutsideGuard, ClickOutsideCapture, on_click_outside(target, F)
├── focus_trap.rs      → focus_trap(), FocusTrapState, FocusDirection
├── keyboard_nav.rs    → FocusableList, cycle_focus, FocusRing
├── scroll_lock.rs     → ScrollLockGuard, is_locked, current_lock_count
└── mod.rs             → re-exports everything
```

## 1. FocusTrap — modal containment

`focus_trap()` returns a `FocusTrap` `IntoElement`. It traps Tab /
Shift+Tab movement within a container and forwards Escape to your
callback. Three keyboard handlers are wired in v0.5+ (the a11y
rewritten for the closure-driven era):

| Keystroke | Handler | Notes |
|---|---|---|
| **Escape** | `on_escape` | Fires your handler and calls `cx.stop_propagation()` so parent overlays don't double-fire. |
| **Tab** | `on_focus_next` | The actual focus move is up to you — FocusTrap doesn't know which children are focusable. If you don't wire this, gpui's default Tab behaviour takes over (focus leaves the trap). |
| **Shift+Tab** | `on_focus_prev` | Symmetric to Tab. |

The companion `FocusTrapState` helper provides
`activate(window, cx)` / `deactivate(window, cx)` — they capture
and restore the focused element so a modal returns focus to its
trigger when closed.

```rust
use yororen_ui::a11y::focus_trap;
use yororen_ui::a11y::FocusTrapState;

// Render
let trap = focus_trap()
    .id("modal-trap")
    .on_escape(|window, cx| {
        // close the modal
    })
    .child(modal_content);

// State machine
let mut trap_state = FocusTrapState::new();
trap_state.activate(window, cx);
// ... user interacts ...
trap_state.deactivate(window, cx);  // focus returns to the trigger
```

## 2. ClickOutsideGuard — popover / dropdown dismiss

Three shapes:

- `ClickOutsideGuard` — a wrapper element you put around a popover.
- `on_click_outside(target: Div, handler: F) -> Div` — apply a
  click-outside handler directly to a `Div`.
- `ClickOutsideCapture` — same idea with capture-phase events.

Typical use for a popover or context menu:

```rust
use yororen_ui::a11y::on_click_outside;

let popover_div = div()
    .absolute()
    .child(menu_content)
    .apply(|div| {
        on_click_outside(div, |_ev, cx| {
            // popover_state.update(cx, |s, _| s.close());
        })
    });
```

## 3. ScrollLockGuard — nested modals

A process-global counter that increments when acquired and
decrements when dropped. RAII via `Drop`. Use it in the path that
opens a modal — when the modal closes, the guard drops and the
counter releases. Nested modals compose naturally.

```rust
use yororen_ui::a11y::ScrollLockGuard;

// In the "open modal" path:
let _lock = ScrollLockGuard::acquire();   // body scroll now locked

// When the modal closes, `_lock` drops and the counter releases.
```

Helpers: `ScrollLockGuard::is_locked()` and
`ScrollLockGuard::current_lock_count()`. There's also
`reset_for_test()` for tests that re-enter the main thread.

## 4. FocusableList + cycle_focus — keyboard nav

`FocusableList` collects the focusable element ids in a region
(typically one row's worth of buttons / inputs). `cycle_focus`
moves between them by `FocusDirection::Next` / `Previous`.

```rust
use yororen_ui::a11y::{cycle_focus, FocusDirection, FocusableList};

// Build the list once per row (or per panel).
let mut list = FocusableList::new();
list.push(("row", "play"));
list.push(("row", "pause"));
list.push(("row", "stop"));

// In your key handler:
let current = current_focused_id;
let next_id = cycle_focus(&list, current, FocusDirection::Next);
cx.focus(next_id);
```

The `a11y::keyboard_nav::FocusRing` helper is also exposed — it's
the headless shape that the `focus_ring` component wraps.

## What v0.3 does NOT do — screen-reader / ARIA bridge

`crates/yororen-ui-core/src/a11y/mod.rs` says it plainly:

> Yororen UI does **not** ship a screen-reader bridge on top of
> `gpui-ce 0.3.x`. The underlying `gpui-ce` 0.3.x release has no
> public API to forward ARIA roles / labels to the OS accessibility
> tree (NSAccessibility / UIA / AT-SPI), and `gpui-ce`'s
> in-progress `main` branch which does have a full
> [AccessKit]-based bridge is not yet published on crates.io.

[AccessKit]: https://accesskit.dev/

What this means in practice:

- **Works today:** Tab / Shift+Tab / arrow-key navigation, Escape
  to close, focus rings, `role` semantics in your own code.
- **Does not work today:** VoiceOver / NVDA / Orca announcing
  component roles, ARIA live regions, structural landmarks
  reaching the OS accessibility tree.

Until gpui-ce publishes the AccessKit bridge, don't promise
screen-reader support to users. Keep semantic intent in your
component tree (use the right component for the job — `button`
not `div.on_click`, `checkbox` not `switch`, etc.) so the day the
bridge lands, your app is ready without rewrites.

## Best practices

1. **Use the right component for the job.** Buttons trigger
   actions; checkboxes toggle boolean state; selects open a
   listbox; modal dialogs block focus. The semantic role is in
   the component, not in your caller code.
2. **Always provide stable ids for stateful elements.** See
   [Design-Keyed-State](Design-Keyed-State). Tab order, focus
   restoration after modal close, and the future screen-reader
   bridge all depend on them.
3. **Wire `on_escape` on overlays.** Modals, popovers, dropdowns
   should all close on Escape. `FocusTrap::on_escape` is the
   central place to do it.
4. **Acquire `ScrollLockGuard` on modal open.** RAII — don't
   forget to drop.
5. **Test with keyboard only.** No mouse. Tab through every
   interactive element; verify Escape closes overlays; verify
   arrow keys move within listbox / tree / menu.

## Related pages

- [Design-Three-Layer-Architecture](Design-Three-Layer-Architecture)
  — a11y concerns belong to the headless layer.
- [Design-Keyed-State](Design-Keyed-State) — ids that drive
  focus + ARIA.
- [Design-Layout-Rules](Design-Layout-Rules) — modal layering
  priorities.
- [Recipe — Settings form](Guide-Recipes-Settings-Form) — a
  fully keyboard-navigable form.
