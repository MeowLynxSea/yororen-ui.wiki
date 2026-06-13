# Migration guide — v0.2 → v0.3

> This page **is** the v0.2 → v0.3 migration guide. It is the
> single source of truth — the repo-root `MIGRATION.md` is now
> a thin redirect to this page. If you spot a drift, fix it
> here.

# v0.2 → v0.3 Migration Guide

v0.3 is a **breaking release** that splits the single v0.2
crate into a Cargo workspace, introduces a new headless core,
replaces the strong-typed `Theme` struct with a JSON-backed
key-value `Theme`, and adds a renderer registry that
third-party crates can register into.

> TL;DR — replace `yororen_ui::component::*` factory
> imports with `yororen_ui::headless::Xxx::xxx(...)` calls;
> replace `cx.set_global(GlobalTheme::new(appearance))`
> (the v0.2 boot pattern) with
> `yororen_ui::renderer::install(cx, appearance)` (the v0.3
> one-call bootstrap that wires theme + 54 default renderers
> at once); drop the strong-typed `Theme` in favor of
> `Theme::from_json(...)` / `Theme::from_value(...)`.

---

## 1. Repository shape change: single crate → workspace

| Before (v0.2) | After (v0.3) |
|---|---|
| One crate: `yororen_ui` (flat lib with `pub mod component; pub mod widget; pub mod theme; pub mod notification; pub mod a11y; pub mod animation; pub mod i18n; pub mod rtl; pub mod assets; pub mod constants; pub mod hover_refresh;`) | Cargo workspace with `crates/yororen-ui-core` (headless API, registry, theme types, a11y, i18n, animation, rtl, assets), `crates/yororen-ui-default-renderer` (the 54 default `TokenXxxRenderer` impls + bundled `system-light.json` / `system-dark.json`), `crates/yororen-ui-brutalism-renderer` (alternative brutalism renderer + its own JSON themes), `crates/yororen-ui-locale-{en, zh-CN, ar}` (locale JSON packages), and a meta `crates/yororen-ui` that re-exports everything |

