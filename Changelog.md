# Changelog / release notes

This project currently tracks changes via git history.

## Changes (2025-02-14)

### ID System Improvements

- **Auto-generated IDs**: Components now automatically generate unique UUID-based IDs (e.g., `ui:text-input:a1b2c3d4-...`) when no ID is provided via `.id()`. This prevents runtime panics and ID collisions.
- **Recommended practice**: While IDs are now auto-generated, it is still recommended to provide stable IDs using `.id()` for components that manage state, as auto-generated IDs change on each render.

## Breaking changes (2025-02-13)

### ID System Changes

- **Removed automatic ID generation**: Components no longer automatically generate IDs using `Location::caller()`. This was causing issues in virtualized lists where IDs would collide.
- **Components requiring explicit IDs**: The following components now require an explicit `.id(...)` call and will panic if rendered without one:
  - TextInput, Select, Checkbox, Radio, RadioGroup, Switch, Slider
  - SearchInput, PasswordInput, TextArea, NumberInput
  - FilePathInput, ComboBox, KeybindingInput
  - DropdownMenu, ToggleButton, SplitButton
- **Optional IDs**: Other components (Button, Card, Badge, etc.) now have optional IDs - provide one only if needed for state management.

### New Features

- **TextInput.max_length()**: New method to limit input characters.
- **Modal.closable() / on_close()**: New methods to show close button and handle close events.
- **constants.rs**: New module with named constants for animation durations and timing values.

### Migration

Before:
```rust
// This would generate different IDs on each render
text_input().placeholder("Name")
```

After:
```rust
// Explicit ID required for stateful components
text_input().id("username").placeholder("Name")
```
