# Badge

A small status or count chip. Variant + text + optional icon. Headless — visuals come from the registered `BadgeRenderer`.

## Import

```rust
use yororen_ui::headless::badge::badge;
```

## Minimal example

```rust
use yororen_ui::headless::badge::badge;
use yororen_ui::headless::badge::BadgeVariant;
use yororen_ui::renderer::IconSource;

badge("new-badge", "New", cx)
    .variant(BadgeVariant::Accent)
    .icon(IconSource::Named("check".into()))
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| (factory args) | `id: impl Into<ElementId>`, `text: impl Into<String>`, `cx: &mut App`. |
| `variant(v)` | One of the `BadgeVariant` enum values (e.g. `Accent`, `Neutral`). |

## Notes

- The factory takes `(id, text, _cx)` — text is required at construction time, not a builder field.
- `IconSource` lives in `yororen_ui::renderer` (the renderer crate re-exports it from headless).
- `.render(cx)` returns `Stateful<Div>`.
- No state entity. Pure data; the renderer owns the visual styling per variant.

## See also

Tag, Avatar, Icon
