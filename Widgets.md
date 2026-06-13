# Widgets

A widget is a piece of UI that owns behavior (virtualization, focus
management, overlay stacking) — not just a styled visual.

## Widget vs. Component

- **Component** = a stateless `XxxProps` builder; the caller
  composes visuals via `.apply(div)` or `.render(cx)` for the
  default look. See [Components](Components).
- **Widget** = either owns a `gpui::Entity<T>` (so it has
  state) or wires multiple components together (so the
  caller writes one `div().child(widget(...))` instead of
  three).

## Widget status

| Widget | Status | Canonical import |
|--------|--------|------------------|
| `VirtualList` | **Shipped** as a headless factory | `yororen_ui::headless::virtual_list::{virtual_list, uniform_virtual_list, VirtualListController, UniformVirtualListController}` |
| `NotificationHost` | **Not shipped** — implement the visual host in your app | `yororen_ui::notification::{Notification, NotificationCenter, NotificationId, DismissStrategy, ToastKind}` |
| `TitleBar` | **Not shipped** — no headless factory yet | *n/a* |

## Shipped widgets

### VirtualList (headless)

`headless/virtual_list.rs` ships:

- `virtual_list(id, cx)` — heterogeneous-row list.
- `uniform_virtual_list(id, cx)` — homogeneous-row list
  (faster; one item builder for every row).
- `VirtualListController` — the trait for the caller's
  per-row data + measurement.
- `UniformVirtualListController` — the trait for the
  uniform case.

Documented in detail on
[Widget-VirtualList](Widget-VirtualList). The gallery demo
renders a 10 000-row virtual list; see `gallery_demo`'s
`sections/lists.rs` for a working example.

### NotificationHost — implement in your app

`NotificationCenter` and the related data types are
shipped at `yororen_ui::notification::*`. The visual host
(notification stack rendered above all overlays) is not
shipped as a public API.

**Working pattern:** implement the host in your own app.
The gallery's
`crates/yororen-ui-demos/gallery_demo/src/notifications_host.rs`
ships a working reference: it reads
`cx.global::<NotificationCenter>().items()` and renders a
`div()` per `Notification` using
`cx.theme().get_color("status.<kind>.bg")` for the kind
color. Wrap the result in
`gpui::deferred(...).with_priority(3)` so it paints above
modals and popovers. The full code is in
`gallery_demo/src/notifications_host.rs`.

Pushed notifications arrive via
`cx.global::<NotificationCenter>().clone().notify(...)`,
where `Notification::kind(ToastKind::Success)` (or
`Warning` / `Error` / `Info` / `Neutral`) controls the
visual.

Persistence: notifications with `sticky = true` survive
window refresh / state restore. Callbacks are not
persisted; `payload` is persisted for `sticky` notifications.

### State-handoff idiom: `cx.entity().clone()`

The canonical pattern for handing a callback a handle to
your own `Entity<MyState>` — used heavily by `VirtualList`
and `Form`:

```rust
.on_change(cx.entity().clone(), |state, value, _window, _cx| {
    state.text = value;
})
```

This is the only sane way to wire `on_change` / `on_pick`
/ `on_close` closures without either (a) holding a
`WeakEntity` (which can dangle) or (b) capturing `cx` in
the closure (which borrows `App` for the render lifetime).
The `cx.entity().clone()` pattern returns an
`Entity<MyState>` you can `.update(cx, ...)` later from
inside the callback. See `inputs_demo` for a working
example of every input wired this way.

## Planned: TitleBar

`TitleBar` is **not implemented** yet. There is no
`yororen_ui::widget` module, no
`crates/yororen-ui-core/src/widget/` directory, and no
`headless/title_bar.rs` factory. The
[Widget-TitleBar](Widget-TitleBar) page documents the
expected API shape; treat it as forward-looking until a
port lands.

## Notes

- `VirtualListController` and `VirtualListHandle` are
  documented on the [Widget-VirtualList](Widget-VirtualList)
  page.