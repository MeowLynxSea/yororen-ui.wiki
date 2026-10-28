# Migration guide

This is the only page that talks about previous versions. It maps the v0.3 API
surface onto Yororen UI 0.4.0, which runs on `gpui-ce` instead of `gpui`.

If you are starting a new project, skip this page — [Getting-Started](Getting-Started)
describes 0.4 directly.

## Dependency and toolchain

| v0.3 | 0.4.0 |
| --- | --- |
| `yororen-ui = "0.3"` | `yororen_ui = "0.4"` |
| `gpui = "0.2"` (upstream gpui) | `gpui = { package = "gpui-ce", version = "0.3.0" }` |
| — | `gpui_ce_platform = "0.3.0"` |
| — | Rust 1.95, edition 2024 |

```toml
[dependencies]
yororen_ui = "0.4"
gpui = { package = "gpui-ce", version = "0.3.0" }
gpui_ce_platform = "0.3.0"
```

The crate is imported as `yororen_ui` (underscore) but published as
`yororen-ui`; the rename happens in `Cargo.toml` only.

Because `gpui` is now an alias for `gpui-ce`, every `use gpui::...` in your code
keeps working. What changes is where the application object comes from.

## Application entry

**v0.3**

```rust
use gpui::{App, Application};

let app = Application::new().with_assets(UiAsset);
app.run(|cx: &mut App| {
    // installs …
    cx.open_window(options, |_, cx| cx.new(|_| MyApp))?;
});
```

**0.4.0**

```rust
use gpui::App;

let app = gpui_ce_platform::application().with_assets(UiAsset);
app.run(|cx: &mut App| {
    // gpui-ce 0.3.0 holds the macOS platform lock in the launch callback.
    cx.spawn(async |cx| cx.update(open_window)).detach();
});

fn open_window(cx: &mut App) {
    // installs …
    cx.open_window(options, |_, cx| cx.new(|_| MyApp))
        .expect("failed to open the main window");
    cx.activate(true);
}
```

Two changes:

1. `Application::new()` is replaced by `gpui_ce_platform::application()`. The
   platform crate owns windowing and asset loading; `gpui-ce` itself no longer
   exposes a constructor.
2. Window creation is deferred. On macOS, `gpui-ce` 0.3.0 holds the platform lock
   for the duration of the launch callback, and `open_window` needs the same
   lock. Creating the window synchronously re-enters it and the process hangs
   before the first frame. `cx.spawn(...)` schedules the work on the foreground
   executor, which runs after the callback returns.

`cx.activate(true)` is new too: the deferred task creates a window that is not
yet frontmost, so activation has to be explicit.

## Deferred priority

`gpui-ce` renamed the builder method:

| v0.3 | 0.4.0 |
| --- | --- |
| `deferred(el).with_priority(2)` | `deferred(el).priority(2)` |

Search for `with_priority` when porting overlay code. The priority values
themselves are unchanged: 1 for popovers, 2 for modals, 3 for notifications.

## Component set

The built-in marker set grew from 55 to 58. The additions:

| Component | Marker | Notes |
| --- | --- | --- |
| Listbox | `markers::Listbox` | Standalone single/multi select list |
| PipsPager | `markers::PipsPager` | Page indicator |
| ScrollView | `markers::ScrollView` | Scrollable container with a controller |

Both bundled renderers implement all 58, so `install` covers them. If you wrote a
renderer crate against the v0.3 trait list, add the three missing impls — the
registry lookup panics only when a component is actually rendered, so a partial
port fails late and far from the cause.

The authoritative list is `yororen_ui_core::renderer::markers`.

## Demos

Eight demos became nine. `winui-showcase` is new: a complete Fluent app frame
with a navigation sidebar, not just a component sampler.

| Then | Now |
| --- | --- |
| `counter`, `gallery_demo`, `gallery_xml`, `inputs_demo`, `layers_demo`, `showcase_xml`, `theme_showcase`, `variant_showcase` | The same eight, plus `winui-showcase` |

Package names are unchanged, so `cargo run -p gallery-demo` still works.

## XML

The macro surface expanded. If your v0.3 markup used only containers, leaves, and
`<If>`/`<For>`, it still compiles unchanged. What is now available:

| Feature | Syntax |
| --- | --- |
| Enum branching | `<Match on={value}>` + `<Case pattern={Variant}>` |
| Local entities | `<State name="count" default={expr}>` |
| Reusable blocks | `<Template name="Section">` + `<Slot />` |
| File composition | `<Include src="ui/section.xml" />` |
| Event modifiers | `on_click.stop`, `on_click.platform`, `on_click.ctrl.shift` |
| Bound handler args | `on_click={bind!(controller.remove, i)}` |
| Keyed loops | `<For each={items} key={item.id} let:item>` |

Two behaviours worth knowing when porting:

- `<For>` without `key` now prints a warning during the build. Rows without a key
  can lose state when the list reorders. Add `key={...}`.
- Style attributes on `<Div>` and on leaves accept plain numbers as pixels
  (`gap="8"`), plus `px`/`rem`/`%` suffixes. Bare tailwind suffixes such as
  `gap="0p5"` still work. On `Column`/`Row`/`Wrap`, `gap="md"` additionally
  resolves a theme spacing token.

## Renderer and theme

The install functions are unchanged:

```rust
yororen_ui::renderer::install(cx, cx.window_appearance());
yororen_ui::renderer::install_with(cx, my_theme());
yororen_ui::winui_renderer::install(cx, cx.window_appearance());
```

`RendererRegistry` is still keyed by marker `TypeId` and still last-wins, so a
per-render install remains the way to hot-swap. The theme remains a JSON tree read
by dot path.

If you hand-wrote palette code against typed theme fields, port it to
`get_color` / `get_number` / `get_string`; `Theme` has no typed accessors.

## Porting checklist

1. Rename the dependency to `yororen_ui = "0.4"` and point `gpui` at
   `package = "gpui-ce", version = "0.3.0"`.
2. Add `gpui_ce_platform = "0.3.0"` and replace `Application::new()` with
   `gpui_ce_platform::application()`.
3. Move `open_window` out of the `run` closure into a function scheduled with
   `cx.spawn(...)`, and call `cx.activate(true)` after opening.
4. Replace `.with_priority(n)` with `.priority(n)`.
5. If you maintain a custom renderer crate, implement the three new traits
   (`Listbox`, `PipsPager`, `ScrollView`) or stop rendering those components.
6. Add `key={...}` to every `<For>` that renders stateful rows.
7. Compile, run `counter-demo`-equivalent smoke tests, then run your app once in
   dark mode and once in an RTL locale.

## What did not change

- The three layers: headless props, swappable renderer, JSON theme.
- `.render(cx)`, `.apply(div)`, and the custom-`Element` escape hatch.
- The controller pattern for XML: handlers on a `Clone` struct, referenced by
  path.
- `RendererRegistry` semantics (last-wins, keyed by marker type).
- Theme paths (`surface.base`, `action.primary.bg`, `tokens.*`).
- Locale install helpers and the three bundled catalogs.

## Related

- [Getting-Started](Getting-Started) — the 0.4 startup sequence in full
- [Renderers](Renderers) — the current registry and install API
- [XML](XML) — current macro usage
- [Troubleshooting](Troubleshooting) — symptoms after a partial port
