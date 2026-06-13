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
# yororen-ui-theme-system is gone. Themes are JSON files now.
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
  four member crates, plus three locale crates and a demos folder:
  - `yororen-ui-core` — headless primitives (`headless::XxxProps`),
    animation, a11y, RTL, i18n mechanism, the `RendererRegistry`
    global, the markers module, the `Theme` type, and 13 embedded
    universal SVG icons.
  - `yororen-ui-default-renderer` — the 38 default
    `TokenXxxRenderer` impls, the `install` / `install_with`
    bootstrap, and the bundled `system-light.json` /
    `system-dark.json` themes.
  - `yororen-ui-brutalism-renderer` (optional, behind the
    `brutalism` feature) — 38 brutalist `BrutalXxxRenderer` impls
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

- **38 default renderers + 38 brutalism renderers.** Each headless
  factory has exactly one trait slot. The default renderer fills
  all 38 with `TokenXxxRenderer` impls (rounded look, soft shadow,
  subtle motion). The brutalism renderer fills all 38 with
  `BrutalXxxRenderer` impls (sharp corners, thick black borders,
  hard offset shadows, monospace typography, high-contrast solid
  colors). Install the one you want at boot — the rest of the app
  doesn't change.

- **Brutalism feature flag.** The brutalism renderer is gated
  behind `features = ["brutalism"]`. Apps that never use it pay no
  compile time or binary size cost.

- **Brutalism renderer replaces the removed `mini` renderer
  feature.** The v0.2-era "mini" renderer was a 4-component demo;
  brutalism is a full 38-component alternative, not a demo. It is
  the canonical answer to "I want a different look without writing
  my own renderer crate".

- **`RendererRegistry` lives in core.** The registry is no longer
  embedded inside `Theme`. It is a global installed by
  `renderer::install`, keyed on the 38 markers in
  `yororen-ui-core::renderer::markers`. Third-party renderer crates
  can add their own markers for custom components.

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
  it. Older demo folders (`todolist`, `file_browser`,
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

### Headless API is unchanged

The headless factory calls are the public contract and did not
move:

```rust
use yororen_ui::headless::button::button;
use yororen_ui::headless::label::label;

let themed = button("save", cx)
    .caption("Save")
    .on_click(|_, _, _| { /* ... */ })
    .render(cx);

let _ = label("count", "0", cx).render(cx);
```

The `.apply(div)` pathway is unchanged and still does a11y only
(focus handle, click handler, id). The v0.3.0 `.raw_hover(...)`
knob has been removed — the headless core no longer injects any
visual feedback. To get an opacity dip on hover, chain
`.hover(|s| s.opacity(0.9))` after `.apply(...)`.

### What is *not* in v0.3.0

- A screen-reader / ARIA bridge. gpui-ce 0.3 lacks public
  AccessKit integration. Focus + keyboard nav + visual indicators
  work; semantic announcement does not.
- A designer surface. Theme customisation is editing a JSON file
  and `cargo run`.
- Cross-platform support beyond what `gpui` already supports.

### Removed (from v0.2)

- `yororen-ui-theme-system` Rust crate — replaced by
  `themes/system-light.json` / `system-dark.json` in the
  default-renderer crate.
- `yororen-ui-theme-catppuccin`, `yororen-ui-theme-material`,
  `yororen-ui-theme-mini` Rust crates — convert to JSON files.
- The `mini` renderer feature — replaced by the
  `brutalism` feature / `yororen-ui-brutalism-renderer` crate,
  which is a full 38-component alternative, not a 4-component
  demo.
- `theme_system::install` / `theme_system::light()` /
  `theme_system::dark()` — use `yororen_ui::renderer::install`
  / `themes::system_light` / `themes::system_dark`.
- `theme.renderers.get_button()` for new code (still works for
  backward compat) — use `cx.renderer_arc::<markers::Button, dyn ButtonRenderer>()`.
- `.raw_hover(...)` on headless props — chain `.hover(...)` after
  `.apply(...)` instead.
- The 5 app-specific `IconName` variants (`Microsoft`,
  `Minecraft`, `Modpack`, `Server`, `PingIndicator`) — load them
  via `IconPath::External("icons/your.svg")` and ship the SVG with
  your app's `AssetSource`.

### Migration TL;DR (full guide: [Migration](Migration))

```rust
// main.rs — before (v0.2)
use yororen_ui::theme_system;
theme_system::install(cx, cx.window_appearance());

// main.rs — after (v0.3)
use yororen_ui::renderer;
renderer::install(cx, cx.window_appearance());
```

```toml
# Cargo.toml — before
[dependencies]
yororen-ui = "0.2"
yororen-ui-theme-system = "0.2"

# Cargo.toml — after
[dependencies]
yororen-ui = "0.3"
# yororen-ui-theme-system is gone. Themes are JSON files.
```

See the [Migration guide](Migration) for the full 8-section
walkthrough (workspace change, install, JSON-backed theme,
`RendererRegistry` move, brutalism, removed theme crates,
headless API unchanged, summary checklist).

## Earlier versions

Earlier v0.2-era notes have been folded into the v0.3.0 entry
above. The previous wiki Changelog carried change notes from
2025-02-13 and 2025-02-14 around ID system changes and the
auto-generated-ID rollout; those are subsumed by the v0.3.0
headless-core rewrite, which replaces the v0.2 component-shape
API with the `XxxProps` builder pattern.
