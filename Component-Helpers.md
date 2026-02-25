# Helpers

This module provides common utility functions used across multiple components to reduce code duplication.

## Usage

Import the helpers from `yororen_ui::component`:

```rust
use yororen_ui::component::{compute_input_style, use_internal_state, create_internal_state};
```

## Functions

### Style Helpers

#### `compute_input_style`

Computes the input style based on theme and component properties. This function consolidates the common style resolution logic found in TextInput, NumberInput, Select, and other input components.

```rust
pub fn compute_input_style(
    theme: &Theme,
    disabled: bool,
    bg_color: Option<gpui::Hsla>,
    border_color: Option<gpui::Hsla>,
    focus_border_color: Option<gpui::Hsla>,
    text_color: Option<gpui::Hsla>,
) -> InputStyle
```

Returns an `InputStyle` struct containing:
- `bg`: The background color
- `border`: The border color
- `focus_border`: The focus border color
- `text_color`: The text color

#### `InputStyle`

A struct holding the computed style values for input components.

```rust
pub struct InputStyle {
    pub bg: gpui::Hsla,
    pub border: gpui::Hsla,
    pub focus_border: gpui::Hsla,
    pub text_color: gpui::Hsla,
}
```

### State Management Helpers

#### `use_internal_state`

Determines whether a component should use internal state management. A component is "uncontrolled" when no external value is provided and no on_change callback is provided.

```rust
pub fn use_internal_state(has_value: bool, has_on_change: bool) -> bool
```

#### `create_internal_state`

Creates a keyed state for internal value management.

```rust
pub fn create_internal_state<T: Clone + Default + 'static>(
    window: &mut Window,
    cx: &mut App,
    id: &ElementId,
    key: String,
    default_value: T,
    should_use: bool,
) -> Option<Entity<T>>
```

#### `resolve_controlled_state`

Resolves the controlled/uncontrolled state for a component. In "controlled" mode, the component's value is managed externally. In "uncontrolled" mode, the component manages its own internal state.

```rust
pub fn resolve_controlled_state<T: Clone + Default + 'static>(
    external: Option<&T>,
    internal: Option<&Entity<T>>,
    cx: &App,
    default_value: T,
) -> T
```

#### `update_internal_state`

Updates the internal state value if it exists.

```rust
pub fn update_internal_state<T: Clone + 'static>(
    internal: &Option<Entity<T>>,
    cx: &mut App,
    new_value: T,
)
```

#### `resolve_state_value`

Reads the value from internal state or returns the external value.

```rust
pub fn resolve_state_value<T: Clone + Default + 'static>(
    external: Option<&T>,
    internal: &Option<Entity<T>>,
    cx: &App,
) -> T
```

## Controlled vs Uncontrolled Components

Many input components in Yororen UI support both controlled and uncontrolled modes:

- **Controlled**: The component's value is managed externally via the `value` parameter and changes are communicated via `on_change` callback.
- **Uncontrolled**: The component manages its own internal state using keyed state.

The helper functions in this module make it easy to implement both patterns consistently across components.

## Note on `gpui::Entity<T>` Updates

Yororen UI uses `gpui::Entity<T>` for internal widget state and some demos use it for app state.
In `gpui-ce 0.3`, an `Entity::update(...)` does not automatically redraw: call `cx.notify()` inside the update closure when you want a refresh.
