# ClickableSurface

A generic clickable container (hover/active styles + handlers).

This is useful when you want “row-like” interaction but you don’t want the semantics of a button.

## Example

```rust
use yororen_ui::component::clickable_surface;

let view = clickable_surface()
    .child("Open")
    .on_click(|_ev, _window, _cx| {
        // ...
    });
```

## When to use

- Clickable rows and cards
- Making an existing layout clickable without changing its structure

Not a good fit:

- A standard action button (use `Button`)

## API

- `clickable_surface()`: constructor
- `id(...)`: stable identity override
- `clickable(bool)`: whether to react to clicks (default: `true`)
- `focusable(bool)`: whether to be keyboard-focusable (default: `false`)
- `variant(ActionVariantKind)`: theme variant used to derive default bg/hover styles
- `on_click(|ev, window, cx| ...)`: click handler
- `on_hover(|active, window, cx| ...)`: hover handler
- `bg(Hsla)` / `hover_bg(Hsla)`: override background colors
- `focus_ring(Hsla)`: focus-visible ring color

## Defaults

- No padding/size is applied; you typically provide your own `px_/py_/h_` etc.
- Not focusable by default (opt in via `focusable(true)` when needed)

## Notes

- `ClickableSurface` does not add padding/size by default; style it like any other container.

## Example: Clickable row shell

```rust
use gpui::{div, px};
use yororen_ui::component::{clickable_surface, label};

let view = clickable_surface()
    .focusable(true)
    .px_3()
    .py_2()
    .rounded_md()
    .child(div().flex().items_center().gap_2().child(label("Open")));
```
