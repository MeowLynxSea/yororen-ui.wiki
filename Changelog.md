# Changelog / release notes

> **This wiki documents the in-development Yororen UI v0.3.0.**
> v0.3.0 has **not** been released yet; the wiki is updated as
> the codebase evolves. If a snippet on a wiki page fails to
> compile, double-check the version banner at the top of that
> page before reporting a bug.

## v0.3.0 (unreleased) — Headless core, swappable renderers, JSON themes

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
    global, the markers module, the `Theme` type, and embedded
    universal SVG icons. **55 component markers** are defined here
    in `src/renderer/markers.rs`.
  - `yororen-ui-default-renderer` — 55 default `TokenXxxRenderer`
    impls (one per marker), the `install` / `install_with`
    bootstrap, and the bundled `system-light.json` /
    `system-dark.json` themes.
  - `yororen-ui-brutalism-renderer` (optional, behind the
    `brutalism` feature) — 55 brutalist `BrutalXxxRenderer` impls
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

- **55 default renderers + 55 brutalism renderers.** Each headless
  factory has exactly one trait slot in the
  `yororen-ui-core::renderer::markers` registry. The default
  renderer fills all 55 with `TokenXxxRenderer` impls (rounded
  look, soft shadow, subtle motion). The brutalism renderer fills
  all 55 with `BrutalXxxRenderer` impls (sharp corners, thick
  black borders, hard offset shadows, monospace typography,
  high-contrast solid colors). Install the one you want at boot —
  the rest of the app doesn't change.

- **Brutalism feature flag.** The brutalism renderer is gated
  behind `features = ["brutalism"]`. Apps that never use it pay no
  compile time or binary size cost.

- **`RendererRegistry` lives in core.** The registry is keyed on
  the 55 markers in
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
  it.

- **New headless-architecture docs.** The wiki now has a dedicated
  [3-layer architecture](Design-Three-Layer-Architecture) page, an
  expanded [Design logic](Design-Logic) page that walks through the
  three render pathways (`.apply(div)` / `.render(cx)` / custom
  element) with a worked button example, and updated
  [Recommended practices](Guide-Recommended-Practices) and
  [Composing UI](Guide-Composing-UI) pages that match the v0.3
  API surface.

### Headless API

The headless factory calls in `yororen_ui::headless::*` are the
v0.3 contract:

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
click handler, id); the visual feedback is the renderer's
responsibility, supplied through the renderer trait impl.

### What is *not* in v0.3.0

- A screen-reader / ARIA bridge. gpui-ce 0.3 lacks public
  AccessKit integration. Focus + keyboard nav + visual indicators
  work; semantic announcement does not.
- A designer surface. Theme customisation is editing a JSON file
  and `cargo run`.
- Cross-platform support beyond what `gpui` already supports.