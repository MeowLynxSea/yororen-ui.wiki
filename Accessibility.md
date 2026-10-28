# Accessibility

Accessibility in Yororen UI is mostly about three things: every interactive
element owns a focus handle, overlays keep keyboard focus inside themselves, and
dismissal paths exist for both pointer and keyboard users. There is no separate
a11y tree to build — the headless layer already attaches the behaviour, and the
renderer attaches the focus handle to the painted element.

## Focus handles

Every interactive factory mints a `FocusHandle` from the context:

```rust
use yororen_ui::headless::button::button;

let props = button("save", cx);   // props.focus_handle is already created
```

| Path | What happens | When to use |
| --- | --- | --- |
| `.render(cx)` | Renderer paints, then `track_focus` + click handler attached | Default for components |
| `.apply(div)` | Only `id` + `track_focus` + click handler attached | You draw the visuals yourself |

```rust
use gpui::{InteractiveElement, ParentElement, Styled, div, px};

button("save", cx)
    .on_click(|_, _, _| { /* … */ })
    .apply(div().bg(gpui::black()).px(px(12.)).py(px(6.)).rounded(px(6.)))
    .child("Save")
```

`apply` is the escape hatch for custom visuals: it wires focus and click, and
adds nothing else. A div that draws a click target but forgets `apply` will not
be reachable by keyboard.

### Reading focus state

`ButtonProps` exposes the handle and a helper:

```rust
let props = button("save", cx);
let handle: &gpui::FocusHandle = props.focus_handle();
let focused: bool = props.is_focused(window);
```

Custom renderers should call `.track_focus(focus_handle)` on the element they
return. The bundled renderers already do; a hand-written one that omits it
produces a button that cannot take focus.

### Drawing a focus ring

`focus_ring` paints a ring around whatever follows it:

```rust
use gpui::{ParentElement, Styled, div};
use yororen_ui::headless::focus_ring::focus_ring;

let handle = cx.focus_handle();

div()
    .relative()
    .child(focus_ring("save-ring", &handle, cx).render(cx))
    .child(
        button("save", cx)
            .on_click(|_, _, _| { /* … */ })
            .render(cx)
            .child("Save"),
    )
```

The ring is decorative. Focus still comes from the handle passed to `button`.

## Focus traps

A modal must not let Tab wander into the page behind it. `FocusTrap` wraps
content and intercepts three keys via `capture_key_down`, so the handlers fire
even when a child has focus:

| Key | Handler | Default without a handler |
| --- | --- | --- |
| `Escape` | `on_escape` | Key propagates to the parent |
| `Tab` | `on_focus_next` | gpui's default tab movement |
| `Shift+Tab` | `on_focus_prev` | gpui's default reverse movement |

```rust
use gpui::{Context, IntoElement, ParentElement, Styled};
use yororen_ui::a11y::focus_trap;

fn dialog(&self, cx: &mut Context<Self>) -> impl IntoElement {
    let trap = focus_trap()
        .on_escape(|_window, cx| {
            // close the modal, then let the event stop here
            let _ = cx;
        })
        .child(self.dialog_body(cx));

    trap
}
```

`on_escape` stops propagation before running the handler, so a modal inside a
popover does not close both. `on_focus_next` / `on_focus_prev` do the same: if
you install a handler, you own the focus move.

### Restoring focus on close

`FocusTrapState` remembers what was focused before the overlay opened:

```rust
use yororen_ui::a11y::FocusTrapState;

let mut trap_state = FocusTrapState::new();
trap_state.activate(window, cx);   // remember current focus

// … later, when the modal closes:
trap_state.deactivate(window, cx); // focus returns to the trigger
```

Hold the state on the view entity, not in a local, so it survives across frames.

## Click outside

Two helpers, for two shapes of problem.

`on_click_outside` wraps a `Div` without any state:

```rust
use gpui::{Context, Div, IntoElement, ParentElement};
use yororen_ui::a11y::on_click_outside;

fn panel(&self, body: Div, cx: &mut Context<Self>) -> impl IntoElement {
    on_click_outside(body, move |_event, _window, cx| {
        cx.notify(); // close the popover, clear the selection, …
    })
}
```

`ClickOutsideGuard` is the stateful variant. It arms and disarms, which matters
when the same click that opened a popover would otherwise immediately close it:

```rust
use std::sync::Arc;
use yororen_ui::a11y::{ClickOutsideGuard, on_click_outside};

let mut guard = ClickOutsideGuard::disarmed();
guard.arm();     // start watching
guard.disarm();  // stop watching

let el = guard.apply(panel_div);
```

| Method | Effect |
| --- | --- |
| `new(callback)` | Armed guard with a callback |
| `disarmed()` | Guard that does nothing until `arm()` |
| `arm()` / `disarm()` | Toggle listening |
| `apply(div)` | Attach to a `Div` |

