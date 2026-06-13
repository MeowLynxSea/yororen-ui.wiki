# Divider

A thin visual separator. Horizontal (default) or vertical.

## Import

```rust
use yororen_ui::headless::divider::divider;
```

## Minimal example

```rust
use yororen_ui::headless::divider::divider;

divider("section-1-divider", cx).render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `vertical()` | Render a vertical divider (default is horizontal). |

## Notes

- Factory takes `(id, _cx)`.
- `.render(cx)` returns `Div` (not `Stateful<Div>`) — the divider does not need a stateful element id.
- No props beyond orientation.

## See also

Spacer, Heading, Text
