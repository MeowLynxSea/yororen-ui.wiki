# Avatar

A user avatar: image, initials, or name. Optional status dot. Headless — visuals come from the registered `AvatarRenderer`.

## Import

```rust
use yororen_ui::headless::avatar::avatar;
```

## Minimal example

```rust
use yororen_ui::headless::avatar::avatar;
use yororen_ui::renderer::IconSource;

avatar("user-1", cx)
    .name("Ada Lovelace")
    .initials("AL")
    .size(px(40.0))
    .circle(true)
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `src(source)` | Image source for the avatar (URL, asset path, etc.). |
| `initials(s)` | Fallback initials when no `src` is available. |
| `name(s)` | Display name (also drives `aria-label` and tooltip text). |
| `size(px)` | Diameter / box size in pixels. |
| `circle(v)` | `true` = circle crop; `false` = rounded square. |
| `has_status(v)` | Show a status dot in the bottom-right corner. |

## Notes

- The factory takes `(id, _cx)`. The id is required so the renderer can keep `ElementId` stable across re-renders.
- No state entity is needed — `AvatarProps` is pure data.
- `.render(cx)` returns `Stateful<Div>`. Use `.into_any_element()` if you need to embed it inside another element that only accepts `AnyElement`.

## See also

Badge, Icon, Image, Label
