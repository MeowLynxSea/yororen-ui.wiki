# Card

A visual container. Optionally interactive (clicks routed to an `on_click`-style handler) or non-interactive (just a frame).

## Import

```rust
use yororen_ui::headless::card::card;
```

## Minimal example

```rust
use yororen_ui::headless::card::card;
use yororen_ui::headless::text::text;

card("settings-card", cx)
    .interactive(true)
    .render(cx)
    .child(text("title", "Settings", cx).size(px(18.0)).render(cx))
```

## Props

| Method | Purpose |
| --- | --- |
| `interactive(v)` | `true` = the card accepts focus + click (use for clickable cards). |
| `has_custom_bg(v)` | Tells the renderer the caller has overridden the background. |

The standard `Div` `IntoElement` chain (`.child(...)`, etc.) carries the body of the card.

## Notes

- Factory takes `(id, _cx)`.
- No `Entity<CardState>` — props are pure data.
- `.render(cx)` returns `Stateful<Div>`.

## See also

ClickableSurface, EmptyState, Form
