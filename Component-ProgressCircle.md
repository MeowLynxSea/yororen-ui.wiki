# ProgressCircle

> **Removed in v0.3.** The v0.2 `ProgressCircle` headless component does not exist in the v0.3 headless layer.

## Import

There is no `progress_circle` factory in `yororen_ui::headless`. There is nothing to import.

## What replaced it

There is no headless `progress_circle` factory. Use one of:

- **`ProgressBar` (the linear `progress` factory)** for determinate progress — it has `value` / `max` / `label` / `indeterminate` props and lives at `yororen_ui::headless::progress::progress`.
- **An inline SVG circle** at the app layer, animated via gpui's animation API.
- **A plain text loading state** (e.g. `label("Loading…", cx).render(cx)`) if a spinner-style progress is not required.

## Minimal example (text fallback)

```rust
use yororen_ui::headless::label::label;

label("loading", "Loading…", cx).render(cx)
```

## Props

There are no props. The v0.3 headless layer does not ship a `progress_circle` factory. Use `ProgressBar` (the linear `progress` factory) for determinate progress, an inline SVG circle at the app layer, or a plain text loading state.

## Notes

- The headless layer does not ship a `progress_circle` factory in v0.3.
- For a determinate progress UI, prefer `ProgressBar` (linear). For a circular UI, build the SVG at the app layer.

## See also

ProgressBar, Spinner (removed in v0.3), Animation
