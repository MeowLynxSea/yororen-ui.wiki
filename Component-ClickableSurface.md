# ClickableSurface

A `div` that accepts a click — a thinner alternative to `Card(interactive: true)`. Useful when you want click semantics on a non-card surface (a list row, a banner, an image).

## Import

```rust
use yororen_ui::headless::clickable_surface::clickable_surface;
```

## Minimal example

```rust
use yororen_ui::headless::clickable_surface::clickable_surface;

clickable_surface("banner-cta", cx)
    .on_click(|_, _window, _cx| {
        // navigate
    })
    .child(text("banner-label", "Tap to open", cx).render(cx))
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `on_click(closure)` | `Fn(&ClickEvent, &mut Window, &mut App) + 'static + Send + Sync`. |
| `disabled(v)` | Disable the click handler and dim the surface. |

The `Div` `IntoElement` chain (`.child(...)`, etc.) carries the surface's content.

## Notes

- Factory takes `(id, _cx)`.
- No focus handle by default; the renderer may add one if it sees a focusable role.
- `.render` consumes the props and returns `Stateful<Div>`.
- **Hover that "sticks"**: background changes via `.hover(...)` may not clear immediately when the mouse leaves if the window isn't re-painted. Attach an `on_hover` handler that calls `window.refresh()` to force it.
- **Do not call `.hover(...)` more than once** on the same element — GPUI panics with `"hover style already set"`. If a hover effect is already wired by the renderer, drive a refresh via `on_hover` instead of stacking another `.hover(...)`.

## See also

Card, ListItem, Button
