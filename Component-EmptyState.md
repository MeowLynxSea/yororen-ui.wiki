# EmptyState

A visual block for "no data" / "no results" states: optional icon, title, description.

## Import

```rust
use yororen_ui::headless::empty_state::empty_state;
```

## Minimal example

```rust
use yororen_ui::headless::empty_state::empty_state;
use yororen_ui::renderer::IconSource;

empty_state("no-results", cx)
    .icon(IconSource::Named("search".into()))
    .title("No matches")
    .description("Try a different keyword.")
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `icon(source)` | Optional leading `IconSource`. |
| `title(text)` | Main heading (e.g. "No results"). |
| `description(text)` | Supporting line below the title. |

## Notes

- Factory takes `(id, _cx)`.
- All three fields are optional. Pass only what you have.
- `.render(cx)` returns `Stateful<Div>`.

## See also

Card, Text, Heading
