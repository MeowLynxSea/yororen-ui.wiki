# Accessibility

Yororen UI is committed to providing accessible components for enterprise applications. This document outlines the accessibility (A11y) features and best practices for building inclusive UIs.

## Overview

Accessibility support in Yororen UI includes:

- Keyboard navigation foundation
- Focus management
- ARIA attribute definitions
- Screen reader compatibility

## Keyboard Navigation

All interactive components support keyboard navigation by default:

- **Tab**: Move focus to the next focusable element
- **Shift+Tab**: Move focus to the previous focusable element
- **Space/Enter**: Activate buttons, toggle checkboxes/radios, select options
- **Escape**: Close dialogs, dropdowns, popovers

### Focus Ring

The `FocusRing` component provides visual focus indication:

```rust
use yororen_ui::component::focus_ring;

focus_ring()
    .color(cx.theme().border.focus)
    .radius(px(4.))
```

Components with `.focusable()` automatically include focus ring styling via `.focus_visible()`.

## Focus Management

### FocusTrap

The `FocusTrap` component helps trap focus within a container (e.g., modal dialogs):

```rust
use yororen_ui::a11y::focus_trap;

focus_trap()
    .id("modal-trap")
    .trap_focus(true)
    .child(modal_content)
```

### FocusTrapState

For programmatic focus management:

```rust
use yororen_ui::a11y::FocusTrapState;

let mut trap_state = FocusTrapState::new();

// When opening a modal
trap_state.activate(window, cx);

// When closing a modal
trap_state.deactivate(window, cx);
```

## ARIA Support

Yororen UI provides ARIA role and attribute definitions through the `a11y` module:

### Role Enum

```rust
use yororen_ui::a11y::Role;

Role::Dialog      // role="dialog"
Role::Combobox   // role="combobox"
Role::Listbox    // role="listbox"
Role::Option     // role="option"
Role::Menu       // role="menu"
Role::MenuItem   // role="menuitem"
Role::Checkbox   // role="checkbox"
Role::Radio      // role="radio"
Role::Switch     // role="switch"
```

### Attribute Builder

```rust
use yororen_ui::a11y::aria;

let attrs = aria()
    .role(Role::Dialog)
    .aria_label("Confirm dialog")
    .aria_modal(true)
    .build();
// Returns: vec![
    ("role".to_string(), "dialog".to_string()),
    ("aria-label".to_string(), "Confirm dialog".to_string()),
    ("aria-modal".to_string(), "true".to_string()),
// ]
```

### Preset Attribute Helpers

```rust
use yororen_ui::a11y::{dialog, combobox, option};

// Dialog attributes
let dialog_attrs = dialog::attrs(Some("title-id"), Some("desc-id"));

// Combobox attributes
let combo_attrs = combobox::attrs(false, Some("active-option-id"), Some("list-id"));

// Option attributes (selected, disabled)
let option_attrs = option::attrs(true, false);
```

## Component Accessibility

### Modal

- `role="dialog"`: Identifies the element as a dialog
- `aria-modal="true"`: Indicates modal behavior
- `aria-labelledby`: Links to the title element
- `aria-describedby`: Links to descriptive content (via `.described_by()`)

```rust
use yororen_ui::component::modal;

modal()
    .title("Confirm Action")
    .described_by("description-id")
    .content("Are you sure you want to proceed?")
    .actions(...)
    .closable(true)
```

### Select / ComboBox

- `role="combobox"`: Identifies as a combobox
- `aria-expanded`: Tracks open/closed state
- `aria-haspopup="listbox"`: Indicates dropdown behavior
- `aria-controls`: Links to the menu container
- Unique menu IDs for proper association

### DropdownMenu

- `role="menu"`: Identifies as a menu container
- `role="menuitem"`: Identifies menu items
- Keyboard navigation support (arrow keys)

### Form Controls

- **Checkbox**: `role="checkbox"`, `aria-checked`
- **Radio**: `role="radio"`, `aria-checked`
- **Switch**: `role="switch"`, `aria-checked`

All form controls support:
- Keyboard activation (Space/Enter)
- Focus management
- Disabled state handling

## Best Practices

### 1. Always Provide Labels

```rust
// Good: Using Label component
label("Accept terms").child(checkbox().id("accept"))

// Avoid: Missing label association
checkbox().id("accept")
```

### 2. Use Semantic HTML Elements

Choose components that match the semantic meaning:
- Use `Button` for actions
- Use `Select`/`ComboBox` for selection
- Use `Checkbox` for boolean choices
- Use `RadioGroup` for mutually exclusive options

### 3. Maintain Focus Order

- Ensure logical tab order matches visual order
- Use `.id()` consistently for stateful components
- Consider focus management when opening/closing modals

### 4. Provide Visual and Non-Visual Feedback

- Don't rely solely on color to convey state
- Use icons, text, or patterns in addition to color
- Ensure disabled states are visually distinct

### 5. Test with Keyboard Only

Verify your UI works without a mouse:
- Can you navigate to all interactive elements?
- Can you activate all functions?
- Is the focus indicator visible?

## Framework Limitations

Currently, gpui's DOM attribute support is limited. Yororen UI provides:

- ARIA type definitions and builders
- Component documentation about accessibility features
- Proper ID management for associations

Full ARIA attribute rendering requires gpui framework enhancements.

## Related Components

- [FocusRing](Component-FocusRing)
- [Modal](Component-Modal)
- [Select](Component-Select)
- [ComboBox](Component-ComboBox)
- [DropdownMenu](Component-DropdownMenu)
- [Checkbox](Component-Checkbox)
- [Radio](Component-Radio)
- [Switch](Component-Switch)
