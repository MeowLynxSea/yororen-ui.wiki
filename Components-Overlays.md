# Overlays

Overlays render above the page. Yororen UI splits them into four pieces: a **scrim** (`Overlay`), a **dialog panel** (`Modal`), an **anchored surface** (`Popover`), and a **hover hint** (`Tooltip`). The caller owns placement and paint order.

```rust
use gpui::IntoElement;
use yororen_ui::headless::modal::{ModalCloseReason, ModalState, modal};
use yororen_ui::headless::overlay::{OverlayCloseReason, overlay};
use yororen_ui::headless::popover::{PopoverPlacement, PopoverState, popover};
use yororen_ui::headless::tooltip::{TooltipPlacement, TooltipState, tooltip};
```

## Layering

gpui paints in tree order. To place an overlay above page content, render it **after** the content and wrap it in `gpui::deferred` with a priority:

```text
root
├── scroll root
│   └── page content
├── modal scrim + panel   deferred, priority 2
└── notification host     deferred, priority 3
```

```rust
use gpui::{IntoElement, ParentElement, Styled, deferred, div};
use yororen_ui::ActiveTheme;

let surface = cx.theme().get_color("surface.base").unwrap_or_default();

div()
    .relative()
    .size_full()
    .child(page_content)
    .child(
        deferred(
            div()
                .absolute()
                .inset_0()
                .bg(gpui::hsla(0.0, 0.0, 0.0, 0.4))
                .child(modal_panel),
        )
        .priority(2),
    )
    .bg(surface)
```

Rules that follow from this:

- **Never render a modal inside a scroll container.** It will be clipped when its section scrolls away.
- **Give the modal's parent `relative()` and `size_full()`** so `.absolute().inset_0()` covers the window.
- **Notifications go above modals** (priority 3) so a toast is never hidden by a dialog.

## Modal

`ModalState` owns open/closed, animation, dismissal flags, and the optional close callback. `modal(...)` renders **only the panel** — you supply the scrim and layering.

```rust
let confirm = ModalState::new(cx);
let confirm_for_close = confirm.clone();

confirm.update(cx, |state, _| {
    state.set_title("Delete project");
    state.set_dismiss_on_escape(true);
    state.set_dismiss_on_scrim(true);
    state.set_on_close(move |reason, _window, cx| {
        confirm_for_close.update(cx, |state, _| state.close());
        let _ = reason; // Escape | ScrimClick | Programmatic
    });
});
```

```rust
use yororen_ui::headless::label::label;

// In render, at the root:
if self.confirm.read(cx).is_visible() {
    let panel = modal("confirm-delete", self.confirm.clone())
        .child(label("confirm-body", "This cannot be undone.", cx).render(cx))
        .child(dialog_actions)
        .render(cx);

    deferred(
        div()
            .absolute()
            .inset_0()
            .bg(scrim_color)
            .child(
                div()
                    .size_full()
                    .flex()
                    .items_center()
                    .justify_center()
                    .child(panel),
            ),
    )
    .priority(2)
} else {
    deferred(div()).priority(2)
}
```

| State method | Effect |
| --- | --- |
| `open()` / `close()` | Change state and start the animation |
| `is_open()` / `is_visible()` | Logical / animated visibility |
| `set_title(text)` | Accessible label for the dialog |
| `set_dismiss_on_escape(bool)` | Escape closes |
| `set_dismiss_on_scrim(bool)` | Scrim click closes |
| `set_initial_focus(FocusHandle)` | Focus target when opened |
| `set_on_close(f)` | `Fn(ModalCloseReason, &mut Window, &mut App)` |
| `invoke_close(reason, …)` | Fire the close callback programmatically |

| Props method | Effect |
| --- | --- |
| `.child(el)` / `.children(iter)` | Panel content |
| `.render(cx)` | Panel element |

`ModalCloseReason` is `Escape`, `ScrimClick`, or `Programmatic`. Use it to distinguish a cancel from a confirm in the same callback.

The renderer draws the panel, the focus trap, and the Escape/scrim handling. Keep focus inside the dialog; return focus to the trigger when it closes (the `a11y::FocusTrapState` helper can capture and restore it).

## Popover

An anchored surface with a trigger and arbitrary content.

