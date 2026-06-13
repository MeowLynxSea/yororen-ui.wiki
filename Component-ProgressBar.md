# ProgressBar

A linear progress bar. Determinate (`value` + `max`) or indeterminate.

## Import

```rust
use yororen_ui::headless::progress::progress;
```

## Minimal example

```rust
use yororen_ui::headless::progress::progress;

progress("upload", cx)
    .value(0.42)
    .max(1.0)
    .label("Uploading…")
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `value(v)` | Current value (default 0). |
| `max(m)` | Maximum value (default 1). |
| `label(s)` | Optional accessible label. |
| `indeterminate(v)` | Render the looping indeterminate animation. |
| `has_custom_height(v)` | Tell the renderer the caller overrode the height. |

## Notes

- Factory takes `(id, _cx)`. The id is required so the renderer can keep the animation state across re-renders.
- No state entity — pure props.
- For a determinate bar, set both `value` and `max`; for an indeterminate bar, set `indeterminate(true)` and skip `value` / `max`.
- `.render(cx)` returns `Stateful<Div>`.

## See also

Spinner (removed in v0.3), ProgressCircle (removed in v0.3), Slider
