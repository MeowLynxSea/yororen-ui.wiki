# Slider

A horizontal slider for selecting a value within a range. Mouse drag is wired internally — callers do not need to provide a drag handler.

## Import

```rust
use yororen_ui::headless::slider::slider;
```

## Minimal example

```rust
use yororen_ui::headless::slider::slider;

slider("volume", cx)
    .value(self.volume)
    .range(0.0, 100.0)
    .step(1.0)
    .on_change({
        let entity = cx.entity();
        move |new: f32, _window, cx| {
            entity.update(cx, |s, _cx| s.volume = new);
        }
    })
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `value(v)` | Current value (clamped to `[min, max]` if outside). |
| `range(min, max)` | Min and max of the track. |
| `step(s)` | Step size; the renderer snaps drag movements to multiples of `s`. |
| `disabled(v)` | Disable the drag handler. |
| `on_change(closure)` | `Fn(f32, &mut Window, &mut App) + 'static + Send + Sync`. Fired continuously during drag. |

## Notes

- Factory takes `(id, _cx)`.
- No state entity. The renderer drives the drag and calls `on_change` on each tick.
- The renderer uses a gpui drag with an empty drag preview so `on_drag_move` continues to fire even when the cursor leaves the track.
- `.render(cx)` returns `Stateful<Div>`.

## See also

NumberInput, ProgressBar, Switch
