# Switch

A toggle switch.

Switch can be controlled or uncontrolled:

- Controlled: provide `checked` + `on_toggle`.
- Uncontrolled: omit `on_toggle` and the switch manages its own state.

## Example

```rust
use gpui::ElementId;
use yororen_ui::component::switch;

let view = switch()
    .key(("settings", "notifications"))
    .checked(true)
    .on_toggle(|checked, _ev: Option<&gpui::ClickEvent>, _window, _cx| {
        // ...
    });
```

## When to use

- Modern on/off toggles in settings

## API

- `switch()`: constructor
- `id(...) / key(...)`: stable identity (recommended for keyed state management; auto-generated if not provided)
- `checked(bool)`
- `disabled(bool)`
- `tone(Hsla)`: override accent when checked
- `on_toggle(|checked, ev: Option<&gpui::ClickEvent>, window, cx| ...)`: `ev` is `Some(event)` for user clicks, `None` for programmatic changes

## Defaults

- Track size: `34x18`
- Knob size: `14x14`
- Accent when checked: `tone(...)` or `theme.action.primary.bg`

## Notes

- Switch is focusable and shows a focus-visible border.

## Example: Uncontrolled switch

```rust
use yororen_ui::component::switch;

let view = switch().key(("demo", "notifications")).checked(false);
```
