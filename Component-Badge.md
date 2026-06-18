# Badge

A small status or count chip.

```rust
use yororen_ui::headless::badge::{badge, BadgeVariant};

badge("new", "New", cx)
    .variant(BadgeVariant::Accent)
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `variant(v)` | `BadgeVariant::Accent` / `Neutral` (default). |
| `icon(source)` | Leading `IconSource`. |
| `has_custom_bg(v)` | Tells the renderer the caller has overridden the background. |

Text is set at construction; there is no `.text(...)` builder. `.render(cx)` returns `Stateful<Div>`. No state entity.

See also: [Tag](Component-Tag), [Avatar](Component-Avatar).