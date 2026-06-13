# Tag

A clickable / closable / selectable chip. Distinct from `Badge` in that Tag carries a click and an optional close button; Badge is purely visual.

## Import

```rust
use yororen_ui::headless::tag::tag;
```

## Minimal example

```rust
use yororen_ui::headless::tag::tag;

tag("lang-rust", "rust", cx)
    .selected(self.filter == "rust")
    .closable(true)
    .on_click({
        let entity = cx.entity();
        move |_event, _window, cx| {
            entity.update(cx, |s, _cx| s.filter = "rust".into());
        }
    })
    .on_close(|_window, _cx| {
        // remove the tag from the parent's set
    })
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `disabled(v)` | Disable both `on_click` and `on_close`. |
| `closable(v)` | Show the × close button. |
| `selected(v)` | Apply the "selected" visual state. |
| `on_click(closure)` | `Fn(&ClickEvent, &mut Window, &mut App) + 'static + Send + Sync`. |
| `on_close(closure)` | `Fn(&mut Window, &mut App) + 'static + Send + Sync`. The × was clicked. |

## Notes

- Factory takes `(id, label, _cx)`. The label is set at construction; there is no `.label(...)` builder.
- The two callbacks have different shapes: `on_click` receives the click event, `on_close` does not (the renderer has already decided to fire it).
- No state entity. `.render(cx)` returns `Stateful<Div>`.

## See also

Badge, Button, ListItem
