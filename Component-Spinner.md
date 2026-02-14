# Spinner

An animated indeterminate loading indicator.

`Spinner` is a lightweight progress/status primitive for "work in progress" states. It consumes
minimal visual space and is ideal for inline loading feedback.

## When to use

- Loading states for small regions (inline rows, buttons, panels)
- Background work where you don't have a deterministic progress value

Not a good fit:

- Long-running tasks where you can report progress (use `ProgressBar` / `ProgressCircle`)
- Full-screen blocking loading states (app/widget layer)

## API

- `spinner()`: constructor (uses caller location to generate a default id)
- `id(...)`: stable identity override
- `size(SpinnerSize)`: preset size (`Sm` / `Md` / `Lg`)
- `diameter(px(...))`: explicit diameter (overrides preset)
- `stroke(px(...))`: explicit stroke thickness (overrides preset)
- `color(Hsla)`: override spinner arc color

## Defaults

- Size preset: `SpinnerSize::Md`
- Track color: `theme.border.muted`
- Indicator color: `theme.action.primary.bg`

## Notes

- Prefer `Spinner` for indeterminate work. For determinate progress, use `ProgressBar` or `ProgressCircle`.
- When rendering many spinners (e.g. a large list), consider only showing them for the active row to reduce visual noise.

## Example

```rust
use gpui::px;
use yororen_ui::component::{SpinnerSize, spinner};

let a = spinner().size(SpinnerSize::Sm);
let b = spinner().diameter(px(24.)).stroke(px(3.));
```
