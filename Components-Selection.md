# Selection

Selection components choose one value from a set. They differ in how much space they use, whether the options are always visible, and whether the text is editable.

```rust
use yororen_ui::headless::combo_box::ComboBoxState;
use yororen_ui::headless::grid_view::GridViewState;
use yororen_ui::headless::listbox::ListboxState;
use yororen_ui::headless::select::SelectState;
```

## Choosing a selector

| Component | Options visible | Searchable | Keyboard | Best for |
| --- | --- | --- | --- | --- |
| [Select](#select) | On open | No | Arrows, Enter, Escape | 5–20 options in a compact form |
| [ComboBox](#combobox) | On open | Yes (editable) | Type, arrows, Enter | Long or dynamic option sets |
| [Listbox](#listbox) | Always | No | Arrows, Enter | A visible list in a panel |
| [GridView](#gridview) | Always | No | Arrows in a grid | Visual/tile choices |

All four store their state in an entity you create once. The factory takes the entity by value, so clone it per frame.

## Select

```rust
use yororen_ui::headless::select::{SelectOption, SelectState, select};

// Once, in the view constructor:
let role = SelectState::new(cx);
role.update(cx, |state, _| {
    state.set_options(vec![
        SelectOption::new("admin", "Administrator"),
        SelectOption::new("editor", "Editor"),
        SelectOption::new("viewer", "Viewer").disabled(true),
    ]);
    state.set_value("editor");
    state.set_placeholder("Choose a role");
});

// Every frame:
select("role", self.role.clone()).render(cx)
```

| State method | Effect |
| --- | --- |
| `set_options(Vec<SelectOption>)` | Replace the option list |
| `set_value(value)` | Mark the current value |
| `set_placeholder(text)` | Trigger text when nothing is selected |
| `open()` / `close()` / `toggle()` | Control the dropdown |
| `highlight(index)` / `highlight_next()` / `highlight_prev()` | Keyboard highlight |
| `pick(value, window, cx)` | Select a value and fire `on_change` |
| `select_highlighted(window, cx)` | Commit the highlighted option |
| `set_on_change(f)` | `Fn(SharedString, &mut Window, &mut App)` |
| `is_open()` / `is_visible()` | Open / animation state |

The renderer draws the trigger and the dropdown, handles pointer selection, and routes arrow keys, Enter, Escape, and outside clicks. `scroll_highlighted_into_view()` is called by the dropdown to keep the highlighted row visible; you do not need to call it manually.

`SelectOption::new(value, label)` — `value` is the stable identifier passed to `on_change`, `label` is what the user sees. `.disabled(true)` skips an option during navigation.

### Wiring the change callback

Set the callback where the entity is created, or refresh it each frame if it captures changing data:

```rust
let role_state = self.role.clone();
let entity = cx.entity();
role_state.update(cx, |state, _| {
    state.set_on_change(move |value, _window, cx| {
        entity.update(cx, |view, cx| {
            view.role = value.to_string();
            cx.notify();
        });
    });
});
```

## ComboBox

An editable selector: type to filter, or open the list and pick.

```rust
use yororen_ui::headless::combo_box::{ComboBoxOption, ComboBoxState, combo_box};

let city = ComboBoxState::new(cx);
city.update(cx, |state, _| {
    state.set_options(vec![
        ComboBoxOption::new("berlin", "Berlin"),
        ComboBoxOption::new("lisbon", "Lisbon"),
        ComboBoxOption::new("tokyo", "Tokyo"),
    ]);
    state.set_placeholder("Search a city");
    state.set_editable(true);
});

// Every frame:
combo_box("city", self.city.clone()).render(cx, window)
```

| State method | Effect |
| --- | --- |
| `set_options(Vec<ComboBoxOption>)` | Option set |
| `set_text(text)` | Text in the embedded input |
| `set_value(value)` | Selected value |
| `set_editable(bool)` | Allow typing |
| `pick(value, window, cx)` | Select and notify |
| `commit_text(window, cx)` | Commit the typed text |
| `select_highlighted(window, cx)` | Commit the highlighted option |
| `set_on_change(f)` | `Fn(SharedString, &mut Window, &mut App)` |

With `set_editable(false)` the control is selection-only: the trigger
text cannot be edited, and the option list is never filtered by the
selected label. Reopening it always lists every option, so the user can
switch values without clearing the text. Filtering by the typed text only
applies while `editable` is `true`.

`combo_box` renders through `.render(cx, window)` because it embeds a text input and registers an IME handler.

## Listbox

A scrollable, always-visible list with single selection.

```rust
use yororen_ui::headless::listbox::{ListboxOption, ListboxState, listbox};

let inbox = ListboxState::new(cx);
inbox.update(cx, |state, _| {
    state.set_options(vec![
        ListboxOption::new("inbox", "Inbox"),
        ListboxOption::new("archive", "Archive"),
        ListboxOption::new("trash", "Trash"),
    ]);
    state.set_selected("inbox");
});

listbox("mailboxes", self.inbox.clone()).render(cx)
```

| State method | Effect |
| --- | --- |
| `set_options(Vec<ListboxOption>)` | Replace options |
| `set_selected(value)` | Selected value |
| `pick(value, window, cx)` | Select and fire the callback |
| `highlight_next()` / `highlight_prev()` | Move the keyboard highlight |
| `select_highlighted(window, cx)` | Commit the highlight |
| `set_on_change(f)` | `Fn(SharedString, &mut Window, &mut App)` |

Long lists scroll through the built-in `ScrollViewController`; the renderer keeps the highlighted row visible.

## GridView

A single-select grid of equal tiles. `set_columns(n)` controls both the layout and the up/down keyboard stride.

```rust
use yororen_ui::headless::grid_view::{GridViewOption, GridViewState, grid_view};

let theme = GridViewState::new(cx);
theme.update(cx, |state, _| {
    state.set_options(vec![
        GridViewOption::new("light", "Light"),
        GridViewOption::new("dark", "Dark"),
        GridViewOption::new("system", "System"),
        GridViewOption::new("high-contrast", "High contrast"),
    ]);
    state.set_columns(2);
    state.set_selected("system");
});

grid_view("theme-picker", self.theme.clone()).render(cx)
```

| State method | Effect |
| --- | --- |
| `set_options(Vec<GridViewOption>)` | Tiles |
| `set_columns(usize)` | Columns per row (minimum 1) |
| `set_selected(value)` | Selected tile |
| `pick(value, window, cx)` | Select and fire the callback |
| `highlight_next/prev()` | Linear movement (wraps) |
| `highlight_down/up()` | Row stride (no vertical wrap) |
| `set_on_change(f)` | `Fn(SharedString, &mut Window, &mut App)` |

## Composition: filter and preview

A search field, a listbox, and a preview pane:

```rust
use gpui::ParentElement;
use yororen_ui::headless::heading::{HeadingLevel, heading};
use yororen_ui::headless::label::label;
use yororen_ui::headless::layout::{Spacing, column, expanded, row};
use yororen_ui::headless::search_input::search_input;

row("browser", cx)
    .w_full()
    .gap(Spacing::Lg)
    .child(
        column("browser-left", cx)
            .w(gpui::px(260.))
            .gap(Spacing::Sm)
            .child(
                search_input("browser-search")
                    .placeholder("Filter…")
                    .value(self.filter.clone())
                    .on_change({
                        let entity = cx.entity();
                        move |value, _, cx| {
                            entity.update(cx, |view, cx| {
                                view.filter = value.to_string();
                                view.refresh_options();
                                cx.notify();
                            });
                        }
                    })
                    .render(cx, window),
            )
            .child(listbox("browser-list", self.list.clone()).render(cx))
            .render(cx),
    )
    .child(
        expanded("browser-preview", cx)
            .child(
                column("browser-preview-inner", cx)
                    .gap(Spacing::Sm)
                    .child(
                        heading(
                            "preview-title",
                            HeadingLevel::H3,
                            self.selected_title.clone(),
                            cx,
                        )
                        .render(cx),
                    )
                    .child(label("preview-body", self.selected_body.clone(), cx).render(cx))
                    .render(cx),
            )
            .render(cx),
    )
    .render(cx)
```

`refresh_options` is your own method: filter the source data and call `set_options` on the list state. The pattern — user input updates a view field, the view refreshes component state, `cx.notify()` schedules the frame — is the same for every selector.

## See also

- [Inputs and forms](Components-Inputs) — text fields and toggles.
- [Menus](Components-Menus) — command lists rather than value selection.
- [Accessibility](Accessibility) — keyboard expectations for selectors.
