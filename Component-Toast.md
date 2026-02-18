# Toast

A single toast primitive.

This is just the visual element (one toast). List/queue placement belongs in a widget layer.

## When to use

- A single status notification (saved, network error, syncing, etc.)
- Stacking, queuing, and auto-dismiss behavior should be handled at a higher layer (widget/app)

## Related

- For toast queue management, persistence, and callbacks, see [NotificationCenter](Guide-Notification)
- [Demos](Demos) - Complete working examples

## API

- `toast()`: constructor
- `.message("...")`: set the toast message
- `kind(ToastKind)`:
  - `Neutral | Success | Warning | Error | Info`
- `icon(bool)`: whether to show the leading icon (default: `true`)
- `wrap(bool)`:
  - default `false`: **single-line + ellipsis** (recommended toast default)
  - `true`: allow wrapping (typically used with `max_width`)
- `width(px(...))`: fixed width
- `max_width(px(...))`: max width (overflow either wraps or ellipsizes depending on `wrap`)
- `content(...)`: custom content element (overrides `.message()`)
- `trailing(...)`: element to render at the end of the toast row (e.g., close button)
- `bg(...) / fg(...)`: override default theme colors

## Layout behavior

- By default, Toast sizes to fit its content.
  - In a `flex_col()` container, to avoid cross-axis stretching, Toast sets `align_self = FlexStart`.
- When you set `width` or `max_width`, the internal text area switches to a flexible layout so
  ellipsis/wrapping works correctly.

## Defaults

- `kind(ToastKind::Neutral)`
- `icon(true)`
- `wrap(false)` (single-line + ellipsis)

## Example

```rust
use yororen_ui::component::{toast, ToastKind};

let view = toast()
    .message("Saved")
    .kind(ToastKind::Success);
```

## Example: Fixed width

```rust
use gpui::px;
use yororen_ui::component::{toast, ToastKind};

let view = toast()
    .message("Fixed width")
    .kind(ToastKind::Info)
    .width(px(260.));
```

## Example: Max width + wrapping

```rust
use gpui::px;
use yororen_ui::component::{toast, ToastKind};

let view = toast()
    .message("A longer message that should wrap")
    .kind(ToastKind::Error)
    .max_width(px(360.))
    .wrap(true);
```

## Example: Custom content

```rust
use yororen_ui::component::{toast, ToastKind, label};

let view = toast()
    .kind(ToastKind::Info)
    .wrap(true)
    .max_width(px(300.))
    .content(
        div()
            .flex()
            .flex_col()
            .gap_1()
            .child(label("Custom title").strong(true).inherit_color(true))
            .child(label("Custom message body").inherit_color(true))
    );
```
