# Image

An image element with optional alt text.

```rust
use yororen_ui::headless::image::image;
use yororen_ui::renderer::ImageSource;

image("cover", ImageSource::Asset("covers/1.jpg".into()), cx)
    .alt("Cover")
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `alt(text)` | Alt text, surfaced as `aria-label`. |

`.render(cx)` returns `Stateful<Div>`. The exact `ImageSource` variants depend on your renderer.