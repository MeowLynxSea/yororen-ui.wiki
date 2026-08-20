# GridView

A single-select grid of uniformly sized tiles. `←` / `→` walk the linear option order (wrapping, exactly like [Listbox](Component-Listbox)); `↑` / `↓` jump a whole row stride without wrapping; `Home` / `End` / `Enter` behave as usual; disabled tiles are skipped.

```rust
use yororen_ui::headless::grid_view::{GridViewOption, GridViewState, grid_view};

let gridview_state = GridViewState::new(&mut **cx);
gridview_state.update(cx, |s, _| {
    s.set_columns(3);
    s.set_options(vec![
        GridViewOption::new("apple",  "Apple"),
        GridViewOption::new("banana", "Banana"),
        GridViewOption::new("cherry", "Cherry"),
        GridViewOption::new("durian", "Durian").disabled(true),
        GridViewOption::new("elderberry", "Elderberry"),
    ]);
    s.set_on_change({
        let entity = cx.entity();
        move |value, _, cx| entity.update(cx, |s, _| s.fruit = value.to_string());
    });
});

grid_view("fruit", gridview_state).render(cx)
```

## State methods

| Method | Purpose |
| --- | --- |
| `new(app)` | Mint a fresh state (4 columns by default). Returns `Entity<Self>`. |
| `set_options(opts)` | Replace the option list. |
| `set_columns(n)` | Tiles per row (clamped to ≥ 1). Drives both the rendered layout and the ↑ / ↓ stride. |
| `set_selected(v)` | Seed the selected value (without firing `on_change`). |
| `set_on_change(f)` | `Fn(SharedString, &mut Window, &mut App) + 'static + Send + Sync`. |
| `pick(value, w, cx)` | Pick `value` (a `SharedString`). |
| `select_highlighted(w, cx)` | Pick the currently highlighted tile. |
| `highlight_next()` / `highlight_prev()` | → / ← (shared wrap-around `ListNavigable` walk). |
| `highlight_down()` / `highlight_up()` | ↓ / ↑ (whole-row stride, no wrap; drifts past disabled tiles). |

`GridViewOption` builders: `new(value, label)`, `.disabled(v)`.

`.render(cx)` returns `Stateful<Div>`. The renderer lays the options out on an equal-width CSS grid (`repeat(n, minmax(0, 1fr))`), so a short last row keeps correctly-sized tiles instead of stretching them. The ← / → algorithm is shared with [Select](Component-Select), [ComboBox](Component-ComboBox), [Listbox](Component-Listbox), and [Menu](Component-Menu) via the `ListNavigable` trait; the ↑ / ↓ stride lives in `grid_view::highlight_down` / `highlight_up`.

In XML the tag is data-driven like `Listbox` — pass the state entity through:

```xml
<GridView id="my-grid" state={controller.gridview_state(cx)} />
```

See also: [Listbox](Component-Listbox), [Tree](Component-Tree), [VirtualRow](Component-VirtualRow).
