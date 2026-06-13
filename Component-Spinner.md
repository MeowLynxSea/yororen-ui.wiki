# Spinner

> **Removed in v0.3.** The v0.2 `Spinner` headless component does not exist in the v0.3 headless layer.

## Import

There is no `spinner` factory in `yororen_ui::headless`. There is nothing to import.

## What replaced it

There is no headless `spinner` factory. Use one of:

- **`ProgressBar` in indeterminate mode** (`progress(...).indeterminate(true)`) for a thin animated bar.
- **An inline SVG spinner** at the app layer (the renderer crate ships example SVGs; or import one of your own).
- **A plain text loading state** (e.g. `label("Loading…", cx).render(cx)`) if visual animation isn't required.

## Minimal example (indeterminate ProgressBar)

```rust
use yororen_ui::headless::progress::progress;

progress("loading", cx)
    .indeterminate(true)
    .render(cx)
```

## Props

There are no props. The v0.3 headless layer does not ship a `spinner` factory. Use `ProgressBar` in indeterminate mode, an inline SVG spinner, or a plain text loading state.

## Notes

- The headless layer does not ship a `spinner` factory in v0.3.
- For a thin animated bar, use `ProgressBar` in indeterminate mode. For a circular spinner, build the SVG at the app layer.

## See also

ProgressBar, ProgressCircle (removed in v0.3), Skeleton
