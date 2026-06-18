# Disclosure

A collapsible header. Toggles a panel of children open / closed.

```rust
use yororen_ui::headless::disclosure::disclosure;

disclosure("advanced", cx)
    .open(self.show_advanced)
    .on_toggle({
        let entity = cx.entity();
        move |new, _, cx| entity.update(cx, |s, _| s.show_advanced = new);
    })
    .child(/* the body that gets collapsed */)
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `open(v)` | Current open/closed state. |
| `disabled(v)` | Disable the toggle. |
| `on_toggle(closure)` | `Fn(bool, &mut Window, &mut App) + 'static + Send + Sync`. |
| `child(el)` | The body the renderer collapses/hides based on `open`. |

Factory takes `(id, _cx)`. `.render(cx)` returns `Stateful<Div>`. No state entity — the parent view owns the boolean.

See also: [Modal](Component-Modal), [Popover](Component-Popover).