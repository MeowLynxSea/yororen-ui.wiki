# Recipe: Empty list / empty search results (`empty_state`)

This recipe shows the standard "empty state" pattern using the
v0.3 headless API.

Goal:

- When data is empty, show a friendly panel with icon + title +
  description.
- Optionally provide a primary action ("Create", "New",
  "Import").

## Building block

- **`empty_state`** — headless factory in
  `crates/yororen-ui-core/src/headless/empty_state.rs`. Builds
  a three-row stack: optional icon (built-in or `Resource`
  path), title, description. The renderer paints the layout
  from the theme tokens (`tokens.control.empty_state.*`).

```rust
pub fn empty_state(id: impl Into<ElementId>, _cx: &mut gpui::App) -> EmptyStateProps
```

`empty_state(id, cx)` takes 2 args (id + `&mut App`).

## Example: empty list with a create action

```rust
use gpui::{Context, IntoElement, ParentElement, Render, Styled, Window, div, px};
use yororen_ui::headless::button::button;
use yororen_ui::headless::empty_state::empty_state;
use yororen_ui::headless::icon::IconSource;

pub struct ProjectsPage {
    pub projects: Vec<String>,
}

impl Render for ProjectsPage {
    fn render(&mut self, _w: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        if self.projects.is_empty() {
            return div()
                .size_full()
                .flex()
                .flex_col()
                .items_center()
                .justify_center()
                .p_6()
                .gap_3()
                .child(
                    empty_state("projects-empty", &mut *cx)
                        .icon(IconSource::Builtin("info".into()))
                        .title("No projects yet")
                        .description("Create your first project to get started.")
                        .render(&mut *cx),
                )
                .child(
                    button("projects-create", cx)
                        .variant(yororen_ui::renderer::ActionVariantKind::Primary)
                        .on_click(|_ev, _w, _cx| {
                            // … dispatch your create flow …
                        })
                        .render(cx)
                        .child("New project"),
                );
        }

        // Otherwise render the list.
        div().child(/* … the projects list … */)
    }
}
```

## Example: empty search results

```rust
use gpui::{Context, IntoElement, ParentElement, Render, Window, div};
use yororen_ui::headless::empty_state::empty_state;
use yororen_ui::headless::icon::IconSource;

pub struct SearchPage {
    pub query:   String,
    pub results: Vec<String>,
}

impl Render for SearchPage {
    fn render(&mut self, _w: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        if self.results.is_empty() {
            return div()
                .size_full()
                .p_6()
                .flex()
                .flex_col()
                .items_center()
                .justify_center()
                .child(
                    empty_state("search-empty", &mut *cx)
                        .icon(IconSource::Builtin("search".into()))
                        .title("No results")
                        .description(format!(
                            "Nothing matches {:?}. Try a different query.",
                            self.query,
                        ))
                        .render(&mut *cx),
                );
        }

        div().child(/* … the results list … */)
    }
}
```

## Icon sources

`empty_state.icon(…)` accepts any `IconSource`:

- `IconSource::Builtin("info".into())` — resolves to
  `yororen-ui-core/assets/icons/info.svg` (and the other
  bundled icons — `search`, `check`, `x`, `chevron-down`, …).
- `IconSource::Resource("my/empty.svg".into())` — passes the
  path through your application's `AssetSource` (registered
  via `Application::new().with_assets(…)`). Use this for
  app-specific illustrations.

For the full icon list see [Component-Icon](Component-Icon).

## Pairing with `virtual_list`

A common shape is a `virtual_list` whose `row` closure emits
an `empty_state` when the row count is zero. Skip the
`virtual_list` entirely when there's no data — render the
`empty_state` at the parent level instead. The `virtual_list`
factory requires `item_count >= 1` (gpui's underlying list
refuses to lay out an empty range), so the parent-level branch
is the cleanest path.

```rust
if items.is_empty() {
    return div().child(
        empty_state("list-empty", &mut *cx)
            .title("Nothing here yet")
            .render(&mut *cx),
    );
}

virtual_list("items", &controller, cx)
    .row(move |ix, _w, _cx| { /* … */ })
    .render(cx)
```

## See also

- [Component-EmptyState](Component-EmptyState) — full API
  reference for `empty_state`
- [Guide-Composing-UI](Guide-Composing-UI) — composing screens
  with empty states
- [Guide-Recipes-VirtualList-Search](Guide-Recipes-VirtualList-Search) —
  the search-box + virtualized-results pattern (often pairs
  with this empty state)
