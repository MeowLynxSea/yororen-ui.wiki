# Radio

A single radio button. Use inside a `RadioGroup` for an exclusive selection.

## Import

```rust
use yororen_ui::headless::radio::radio;
```

## Minimal example

```rust
use yororen_ui::headless::radio::radio;

radio("theme-dark", cx)
    .checked(self.theme == "dark")
    .on_toggle({
        let entity = cx.entity();
        move |_v: bool, _window, cx| {
            entity.update(cx, |s, _cx| s.theme = "dark".into());
        }
    })
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `checked(v)` | Whether this radio is the active one in its group. |
| `disabled(v)` | Disable the toggle. |
| `on_toggle(closure)` | `Fn(bool, &mut Window, &mut App) + 'static + Send + Sync`. Fired when the user picks this radio. |
| `has_custom_tone(v)` | Tell the renderer the caller overrode the accent color. |
| `custom_tone(hsla)` | Override the rendered accent color. |

## Notes

- Factory takes `(id, cx)`. The `cx` is needed for the focus handle.
- No state entity. Use `RadioGroup` to keep the "exactly one selected" invariant.
- `.render(cx)` returns `Stateful<Div>`.

## See also

RadioGroup, Checkbox, Switch, ToggleButton
