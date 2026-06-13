# TitleBar

> **v0.3 status: planned.** `TitleBar` is referenced in
> [Widgets](Widgets) and the meta-crate `README`, but **no
> implementation ships in v0.3**. There is no
> `yororen_ui::widget::TitleBar`, no `TitleBarConfig`, no
> `titlebar_with_items_and_config(...)`, no `Navigator`, and no
> `Entity<TitleBarState>` anywhere in the workspace. The only
> `title_bar`-related file is
> `crates/yororen-ui-core/build.rs`, whose first line is a
> comment crediting an external `title_bar/build.rs` source —
> there is no headless module, no renderer, and no entity type.

This page exists so the [Widgets](Widgets) sidebar link resolves
to something useful. The sections below describe the **planned**
v0.4 shape (the v0.2-era API documented in the previous
revision of this page) and a **v0.3 workaround** that builds
equivalent window chrome from existing primitives.

## When to use (planned)

- Desktop-style apps where you want a consistent custom title
  bar (drag area + window controls).
- Apps that want a built-in simple navigation strip with a
  fixed set of tabs.

Not a good fit:

- Complex routing requirements — the planned `Navigator` is a
  simple "tabs" model; you may want your own widget and state
  model for hierarchical routing.

## Planned sections (v0.4)

The planned `TitleBar` exposes three slots the caller composes
into:

- **Leading** — typically a menu trigger or app logo (left side,
  before the drag area).
- **Center** — the drag area; the default renderer fills this
  with the title / badge.
- **Trailing** — platform-specific window controls on non-macOS
  (minimize / maximize / close); macOS keeps the native traffic
  lights and reserves space for them when the window is not
  fullscreen.

Customization: each slot is a `Div` children list the caller
composes via the `*_with_items` / `*_with_config` constructors
below.

## Planned API (v0.4, not shipped)

> None of the symbols below exist in v0.3. They are listed so
> the wiki cross-link is honest about what was promised in
> v0.2-era docs and what still needs to land.

State ownership (planned): the `TitleBar` widget **owns an
`Entity<TitleBarState>`** — the current page index lives on the
entity and is read from the caller's root view to decide which
page to render. This matches the [Widgets](Widgets) page's
"owns a `gpui::Entity<T>`" definition of a widget.

### Planned constructors

| Function | Purpose |
| --- | --- |
| `titlebar(cx: &mut App) -> Entity<TitleBar>` | Construct with `DEFAULT_NAV_ITEMS` and a default title/badge. |
| `titlebar_with_items(cx: &mut App, items) -> Entity<TitleBar>` | Construct with custom nav items. |
| `titlebar_with_config(cx: &mut App, config) -> Entity<TitleBar>` | Default nav items + configurable title/badge. |
| `titlebar_with_items_and_config(cx: &mut App, items, config) -> Entity<TitleBar>` | Custom items + configurable title/badge. |

### Planned advanced building blocks

| Function | Purpose |
| --- | --- |
| `navigator(cx) -> Navigator` | The navigation strip element used inside `TitleBar` with default items. |
| `navigator_with_items(cx, items) -> Navigator` | The navigation strip with custom items. |
| `TitleBar::current_page(&self, cx) -> usize` | Read the currently selected nav index from the entity. |

### Planned defaults

- Default navigation items: `DEFAULT_NAV_ITEMS`.
- Height: `h_10()`.

### Planned notes

These are the planned v0.4 behaviors — they are **not**
implemented in v0.3:

- On macOS, `TitleBar` reserves space for the traffic lights
  when the window is not fullscreen.
- Double-clicking the title bar triggers window zoom / maximize.

## Planned example (v0.4 — will not compile in v0.3)

> **This example is illustrative.** The exact public `TitleBar`
> struct field layout, `TitleBarConfig` builder methods, and
> `titlebar_with_items_and_config` parameter order are not yet
> fixed — they are the **planned** v0.4 surface documented in
> the tables above. Once `TitleBar` lands, the field names
> below (`nav_items`, `title`, `badge`, `current_page`) and
> the constructor call should match the real source; until
> then, treat this block as a usage sketch, not compilable
> Rust.

```rust
// v0.4 SHAPE — does not compile against v0.3.
// Planned surface only; field names + constructor order are
// illustrative and will be confirmed against the real source
// when TitleBar lands.
use gpui::{App, div};
use yororen_ui::widget::{
    TitleBar, TitleBarConfig, TitleBarConfigBuilder, TitleBarItem,
    titlebar_with_items_and_config,
};

/// `Root` is a v0.4 application shell. The TitleBar entity
/// owns the current page index — your root view reads it to
/// decide which page to render.
struct Root {
    /// The TitleBar widget. Holds the navigation strip,
    /// title, badge, and platform-specific window controls.
    /// Owns an `Entity<TitleBarState>` internally.
    title_bar: gpui::Entity<TitleBar>,
    /// Pages the nav strip switches between. Indexed by
    /// `TitleBar::current_page(&self, cx) -> usize`.
    pages: Vec<gpui::AnyView>,
    /// Mirrors the nav items used at construction time, so
    /// the caller can read/modify the list without holding
    /// the entity lock.
    nav_items: Vec<TitleBarItem>,
    /// Mirrors the title rendered in the center slot.
    title: String,
    /// Mirrors the optional badge rendered next to the title.
    badge: Option<String>,
    /// Cached `current_page` for the most recent render frame,
    /// used by tests and analytics. Updated inside `render`.
    last_page: usize,
}

impl Root {
    fn new(cx: &mut App, pages: Vec<gpui::AnyView>) -> Self {
        let nav_items: Vec<TitleBarItem> = vec![
            TitleBarItem::new("home", "Home"),
            TitleBarItem::new("explore", "Explore"),
            TitleBarItem::new("settings", "Settings"),
        ];
        let title = "My App".to_string();
        let badge = Some("Beta".to_string());
        let config: TitleBarConfig = TitleBarConfig::new(&title)
            .badge(badge.as_deref().unwrap_or(""));
        let title_bar = titlebar_with_items_and_config(cx, &nav_items, config);
        Self {
            title_bar,
            pages,
            nav_items,
            title,
            badge,
            last_page: 0,
        }
    }

    fn render(&mut self, _w: &mut gpui::Window, cx: &mut gpui::Context<Self>)
        -> impl gpui::IntoElement
    {
        // Read the selected nav index from the TitleBar entity.
        // `current_page` lives on the entity's internal state
        // (the planned `Entity<TitleBarState>`).
        let current = self.title_bar.read(cx).current_page(cx);
        self.last_page = current;
        div()
            .flex()
            .flex_col()
            .child(self.title_bar.clone())
            .child(div().flex_1().child(self.pages[current].clone()))
    }
}
```

