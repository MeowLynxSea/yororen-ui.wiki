# Toast

> **Removed in v0.3 as a headless component.** The v0.2 `Toast` headless component is gone.

## Import

There is no `toast` factory in `yororen_ui::headless`. There is nothing to import.

## Props

The v0.2 `Toast` builder methods are gone. There are no props. The renderer crate exposes a `ToastRenderer` trait at `yororen_ui::renderer::toast::ToastRenderer` (re-exported from headless) that defines the **visual tokens** for a toast: background, foreground, padding, border radius, border, shadow alpha. Stack / queue / auto-dismiss logic is **not** provided — the v0.3 design is to put that policy in your application layer.

| Old v0.2 prop | v0.3 status |
| --- | --- |
| `caption(text)` | Composed from `popover(...)` + `label(...)` or a custom element at the app layer. |
| `dismiss_after(ms)` | Drive auto-dismiss with a `cx.spawn` timer that calls `popover_state.close()`. |
| `variant(kind)` | Rendered by the app using the `ToastRenderer` trait's tokens (or a custom `Popover` style). |

## What replaced it

The v0.3 headless layer does not ship a `toast()` factory. The renderer crate exposes a `ToastRenderer` trait at `yororen_ui::renderer::toast::ToastRenderer` (re-exported from headless) that defines the **visual tokens** for a toast: background, foreground, padding, border radius, border, shadow alpha. Stack / queue / auto-dismiss logic is **not** provided — the v0.3 design is to put that policy in your application layer.

Build toasts from `Popover` (or a custom `gpui::deferred` element) plus a small toast queue on the parent view.

## Minimal example (popover-based, dismissible)

```rust
use yororen_ui::headless::popover::{popover, PopoverState, PopoverPlacement};
use yororen_ui::headless::label::label;
use gpui::Entity;

let toast_state: Entity<PopoverState> = PopoverState::new(&mut **cx);
toast_state.update(cx, |s, _cx| {
    s.set_placement(PopoverPlacement::TopEnd);
    s.set_dismiss_on_outside_click(true);
});

popover("toast", toast_state)
    .content(label("toast-msg", "Saved.", cx).render(cx))
    .render(cx)
```

The caller drives auto-dismiss (e.g. by `cx.spawn(async move |cx| { cx.background_executor().timer(Duration::from_secs(3)).await; state.update(cx, |s, _cx| s.close()); })`).

## Notes

- There is no `toast()` factory under `yororen_ui::headless`.
- The `ToastRenderer` trait (in `yororen_ui::renderer::toast`) is renderer-internal — apps typically do not implement it. The default renderer (`yororen-ui-default-renderer`) ships one.
- For the visual shape (background / foreground / padding / radius / border / shadow) consult the `ToastRenderer` trait's methods.

## See also

Popover, Notification (Guide), Migration
