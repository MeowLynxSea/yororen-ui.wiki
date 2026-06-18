# Checkbox

A boolean toggle.

```rust
use yororen_ui::headless::checkbox::checkbox;

checkbox("tos", cx)
    .checked(self.agreed)
    .on_toggle({
        let entity = cx.entity();
        move |new, _, cx| entity.update(cx, |s, _| s.agreed = new);
    })
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `checked(v)` | Current checked state. |
| `disabled(v)` | Disable interaction. |
| `on_toggle(closure)` | `Fn(bool, &mut Window, &mut App) + 'static + Send + Sync`. |
| `has_custom_tone(v)` / `custom_tone(hsla)` | Override accent color. |

Factory takes `(id, cx)` (mints a focus handle). `.render(cx)` returns `Stateful<Div>`. No state entity.

See also: [Switch](Component-Switch), [Radio](Component-Radio), [ToggleButton](Component-ToggleButton).