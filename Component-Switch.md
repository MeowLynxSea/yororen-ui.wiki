# Switch

A binary on/off toggle. Larger and more emphatic than `Checkbox`; smaller and more "live" than `ToggleButton`.

## Import

```rust
use yororen_ui::headless::switch::switch;
```

## Minimal example

```rust
use yororen_ui::headless::switch::switch;

switch("notifications", cx)
    .checked(self.notifications_on)
    .on_toggle({
        let entity = cx.entity();
        move |new: bool, _window, cx| {
            entity.update(cx, |s, _cx| s.notifications_on = new);
        }
    })
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `checked(v)` | Current state. |
| `disabled(v)` | Disable the toggle. |
| `on_toggle(closure)` | `Fn(bool, &mut Window, &mut App) + 'static + Send + Sync`. Fired with the new state. |
| `has_custom_tone(v)` | Tell the renderer the caller overrode the on-tone color. |
| `custom_tone(hsla)` | Override the rendered on-tone color. |

## Notes

- Factory takes `(id, cx)`. The `cx` is needed for the focus handle.
- No state entity — caller owns the boolean.
- `.render(cx)` returns `Stateful<Div>`.

## See also

Checkbox, ToggleButton, Radio, RadioGroup
