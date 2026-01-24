# ContextMenuTrigger

A right-click trigger primitive.

This is a low-level building block: it detects a right mouse down and calls your handler.
The actual context menu rendering (popover, dropdown, custom overlay) is owned by your app/widget.

## Example

```rust
use yororen_ui::component::context_menu_trigger;

let view = context_menu_trigger().on_open(|_ev, _window, _cx| {
    // show a context menu / popover in your app
});
```

## When to use

- Add a context menu trigger to rows/cards
- Implement file-tree or list item menus

## Recipes

- `Guide-Recipes-ContextMenu`

## API

- `context_menu_trigger()`: constructor
- `id(...)`: stable identity
- `enabled(bool)`: enable/disable the trigger (default: `true`)
- `consume(bool)`: stop propagation when triggered (default: `true`)
- `variant(ActionVariantKind)`: theme variant used to derive bg/hover colors
- `on_open(|mouse_down, window, cx| ...)`: called on right mouse down
- `bg(Hsla)` / `hover_bg(Hsla)`: override background colors

## Notes

- This component only installs a right-click handler; it does not show any menu by itself.

## Defaults

- `enabled(true)`
- `consume(true)`
- Variant: `ActionVariantKind::Neutral`
