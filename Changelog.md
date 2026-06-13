# Changelog / release notes

> **This wiki documents Yororen UI v0.3.0.** Any page that still
> shows v0.2-era examples has been rewritten; if a snippet on a wiki
> page fails to compile, double-check the version banner at the top
> of that page before reporting a bug.

## v0.3.0 (2026-06-12) — Headless core, swappable renderers, JSON themes

> **v0.3 is a breaking release.** See
> [Migration (v0.2 → v0.3)](Migration) for the full list of changes
> and a step-by-step upgrade guide.

### TL;DR

```toml
# Cargo.toml
[dependencies]
yororen-ui = "0.3"          # meta-crate — re-exports core + default-renderer
# No theme-* crate dep. Themes are JSON files now.
```

```rust
// main.rs
use yororen_ui::renderer;
use yororen_ui::assets::UiAsset;

let app = gpui::Application::new().with_assets(UiAsset);
app.run(|cx| {
    renderer::install(cx, cx.window_appearance());
    // ... open windows
});
```

### Highlights

- **Cargo workspace split.** `yororen-ui` is now a workspace of
  member crates, three locale crates, and a demos folder:
  - `yororen-ui-core` — headless primitives (`headless::XxxProps`),
    animation, a11y, RTL, i18n mechanism, the `RendererRegistry`
    global, the markers module, the `Theme` type, and 13 embedded
    universal SVG icons. **54 component markers** are defined here
    in `src/renderer/markers.rs`.
  - `yororen-ui-default-renderer` — 54 default `TokenXxxRenderer`
    impls (one per marker), the `install` / `install_with`
    bootstrap, and the bundled `system-light.json` /
    `system-dark.json` themes.
  - `yororen-ui-brutalism-renderer` (optional, behind the
    `brutalism` feature) — 54 brutalist `BrutalXxxRenderer` impls
    and the bundled `brutalism-light.json` / `brutalism-dark.json`
    themes.
  - `yororen-ui` (meta-crate) — re-exports the three above so a
    single dependency is enough for the common case.
  - `yororen-ui-locale-{en,zh-CN,ar}` — bundled JSON translations,
    pulled in by the meta-crate by default.

- **JSON-backed `Theme`.** The `Theme` type is a thin wrapper over
  `serde_json::Value`. There is no Rust schema; the renderer reads
  paths like `"action.primary.bg"` and
  `"tokens.control.button.min_height"` at render time. Missing
  paths fall back to renderer defaults. See
  [Theming](Guide-Theming) for the path conventions and the
  authoring workflow.

- **54 default renderers + 54 brutalism renderers.** Each headless
  factory has exactly one trait slot in the
  `yororen-ui-core::renderer::markers` registry. The default
  renderer fills all 54 with `TokenXxxRenderer` impls (rounded
  look, soft shadow, subtle motion). The brutalism renderer fills
  all 54 with `BrutalXxxRenderer` impls (sharp corners, thick
  black borders, hard offset shadows, monospace typography,
  high-contrast solid colors). Install the one you want at boot —
  the rest of the app doesn't change.

- **Brutalism feature flag.** The brutalism renderer is gated
  behind `features = ["brutalism"]`. Apps that never use it pay no
  compile time or binary size cost.

- **`RendererRegistry` lives in core.** The registry is keyed on
  the 54 markers in
  `yororen-ui-core::renderer::markers`. Third-party renderer crates
  can add their own markers for custom components and register
  them via `cx.register_renderer_arc::<markers::X, dyn XxxRenderer>(...)`.

- **Demos relocated to `crates/yororen-ui-demos/`.** The
  `demo/<name>/` folder is gone. Demos are workspace members now,
  one folder per demo, each with its own `Cargo.toml`. Six demos
  ship in v0.3.0:
  - `counter` — the canonical first example.
  - `gallery_demo` — every component in one scrolling window.
  - `inputs_demo` — text inputs, selects, forms, validation.
  - `layers_demo` — the three render pathways (`.apply(div)` /
    `.render(cx)` / custom element) side by side.
  - `theme_showcase` — live theme switching across multiple JSON
    themes.
  - `variant_showcase` — action / status / control variants.
  See [Demos](Demos) for what each one demonstrates and how to run
  it. Older v0.2-era demo folders (`todolist`, `file_browser`,
  `popover_placement`, `tree_expanded`, `toast_notification`,
  `flavor_gallery`, `theme_compare`, `i18n_showcase`,
  `modal_a11y`, `meta`, `headless demo`) are still in
  `crates/yororen-ui-demos/` on disk but are excluded from the
  workspace until they are ported to the v0.3 headless API.

- **New headless-architecture docs.** The wiki now has a dedicated
  [3-layer architecture](Design-Three-Layer-Architecture) page, an
  expanded [Design logic](Design-Logic) page that walks through the
  three render pathways (`.apply(div)` / `.render(cx)` / custom
  element) with a worked button example, and updated
  [Recommended practices](Guide-Recommended-Practices) and
  [Composing UI](Guide-Composing-UI) pages that match the v0.3
  API surface.

