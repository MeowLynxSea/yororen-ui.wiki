# DragHandle

A draggable element that carries a typed `value` payload. The payload is read by the drop target on a successful drop; the headless layer does not prescribe a drag/drop protocol — the renderer supplies one.

## Import

```rust
use yororen_ui::headless::drag_handle::drag_handle;
```

## Minimal example

```rust
use yororen_ui::headless::drag_handle::drag_handle;

#[derive(Clone)]
struct RowPayload {
    id: u32,
}

drag_handle("row-42", cx)
    .value(RowPayload { id: 42 })
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `value<T: Any + Send + Sync>(v)` | Typed payload. Read by the drop target via `cx.entity().read(cx)` then `as_any().downcast_ref::<T>()`. |

## Notes

- Factory takes `(id, _cx)`. The id is required so the platform can route drag events.
- `DragHandleProps` is intentionally minimal — there is **no** `.on_drag`, `.on_drop`, or `.child` on the props struct. Drag visual feedback and child content go through the renderer's own composition.
- Cloning a `DragHandleProps` with a `value` set drops the value (the trait object isn't `Clone`); clone `.id.clone()` if you only need the id.
- `.render(cx)` returns `Stateful<Div>`.

## See also

ListItem, TreeItem, VirtualRow
