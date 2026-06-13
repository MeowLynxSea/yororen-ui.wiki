# Widgets

> **v0.3:** Widgets are higher-level building blocks that
> either own a `gpui::Entity<T>` (window chrome, virtualized
> list state) or wrap a multi-component pattern (overlay
> host). The v0.2-era `yororen_ui::widget` module **does
> not exist** in v0.3 — there is no `pub mod widget` in
> `crates/yororen-ui/src/lib.rs`, no
> `crates/yororen-ui-core/src/widget/` directory, and no
> headless `title_bar.rs` factory. **Any code that imports
> `yororen_ui::widget::*` will not compile.** Use the
> canonical paths documented below.

This is the v0.3 widget index. A widget is a piece of UI
that owns behavior (virtualization, window chrome, focus
management, overlay stacking) — not just a styled visual.

## Widget vs. Component

- **Component** = a stateless `XxxProps` builder; the caller
  composes visuals via `.apply(div)` or `.render(cx)` for the
  default look. See [Components](Components).
- **Widget** = either owns a `gpui::Entity<T>` (so it has
  state) or wires multiple components together (so the
  caller writes one `div().child(widget(...))` instead of
  three).

## Widget status in v0.3

| Widget | v0.3 status | Canonical import |
|--------|-------------|------------------|
| `VirtualList` | **Shipped** as a headless factory | `yororen_ui::headless::virtual_list::{virtual_list, uniform_virtual_list, VirtualListController, UniformVirtualListController}` |
| `NotificationHost` | **Not shipped as a public API** — the function in `yororen-ui-default-renderer/src/notification_host.rs` is dead code (its `crate::component` import does not exist in v0.3, and the file is not declared `pub mod` from the default-renderer's `lib.rs`). The state-machine types (`Notification`, `NotificationCenter`, `NotificationId`, `DismissStrategy`, `ToastKind`) are reachable at `yororen_ui::notification::*`; the visual host itself must be implemented in your app (copy the gallery's `crates/yororen-ui-demos/gallery_demo/src/notifications_host.rs`). | *n/a — no public import path* |
| `TitleBar` | **Planned** — no headless factory and no `yororen_ui::widget` module exists. Do not use. | *n/a — see [Planned: TitleBar](#planned-titlebar) below* |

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

### NotificationHost — not shipped as a public API in v0.3

> **Warning — `notification_host()` is not a public API in
> v0.3.** The function exists at
> `crates/yororen-ui-default-renderer/src/notification_host.rs:18`,
> but the file is **not declared `pub mod` in the
> default-renderer's `lib.rs`** (see
> `crates/yororen-ui-default-renderer/src/lib.rs:27-29` —
> only `animation`, `renderers`, `themes` are `pub mod`).
> On top of that, the file imports
> `use crate::component::{Icon, IconName, label, toast};`
> — a module that does not exist in v0.3. The file is dead
> code and **will not compile** if exposed. The gallery
> demo confirms this in
> `crates/yororen-ui-demos/gallery_demo/src/notifications_host.rs:9-16`:
> "The default-renderer ships a `notification_host.rs`
> file, but it imports from a `crate::component` module
> that does not exist (...). The file is dead code and is
> not part of the public API." Do **NOT** import
> `yororen_ui::notification::notification_host` (no such
> path) or `yororen_ui::renderer::notification_host` (also
> unreachable — the default-renderer crate is re-exported
> at `yororen_ui::renderer` via
> `pub use yororen_ui_default_renderer as renderer;`, but
> `notification_host.rs` is not a `pub mod` of that crate).

What IS shipped and public:

- `yororen_ui::notification::Notification`,
  `yororen_ui::notification::NotificationCenter`,
  `yororen_ui::notification::NotificationId`,
  `yororen_ui::notification::DismissStrategy`,
  `yororen_ui::notification::ToastKind` — the data and
  state machine, reachable at `yororen_ui::notification::*`
  (the meta-crate re-exports the core `notification` module
  via `pub use yororen_ui_core::{..., notification, ...}`
  in `crates/yororen-ui/src/lib.rs:26`).

