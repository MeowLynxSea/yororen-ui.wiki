# Keyed state (`key(...)` / `id(...)`)

`gpui` stores many pieces of UI state (cursor, selection, open menus, toggles, etc.) against an
`ElementId`.

Yororen UI uses the convention:

- Any Component that owns internal state should expose `key(...)`.
- `key(...)` is an alias of `id(...)`.

When to use:

- Any repeated UI (lists/grids).
- Virtualized rows.
- Anything reorderable.

Guideline:

- Keys should come from your data model (id/uuid/path).
- Do not use call-site location as identity when virtualization can recycle rows.

## Components using keyed state

The following components use `gpui::Window::use_keyed_state` internally to manage state:

- `TextInput`
- `Select`
- `Checkbox`
- `Radio`
- `RadioGroup`
- `Switch`
- `Slider`
- `SearchInput`
- `PasswordInput`
- `TextArea`
- `NumberInput`
- `FilePathInput`
- `ComboBox`
- `KeybindingInput`
- `DropdownMenu`
- `ToggleButton`
- `SplitButton`

These components will automatically generate a unique ID (e.g., `ui:text-input:a1b2c3d4-...`) if no ID is provided via `.id()`. However, for proper state management across re-renders, it is recommended to provide stable, unique IDs using `.id()`.

## Example

```rust
use gpui::ElementId;
use yororen_ui::component::{text_input, virtual_row};

let row = virtual_row(("settings", "username-row"))
    .child(
        text_input()
            .key(ElementId::from((ElementId::from("settings"), "username")))
            .placeholder("Username"),
    );
```
