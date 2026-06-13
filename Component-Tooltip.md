# Tooltip

A small text label that appears next to a trigger on hover or focus. The trigger stays visible always; the tooltip text floats over it via `gpui::deferred` when the state is open.

The caller owns a `Entity<TooltipState>`.

## Import

```rust
use yororen_ui::headless::tooltip::{tooltip, TooltipState, TooltipPlacement};
```

## Minimal example

```rust
use yororen_ui::headless::tooltip::{tooltip, TooltipState, TooltipPlacement};
use yororen_ui::headless::button::button;
use gpui::Entity;

let tooltip_state: Entity<TooltipState> = cx.new(|cx| {
    let mut s = TooltipState::new(cx);
    s.set_placement(TooltipPlacement::Top);
    s.set_delay_ms(500);
    s
});

tooltip(
    "save-tip",
    "Save the current file (⌘S)",
    tooltip_state,
)
    .trigger(button("save-btn", cx).caption("Save").render(cx))
    .render(cx)
```

A typical lifecycle — wire the trigger's hover / focus to toggle the state:

```rust
tooltip_state.update(cx, |s, _cx| s.open());
// or, in a hover handler:
.on_hover({
    let entity = cx.entity();
    move |hovered, _window, cx| {
        entity.update(cx, |s, _cx| {
            let mut state = s.tooltip_state.clone();
            if hovered { state.update(cx, |s, _cx| s.open()); }
            else { state.update(cx, |s, _cx| s.close()); }
        });
    }
})
```

## State methods (called on `&Entity<TooltipState>` via `state.update(...)` or `state.read(...)`)

| Method | Purpose |
| --- | --- |
| `new(app)` | Mint a fresh state. Returns `Entity<Self>`. |
| `open()` / `close()` / `is_open()` | Show or hide the tooltip text. |
| `set_placement(p)` | `TooltipPlacement` enum (e.g. `Top`, `BottomStart`, `Right`). |
| `set_delay_ms(n)` | Delay (ms) before the tooltip appears. Default `0`. |
| `set_on_close(f)` | `Fn(&mut Window, &mut App) + 'static + Send + Sync`. |

## Props (the `TooltipProps` builder, set between factory and `.render`)

| Method | Purpose |
| --- | --- |
| `has_custom_bg(v)` | Tell the renderer the caller overrode the background. |
| `has_custom_fg(v)` | Tell the renderer the caller overrode the foreground. |
| `trigger(el)` | The trigger element (rendered in normal flow). |

## Notes

- Factory takes `(id, text, state: Entity<TooltipState>)` — three args. The text is the tooltip's content.
- `.render(cx)` is one-arg and returns `Stateful<Div>`.
- The trigger's hover / focus wiring is the caller's responsibility — pass a trigger element with the appropriate `on_hover` / `on_focus` handler that toggles the state.
- The renderer paints the tooltip text via `gpui::deferred` so it floats over the trigger.

## See also

Popover, ShortcutHint, Button
