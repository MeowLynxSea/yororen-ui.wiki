# ListItem

A row in a list. Title plus optional description, leading icon, trailing icon, selected/disabled state, and click handler.

## Import

```rust
use yororen_ui::headless::list_item::list_item;
```

## Minimal example

```rust
use yororen_ui::headless::list_item::list_item;

list_item("item-1", "Ada Lovelace", cx)
    .description("mathematician")
    .leading_icon("user".into())
    .selected(self.selected_id == "item-1")
    .on_click({
        let entity = cx.entity();
        move |_event, _window, cx| {
            entity.update(cx, |s, _cx| s.selected_id = "item-1".into());
        }
    })
    .render(cx)
```

## Props

| Method | Purpose |
| --- | --- |
| `description(s)` | Secondary line below the title. |
| `leading_icon(s)` | Icon name shown on the left. |
| `trailing_icon(s)` | Icon name shown on the right (e.g. a chevron). |
| `selected(v)` | Apply the "selected" visual state. |
| `disabled(v)` | Disable the click handler and dim the row. |
| `on_click(closure)` | `Fn(&ClickEvent, &mut Window, &mut App) + 'static + Send + Sync`. |

## Notes

- Factory takes `(id, title, _cx)`. Title is required at construction.
- For a selectable list where only one item is selected, store the selected id in the parent view and pass `.selected(parent.selected_id == row_id)` for each row.
- `.render(cx)` returns `Stateful<Div>`.

## See also

Select, ComboBox, TreeItem, ClickableSurface
