# Spacer

A flexible empty box that grows to fill the available space. Useful for pushing siblings to the ends of a flex row.

## Import

```rust
use yororen_ui::headless::spacer::spacer;
```

## Minimal example

```rust
use yororen_ui::headless::spacer::spacer;
use yororen_ui::headless::button::button;

div()
    .flex()
    .items_center()
    .child(button("cancel", cx).caption("Cancel").render(cx))
    .child(spacer("spacer", cx).render(cx))
    .child(button("ok", cx).caption("OK").render(cx))
```

## Props

There are no builder methods. The factory takes only `(id, _cx)`.

## Notes

- `spacer` is a `flex_grow`-style element; place it inside a flex container.
- No state entity.
- `.render(cx)` returns `Stateful<Div>`.

## See also

Divider, EmptyState
