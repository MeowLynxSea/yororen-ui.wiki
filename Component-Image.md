# Image

A headless image. Source is required at construction time (no `src` builder method).

## Import

```rust
use yororen_ui::headless::image::image;
```

## Minimal example

```rust
use yororen_ui::headless::image::image;
use yororen_ui::renderer::ImageSource;

image("hero", ImageSource::Asset("banner.png".into()), cx)
    .alt("Hero banner")
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `alt(text)` | Alternative text for accessibility. The renderer surfaces it as `aria-label`. |

The factory's second argument is the `ImageSource`.

## Notes

- Factory takes `(id, source, _cx)`.
- `ImageSource` lives in `yororen_ui::renderer` (re-exported from headless). The exact variants depend on the renderer.
- `.render(cx)` returns `Stateful<Div>`.

## See also

Avatar, Icon
