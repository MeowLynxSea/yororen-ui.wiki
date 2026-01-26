# Hover behaviors

## Why hover can "stick"

Some hover visuals (especially background changes via `.hover(...)`) can appear to "stick" after the
mouse leaves an element when the window isn't re-painted immediately.

This is not a logic bug in your component state; it's a paint/update timing detail.

## Recommended pattern

If you observe a hover background that doesn't clear until you move the mouse over another widget,
attach a hover callback that triggers a refresh.

Prefer using `ClickableSurface` (or other interactive components) so you can use `on_hover`:

```rust
use yororen_ui::component::clickable_surface;

let view = clickable_surface()
    .clickable(false)
    .focusable(false)
    .bg(gpui::transparent_black())
    .hover_bg(cx.theme().surface.hover)
    .on_hover(|_active, window, _cx| window.refresh());
```

Notes:

- Avoid setting multiple hover styles on the same element. GPUI will panic with
  "hover style already set" if `.hover(...)` is called more than once on the same element.
- If your element already uses `.hover(...)` for styles, don't try to add another `.hover(...)`
  just to refresh; use an `on_hover` handler instead.
