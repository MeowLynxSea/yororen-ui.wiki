# Helpers

> **Removed in v0.3.** The v0.2 helpers (`compute_input_style`, `use_internal_state`, etc.) do not exist in the v0.3 headless layer.

## Import

There is no `helpers` module under `yororen_ui::headless` in v0.3. There is nothing to import.

## What replaced them

The v0.3 headless layer is purely **declarative**: every prop is a plain field on a `XxxProps` struct, every style override is a typed builder method, and the renderer supplies all visual decisions. There is no "helper" function to call.

Concretely:

- `compute_input_style` → set the `has_custom_bg` / `custom_bg` / `custom_border` / `custom_focus_border` / `custom_text_color` props on the input directly. The renderer reads them.
- `use_internal_state` → the renderer mints the entity itself via `window.use_keyed_state(...)`. The caller passes props, not a state entity.
- The v0.2 closure-capture helper for `on_*` callbacks → in v0.3 use the `cx.entity().clone()` pattern:

```rust
.on_change({
    let entity = cx.entity();
    move |new: &str, _window, cx| {
        entity.update(cx, |s, _cx| s.field = new.to_string());
    }
})
```

## Minimal example

Replace a v0.2 helper-driven input with a v0.3 prop-driven one:

```rust
use yororen_ui::headless::text_input::text_input;

text_input("name-input")
    .placeholder("Name")
    .disabled(false)
    .on_change({
        let entity = cx.entity();
        move |new: &str, _window, cx| {
            entity.update(cx, |s, _cx| s.name = new.to_string());
        }
    })
    .render(cx, window)
```

## Notes

- There is no `helpers` module under `yororen_ui::headless`.
- Custom visual overrides on inputs go through the typed `custom_*` / `has_custom_*` props, not a helper function.

## Props

There are no props. The v0.3 headless layer is purely declarative: every prop is a typed field on a `XxxProps` struct, and visual decisions are supplied by the renderer. There is no "helper" function to call.

| Old v0.2 helper | v0.3 replacement |
| --- | --- |
| `compute_input_style` | Set the `has_custom_bg` / `custom_bg` / `custom_border` / `custom_focus_border` / `custom_text_color` props on the input directly. |
| `use_internal_state` | The renderer mints the entity itself via `window.use_keyed_state(...)`. The caller passes props, not a state entity. |
| v0.2 closure-capture helper for `on_*` callbacks | The `cx.entity().clone()` pattern (see the example below). |

## See also

TextInput, Form, Migration
