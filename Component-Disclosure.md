# Disclosure

A collapsible header. Toggles a panel of children open/closed.

## Import

```rust
use yororen_ui::headless::disclosure::disclosure;
```

## Minimal example

```rust
use yororen_ui::headless::disclosure::disclosure;

disclosure("advanced", cx)
    .open(self.show_advanced)
    .on_toggle({
        let entity = cx.entity();
        move |new: bool, _window, cx| {
            entity.update(cx, |s, _cx| s.show_advanced = new);
        }
    })
    .child(text("advanced-label", "Advanced", cx).render(cx))
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `open(v)` | Current open/closed state. |
| `disabled(v)` | Disable the toggle. |
| `on_toggle(closure)` | `Fn(bool, &mut Window, &mut App) + 'static + Send + Sync`. Fired with the new state. |

The `Div` `IntoElement` chain (`.child(...)`, etc.) is the disclosure body — the renderer collapses/hides it based on `open`.

## Notes

- Factory takes `(id, _cx)`.
- No state entity — the caller owns the boolean.
- `.render(cx)` returns `Stateful<Div>`.

## See also

Popover, Modal, Form
