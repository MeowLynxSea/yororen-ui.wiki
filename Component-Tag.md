# Tag

A small tag/chip. Can be selectable and/or closable.

Tags are often used for filters, categories, and quick labels.

## Example

```rust
use yororen_ui::component::tag;

let view = tag("Filter")
    .selected(true)
    .closable(true)
    .on_close(|_ev, _window, _cx| {
        // ...
    });
```

## When to use

- Filter chips
- Small category labels

## API

- `tag("...")`: constructor
- `selected(bool)`: switch to primary styling
- `closable(bool)`: show a close button
- `on_close(|ev, window, cx| ...)`: close button handler
- `tone(Hsla)`: override background tone

## Notes

- The close button is a small `IconName::Close` inside the chip.

## Defaults

- Height: `26px`
- Typography: `text_xs` + medium weight
- Selected style uses `theme.action.primary` colors

## Example: Closable filter chips

```rust
use yororen_ui::component::tag;

let chip = tag("Owner: me")
    .selected(true)
    .closable(true)
    .on_close(|_ev, _window, _cx| {
        // remove chip from your filter state
    });
```