```rust
let filter = PopoverState::new(cx);
filter.update(cx, |state, _| {
    state.set_placement(PopoverPlacement::BottomStart);
    state.set_width(gpui::px(260.));
    state.set_dismiss_on_escape(true);
    state.set_dismiss_on_outside_click(true);
});

let trigger = button("filter-trigger", cx)
    .caption("Filter")
    .on_click({
        let state = self.filter.clone();
        move |_, _, cx| state.update(cx, |state, _| state.toggle())
    })
    .render(cx);

popover("filter-popover", self.filter.clone())
    .trigger(trigger.into_any_element())
    .content(filter_panel)
    .render(cx)
```

| State method | Effect |
| --- | --- |
| `open()` / `close()` / `toggle()` | Visibility |
| `is_open()` / `is_visible()` | Logical / animated state |
| `set_placement(PopoverPlacement)` | `BottomStart` (default), `BottomEnd`, `TopStart`, `TopEnd`, `LeftStart`, `LeftEnd`, `RightStart`, `RightEnd` |
| `set_width(px)` | Fixed content width |
| `set_dismiss_on_escape(bool)` | Escape closes |
| `set_dismiss_on_outside_click(bool)` | Outside click closes |
| `set_on_close(f)` | `Fn(&mut Window, &mut App)` |
| `invoke_close(…)` | Fire close programmatically |

| Props method | Effect |
| --- | --- |
| `.trigger(AnyElement)` | Anchor element |
| `.content(AnyElement)` | Floating body |
| `.render(cx)` | Composed popover |

The popover does not attach a click handler to the trigger. Toggle the state yourself, as above; this lets the same trigger support hover, keyboard activation, or a context menu.

## Tooltip

A delayed hint anchored to a trigger.

```rust
let tip = TooltipState::new(cx);
tip.update(cx, |state, _| {
    state.set_placement(TooltipPlacement::Top);
    state.set_delay_ms(400);
});

tooltip("save-tip", "Save changes (Ctrl+S)", self.tip.clone())
    .trigger(button("save", cx).caption("Save").render(cx).into_any_element())
    .render(cx)
```

| State method | Effect |
| --- | --- |
| `open()` / `close()` / `is_open()` | Visibility |
| `set_placement(TooltipPlacement)` | `Top`, `Bottom` (default), `Left`, `Right` |
| `set_delay_ms(u64)` | Hover delay (default 400 ms) |
| `set_on_close(f)` | Close callback |

| Props method | Effect |
| --- | --- |
| `.trigger(AnyElement)` | Anchor element |
| `.has_custom_bg(bool)` / `.has_custom_fg(bool)` | Tell the renderer you are overriding colors |
| `.render(cx)` | Composed tooltip |

The string passed to `tooltip(id, text, state)` is the hint content. The renderer handles hover timing and placement.

## Overlay

`Overlay` is a scrim with dismissal and a focus handle — no panel and no content. Use it when you build a custom dialog and only need the backdrop semantics.

```rust
use gpui::ParentElement;
use yororen_ui::headless::layout::stack;
use yororen_ui::headless::overlay::overlay;

let scrim = overlay("custom-scrim", cx)
    .open(self.custom_open)
    .dismiss_on_escape(true)
    .dismiss_on_scrim(true)
    .on_close({
        let entity = cx.entity();
        move |reason, _, cx| {
            entity.update(cx, |view, cx| {
                view.custom_open = false;
                view.last_close_reason = Some(reason);
                cx.notify();
            });
        }
    })
    .render(cx);

// Stack your custom panel on top of the scrim:
stack("custom-dialog", cx)
    .w_full()
    .h_full()
    .child(scrim)
    .child(custom_panel)
    .render(cx)
```

| Props method | Effect |
| --- | --- |
| `.open(bool)` | Visible / hidden |
| `.dismiss_on_escape(bool)` | Escape closes |
| `.dismiss_on_scrim(bool)` | Scrim click closes |
| `.on_close(f)` | `Fn(OverlayCloseReason, &mut Window, &mut App)` |
| `.focus_handle()` | The focus handle for trapping |
| `.render(cx)` | Scrim element |

`OverlayCloseReason` is `Escape`, `ScrimClick`, or `Programmatic`.

## Choosing between Modal and Overlay

| Need | Use |
| --- | --- |
| Standard dialog with a scrim, Escape, focus trap | `Modal` + a scrim div (or `Overlay`) |
| Fully custom dialog chrome | `Overlay` + your own panel in a `Stack` |
| Anchored panel | `Popover` |
| Hover hint | `Tooltip` |
| Command list from a button | `DropdownMenu` (see [Menus](Components-Menus)) |

## See also

- [Accessibility](Accessibility) — focus traps, Escape handling, scroll locking.
- [Menus](Components-Menus) — flyouts and context menus.
- [Development model](Development-Model) — root-level composition.
