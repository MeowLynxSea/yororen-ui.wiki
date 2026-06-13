# Popover

A floating panel that anchors to a trigger element. Used for menus, settings flyouts, autocomplete suggestions, and any small "pop this near something" UI.

The caller owns a `Entity<PopoverState>`.

## Import

```rust
use yororen_ui::headless::popover::{popover, PopoverState, PopoverPlacement};
```

## Minimal example

```rust
use yororen_ui::headless::popover::{popover, PopoverState, PopoverPlacement};
use yororen_ui::headless::button::button;
use yororen_ui::headless::label::label;
use gpui::Entity;

let popover_state: Entity<PopoverState> = cx.new(|cx| {
    let mut s = PopoverState::new(cx);
    s.set_placement(PopoverPlacement::BottomEnd);
    s.set_dismiss_on_outside_click(true);
    s
});

let entity = cx.entity();
popover("user-menu", popover_state)
    .trigger(button("user-btn", cx)
        .caption("Profile")
        .on_click({
            let entity = cx.entity();
            move |_event, _window, cx| {
                popover_state.update(cx, |s, _cx| s.toggle());
            }
        })
        .render(cx))
    .content(label("user-email", "ada@example.com", cx).render(cx))
    .render(cx)
```

## Props (state methods on `&Entity<PopoverState>` via `state.update(...)` / `state.read(...)`)

The headless `popover(id, state)` factory takes the id and the state entity. The trigger and content are passed via `.trigger(...)` and `.content(...)` as pre-built `AnyElement`s. All runtime control flows through methods on the state. The methods shown below are the 6 most common.

| Method | Purpose |
| --- | --- |
| `new(app)` | Mint a fresh state. Returns `Entity<Self>`. |
| `open()` / `close()` / `toggle()` | Show or hide. |
| `is_open()` / `is_visible()` | Current state. |
| `set_placement(p)` | `PopoverPlacement` enum (e.g. `Bottom`, `BottomEnd`, `RightStart`). |
| `set_width(px)` | Force a fixed width. |
| `set_dismiss_on_escape(v)` | Pressing Escape closes the popover. |
| `set_dismiss_on_outside_click(v)` | Clicking outside the trigger + content closes the popover. |
| `set_on_close(f)` | `Fn(&mut Window, &mut App) + 'static + Send + Sync`. |

## Notes

- Factory takes `(id, state: Entity<PopoverState>)`.
- `.render(cx)` is one-arg and returns `Stateful<Div>`. Children are passed as pre-built `AnyElement`s via `.trigger(...)` and `.content(...)`.
- The popover's "open on trigger click" wiring is the caller's responsibility — add a `on_click` to the trigger element that calls `state.toggle()`. The popover itself does not intercept the trigger's clicks.
- The renderer floats the content with `gpui::deferred` and absolute positioning; you do not need to do this yourself.

## See also

Modal, DropdownMenu, Tooltip, Form
