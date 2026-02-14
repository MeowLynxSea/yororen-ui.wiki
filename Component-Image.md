# Image

Displays an image with loading + fallback placeholders.

`Image` supports two sources:

- Embedded `Arc<gpui::Image>`: Load from bytes using `image_from_bytes()`, typically PNG or JPEG format
- A file path (`PathBuf`): Direct file system path to an image file

## Example

```rust
use std::sync::Arc;
use gpui::Image;
use yororen_ui::component::image;

// Load from file path
let path = std::path::PathBuf::from("path/to/image.png");
let view = image(path);

// Or load from bytes
let bytes = std::fs::read("path/to/image.png").unwrap();
let img: Arc<Image> = yororen_ui::component::image_from_bytes(bytes).unwrap();
let view = image(img);
```

## When to use

- Thumbnails and content images
- Displaying local images from a file path

## API

- `image(source)`: constructor (`source` can be `Arc<Image>` or `PathBuf`)
- `fit(ImageFit)`:
  - `Contain` (default)
  - `Cover`

Helper:

- `image_from_bytes(Vec<u8>) -> Arc<Image>`: convenience to build a PNG image

## Notes

- Supported formats: PNG, JPEG, WebP (via gpui's Image decoding)
- The view uses `with_loading(...)` and `with_fallback(...)` placeholders.
- For large images, consider using lazy loading or downscaling to reduce memory usage.

## Defaults

- Fit: `ImageFit::Contain`
- Placeholder background: `theme.surface.sunken`
