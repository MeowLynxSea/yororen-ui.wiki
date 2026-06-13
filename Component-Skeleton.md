# Skeleton

A loading placeholder. Renders a soft block in the same shape as the content it stands in for. No data, no state.

## Import

```rust
use yororen_ui::headless::skeleton::skeleton;
```

## Minimal example

```rust
use yororen_ui::headless::skeleton::skeleton;

skeleton("avatar-placeholder", cx)
    .block(true)
    .rounded(true)
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `block(v)` | Render as a full-width block. |
| `block_sharp(v)` | Like `block` but with sharp corners (no rounding). |
| `rounded(v)` | Render with a soft rounded shape (default for the non-block variant). |

## Notes

- Factory takes `(id, _cx)`.
- The id is required so the renderer can keep the shimmer animation's keyed state.
- `.render(cx)` returns `Div` (not `Stateful<Div>`) — the skeleton does not need a stateful element id.

## See also

ProgressBar, Spinner (removed in v0.3), EmptyState
