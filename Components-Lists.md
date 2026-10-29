# Lists and data

List-shaped components cover rows, tables, trees, virtualized collections, scrolling, disclosure, and page indicators.

```rust
use yororen_ui::headless::disclosure::disclosure;
use yororen_ui::headless::list_item::list_item;
use yororen_ui::headless::pips_pager::PipsPagerState;
use yororen_ui::headless::scroll_view::{ScrollViewController, scroll_view};
use yororen_ui::headless::table::{TableColumn, table};
use yororen_ui::headless::tree::{TreeData, node_id, tree};
use yororen_ui::headless::tree_item::tree_item;
use yororen_ui::headless::virtual_list::{
    UniformVirtualListController, VirtualListController, uniform_virtual_list, virtual_list,
};
```

## ListItem

A single row with a title, optional description, optional leading/trailing icons, and selection.

```rust
list_item(("project", ix), project.name.clone(), cx)
    .description(project.path.clone())
    .leading_icon("folder")
    .trailing_icon("arrow-right")
    .selected(self.selected == Some(ix))
    .on_click({
        let entity = cx.entity();
        move |_, _, cx| {
            entity.update(cx, |view, cx| {
                view.selected = Some(ix);
                cx.notify();
            });
        }
    })
    .render(cx)
```

| Method | Effect |
| --- | --- |
| `.description(text)` | Secondary line |
| `.leading_icon(name)` / `.trailing_icon(name)` | Built-in icon names |
| `.selected(bool)` | Selected styling |
| `.disabled(bool)` | Dim and block clicks |
| `.on_click(f)` | `Fn(&ClickEvent, &mut Window, &mut App)` |

