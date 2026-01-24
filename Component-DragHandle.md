# DragHandle

A drag handle primitive (mouse down/move hooks + cursor).

`DragHandle` is intentionally minimal: it gives you cursor styling (`grab` / `grabbing`) and
mouse event hooks. Your app owns any drag state and reordering logic.

## Example

```rust
use yororen_ui::component::drag_handle;

let view = drag_handle()
    .on_drag_start(|_ev, _window, _cx| {
        // ...
    })
    .on_drag_move(|_ev, _window, _cx| {
        // ...
    });
```

## When to use

- Reorderable lists (together with your own drag/reorder state)
- “Grab handle” affordances in complex rows

## API

- `drag_handle()`: constructor
- `id(...)`: stable identity
- `enabled(bool)`: disable interaction
- `dragging(bool)`: render `grabbing` cursor / dragging visual state (controlled by caller)
- `variant(ActionVariantKind)`: theme variant for bg/hover colors
- `on_drag_start(|mouse_down, window, cx| ...)`
- `on_drag_move(|mouse_move, window, cx| ...)`: only called while dragging
- `on_drag_end(|mouse_move, window, cx| ...)`: called when mouse moves without dragging
- `bg(Hsla)` / `hover_bg(Hsla)`

## Notes

- The component does not capture the mouse; it relies on GPUI drag detection (`ev.dragging()`).

## Defaults

- `enabled(true)`
- `dragging(false)`
- Variant: `ActionVariantKind::Neutral`
