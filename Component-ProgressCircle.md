# ProgressCircle

A circular determinate progress indicator.

`ProgressCircle` renders a themed track ring and a progress arc based on `value`.

## When to use

- Compact progress in dense layouts
- Places where a circular affordance reads better than a bar

Not a good fit:

- Indeterminate loading (use `Spinner`)

## API

- `progress_circle()`: constructor (uses caller location to generate a default id)
- `id(...)`: stable identity override
- `value(f32)`: determinate progress in `[0.0, 1.0]` (clamped)
- `size(ProgressCircleSize)`: preset size (`Sm` / `Md` / `Lg`)
- `diameter(px(...))`: explicit diameter (overrides preset)
- `stroke(px(...))`: explicit stroke thickness (overrides preset)
- `track_color(Hsla)`: override track ring color
- `indicator_color(Hsla)`: override progress arc color

## Defaults

- Size preset: `ProgressCircleSize::Md`
- Stroke: preset-dependent
- Track: `theme.border.muted`
- Indicator: `theme.action.primary.bg`

## Interaction and behavior

- Determinate only (no indeterminate mode). Use `Spinner` for indeterminate loading.
- `value` is clamped to `[0.0, 1.0]`.

## Example

```rust
use gpui::px;
use yororen_ui::component::progress_circle;

let a = progress_circle().value(0.25);
let b = progress_circle().diameter(px(40.)).stroke(px(5.)).value(0.66);
```
