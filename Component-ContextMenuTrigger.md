# ContextMenuTrigger

A `div` that, on right-click (or a custom show gesture), raises a `on_show(point, window, cx)` callback. The caller is responsible for opening a `Popover`, `DropdownMenu`, or floating layer at the returned screen point.

## Import

```rust
use yororen_ui::headless::context_menu_trigger::context_menu_trigger;
```

## Minimal example

```rust
use yororen_ui::headless::context_menu_trigger::context_menu_trigger;
use yororen_ui::headless::dropdown_menu::{dropdown_menu, DropdownMenuState, DropdownMenuItem};
use gpui::Entity;

let menu_state = self.menu_state.clone();
context_menu_trigger("row-1", cx)
    .on_show(move |point, _window, cx| {
        menu_state.update(cx, |s, _cx| s.open());
        // The caller positions the floating menu at `point`
        // (e.g. via a `Popover` whose `placement` is driven by `point`).
    })
    .child(text("row-1-label", "Row", cx).render(cx))
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `disabled(v)` | Suppress the `on_show` callback. |
| `on_show(closure)` | `Fn(Point<Pixels>, &mut Window, &mut App) + 'static + Send + Sync`. Receives the screen point. |

The `Div` `IntoElement` chain (`.child(...)`, etc.) carries the visible content.

## Notes

- Factory takes `(id, _cx)`.
- The headless layer does not render a menu — it just reports the gesture. Pair with a `Popover` or `DropdownMenu` to display the actual items.
- `.render` consumes the props and returns `Stateful<Div>`.
- Capture the menu's state entity with `cx.entity().clone()` so `on_show` can mutate it from the callback.

## See also

Popover, DropdownMenu, ListItem
