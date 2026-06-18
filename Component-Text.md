# Text

A bare text run. Use [Label](Component-Label) when you need muted / strong / truncate semantics.

```rust
use yororen_ui::headless::text::text;

text("caption", "Last updated 2 minutes ago", cx)
    .size(px(14.))
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `size(px)` | Render size in pixels. |

Text is set at construction. `.render(cx)` returns `Stateful<Div>`.