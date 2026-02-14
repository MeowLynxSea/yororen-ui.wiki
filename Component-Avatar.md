# Avatar

Displays a user/avatar image.

Avatar is a small image container with sensible defaults for user icons. Use `.w()` and `.h()`
(or `.size()`) to set dimensions.

- Default size: `40px` (via theme `size_10()`)
- Default shape: `AvatarShape::Circle`
- Optional status dot: `.status(color)`

## Example

```rust
use gpui::{px, Image};
use std::sync::Arc;
use yororen_ui::component::{avatar, AvatarShape};

// Loading from bytes (e.g., file or network)
let image_bytes = std::fs::read("path/to/avatar.png").ok();
let image = image_bytes.and_then(|bytes| yororen_ui::component::image_from_bytes(bytes).ok());
let view = avatar(image.map(Arc::new))
    .w(px(40.))
    .h(px(40.))
    .shape(AvatarShape::Circle);
```

## When to use

- User profile pictures
- Account switchers / user menus
- Small “who is this” identity chips (often combined with `Label`)

Not a good fit:

- Arbitrary content thumbnails (use `Image`)

## API

- `avatar(Option<Arc<Image>>)` / `Avatar::new(...)`: constructor
- `shape(AvatarShape)`:
  - `Circle` (default)
  - `Square`
- `bg(Hsla)`: background behind the image / fallback
- `status(Hsla)`: render a small status dot (online / busy / etc.)
- Styling: use `.w(px(...))` and `.h(px(...))` (or `.size(px(...))`) to set dimensions

## Layout and behavior

- When `image` is `None`, Avatar renders a simple fallback (`"?"`).
- The status dot is positioned bottom-right and has a border matching `theme.surface.base` so it
  reads well on top of the avatar.

## Defaults

- Size: `40px` (theme `size_10()`)
- Shape: `Circle`
- Fallback content: `"?"` when no image is provided

## Example: Status dot

```rust
use gpui::rgb;
use yororen_ui::component::avatar;

let view = avatar(None).status(rgb(0x00FF00));
```

## Example: Square avatar + fallback background

```rust
use gpui::rgb;
use yororen_ui::component::{avatar, AvatarShape};

let view = avatar(None)
    .shape(AvatarShape::Square)
    .bg(rgb(0xEFEFF2));
```
