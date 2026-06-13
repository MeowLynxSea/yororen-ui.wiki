# VirtualList

> **v0.3 API.** The virtual-list widget is headless and controller-
> driven. Two factories live in
> `yororen_ui::headless::virtual_list`: `virtual_list` (variable
> height) and `uniform_virtual_list` (fixed height, faster). The
> caller owns a `VirtualListController` / `UniformVirtualListController`
> on their view state, threads it into the factory every frame, and
> uses `&self` methods on the controller (`reset` / `splice` /
> `append` / `scroll_to_*`) to mutate the list across frames.

The renderer hands your row closure to `gpui::list` (or
`gpui::uniform_list` for the uniform variant) and paints a
theme-derived scrollable container. Source:
`crates/yororen-ui-core/src/headless/virtual_list.rs`.

## When to use

- Long scrolling lists (settings pages, search results, file
  trees, infinite feeds).
- Any UI where you want smooth scrolling and you can structure
  content as rows.
- `uniform_virtual_list` when every row is the same height — it
  measures only the first row and lays out the rest in a straight
  line, which is materially faster than `gpui::list` (which
  measures every row through taffy) for large lists.

Not a good fit:

- A single giant scroll view that is one huge item —
  virtualization cannot help if one item is huge.
- Variable-height lists where every row also needs a custom
  `on_visible_range_change` — the uniform variant does not
  support `set_scroll_handler` (gpui's `UniformList` has no
  equivalent).

## Recipes

- [VirtualList + search](Guide-Recipes-VirtualList-Search) — a
  full app combining search input + virtual list.

## API

### Controllers

`VirtualListController` is a `&self` handle over a
`gpui::ListState`. It is cheap to clone (`ListState` is
`Rc<RefCell<…>>`). Construct it once on your view state, mutate
it via the methods below, and pass it (by reference) into
`virtual_list(...)` every render.

```rust
use yororen_ui::headless::virtual_list::VirtualListController;

// Constructor with explicit alignment + overdraw.
let controller = VirtualListController::new(0, ListAlignment::Top, px(16.));

// Or use the default — Top alignment, 16-px overdraw.
let controller = VirtualListController::with_default(0);
```

`UniformVirtualListController` is the analogous `&self` handle
over a `gpui::UniformListScrollHandle`. Unlike the variable-
height variant, it does **not** own the item count —
`gpui::uniform_list` takes the count directly at construction,
so the caller passes it as the second argument to
`uniform_virtual_list(...)` each frame.

```rust
use yororen_ui::headless::virtual_list::UniformVirtualListController;

let controller = UniformVirtualListController::new();
```

### Controller methods

#### `VirtualListController`

| Method | Purpose |
| --- | --- |
| `new(item_count, alignment, overdraw)` | Mint a controller with explicit alignment and overdraw. |
| `with_default(item_count)` | Mint a controller with `ListAlignment::Top` and a 16-px overdraw. |
| `state()` | Snapshot the inner `gpui::ListState` — pass it through the factory. |
| `reset(element_count)` | Inform the list the item count changed to `element_count` (used after adding/removing items in bulk). |
| `splice(old_range, new_count)` | Inform the list that the items in `old_range` have been replaced by `new_count` new items. |
| `append(n)` | Append `n` items at the tail. Preserves the current `logical_scroll_top`, so the user's scroll position stays put when new tail items arrive — the right call for "infinite loading". Internally `splice(item_count..item_count, n)`; no-op when `n == 0`. |
| `scroll_to_reveal_item(ix)` | Scroll so that item `ix` is fully visible. |
| `scroll_to_top()` | Scroll to item 0 with no pixel offset. No-op if the list is empty. |
| `scroll_to_bottom()` | Scroll so the last item is at the top of the viewport. No-op if the list is empty. |

#### `UniformVirtualListController`

| Method | Purpose |
| --- | --- |
| `new()` | Mint a fresh controller. The bound list count is whatever the caller passes to `uniform_virtual_list(...)` each frame. |
| `handle()` | Snapshot the inner `UniformListScrollHandle` — used by renderers internally. |
| `scroll_to_item(ix)` | Scroll so item `ix` is at the top of the viewport (non-strict; no-op if already fully visible). |
| `scroll_to_top()` | Scroll to item 0. |
| `scroll_to_bottom()` | Scroll so the last item is fully visible at the bottom. |

### Factories

```rust
use yororen_ui::headless::virtual_list::{virtual_list, uniform_virtual_list};
```

```rust
fn virtual_list(
    id: impl Into<ElementId>,
    controller: &VirtualListController,
    cx: &mut App,
) -> VirtualListProps

fn uniform_virtual_list(
    id: impl Into<ElementId>,
    item_count: usize,
    controller: &UniformVirtualListController,
    cx: &mut App,
) -> UniformVirtualListProps
```

Both return a `XxxProps` struct. Call `.row(closure)` to provide
the per-item renderer, then `.render(cx)` to consume the props
and return a `Stateful<Div>`.