**The working v0.3 pattern:** implement the host in your
own app. The gallery's
`crates/yororen-ui-demos/gallery_demo/src/notifications_host.rs`
ships a working reference: it reads
`cx.global::<NotificationCenter>().items()` and renders a
`div()` per `Notification` using
`cx.theme().get_color("status.<kind>.bg")` for the kind
color. Wrap the result in
`gpui::deferred(...).with_priority(3)` so it paints above
modals and popovers. The full code is in
`gallery_demo/src/notifications_host.rs` (about 300 lines,
documented).

Pushed notifications arrive via
`cx.global::<NotificationCenter>().clone().notify(...)`,
where `Notification::kind(ToastKind::Success)` (or
`Warning` / `Error` / `Info` / `Neutral`) controls the
visual.

Persistence: notifications with `sticky = true` survive
window refresh / state restore. Callbacks are not
persisted; `payload` is persisted for `sticky` notifications.

### State-handoff idiom: `cx.entity().clone()`

Not strictly a widget, but the v0.3 idiom for handing a
callback a handle to your own `Entity<MyState>` — used
heavily by `VirtualList` and `Form`:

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

`TitleBar` is **not implemented** in v0.3.

What exists today:

- `crates/yororen-ui-core/build.rs` copies a build script
  from upstream Zed's `title_bar` crate (the build script
  generates the platform-specific traffic-light icon SVGs).
  This is a carry-over from the v0.2 era; no Rust source
  for `TitleBar` itself is in this workspace.
- `crates/yororen-ui/src/lib.rs` does **not** export
  `widget`, `TitleBar`, `TitleBarConfig`, `titlebar`,
  `titlebar_with_items`, `titlebar_with_config`, or
  `titlebar_with_items_and_config`.
- `crates/yororen-ui-core/src/widget/` does **not** exist.
- `crates/yororen-ui-core/src/headless/title_bar.rs` does
  **not** exist.
- A v0.2-era wiki page
  [Widget-TitleBar](Widget-TitleBar) documents an old API
  path that does **not** exist in v0.3. Treat it as
  historical until a v0.3 port lands.

> **Warning — these widgets do not exist as public
> headless APIs in v0.3 — they are planned.** Do **NOT**
> import `yororen_ui::widget::TitleBar` (or any sibling
> widget name such as `TitleBarConfig`, `titlebar`,
> `titlebar_with_items`, `titlebar_with_config`,
> `titlebar_with_items_and_config`, `Navigator`,
> `navigator`, `navigator_with_items`) from anywhere. The
> workspace has **no** `yororen_ui::widget` module —
> `lib.rs` does not export one, there is no
> `core/src/widget/` directory, and there is no
> `core/src/headless/title_bar.rs` factory. Code that
> imports `yororen_ui::widget::*` will fail to compile.

## What changed from v0.2

- `yororen_ui::widget` (the v0.2 re-export module) is
  removed. Its members (`TitleBar`, `TitleBarConfig`,
  `titlebar`, `titlebar_with_items`, `titlebar_with_config`,
  `titlebar_with_items_and_config`, `Navigator`,
  `navigator`, `navigator_with_items`) are **not** exposed
  under any other path in v0.3.
- `VirtualList` is no longer a "widget module" — it is a
  headless factory in `yororen-ui-core/src/headless/virtual_list.rs`,
  re-exported at `yororen_ui::headless::virtual_list`.
- `NotificationHost` (the visual toast stack) is **not
  shipped** in v0.3. The `notification_host()` function
  exists in `yororen-ui-default-renderer/src/notification_host.rs`
  but the file is not declared `pub mod` in the
  default-renderer's `lib.rs` and would not compile if it
  were (it imports a `crate::component` module that does
  not exist). Apps must implement their own notification
  host; the gallery's
  `crates/yororen-ui-demos/gallery_demo/src/notifications_host.rs`
  is the canonical reference.

## Notes

- `VirtualListController` and `VirtualListHandle` are
  documented on the [Widget-VirtualList](Widget-VirtualList)
  page.
- See [Migration](Migration) for the v0.2 → v0.3 rename
  map for widget imports.
