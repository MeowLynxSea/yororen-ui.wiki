# Divider

A horizontal or vertical line.

```rust
use yororen_ui::headless::divider::divider;

divider("section", cx).render(cx)              // horizontal (default)
divider("split", cx).vertical().render(cx)    // vertical
```

## Props

| Method | Purpose |
| --- | --- |
| `vertical()` | Render a vertical divider. Default is horizontal. |

`.render(cx)` returns `Div` (not `Stateful<Div>`) — the divider does not need a focusable id. Color from `border.divider`, geometry from `tokens.control.divider.*`.