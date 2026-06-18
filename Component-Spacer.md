# Spacer

A flexible empty box that grows to fill available space inside a flex container.

```rust
div()
    .flex().items_center()
    .child(button("cancel", cx).caption("Cancel").render(cx))
    .child(spacer("fill", cx).render(cx))
    .child(button("ok", cx).caption("OK").render(cx))
```

No builder methods — the factory takes only `(id, _cx)`. `.render(cx)` returns `Stateful<Div>`.

See also: [Divider](Component-Divider).