# Select

A non-editable dropdown.

Select is the lightweight dropdown for small option sets.

## Example

```rust
use gpui::ElementId;
use yororen_ui::component::{select, select_option};

let region = select()
    .key(ElementId::from((ElementId::from("settings"), "region")))
    .placeholder("Region")
    .options([
        select_option().value("us").label("US"),
        select_option().value("eu").label("EU"),
    ])
    .on_change(|value, _ev, _window, _cx| {
        // ...
    });
```

## When to use

- Small option sets where search is unnecessary

Not a good fit:

- Large option sets (use `ComboBox`)

## API

- `select()`: constructor
- `id(...) / key(...)`: stable identity
- `options([...])` / `option(SelectOption)`
- `select_option()` + `.value("...").label("...")` + `.disabled(true)`
- `value(String)`: set selected value (controlled)
- `placeholder("...")`
- `localized()`: use i18n placeholder (see [Internationalization](Design-Internationalization))
- `disabled(bool)`
- `menu_width(px(...))`: explicit menu width
- `on_change(|value, ev, window, cx| ...)`
- Styling: `bg/border/focus_border/text_color/height`

## Interaction and behavior

- Menu open state is internal (`ui:select:open`).
- Clicking outside closes the menu.

## Defaults

- Height: `36px`
- Placeholder: `"Select…"`
- If you omit `on_change` and `value`, Select owns an internal selected value.

## Notes

- For large option sets or when users need search, use `ComboBox`.
