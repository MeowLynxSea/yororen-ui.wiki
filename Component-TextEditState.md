# TextEditState

A helper type for text editing (selection, cursor, marked text) used by text input components.

This is not typically used directly in app UI layouts, but it can be useful when you need to
inspect or manipulate selections/cursor behavior.

## Example

```rust
use yororen_ui::component::TextEditState;

let mut state = TextEditState::new();
state.set_content("Hello");
state.move_to(5);
```

## When to use

- Implementing your own text input/editing component
- Inspecting selections or translating between UTF-16 offsets and Rust string offsets

## API highlights

- `content()` / `set_content(...)`
- `selected_range()` / `selected_text_range()`
- `move_to(offset)` / `select_to(offset)`
- `replace_text_in_range(...)` / `replace_and_mark_text_in_range(...)`
- UTF-16 helpers: `offset_from_utf16`, `offset_to_utf16`, `range_to_utf16`, `range_from_utf16`

## Defaults

- `TextEditState::new()` starts with empty content and a zero-length selection.