### Builder methods (`VirtualListProps`)

| Method | Purpose |
| --- | --- |
| `item_count(n)` | Update the item count snapshot (without touching the controller's inner state — also call `controller.reset(n)` so `ListState` stays in sync). |
| `alignment(ListAlignment)` | Top vs bottom alignment — see `gpui::ListAlignment`. |
| `overdraw(Pixels)` | Overdraw in pixels above and below the visible area to smooth out scrolling. |
| `sizing(ListSizingBehavior)` | `Infer` makes the list adopt the height of its tallest item; `Auto` (default) lets the parent drive the size. |
| `row(impl FnMut(usize, &mut Window, &mut App) -> AnyElement + 'static)` | Per-item renderer closure. **Required** before `.render(cx)`. |
| `on_visible_range_change(impl FnMut(Range<usize>, usize, &mut Window, &mut App) + 'static)` | Optional callback that fires when the visible range changes (scroll, resize, item-count change). Wired through `ListState::set_scroll_handler`. |
| `apply(Div) -> Stateful<Div>` | Set the id on a caller-supplied `Div` and return it. Closure-driven lists rarely need this — `.render(cx)` is the common path. |
| `render(cx) -> Stateful<Div>` | Consume the props and return a `Stateful<Div>` driven by the registered `VirtualListRenderer`. |

### Builder methods (`UniformVirtualListProps`)

| Method | Purpose |
| --- | --- |
| `item_count(n)` | Update the item count. |
| `sizing(ListSizingBehavior)` | `Infer` makes the list adopt `item_height * item_count`; `Auto` (default) lets the parent drive the size. |
| `row(impl FnMut(usize, &mut Window, &mut App) -> AnyElement + 'static)` | Per-item renderer closure. **Required** before `.render(cx)`. Must produce equal-height elements — `uniform_list` measures only the first row. |
| `apply(Div) -> Stateful<Div>` | Set the id on a caller-supplied `Div`. |
| `render(cx) -> Stateful<Div>` | Consume the props and return a `Stateful<Div>` driven by the registered `UniformVirtualListRenderer`. |

> The uniform variant has **no** `on_visible_range_change` —
> `gpui::UniformList` does not expose a scroll-handler setter.

## State ownership

- Hold a `VirtualListController` (or `UniformVirtualListController`)
  on your view state. The controller is cheap to clone and
  thread into the factory every frame.
- Keep the row closure cheap — virtualization helps, but the
  visible rows still pay the per-frame cost.

## Dynamic height and updates

When the row count changes, **the caller must notify both the
props snapshot AND the controller**. `virtual_list(id, &controller,
cx)` snapshots `controller.state().item_count()` at construction,
so the easiest mental model is:

- **Bulk replace** → call `controller.reset(new_count)`. Scroll
  position is cleared (snaps to the top).
- **In-place edit** → call `controller.splice(old_range, new_count)`.
- **Infinite load (append)** → call `controller.append(n)`.
  Preserves the current scroll position — the right call when
  fetching more items at the tail.

If you want to drive the snapshot explicitly (e.g. to keep
`item_count` stable across the visible-range change that may
trigger a `reset`), call `props.item_count(n)` too. The props
factory reads `controller.state().item_count()` on every render,
so the two stay in sync as long as both are updated.

## Worked example: variable-height infinite list

The pattern below is lifted from the gallery demo
(`crates/yororen-ui-demos/gallery_demo/src/sections/lists.rs`):
a 10k-item list where the row closure uses `cx.entity().clone()`
to read/write the selection, and `on_visible_range_change`
lazily appends more rows when the user scrolls near the tail.

```rust
use std::ops::Range;
use gpui::{Context, IntoElement, Render, Window, div, px};
use yororen_ui::headless::list_item::list_item;
use yororen_ui::headless::virtual_list::{virtual_list, VirtualListController};

pub struct FeedView {
    list_controller: VirtualListController,
    // Tracked count + range — updated by on_visible_range_change
    // (the controller is updated at the top of `render` to avoid
    // re-entering ListState's RefCell from inside the scroll path).
    item_count: usize,
    load_count: usize,
    visible_range: Option<Range<usize>>,
    /// Currently selected row index, or `None` if no row is selected.
    /// Updated by the row `on_click` closure on user tap.
    selected: Option<usize>,
}

impl FeedView {
    pub fn new(cx: &mut Context<Self>) -> Self {
        // 100 items, top-aligned, 20-px overdraw.
        let list_controller =
            VirtualListController::new(100, gpui::ListAlignment::Top, px(20.));
        Self {
            list_controller,
            item_count: 100,
            load_count: 0,
            visible_range: None,
            selected: None,
        }
    }

    fn render_inner(&mut self, cx: &mut Context<Self>) -> impl IntoElement {
        // Sync the controller to the tracked count *before* we
        // build the props snapshot. Doing it here (one frame
        // later) keeps the ListState RefCell out of the
        // on_visible_range_change borrow path.
        let current = self.list_controller.state().item_count();
        if current < self.item_count {
            self.list_controller.append(self.item_count - current);
        } else if current > self.item_count {
            self.list_controller.reset(self.item_count);
        }

        let entity_for_row = cx.entity().clone();
        let entity_for_range = cx.entity().clone();

        virtual_list("feed", &self.list_controller, cx)
            .row(move |ix, _window, cx| {
                // Re-read selection from the entity on every
                // row construction — the closure is FnMut and is
                // re-invoked per visible row per frame.
                let selected = entity_for_row.read(cx).selected == Some(ix);
                list_item(format!("feed-row-{ix}"), format!("Item {ix}"), cx)
                    .selected(selected)
                    .on_click(move |_ev, _w, cx| {
                        entity_for_row.update(cx, |s, _cx| s.selected = Some(ix));
                    })
                    .render(cx)
                    .into_any_element()
            })
            .on_visible_range_change(move |range, total, _window, cx| {
                // Only bump the tracked count — the actual
                // controller.reset/append happens at the top of
                // the next render frame.
                entity_for_range.update(cx, |s, _cx| {
                    s.visible_range = Some(range.clone());
                    if range.end + 50 >= total && s.item_count < 10_000 {
                        s.item_count += 100;
                        s.load_count += 1;
                    }
                });
            })
            .render(cx)
            .w(px(320.))
            .h(px(360.))
    }
}

impl Render for FeedView {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        self.render_inner(cx)
    }
}
```

### Why split `reset/append` between callback and `render`?

`gpui::ListState` is `Rc<RefCell<…>>`. The
`on_visible_range_change` callback fires from inside
`gpui::list`'s scroll path **while** `ListState`'s `RefCell` is
already borrowed by paint. Calling `controller.reset(...)` (or
`splice(...)`) from inside the callback would re-borrow the same
`RefCell` and panic with "RefCell already borrowed".

The fix is the same pattern used in `gallery_demo`: the callback
only writes to plain fields (`item_count`, `visible_range`), and
the next `render` frame syncs the controller from those fields.
That moves the controller mutation to a fresh stack with no
outstanding aliases.

## Worked example: fixed-height uniform list

1000 equal-height rows, no infinite-loading (the count is fixed).
Scroll-to-top / scroll-to-bottom driven by buttons via the
`UniformVirtualListController`. See `gallery_demo/src/sections/
lists.rs` for the canonical wiring.

```rust
use gpui::{Context, IntoElement, Render, Window, div, px};
use yororen_ui::headless::list_item::list_item;
use yororen_ui::headless::virtual_list::{
    uniform_virtual_list, UniformVirtualListController,
};

pub struct FixedList {
    controller: UniformVirtualListController,
    count: usize,
}

impl FixedList {
    pub fn new() -> Self {
        Self { controller: UniformVirtualListController::new(), count: 1_000 }
    }

    fn jump_top(&self) { self.controller.scroll_to_top(); }
    fn jump_bottom(&self) { self.controller.scroll_to_bottom(); }
}

impl Render for FixedList {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        uniform_virtual_list("fixed", self.count, &self.controller, cx)
            .row(|ix, _w, cx| {
                list_item(format!("fixed-row-{ix}"), format!("Row {ix}"), cx)
                    .render(cx)
                    .into_any_element()
            })
            .render(cx)
            .w(px(320.))
            .h(px(360.))
    }
}
```

## Defaults

- `virtual_list` uses `ListAlignment::Top` and a 16-px overdraw.
- `uniform_virtual_list` uses `ListSizingBehavior::default()`.
- The default `VirtualListRenderer` paints a 1-px border + small
  radius on the outer wrapper. Override with
  `.border_color(...)` / `.rounded(px(0.))` if you want the list
  to read as the page itself rather than as a framed panel
  (the gallery demo does this for its top-level section list).

## Notes

- The first argument to either factory is the stable `ElementId`
  — use a `&'static str` for fixed lists, or a per-entity id when
  the list is rebuilt each frame.
- `render(cx)` returns `Stateful<Div>`, so you can chain
  `.w(...)` / `.h(...)` / `.border_color(...)` on the result.
- The row closure is `Box<dyn FnMut + 'static>` and is consumed
  by `.render(cx)` (which delegates to the renderer that hands it
  to `gpui::list` / `gpui::uniform_list`). The renderer is
  responsible for wrapping the closure in whatever `RenderOnce`
  shell it needs — the headless layer deliberately stops at
  "data + control" and does not define a `RenderOnce` element.
- When item count or row height changes, notify via
  `controller.reset / splice / append` (NOT inside the
  `on_visible_range_change` callback — see "Why split
  reset/append between callback and render" above).

## See also

- [VirtualRow](Component-VirtualRow) — the per-row shell that
  gives each row a stable identity and a divider contract.
- [ListItem](Component-ListItem) — the default row content.
- [VirtualList + search recipe](Guide-Recipes-VirtualList-Search).
- [Virtualization design](Design-Virtualization).
