# Avatar

A user avatar: image, initials, or name. Optional status dot.

```rust
use yororen_ui::headless::avatar::avatar;

avatar("user-1", cx)
    .name("Ada Lovelace")
    .initials("AL")
    .circle(true)
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `src(source)` | Image source: an `http(s)://` URL or a filesystem path (relative paths resolve against the process working directory). When set, the image is shown; otherwise initials/name are used. |
| `initials(s)` | Fallback when no `src`. |
| `name(s)` | Display name + `aria-label`. |
| `size(px)` | Diameter. |
| `circle(v)` | `true` = circle; `false` = rounded square. |
| `has_status(v)` | Show the status dot. |
| `status_color(hsla)` | Status dot color. |

`.render(cx)` returns `Stateful<Div>`. Pure data — no state entity.

See also: [Badge](Component-Badge), [Icon](Component-Icon), [Image](Component-Image).