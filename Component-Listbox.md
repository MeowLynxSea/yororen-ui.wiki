# Listbox

A scrollable single-select list of options. The renderer paints one row per option, marks the highlighted and selected rows, and fires `state.pick(value, …)` on click. `↑` / `↓` / `Home` / `End` / `Enter` move highlight and pick once a row is highlighted; disabled options are skipped.

The caller owns a `Entity<ListboxState>`.

## Import

```rust
use yororen_ui::headless::listbox::{listbox, ListboxOption, ListboxState};
```

## Minimal example

```rust
use yororen_ui::headless::listbox::{listbox, ListboxOption, ListboxState};
use gpui::Entity;

let listbox_state: Entity<ListboxState> = cx.new(|cx| {
    let mut s = ListboxState::new(cx);
    s.set_options(vec![
        ListboxOption::new("apple", "Apple"),
        ListboxOption::new("banana", "Banana"),
        ListboxOption::new("cherry", "Cherry").disabled(true),
        ListboxOption::new("durian", "Durian"),
    ]);
    s.set_on_change({
        let entity = cx.entity();
        move |value: SharedString, _window, cx| {
            entity.update(cx, |s, _cx| s.fruit = value.to_string());
        }
    });
    s
});

listbox("fruit", listbox_state).render(cx)
```

## Props (state methods on `&Entity<ListboxState>` via `state.update(...)` / `state.read(...)`)

The headless `listbox(id, state)` factory takes the id and the state entity. All runtime control flows through methods on the state. The methods shown below are the 6 most common; the full list is in the source.

| Method | Purpose |
| --- | --- |
| `new(app)` | Mint a fresh state. Returns `Entity<Self>`. |
| `set_options(opts)` | Replace the option list. |
| `set_selected(v)` | Seed the selected value (without firing `on_change`). |
| `set_on_change(f)` | `Fn(SharedString, &mut Window, &mut App) + 'static + Send + Sync`. Fires on pick. |
| `pick(value, w, cx)` | Pick `value` (a `SharedString`). The `value` arg is **mandatory**. |
| `select_highlighted(w, cx)` | Pick whatever option is currently highlighted. |
| `highlight_next()` / `highlight_prev()` | Move the highlighted option. |

`ListboxOption` builders: `new(value, label)`, `disabled(v)`.

## Notes

- Factory takes `(id, state: Entity<ListboxState>)`.
- `.render(cx)` is one-arg and returns `Stateful<Div>`.
- The keyboard-nav algorithm is shared with `Select`, `ComboBox`, and `Menu` via the `ListNavigable` trait (see `headless/list_navigable.rs`), so the four option-list surfaces move highlight identically.
- Disabled options (`ListboxOption::disabled(true)`) are visible but skipped by the highlight algorithm — the highlight never lands on them.
- The renderer responds to `↑` / `↓` / `Home` / `End` / `Enter` once the listbox has focus (after click or `Tab`).

## See also

Select, ComboBox, ListItem, Menu