For simple rows, `list_item` is lighter than composing labels and icons manually. For rich rows (avatars, badges, multiple actions), compose your own row layout — see [Text and display](Components-Text#composition-a-person-row).

## Table

Columns, rows, and optional row selection. The renderer paints the header and body.

```rust
table("users", cx)
    .columns([
        TableColumn::new("name", "Name").width(220.),
        TableColumn::new("role", "Role").width(140.),
        TableColumn::new("status", "Status"),
    ])
    .rows(vec![
        vec!["Ada Lovelace".into(), "Admin".into(), "Active".into()],
        vec!["Grace Hopper".into(), "Editor".into(), "Away".into()],
    ])
    .selected(self.selected_row)
    .on_select({
        let entity = cx.entity();
        move |ix, _, cx| {
            entity.update(cx, |view, cx| {
                view.selected_row = ix;
                cx.notify();
            });
        }
    })
    .render(cx)
```

| Method | Effect |
| --- | --- |
| `.column(TableColumn)` / `.columns(iter)` | Column definitions |
| `.row(Vec<SharedString>)` / `.rows(iter)` | Body rows |
| `.selected(usize)` | Selected row index; omit the call to start with no selection |
| `.on_select(f)` | `Fn(usize, &mut Window, &mut App)` |

A `TableColumn` has `id`, `header`, and an optional `width`; when no width is set the renderer distributes the available space.

## Tree

`Tree` is a shell; you render the rows. This separation lets you decide which nodes are visible, whether rows have checkboxes, and how large the tree is.

### Build the data

```rust
let mut data = TreeData::new();

data.add(None, node_id("root"), "my-app");
data.add(Some(node_id("root")), node_id("src"), "src");
data.add(Some(node_id("src")), node_id("main"), "main.rs");
data.add(Some(node_id("src")), node_id("lib"), "lib.rs");
data.add(Some(node_id("root")), node_id("cargo"), "Cargo.toml");
```

`TreeData::add(parent, id, label)` stores the label and the parent/child relation. `node_id("x") ` is a shorthand for `TreeNodeId::new("x")`.

### Flatten and render rows

```rust
use gpui::{IntoElement, ParentElement};

let expanded = self.expanded.clone();          // BTreeSet<TreeNodeId>
let rows = self.tree_data.flatten(&expanded);

let mut tree_el = tree("files", cx)
    .data(self.tree_data.clone())
    .selection_mode(yororen_ui::headless::tree::TreeSelectionMode::Single)
    .selected(self.selected_node.clone());

for id in &expanded {
    tree_el = tree_el.expanded(id.clone());
}

let mut rendered = tree_el.render(cx);

for (id, depth) in rows {
    let has_children = !self.tree_data.children_of(&id).is_empty();
    let is_expanded = expanded.contains(&id);
    let label = self.tree_data.label_of(&id).unwrap_or("").to_string();

    rendered = rendered.child(
        tree_item(format!("tree-{id}"), id.clone(), label, cx)
            .depth(depth)
            .has_children(has_children)
            .expanded(is_expanded)
            .selected(self.selected_node.as_ref() == Some(&id))
            .on_toggle({
                let entity = cx.entity();
                let id = id.clone();
                move |_, _, cx| {
                    entity.update(cx, |view, cx| {
                        if !view.expanded.remove(&id) {
                            view.expanded.insert(id.clone());
                        }
                        cx.notify();
                    });
                }
            })
            .on_click({
                let entity = cx.entity();
                let id = id.clone();
                move |_, _, cx| {
                    entity.update(cx, |view, cx| {
                        view.selected_node = Some(id.clone());
                        cx.notify();
                    });
                }
            })
            .render(cx, window),
    );
}

rendered
```

| TreeProps method | Effect |
| --- | --- |
| `.data(TreeData)` | The tree model |
| `.expanded(id)` | Mark a node expanded (chainable) |
| `.selected(Option<TreeNodeId>)` | Single selection |
| `.selected_id(id)` | Single selection helper |
| `.selected_ids(BTreeSet<TreeNodeId>)` | Multi-selection set |
| `.selection_mode(TreeSelectionMode)` | `None` / `Single` / `Multiple` |
| `.multi_select()` / `.single_select()` | Shorthands |

| TreeItemProps method | Effect |
| --- | --- |
| `.depth(usize)` | Indentation level |
| `.has_children(bool)` | Draws a chevron |
| `.expanded(bool)` | Chevron direction |
| `.selected(bool)` | Selected styling |
| `.checkbox(bool)` / `.checked(bool)` / `.indeterminate(bool)` | Multi-select affordances |
| `.on_click` / `.on_toggle` / `.on_check` / `.on_double_click` | Events |

### Multi-selection helpers

`TreeData` exposes the common gestures so you do not have to reimplement them:

| Method | Purpose |
| --- | --- |
| `subtree_ids(id)` | Every descendant of a node |
| `select_range(...)` | Range selection over a visible order |
| `children_of(id)` | Direct children |
| `label_of(id)` | Stored label |
| `flatten(&expanded)` | Visible rows with depth |

The demo's tree section uses a single selection; the data helpers support the checkbox flow when you opt into `TreeSelectionMode::Multiple`.

## VirtualList

For long, variable-height lists. The controller wraps `gpui::ListState` and survives frames.

```rust
use std::sync::Arc;
use gpui::{AnyElement, IntoElement, ParentElement};

struct ProjectList {
    projects: Arc<Vec<Project>>,
    controller: VirtualListController,
}

// Construction:
let controller = VirtualListController::with_default(projects.len());

// Render:
let projects = self.projects.clone();
let entity = cx.entity();

virtual_list("projects", &self.controller, cx)
    .item_count(projects.len())
    .row(move |ix, _window, cx| {
        let project = &projects[ix];
        list_item(("project", ix), project.name.clone(), cx)
            .description(project.path.clone())
            .on_click({
                let entity = entity.clone();
                move |_, _, cx| {
                    entity.update(cx, |view, cx| {
                        view.open(ix);
                        cx.notify();
                    });
                }
            })
            .render(cx)
            .into_any_element()
    })
    .render(cx)
```

| Controller method | Effect |
| --- | --- |
| `with_default(count)` | Top-aligned list with 16 px overdraw |
| `new(count, alignment, overdraw)` | Custom alignment/overdraw |
| `reset(count)` | Replace the item count, scroll to top |
| `append(n)` | Grow the tail without moving the scroll position |
| `splice(range, count)` | Replace a range |
| `scroll_to_reveal_item(ix)` | Scroll an item into view |
| `scroll_to_top()` / `scroll_to_bottom()` | Jump |
| `state()` | The underlying `ListState` |

| Props method | Effect |
| --- | --- |
| `.item_count(n)` | Number of rows |
| `.alignment(ListAlignment)` | `Top` / `Bottom` |
| `.overdraw(px)` | Extra rows built offscreen |
| `.sizing(ListSizingBehavior)` | gpui sizing behavior |
| `.row(f)` | `FnMut(usize, &mut Window, &mut App) -> AnyElement` |
| `.on_visible_range_change(f)` | `Fn(Range<usize>, usize, …)` for infinite loading |

The row closure must return `AnyElement` and must be `'static`. Clone an `Arc<Vec<T>>` for the data, not `&self`.

Do **not** call `reset` or `splice` from inside `on_visible_range_change` — the callback runs while gpui holds the list's internal borrow. Record the target count and apply it at the top of the next `render`, as the gallery demo does.

## UniformVirtualList

When every row has the same height, `gpui::uniform_list` is significantly faster: it measures the first row and lays out the rest without taffy.

```rust
let rows = self.rows.clone();          // Arc<Vec<Row>>
let controller = self.uniform_controller.clone();

uniform_virtual_list("log", rows.len(), &controller, cx)
    .row(move |ix, _window, _cx| {
        gpui::div()
            .px_2()
            .child(rows[ix].message.clone())
            .into_any_element()
    })
    .render(cx)
```

| Method | Effect |
| --- | --- |
| `UniformVirtualListController::new()` | Controller with a scroll handle |
| `.scroll_to_item(ix)` / `.scroll_to_top()` / `.scroll_to_bottom()` | Programmatic scrolling |
| `.item_count(n)` | Number of rows |
| `.sizing(...)` | gpui sizing behavior |
| `.row(f)` | Row closure |

The trade-off: uniform lists have no `on_visible_range_change`, and rows that differ in height will overlap or leave gaps.

## ScrollView

A scroll container with renderer-drawn scrollbars and a controller you own.

```rust
use yororen_ui::headless::scroll_view::{
    ScrollViewController, ScrollbarVisibility, scroll_view,
};

// In the view:
scroll: ScrollViewController,

// In render:
scroll_view("page-scroll", &self.scroll, cx)
    .gap(gpui::px(12.))
    .scrollbar_visibility(ScrollbarVisibility::Always)
    .child(long_content)
    .render(cx)
    .size_full()
```

| Props method | Effect |
| --- | --- |
| `.scroll_x(bool)` / `.scroll_y(bool)` | Enable axes (Y on by default) |
| `.scrollbar_visibility(ScrollbarVisibility)` | `Always` or `Never` |
| `.framed(bool)` | Draw a frame around the viewport |
| `.max_content_height(px)` | Clamp the content height |
| `.gap(px)` | Gap between children |
| `.child(el)` / `.children(iter)` | Content |
| `.on_scroll(f)` | `Fn(Point<Pixels>, Size<Pixels>, &mut Window, &mut App)` |

| Controller method | Effect |
| --- | --- |
| `scroll_to(offset)` / `scroll_by(delta)` | Programmatic movement |
| `scroll_to_top/bottom/left/right()` | Jumps |
| `scroll_to_item(ix)` | Scroll a direct child into view |
| `bounds_for_item(ix)` | Layout bounds of a direct child |
| `is_at_top/bottom/left/right()` | Edge checks |
| `offset()` / `max_offset()` | Current metrics |

`scroll_to_item` only knows **direct children** of the scroll element. To reveal a nested descendant, compute its position yourself and call `scroll_to(point)`.

## Disclosure

A collapsible section header. You add the body only when it is open.

```rust
let mut section = disclosure("advanced", "Advanced settings", cx)
    .open(self.advanced_open)
    .on_toggle({
        let entity = cx.entity();
        move |_, _, cx| {
            entity.update(cx, |view, cx| {
                view.advanced_open = !view.advanced_open;
                cx.notify();
            });
        }
    })
    .render(cx);

if self.advanced_open {
    section = section.child(advanced_body);
}

section
```

| Method | Effect |
| --- | --- |
| `.open(bool)` | Expanded state |
| `.disabled(bool)` | Block toggling |
| `.on_toggle(f)` | `Fn(&ClickEvent, &mut Window, &mut App)` |

## PipsPager

A row or column of page dots with optional ellipsis and navigation chevrons.

```rust
use yororen_ui::headless::pips_pager::{PipsPagerOrientation, PipsPagerState, pips_pager};

let pager = PipsPagerState::new(cx);
pager.update(cx, |state, _| {
    state.set_page_count(self.pages.len());
    state.set_orientation(PipsPagerOrientation::Horizontal);
    state.set_max_visible_pips(Some(5));
    state.set_nav_buttons(true);
    state.set_on_change({
        let entity = cx.entity();
        move |page, _, cx| {
            entity.update(cx, |view, cx| {
                view.current_page = page;
                cx.notify();
            });
        }
    });
});

pips_pager("pages", self.pager.clone()).render(cx)
```

| State method | Effect |
| --- | --- |
| `set_page_count(n)` | Number of pages |
| `set_orientation(PipsPagerOrientation)` | `Horizontal` / `Vertical` |
| `set_max_visible_pips(Option<usize>)` | Elide long page counts |
| `set_nav_buttons(bool)` | Previous/next chevrons |
| `next/prev/go_to(page, …)` | Programmatic navigation |
| `skip_forward/backward(…)` | Jump one elided window, or a single page when no window is set |
| `set_on_change(f)` | `Fn(usize, &mut Window, &mut App)` |

The pager owns the current page. Clicking a pip, a chevron, or pressing arrows/Home/End updates it and fires `on_change`.

## See also

- [Selection](Components-Selection) — choosing values from lists.
- [Layout and containers](Components-Layout) — arranging list sections.
- [Theming](Theming) — `tokens.control.table.*`, `tokens.spacing.*`.