### Headless API — what v0.3 lands

The headless factory calls in `yororen_ui::headless::*` are the
v0.3 contract. v0.2 did not have a headless layer; v0.2 components
lived under `yororen_ui::component::*` and v0.2 widgets under
`yororen_ui::widget::*`, both of which are removed in v0.3.

```rust
use yororen_ui::headless::button::button;
use yororen_ui::headless::label::label;

let themed = button("save", cx)
    .caption("Save")
    .on_click(|_, _, _| { /* ... */ })
    .render(cx);

let _ = label("count", "0", cx).render(cx);
```

The `.apply(div)` pathway still does a11y only (focus handle,
click handler, id); the visual feedback is now the renderer's
responsibility, supplied through the renderer trait impl.

### What is *not* in v0.3.0

- A screen-reader / ARIA bridge. gpui-ce 0.3 lacks public
  AccessKit integration. Focus + keyboard nav + visual indicators
  work; semantic announcement does not.
- A designer surface. Theme customisation is editing a JSON file
  and `cargo run`.
- Cross-platform support beyond what `gpui` already supports.

### Removed (from v0.2)

- `yororen_ui::component::*` module — the 50+ direct component
  types from v0.2 (`component::button`, `component::text_input`,
  `component::card`, …) are gone. Use the headless factories in
  `yororen_ui::headless::*` instead.
- `yororen_ui::widget::*` module — the v0.2 widgets
  (`widget::titlebar`, `widget::virtual_list`) are gone.
  `titlebar` no longer ships in v0.3; `virtual_list` is now a
  headless factory in `yororen_ui::headless::virtual_list::*`.
- `yororen_ui::theme::Theme` (the strong-typed Rust struct from
  v0.2) — replaced by `Theme::from_json(...)` / `Theme::from_value(...)`.
  v0.2's `Theme::default_dark()` / `default_light()` builders are
  gone; you load a bundled JSON theme (`themes/system-light.json`
  or `themes/system-dark.json`) via
  `yororen_ui::renderer::install(cx, appearance)` instead.
- The v0.2 install pattern (no helper existed in v0.2 — apps
  constructed `Theme::default_dark()` themselves and set the
  global) — replaced by `yororen_ui::renderer::install(cx, appearance)`
  for the default renderer, or
  `yororen_ui::brutalism_renderer::install(cx)` /
  `install_with_default_theme(cx)` /
  `install_with(cx, Theme::from_json(...)?)` for customisation.
- `theme.renderers.get_button()` for new code (still works for
  backward compat in v0.2.x apps) — use
  `cx.renderer_arc::<markers::Button, dyn ButtonRenderer>()`.
- The 5 app-specific `IconName` variants (`Microsoft`,
  `Minecraft`, `Modpack`, `Server`, `PingIndicator`) — load them
  via `IconPath::External("icons/your.svg")` and ship the SVG with
  your app's `AssetSource`.

> **Note on `yororen-ui-theme-*` crates.** The crate names
> `yororen-ui-theme-system`, `yororen-ui-theme-catppuccin`,
> `yororen-ui-theme-material`, and `yororen-ui-theme-mini` did
> not exist in v0.2 and are not part of any v0.2 → v0.3 upgrade.
> They briefly appeared during a v0.3 intermediate state and were
> dropped (commit `af490386 chore(workspace): drop 4 theme-*
> crates in favor of bundled JSON themes`). If you see wiki pages
> or older migration notes claiming v0.2 had these crates or a
> `theme_system::install(cx, …)` helper, that prose is wrong and
> has been rewritten.

### Migration TL;DR (full guide: [Migration](Migration))

```rust
// main.rs — before (v0.2)
use yororen_ui::theme::Theme;
use yororen_ui::component::button::button;

let theme = Theme::default_dark();
// ... construct theme + assets yourself; v0.2 had no install helper

// main.rs — after (v0.3)
use yororen_ui::renderer;
use yororen_ui::headless::button::button;

renderer::install(cx, cx.window_appearance());
let themed = button("save", cx).caption("Save").render(cx);
```

```toml
# Cargo.toml — before
[dependencies]
yororen-ui = "0.2"

# Cargo.toml — after
[dependencies]
yororen-ui = "0.3"
# No theme-* crate dep. Themes are JSON files, bundled in the default-renderer crate.
```

See the [Migration guide](Migration) for the full walkthrough
(workspace change, headless API move, JSON-backed theme,
`RendererRegistry` move, brutalism, callback pattern
`cx.entity().clone()`, render-arity changes for IME inputs).

## Earlier versions

Earlier v0.2-era notes have been folded into the v0.3.0 entry
above. The previous wiki Changelog carried change notes from
2025-02-13 and 2025-02-14 around ID system changes and the
auto-generated-ID rollout; those are subsumed by the v0.3.0
headless-core rewrite, which replaces the v0.2 component-shape
API with the `XxxProps` builder pattern.