`ClickOutsideCapture` is the builder form for cases where you want to compose it
inline:

```rust
use yororen_ui::a11y::ClickOutsideCapture;

let el = ClickOutsideCapture::new()
    .on_click_outside(|_ev, _window, _cx| { /* … */ })
    .child(content);
```

## Scroll lock

When a modal opens, the surface behind it should stop scrolling. The lock is a
process-wide counter, so nested overlays nest correctly: the page only unlocks
when the last holder releases.

```rust
use yororen_ui::a11y::{ScrollLockGuard, is_locked};

fn modal_body(&self) -> impl IntoElement {
    // Holds the lock for as long as this guard lives.
    let _lock = ScrollLockGuard::acquire();
    // …
}
```

| Function | Effect |
| --- | --- |
| `ScrollLockGuard::acquire()` | Increment the counter |
| `ScrollLockGuard::new()` | Alias for `acquire` |
| `.release()` | Decrement early; idempotent |
| `.forget()` | Keep the lock after the guard drops |
| `is_locked()` | `true` when the counter is above zero |
| `current_lock_count()` | Diagnostic count |

The guard does not scroll anything itself. Your scroll container checks
`is_locked()` and refuses to move — that is the whole mechanism, and it is
deliberately explicit because gpui has no document body.

## Focus cycling

For custom roving-focus widgets (toolbars, segmented controls, card grids), the
keyboard module provides an ordered list and a wrap-around cursor:

```rust
use yororen_ui::a11y::{FocusDirection, FocusableList, cycle_focus};

let list = FocusableList::from_elements(["bold", "italic", "underline"]);
let next = cycle_focus(&list, "italic", FocusDirection::Next); // Some("underline")
let prev = cycle_focus(&list, "bold", FocusDirection::Previous); // Some("underline")
```

| Type | Purpose |
| --- | --- |
| `FocusableList` | Ordered ids: `push`, `insert`, `remove`, `position`, `get`, `first`, `last`, `iter` |
| `FocusDirection` | `Next`, `Previous`, `First`, `Last` |
| `cycle_focus` | Returns the id after/before `current`, wrapping at both ends |
| `FocusRing` | `FocusableList` plus `cycle(current, direction)` |

`cycle_focus` returns `None` only when the list is empty. If `current` is not in
the list, `Next` returns the first element and `Previous` returns the last, which
makes "focus escaped the group" recoverable.

## Component keyboard paths

The headless layer does not implement key handling for you — each component
decides. The shapes that exist:

| Component | Keyboard behaviour |
| --- | --- |
| Button, icon button, toggle button | Focusable; activate with the platform's standard key |
| Text inputs, text area | Handle typing, cursor movement, selection |
| Listbox, grid view, select, combo box, menu | `Focusable` state; arrows move the highlight, `Enter` commits |
| Modal, popover, select, combo box | `dismiss_on_escape` defaults to `true` |
| FocusTrap | Intercepts `Escape`, `Tab`, `Shift+Tab` via capture |
| Keybinding input | Captures a chord and reports it |

`ModalState`, `PopoverState`, `SelectState`, and `ComboBoxState` all expose
`set_dismiss_on_escape(bool)`. Turning it off is occasionally right for a
destructive confirmation, but a dialog with no keyboard exit is a bug.

### Showing shortcuts

Two components display key chords so the UI documents its own bindings:

```rust
use yororen_ui::headless::keybinding_display::keybinding_display;
use yororen_ui::headless::shortcut_hint::shortcut_hint;

keybinding_display("save-keys", ["secondary", "s"], cx).render(cx);
shortcut_hint("save-hint", "Save", ["secondary", "s"], cx).render(cx);
```

Key names are painted verbatim — there is no platform substitution. Choose the
label yourself (`⌘` on macOS, `Ctrl` elsewhere) before passing it in. The binding
itself must still be registered in the app keymap; these components only paint it.

## Checklist

- Every clickable div goes through `.apply(...)` or a component's `.render(...)`.
- Custom renderers call `.track_focus(props.focus_handle)`.
- Dialogs wrap content in `focus_trap()` and close on `Escape`.
- `FocusTrapState::activate` runs when the overlay opens, `deactivate` when it
  closes, so focus returns to the trigger.
- Popovers and menus close on click outside, with a guard armed only after the
  opening click.
- Scroll containers check `is_locked()` before scrolling.
- Shortcut glyphs come from `keybinding_display` / `shortcut_hint`, not
  hard-coded "⌘S" strings.

## Related

- [Components-Overlays](Components-Overlays) — modal and popover state, including `dismiss_on_escape`
- [Components-Inputs](Components-Inputs) — text entry focus and keybinding input
- [Internationalization](Internationalization) — RTL-aware layout for the same widgets
- [Development-Model](Development-Model) — `render` vs `apply` in depth
