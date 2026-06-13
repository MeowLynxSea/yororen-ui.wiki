# Heading

A semantic heading (`h1`–`h6`). Visual size is determined by the renderer; the headless layer only carries the level and text.

## Import

```rust
use yororen_ui::headless::heading::heading;
```

## Minimal example

```rust
use yororen_ui::headless::heading::heading;
use yororen_ui::headless::heading::HeadingLevel;

heading("page-title", HeadingLevel::H1, "Settings", cx).render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| (factory args) | `id: impl Into<ElementId>`, `level: HeadingLevel`, `text: impl Into<String>`, `cx: &mut App`. |

There are no builder methods — text and level are set in the factory call.

## Notes

- The factory takes `(id, level, text, _cx)` — no builder.
- `HeadingLevel` is a re-export from `yororen_ui::headless::heading`.
- `.render(cx)` returns `Stateful<Div>`.

## See also

Text, Label, Divider