The fields on `Root` mirror the planned v0.4 surface so the
struct is well-formed enough to be a meaningful sketch:

| Field | Mirrors | Source in the planned API |
| --- | --- | --- |
| `title_bar` | The widget entity | Returned by every `titlebar*` constructor. |
| `pages` | The page stack the nav strip switches between. | Caller-owned. |
| `nav_items` | The nav list passed to `titlebar_with_items*`. | Mirrors the second argument. |
| `title` | The string passed to `TitleBarConfig::new(...)`. | Mirrors the config's `title` field. |
| `badge` | The string passed to `TitleBarConfig::badge(...)`. | Mirrors the config's optional `badge` field. |
| `last_page` | The most recent `current_page(cx)` value. | Derived from the entity each frame. |

## What to use today (v0.3) — worked example

Until `TitleBar` lands, build window chrome yourself from
existing primitives. The example below is a 3-tab navigation
strip + title bar built from [Heading](Component-Heading),
[ToggleButton](Component-ToggleButton), and [Tag](Component-Tag)
— the same primitives the gallery demo's toolbar uses
(`build_toolbar` in
`crates/yororen-ui-demos/gallery_demo/src/gallery_app.rs`).

```rust
use gpui::{Context, IntoElement, ParentElement, Render, Styled, Window, div, px};
use yororen_ui::headless::heading::{HeadingLevel, heading};
use yororen_ui::headless::tag::tag;
use yororen_ui::headless::toggle_button::toggle_button;

const TABS: [&str; 3] = ["Home", "Explore", "Settings"];

struct Root {
    current_tab: usize,
}

impl Render for Root {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        // Center: title + optional badge. `tag` exposes
        // disabled / closable / selected / on_click — no `variant`
        // builder in v0.3; the renderer picks the default look.
        let center = div()
            .flex()
            .flex_row()
            .items_center()
            .gap(px(8.))
            .child(heading("app-title", HeadingLevel::H1, "My App", cx).apply(div()))
            .child(tag("app-badge", "Beta", cx).render(cx));

        // Trailing: navigation strip — 3 mutually-exclusive toggle_buttons.
        // Use `.caption(...)` (not `.child(...)`) so the renderer's
        // default caption slot picks up the label.
        let mut nav = div().flex().flex_row().gap(px(4.));
        for (ix, label) in TABS.iter().enumerate() {
            let tab_id = format!("tab-{ix}");
            let entity = cx.entity().clone();
            let label_owned = label.to_string();
            nav = nav.child(
                toggle_button(tab_id, cx)
                    .selected(self.current_tab == ix)
                    .caption(label_owned.clone())
                    .on_toggle(move |_selected, _ev, _w, cx| {
                        entity.update(cx, |this, _cx| this.current_tab = ix);
                    })
                    .render(cx),
            );
        }

        div()
            .flex()
            .flex_row()
            .items_center()
            .justify_between()
            .w_full()
            .h(px(40.))   // ~h_10()
            .px(px(12.))
            .child(center)
            .child(nav)
    }
}
```

Key shape decisions that match the planned `TitleBar`:

- **Center slot** owns the title / badge — wrap with
  [Heading](Component-Heading) and a subtle [Tag](Component-Tag).
- **Trailing slot** owns the nav strip — a row of
  [ToggleButton](Component-ToggleButton) children with a single
  `selected` field on your view state (`current_tab` here). The
  planned gpui-ce 0.4 callback shape will likely use
  `cx.listener(|this, _ev, _w, cx| this.current_tab = ix)`;
  on gpui-ce 0.3 today, the working pattern is
  `move |_, _, _| { entity.update(cx, |v, _| v.current_tab = ix) }`.
- **Height** is whatever you set via `.h(...)`; the planned
  default of `h_10()` is `px(40.)` (matches Tailwind's `h-10`
  at the default 4-px grid).

For the **leading slot** (menu trigger, app logo), prepend a
[Button](Component-Button) or [IconButton](Component-IconButton)
to the row before the center.

For **window controls on non-macOS**, render minimize / maximize
/ close buttons manually using [IconButton](Component-IconButton)
in the leading slot. On macOS, prefer letting the native traffic
lights paint over your chrome and reserve the left padding via
`.pl(px(72.))` so your content does not collide with them.

## See also

- [Widgets](Widgets) — v0.3 widget index.
- [Composing UI](Guide-Composing-UI) — patterns for assembling
  a window chrome from existing primitives in v0.3.
- [Heading](Component-Heading), [Tag](Component-Tag),
  [ToggleButton](Component-ToggleButton),
  [IconButton](Component-IconButton) — primitives used in the
  v0.3 workaround.
