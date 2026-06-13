# FocusRing

A small wrapper that paints a focus indicator around a child element when the supplied `FocusHandle` is focused. Use when you need explicit focus visuals (e.g. on a custom interactive element).

## Import

```rust
use yororen_ui::headless::focus_ring::focus_ring;
```

## Minimal example

```rust
use yororen_ui::headless::focus_ring::focus_ring;
use gpui::FocusHandle;

let handle = self.my_focus_handle.clone();
focus_ring("my-ring", &handle, cx).render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `has_custom_color(v)` | Tell the renderer the caller overrode the focus color. |

The `Div` `IntoElement` chain (`.child(...)`, etc.) carries the wrapped content.

## Notes

- Factory takes `(id, &FocusHandle, _cx)`. The handle is borrowed (and cloned inside the props).
- No state entity.
- `.render(cx)` returns `Stateful<Div>`.

## See also

ClickableSurface, Card, Button