There is **no** `yororen-ui-theme-system` /
`yororen-ui-theme-{catppuccin,material,mini}` crate — not
in v0.2 and not in v0.3. Those four names were briefly
created during the v0.3 intermediate workspace state
(commits `3d7de5de` → `b0856368`) and removed in
`af490386` ("chore(workspace): drop 4 theme-* crates in
favor of bundled JSON themes"). They never shipped in any
release.

```toml
# Cargo.toml — easy migration (recommended)
[dependencies]
yororen-ui = "0.3"
# No theme package dep needed. Themes are JSON files
# bundled inside the renderer crates; you only need
# a renderer dep if you want to bring your own.

# Cargo.toml — bring your own renderer (third-party)
[dependencies]
yororen-ui = "0.3"
my-renderer = "0.1"   # registers itself with cx.register_renderer_arc
```

The 4 v0.2 demo folders (`demo/counter`,
`demo/file_browser`, `demo/toast_notification`,
`demo/todolist`) are gone in v0.3. They are excluded from
the workspace because they use v0.2's `yororen_ui::component`
shape and don't compile against v0.3's headless API. The
v0.3 workspace ships 6 demos that exercise the new API:
`counter`, `gallery_demo`, `inputs_demo`, `layers_demo`,
`theme_showcase`, `variant_showcase`.

---

## 2. Install the theme + register renderers

**Before (v0.2):**

```rust
use yororen_ui::component;
use yororen_ui::theme::GlobalTheme;

component::init(cx);
cx.set_global(GlobalTheme::new(cx.window_appearance()));
```

`component::init` registered the v0.2 input booleans
(`text_input::init`, `text_area::init`,
`password_input::init`); the `Theme` was installed as a
process global via `cx.set_global(GlobalTheme::new(...))`,
where `GlobalTheme::new(appearance)` resolved to
`Theme::default_dark()` or `Theme::default_light()` based
on `WindowAppearance`.

**After (v0.3):**

```rust
use yororen_ui::renderer;

renderer::install(cx, cx.window_appearance());
```

`renderer::install` does two things: it sets the global
`Theme` (loaded from `themes/system-light.json` or
`themes/system-dark.json` based on `WindowAppearance`),
and it registers the **54** default `TokenXxxRenderer`
impls against the core `RendererRegistry`. One call
replaces the v0.2 `component::init` + `GlobalTheme::new`
pair.

If you want a custom JSON theme, call
`renderer::install_with(cx, Theme::from_json(my_json)?)`
instead — that path lets you ship a `themes/my-*.json`
file and pass it in without touching the renderer
registration.

---

## 3. JSON-backed `Theme` (no compile-time schema)

The `Theme` type in v0.3 is a thin wrapper around
`serde_json::Value`:

```rust
#[derive(Clone, Debug, Default)]
pub struct Theme(pub serde_json::Value);
```

There is no compile-time schema and no `Theme` struct
with named fields. Renderers read dot-paths like
`"action.primary.bg"` /
`"tokens.control.button.min_height"` and fall back to
their own defaults if a path is missing. The bundled
`system-light.json` / `system-dark.json` files cover
every path the 54 default renderers consume.

```rust
use yororen_ui::Theme;
use yororen_ui::renderer;

// Authoring your own theme
let theme_json = serde_json::json!({
    "action": {
        "primary": { "bg": "#3b82f6", "fg": "#ffffff" }
    },
    "tokens": { "control": { "button": { "min_height": 36 } } },
    "themeColor": "#3b82f6"
});
let theme = Theme::from_value(theme_json);
renderer::install_with(cx, theme);
```

For raw JSON strings, use `Theme::from_json(s)` which
returns `Result<Theme, serde_json::Error>`. The two
constructors are documented at
`crates/yororen-ui-core/src/theme/mod.rs:39-54`.

---

## 4. Renderer registry (moved out of `Theme`)

In v0.2, renderers lived as fields on the `Theme` struct
itself (`theme.renderers.get_button()`). In v0.3, the
registry lives at `yororen_ui_core::renderer::RendererRegistry`
and is wired as a process global; renderers register
themselves by marker type:

```rust
use yororen_ui_core::renderer::markers;
use yororen_ui_core::renderer::button::ButtonRenderer;

cx.register_renderer_arc::<markers::Button, dyn ButtonRenderer>(
    Arc::new(MyButtonRenderer),
);
```

And components retrieve the registered renderer via:

```rust
let r: &Arc<dyn ButtonRenderer> = cx
    .renderer_arc::<markers::Button, dyn ButtonRenderer>()
    .expect("ButtonRenderer registered");
```

The 54 markers (`Button`, `Label`, `TextInput`,
`TextArea`, `Modal`, `VirtualList`, `UniformVirtualList`,
…) live in `crates/yororen-ui-core/src/renderer/markers.rs`.
The file declares them via a `marker!($($name),*)` macro
that expands one zero-sized type per name; the count of
identifiers in the macro invocation is the canonical
answer. Third-party renderer crates can add their own
markers next to their own headless modules.

> The marker count is **54**, not 38. The file's own
> docstring says "38 markers" — that comment is stale
> (left over from an earlier snapshot of the headless
> surface). The renderers themselves are 54; the
> default-renderer and brutalism-renderer each register
> exactly 54 `XxxRenderer` impls. To verify locally:
> `awk '/^marker!/{flag=1;next} /^);/{flag=0} flag'
> crates/yororen-ui-core/src/renderer/markers.rs |
> grep -cE '^\s+[A-Z][a-zA-Z]+,'` returns 54.

The old `theme.renderers.get_button()` API is gone
in v0.3 — renderers are no longer fields on the `Theme`
struct, so there is nothing to call
`get_button()` on. Use the `cx.renderer_arc` API instead.

---

## 5. Optional: brutalism renderer

A complete alternative to the default renderer is bundled
under the `brutalism` feature. It implements all 54
`XxxRenderer` traits with a neo-brutalism style: sharp
corners, thick black borders, hard offset shadows,
monospace typography, and high-contrast solid colors.

```toml
[dependencies]
yororen-ui = { version = "0.3", features = ["brutalism"] }
```

```rust
use yororen_ui::brutalism_renderer as brutalism;

// Follow the system appearance:
brutalism::install(cx);
// Or always use the bundled light theme:
brutalism::install_with_default_theme(cx);
// Or bring your own JSON:
brutalism::install_with(cx, Theme::from_json(my_json)?);
```

The renderer overrides every component — buttons, inputs,
modals, lists, etc. — so the same `headless::Xxx` factory
emits a completely different visual. The two bundled
themes (`brutalism-light.json` / `brutalism-dark.json`)
ship inside the crate; the meta-crate re-exports
`brutalism::install` and `brutalism::install_with_default_theme`
for the common paths.

---

## 6. Component paths moved: `component::Xxx` → `headless::Xxx::xxx(...)`

The v0.2 component factory paths
(`yororen_ui::component::button::button`,
`yororen_ui::component::text_input::text_input`,
`yororen_ui::component::card::card`, …) **no longer
exist in v0.3**. The `pub mod component;` declaration
was removed in v0.3. v0.2 → v0.3 is a hard break on
every component import — there is no shim.

The v0.3 headless factories are at
`yororen_ui::headless::Xxx::xxx(...)`:

| v0.2 (removed) | v0.3 (headless) |
|---|---|
| `yororen_ui::component::button::button(...)` | `yororen_ui::headless::button::button(id, cx)` |
| `yororen_ui::component::label::label(...)` | `yororen_ui::headless::label::label(id, text, cx)` |
| `yororen_ui::component::text_input::text_input(...)` | `yororen_ui::headless::text_input::text_input(id)` |
| `yororen_ui::component::card::card(...)` | `yororen_ui::headless::card::card(id, cx)` |
| `yororen_ui::component::modal::modal(...)` | `yororen_ui::headless::modal::modal(id, state)` |

The headless factories return *props* (`ButtonProps`,
`LabelProps`, `TextInputProps`, `CardProps`, `ModalProps`,
…) — they have no built-in visual. To get a default-styled
`Stateful<Div>` from a props builder, call
`.default_render(cx)`; that resolves to the
`XxxRenderer` registered for that marker. To take full
visual control, chain `.apply(div().bg(my_color).child(...))`
on the props and skip the default render.

```rust
// Default-styled (uses the registered ButtonRenderer):
yororen_ui::headless::button::button("save", cx)
    .on_click(|_, _, _| { /* ... */ })
    .default_render(cx)
    .child("Save")

// Custom-styled (no renderer lookup; the caller owns the div):
yororen_ui::headless::button::button("save", cx)
    .on_click(|_, _, _| { /* ... */ })
    .apply(div().bg(my_red).p_2())
    .child("Save")
```

Note: inputs that need a `&mut Window` for IME
(`text_input`, `password_input`, `number_input`,
`search_input`, `file_path_input`, `keybinding_input`,
`text_area`, `combo_box`) must be rendered with
`.render(cx, window)` — the 2-arg render form — not
`.render(cx)`. Buttons, labels, cards, modals, etc. still
use the 1-arg `.render(cx)` form.

### `card()` quirk

`CardProps` has no `.child()` method. The pattern is to
call `.render(cx)` first (which returns a `Stateful<Div>`),
then chain `.child(...)` on the result:

```rust
yororen_ui::headless::card::card("id", cx)
    .interactive(true)
    .render(cx)
    .child(div().child("Card content"))
```

### `text_input` boot call

`yororen_ui::headless::text_input` needs a one-time
`init(cx)` to wire its key bindings. The call is
idempotent (OnceLock-based), so calling it more than
once is fine:

```rust
yororen_ui::headless::text_input::init(cx);
```

In the recommended v0.3 boot path
(`yororen_ui::renderer::install(cx, appearance)`), this
is handled for you internally.

### Removed: `pub mod widget`

v0.2 had `pub mod widget` with two widgets:
`yororen_ui::widget::titlebar` and
`yororen_ui::widget::virtual_list`. The `pub mod widget;`
declaration was **removed** in v0.3. The two widgets
replaced as follows:

- **virtual_list** → promoted into the v0.3 headless core
  as `yororen_ui::headless::virtual_list::{virtual_list,
  uniform_virtual_list}` plus a `VirtualListRenderer`
  trait in `yororen-ui-core` and a default
  `TokenVirtualListRenderer` shipped by
  `yororen-ui-default-renderer`. `gallery_demo` exercises
  it from `crates/yororen-ui-demos/gallery_demo/src/sections/lists.rs:23`
  and `crates/yororen-ui-demos/gallery_demo/src/gallery_app.rs:53`.
  Use the headless API directly; no need to copy any code.
- **titlebar** → no headless or renderer ship. v0.3 does
  not provide a title-bar widget. The wiki page
  `Widget-TitleBar` documents it as a planned v0.4 widget;
  until then, build your own title bar out of `div()`,
  `text()`, and `button()` and plug in
  `yororen_ui::headless::button::button(...)` for actions.

---

## 7. `cx.listener(...)` is gone (gpui-ce 0.3 callback pattern)

The v0.2 callback wiring pattern
`cx.listener(|this, ev, cx| { … })` does not exist in
gpui-ce 0.3 (the dependency yororen-ui uses). In v0.3,
clone the entity handle you want to mutate and move it
into a `move` closure:

```rust
let inc_entity = state.counter.clone();

div().child(
    yororen_ui::headless::button::button("inc", cx)
        .on_click(move |_, _, _| {
            inc_entity.update(cx, |v, _cx| v.value += 1);
        })
        .default_render(cx)
        .child("Increment")
)
```

The same rule applies to every `on_*` callback
(`on_click`, `on_change`, `on_submit`, `on_toggle`, …) on
every headless props builder. The `move` closure owns
the cloned `Entity<T>` handle; calling `.update(cx, ...)`
inside the callback dispatches to the entity's update
method.

For render methods that take `&mut Context<Self>` instead
of `&mut App` (the common case inside `impl Render`),
the headless factory still needs `&mut App` to mint a
`FocusHandle`. Use the `&mut **cx` deref trick inline at
the call site (the v0.3 counter demo shows the pattern
in `crates/yororen-ui-demos/counter/src/counter_app.rs:39-60`):

```rust
fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
    div().child(
        yororen_ui::headless::button::button("id", &mut **cx)
            .on_click(...)
            .default_render(cx)
            .child("Click me")
    )
}
```

The inline `&mut **cx` is a temporary borrow; it does
not collide with later uses of `cx` in the same scope.

---

## 8. Summary checklist

- [ ] Bump `yororen-ui` to `0.3` in your `Cargo.toml`
- [ ] Replace `use yororen_ui::component::*;` with `use yororen_ui::headless::*;` (and rewrite every factory call to the new arity)
- [ ] Delete `use yororen_ui::widget::*;` imports (the `widget` module is gone) — port `titlebar` and `virtual_list` from the v0.3 demo code
- [ ] Replace `component::init(cx)` + `cx.set_global(GlobalTheme::new(...))` with `yororen_ui::renderer::install(cx, appearance)`
- [ ] Move any custom theme code that was building `Theme` fields directly into a JSON file under `themes/`, then load with `Theme::from_json` / `Theme::from_value`
- [ ] If you wrote a custom renderer trait, register it via `cx.register_renderer_arc::<markers::X, dyn XxxRenderer>(...)` (replaces the old `theme.renderers.get_*()` lookups)
- [ ] Rewrite `cx.listener(|this, ev, cx| { ... })` callbacks as `move |_, _, _| { entity.update(cx, |v, cx| { ... }) }`
- [ ] For inputs that need IME (`text_input` / `password_input` / `number_input` / `search_input` / `file_path_input` / `keybinding_input` / `text_area` / `combo_box`), use `.render(cx, window)` instead of `.render(cx)`
- [ ] For `card()`, call `.render(cx).child(...)` (no `.child()` on `CardProps` itself)
