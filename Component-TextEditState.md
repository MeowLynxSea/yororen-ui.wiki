# TextEditState

> **Removed in v0.3 as a public component.** The v0.2 `TextEditState` headless component is no longer a public factory. The state machine it embodied was split into two building blocks that are still in the v0.3 headless layer.

## Import

```rust
use yororen_ui::headless::text_input::TextInputState;
use yororen_ui::headless::text_input_core::TextInputCore;
```

## Props

The v0.2 `text_edit_state` builder methods are gone. The replacement is to use the v0.3 public types directly:

| Type | Purpose |
| --- | --- |
| `TextInputCore` | The shared caret / selection / IME / cursor-blink state machine. |
| `TextInputState` | `TextInputCore` + value / placeholder / `max_length` / `on_change` / `on_submit`. |

## What replaced it

The caret / selection / IME / cursor-blink state machine now lives on `TextInputCore` (a public type re-exported at `yororen_ui::headless::text_input_core::TextInputCore` and via `yororen_ui::headless::text_input::TextInputCore`). Every text-style input in v0.3 — `text_input`, `text_area`, `password_input`, `search_input`, `number_input`, `file_path_input`, `keybinding_input`, and the trigger half of `combo_box` — composes a `TextInputCore` (directly or via `TextInputState`).

If you are building a custom text input on top of the same state machine, the public types you can use are:

| Type | Path | Purpose |
| --- | --- | --- |
| `TextInputCore` | `yororen_ui::headless::text_input_core::TextInputCore` | The shared caret / selection / IME / cursor-blink state machine. |
| `TextInputState` | `yororen_ui::headless::text_input::TextInputState` | `TextInputCore` + value / placeholder / `max_length` / `on_change` / `on_submit`. |

## Minimal example

```rust
use yororen_ui::headless::text_input::TextInputState;
use yororen_ui::headless::text_input_core::TextInputCore;

fn new_state(cx: &mut gpui::App) -> TextInputState {
    TextInputState::new(cx)
}

fn read_caret(state: &TextInputState) -> usize {
    state.caret  // deref-coerced to TextInputCore::caret
}
```

## Notes

- The `helpers::text_edit_state` module path is **gone** in v0.3.
- `TextInputCore` is what `TextInputState::Deref`s to, so field access (`state.caret`, `state.selection_start`, `state.scroll_x`) still works.
- For a fully custom input, hold the `TextInputCore` (or `TextInputState`) on the parent view and implement `EntityInputHandler` for it the way `TextInputState` does.

## See also

TextInput, TextArea, ComboBox, Helpers (removed in v0.3)
