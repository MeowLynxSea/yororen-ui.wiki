# Demos

> **v0.3:** All six demos are workspace members under
> `crates/yororen-ui-demos/`. The `Cargo.toml` `[workspace]`
> `members` list is the source of truth for what builds.
> Twelve more v0.2-era demo folders still exist on disk but
> are listed under `[workspace] exclude` until each is ported
> to the v0.3 headless API — do not claim they run.

This page lists the six demos that ship with the v0.3
workspace, each focused on a different aspect of the
three-layer architecture (headless / renderer / theme).

## Running a demo

Each demo is its own `cargo run`-able crate. From the
workspace root:

```bash
cargo run -p <package-name>
```

Or from the demo's own directory:

```bash
cd crates/yororen-ui-demos/<demo-dir> && cargo run
```

`<package-name>` is the `Cargo.toml` `[package].name` — it
is not always identical to the directory name. The table
below gives both.

## Demo overview

| Demo | Path | Package | Best for |
|------|------|---------|----------|
| [counter](#counter) | `crates/yororen-ui-demos/counter/` | `counter-demo` | First-time learners — minimal yororen-ui app |
| [gallery_demo](#gallery_demo) | `crates/yororen-ui-demos/gallery_demo/` | `gallery-demo` | Kitchen-sink reference — every component, theme switching, i18n, virtualized list |
| [inputs_demo](#inputs_demo) | `crates/yororen-ui-demos/inputs_demo/` | `inputs-demo` | Any input-heavy screen — all 7 text inputs, plus `form` + `form_field` |
| [layers_demo](#layers_demo) | `crates/yororen-ui-demos/layers_demo/` | `layers-demo` | Understanding the three render pathways and a Material-Design-style ripple example |
| [theme_showcase](#theme_showcase) | `crates/yororen-ui-demos/theme_showcase/` | `theme-showcase-demo` | Live theme switching — `theme::install` re-called per render |
| [variant_showcase](#variant_showcase) | `crates/yororen-ui-demos/variant_showcase/` | `variant-showcase-demo` | Visual comparison of `ActionVariantKind` (Neutral / Primary / Danger) |

---

## counter

**Path**: `crates/yororen-ui-demos/counter/`
**Package**: `counter-demo`

**Purpose**: A minimal counter application demonstrating the
most fundamental yororen-ui concepts — a single global
`gpui::Entity<T>`, button click handling, and reactive UI
updates via `cx.notify()`.

**Key features**

- The one-call `renderer::install(cx, cx.window_appearance())`
  bootstrap.
- `locale_en::install(cx)` for default English strings.
- `gpui::Entity<T>` global state + `cx.notify()` for reactive
  updates.
- `headless::button` + `on_click` wired to a `&mut App` handler.

**Best for**: Developers new to yororen-ui as their first
learning example; the smallest possible starter template.

**Run**:

```bash
cargo run -p counter-demo
```

---

## gallery_demo

**Path**: `crates/yororen-ui-demos/gallery_demo/`
**Package**: `gallery-demo`

**Purpose**: A one-stop demo that exercises every component
shipped by yororen-ui and lets the user hot-swap between the
default and the brutalism renderer at runtime.

**Key features**

- A toolbar-driven **theme switcher** that re-installs the
  renderer + theme on every render (default vs. brutalism,
  light vs. dark, plus inline Catppuccin and Material-rose
  JSON themes).
- A toolbar-driven **locale switcher** (`en` / `zh-CN` /
  `ar`) using `yororen_ui::locale::install_with_translations`
  to layer gallery-local translations on top of the bundled
  ones.
- Per-category sections covering **actions** (button family),
  **display**, **surfaces**, **inputs**, **controls**,
  **overlays**, **lists**.
- A **virtualized list** of 10 000 rows demonstrating the
  headless `VirtualList` controller.
- A **custom notification host** (see
  [`gallery_demo/src/notifications_host.rs`](https://github.com/your-org/yororen-ui/blob/main/crates/yororen-ui-demos/gallery_demo/src/notifications_host.rs)
  for the canonical `deferred_host` implementation) wired to
  a `NotificationCenter` global, with `ToastKind` (Neutral /
  Success / Warning / Error / Info) exercised from the
  toolbar. The v0.3 `notification_host()` factory in
  `yororen-ui-default-renderer` is **dead code** — see
  [Widgets](Widgets#planned-widgets-not-yet-shipped) for the
  file:line citation.

**Best for**: The single best reference when you need to
copy a known-working pattern for any component, theme
swap, locale swap, or long-list render.

**Run**:

```bash
cargo run -p gallery-demo
```

---

## inputs_demo

**Path**: `crates/yororen-ui-demos/inputs_demo/`
**Package**: `inputs-demo`

**Purpose**: One window with a vertical scroll of one panel
per input component, wired with proper `on_change`
closures. The reference for any input-heavy screen.

**Key features**

- All **seven text inputs**: `text_input`, `password_input`,
  `number_input`, `search_input`, `file_path_input`,
  `keybinding_input`, `text_area`.
- A **form** panel composed of `form` + `form_field` showing
  the validated-submit lifecycle.
- A demo-local black/white/grey theme with ~8% lightness
  hover/active deltas, so the input borders and hover
  states are visually obvious (the bundled `system-light`
  ships a 2.6% delta that is below human perception).
- `yororen_ui::headless::text_input::init(cx)` called once
  at startup — the renderer wires the keymap; this call
  only registers it (idempotent).

**Best for**: Settings pages, sign-up / sign-in forms, any
form with multiple validated fields.

**Run**:

```bash
cargo run -p inputs-demo
```

---

## layers_demo

**Path**: `crates/yororen-ui-demos/layers_demo/`
**Package**: `layers-demo`

**Purpose**: Three side-by-side panels demonstrating the
v0.3 three-layer architecture in action — the same
`headless::button` factory, three completely different
visual outcomes.

**Key features**

1. **Headless only** — `headless::button` returns a
   `ButtonProps`; the caller paints a raw `div()`. The
   button is just focus + click.
2. **Headless + default-renderer** — same factory, then
   `.render(cx)` reads the registered `TokenButtonRenderer`
   and applies the default theme-driven look.
3. **Headless + caller custom (Material ripple)** — same
   factory, no `default_render`; the caller paints its own
   teal background and a custom `RippleElement` expands an
   opaque circle from each click point over 450ms
   (`request_animation_frame`-driven).
- A fourth row exercises the same split on
  `headless::text_input`, proving the headless / renderer
  split is not button-specific.
- The same demo-local monochrome theme as `inputs_demo` for
  clear hover / active feedback.

**Best for**: Understanding how the three layers compose;
adapting a custom renderer for one component without
forking the rest.

**Run**:

```bash
cargo run -p layers-demo
```

---

## theme_showcase

**Path**: `crates/yororen-ui-demos/theme_showcase/`
**Package**: `theme-showcase-demo`

**Purpose**: Live theme switching. The same `headless::button`
is rendered by the same `TokenButtonRenderer`; only the JSON
the renderer reads changes between renders.

**Key features**

- The renderer is registered once in `main.rs` (`install`
  without a theme). A theme is installed **per render** in
  `theme_app` via `default_renderer::install_with(cx, theme)`.
- Four bundled themes cycle on every "Next theme" click:
  - `themes/system-light.json` (bundled neutral light)
  - `themes/system-dark.json` (bundled neutral dark)
  - inline `CATPPUCCIN` (Catppuccin Mocha)
  - inline `MATERIAL` (Material Rose)
- Demonstrates the **theme is just JSON** — the renderer
  doesn't care which JSON you feed it.

**Best for**: A "Next theme" toolbar, A/B theme testing,
shipping a white-label look per customer.

**Run**:

```bash
cargo run -p theme-showcase-demo
```

---

## variant_showcase

**Path**: `crates/yororen-ui-demos/variant_showcase/`
**Package**: `variant-showcase-demo`

**Purpose**: Three side-by-side buttons demonstrating how the
same `headless::button` + `default_render` can pull a
different `action.<variant>.*` slot from the theme JSON.

**Key features**

- Exercises the three shipped `ActionVariantKind`s:
  `Neutral`, `Primary`, `Danger`.
- Shows the v0.3 headless API path: variant is read by the
  renderer's `ButtonRenderState` (built per-render inside
  `default_render`). To exercise a non-default variant the
  demo pulls the renderer through the new core registry:
  1. `cx.renderer_arc::<markers::Button, dyn ButtonRenderer>()`
  2. Build a `ButtonRenderState` with the desired variant
  3. Call the renderer's `bg` / `fg` / `padding` / etc.
- A fourth button demonstrates the `apply` escape hatch:
  when you need a shape `default_render` doesn't provide
  (e.g. a fixed-size pill), read the same renderer tokens by
  hand and compose your own `div`, then wire it back to the
  headless button via `apply(...)`.

**Best for**: Visual comparison of the action variants;
copying the registry call when you need to read renderer
tokens without going through `default_render`.

**Run**:

```bash
cargo run -p variant-showcase-demo
```

---

## Demos on the exclude list (not yet ported to v0.3)

The `Cargo.toml` `[workspace] exclude` list contains twelve
v0.2-era demo folders. They are still on the v0.2 component
shape and do not compile against the v0.3 headless API.
They stay excluded until each is ported. **Do not claim any
of them runs.**

- `flavor_gallery`
- `theme_compare`
- `theme_showcase` *(note: also present in `members` — the
  exclude entry is a known bug; the working copy under
  `members` is the one that runs today.)*
- `variant_showcase` *(same caveat as `theme_showcase`)*
- `todolist`
- `file_browser`
- `popover_placement`
- `tree_expanded`
- `toast_notification`
- `headless demo`
- `i18n_showcase`
- `modal_a11y`
- `meta`

---

## Choosing a demo

| Your goal | Start here |
|-----------|------------|
| First time learning yororen-ui | `counter` |
| Building a real app, need a kitchen-sink reference | `gallery_demo` |
| Building a form / settings page | `inputs_demo` |
| Understanding the three layers / writing a custom renderer | `layers_demo` |
| Adding a theme switcher / white-labelling | `theme_showcase` |
| Picking the right `ActionVariantKind` | `variant_showcase` |

---

## Learn more

- [Quick Start](Guide-Quick-Start)
- [Recommended Practices](Guide-Recommended-Practices)
- [Components](Components)
- [Widgets](Widgets)
