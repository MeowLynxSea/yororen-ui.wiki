# Image

An image element with optional alt text.

```rust
use yororen_ui::headless::image::{image, ImageSource};

image("cover", ImageSource::Resource("./assets/cover.jpg".into()), cx)
    .alt("Cover")
    .render(cx)
```

## Sources

`ImageSource::Resource` accepts:

- an `http://` / `https://` URL — fetched over HTTP;
- any other string — treated as a filesystem path. Relative paths
  resolve against the process working directory, so prefer absolute
  paths (e.g. built from `env!("CARGO_MANIFEST_DIR")`) when the
  launch directory is not fixed.

Use `ImageSource::Embedded` for keys in the app's registered
`gpui::AssetSource` (embedded assets), or `ImageSource::Handle` for a
pre-loaded `gpui::Image`.

## Props

| Method | Purpose |
| --- | --- |
| `alt(text)` | Alt text, surfaced as `aria-label`. |

`.render(cx)` returns `Stateful<Div>`. The exact `ImageSource` variants depend on your renderer.
