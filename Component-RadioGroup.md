# RadioGroup

A wrapper that ensures exactly one `Radio` child is selected. Owns the `selected` index and routes the `on_change` callback with the new index.

## Import

```rust
use yororen_ui::headless::radio_group::radio_group;
```

## Minimal example

```rust
use yororen_ui::headless::radio::radio;
use yororen_ui::headless::radio_group::radio_group;

let group = radio_group("theme", cx)
    .name("theme")
    .selected(self.theme_idx)
    .on_change({
        let entity = cx.entity();
        move |new: usize, _window, cx| {
            entity.update(cx, |s, _cx| s.theme_idx = new);
        }
    });

// Children are nested `radio(...)` elements; their own on_toggle is
// ignored when the group is the source of truth.
group.render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `name(s)` | Group name. Used by the renderer to dedupe Tab order and by accessibility. |
| `selected(i)` | Index of the currently selected radio. |
| `on_change(closure)` | `Fn(usize, &mut Window, &mut App) + 'static + Send + Sync`. Fired with the new index when the user picks a different radio. |

## Notes

- Factory takes `(id, _cx)`.
- No state entity — the parent view owns `selected` and the radio children.
- For a single on/off toggle use `Switch`; for multi-select use a row of `Checkbox` elements.

## See also

Radio, Switch, Checkbox, ToggleButton
