# Recipe: Search + results list (`search_input` + `virtual_list`)

This recipe shows the common "search box + virtualized
results" pattern using the v0.3 headless API.

Goal:

- A search input with `on_change` + `on_clear`.
- A result list that stays smooth for large datasets.
- Stable row identity and lazy-loading via
  `on_visible_range_change`.

## Building blocks

- **`search_input`** — text input with a search icon and a
  built-in clear (×) button. Builder extras: `.on_clear(F)`
  fires after the renderer clears the input on Escape.
  `search_input(id)` takes 1 arg.
- **`virtual_list`** + **`VirtualListController`** — wraps
  `gpui::ListState` with a row renderer closure. Use
  `.on_visible_range_change(F)` for infinite loading.
- **`list_item`** — the row content. `list_item(id, title, cx)`
  takes 3 args.
- **`label`** — the row text.

## Example

```rust
use gpui::{
    Context, IntoElement, ParentElement, Render, SharedString, Window, div, px,
};
use yororen_ui::headless::label::label;
use yororen_ui::headless::list_item::list_item;
use yororen_ui::headless::search_input::search_input;
use yororen_ui::headless::virtual_list::{
    VirtualListController, virtual_list,
};

pub struct SearchView {
    pub all_items:  Vec<String>,
    pub visible:    Vec<usize>,          // indices into all_items that match
    pub controller: VirtualListController,
}

impl SearchView {
    pub fn new(_cx: &mut gpui::App) -> Self {
        Self {
            all_items: Vec::new(),
            visible:   Vec::new(),
            controller: VirtualListController::with_default(0),
        }
    }

    /// Replace the dataset. Updates the visible list to "all" and
    /// asks the controller to lay out the new total.
    pub fn set_items(&mut self, items: Vec<String>) {
        self.visible = (0..items.len()).collect();
        self.all_items = items;
        self.controller.reset(self.visible.len());
    }

    /// Apply a query (case-insensitive substring match). Updates
    /// `visible` and asks the controller to lay out the new total.
    pub fn apply_query(&mut self, q: &str) {
        if q.is_empty() {
            self.visible = (0..self.all_items.len()).collect();
        } else {
            let needle = q.to_lowercase();
            self.visible = self
                .all_items
                .iter()
                .enumerate()
                .filter(|(_, s)| s.to_lowercase().contains(&needle))
                .map(|(i, _)| i)
                .collect();
        }
        self.controller.reset(self.visible.len());
    }
}

impl Render for SearchView {
    fn render(&mut self, _w: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let entity = cx.entity();

        // Capture values the closures need.
        let entity_for_change     = entity.clone();
        let controller_for_change = self.controller.clone();
        let all_items_for_change  = self.all_items.clone();

        div()
            .size_full()
            .flex()
            .flex_col()
            .gap_3()
            .p_4()
            // ---- Toolbar: heading + search box ---------------------------
            .child(
                div().flex().items_center().justify_between().gap_3()
                    .child(label("search-title", "Search", cx).render(cx))
                    .child(
                        search_input("search-box")
                            .placeholder("Search…")
                            .on_change({
                                let entity     = entity_for_change.clone();
                                let controller = controller_for_change.clone();
                                let all_items  = all_items_for_change.clone();
                                move |value: &str, _w, cx| {
                                    entity.update(cx, |s, _cx| s.apply_query(value));
                                    let visible_len = entity.read(cx).visible.len();
                                    controller.reset(visible_len);
                                }
                            })
                            .on_clear(|_w, _cx| {
                                // Renderer already cleared the input on
                                // Escape.
                            })
                            .render(cx, _w),
                    ),
            )
            // ---- Results: virtual_list with stable per-row id -----------
            .child({
                let entity_for_rows    = entity.clone();
                let controller_for_vl  = self.controller.clone();

                virtual_list("search-results", &controller_for_vl, cx)
                    .row(move |ix, _w, cx| {
                        let visible = entity_for_rows.read(cx).visible.clone();
                        let all     = entity_for_rows.read(cx).all_items.clone();
                        let source_ix = visible.get(ix).copied().unwrap_or(0);
                        let text       = all.get(source_ix).cloned().unwrap_or_default();
                        // Stable id derived from the source item's index —
                        // safe because `visible` rebuilds via `reset` rather
                        // than reordering in place.
                        let row_id = format!("search-row-{source_ix}");
                        list_item(row_id, text.clone(), cx)
                            .selected(false)
                            .render(cx)
                            .child(
                                label(
                                    format!("search-row-label-{source_ix}"),
                                    text,
                                    cx,
                                )
                                .render(cx),
                            )
                            .into_any_element()
                    })
                    .on_visible_range_change(move |range, _total, _w, _cx| {
                        // Lazy-load hook: if the user is near the end of
                        // the current total, fetch more and bump the
                        // controller.
                        if range.end + 50 >= _total {
                            // … your "fetch next batch" logic …
                            // controller_for_vl.append(100);
                            let _ = range;
                        }
                    })
                    .render(cx)
            })
    }
}
```

## Notes

- **Stable keys from the source data.** The example keys by
  `source_ix` (the index into `all_items`) because `visible`
  rebuilds from scratch on every query via `controller.reset`.
  If your data can reorder (sort by relevance, drag rows),
  key by the data's primary id instead.
- **Use `controller.reset(n)` for full replacement.** When
  the query changes, the visible set is rebuilt and the total
  count may have changed — `reset` re-establishes both.
- **Use `controller.append(n)` for tail-only growth.** For
  a feed that grows at the end (chat, logs), `append`
  preserves the user's scroll position; `reset` doesn't.
- **Use `controller.splice(old_range, new_count)` for partial
  updates.** If a row's height changes (disclosure opens) or
  you edit one row in place, `splice` re-measures that range.
- **`on_visible_range_change` is the lazy-load hook.** The
  closure is called by the renderer whenever the visible
  range changes (scroll, resize, item-count change). It's
  `FnMut + 'static` (not `Send + Sync`) — the renderer hands
  it to `gpui::ListState::set_scroll_handler`, which only
  requires single-threaded mutation.
- **`uniform_virtual_list`** is the fixed-height variant.
  Same shape, but `gpui::uniform_list` measures only the
  first row — significantly faster for large lists.
  Trade-off: no `on_visible_range_change` support.
- **`search_input` clears on Escape automatically.** The
  renderer's Escape handler resets the input's internal value
  and fires `on_clear` if you wired it. Your hook is for the
  extra work (logging, re-fetching) — you don't need to clear
  the value yourself.
- **All input factories take 1 arg (id) and render via
  `.render(cx, window)`** — both arguments required.

## See also

- [Guide-Composing-UI](Guide-Composing-UI) §2 — `virtual_list`
  + `list_item` at the top level
- [Guide-Recipes-EmptyState](Guide-Recipes-EmptyState) —
  pairing with the empty-results state
- [Component-SearchInput](Component-SearchInput) — full API
  reference
- [Widget-VirtualList](Widget-VirtualList) — full API
  reference for `virtual_list` and `VirtualListController`
- `codex-skills/yororen-ui-state-inputs` §7 — virtual list
  patterns
