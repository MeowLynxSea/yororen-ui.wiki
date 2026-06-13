# Design — Three-layer architecture

The canonical mental model for `yororen-ui` v0.3+. Every other design
doc, every component page, every recipe, and every agent skill assumes
this picture, so read it first.

## TL;DR

```
theme JSON  ─▶  renderer (XxxRenderer)  ─▶  headless (XxxProps)  ─▶  gpui-ce
```

| Layer | Crate | Role |
|---|---|---|
| **headless** | `yororen-ui-core` | data + state machine + a11y + i18n. **No visual decisions.** |
| **renderer** | `yororen-ui-default-renderer` *or* `yororen-ui-brutalism-renderer` | turns props into a styled `Div`. One trait impl per headless component. |
| **theme** | a JSON file | palette + design tokens the renderer reads by path. |

The headless layer is the source of truth. The renderer is swappable.
The theme is data.

## ASCII diagram

```
            ┌────────────────────────────────────────────────────────┐
            │  theme JSON  (system-light.json, brutalism-light.json, │
            │                your-app/my-light.json, …)              │
            │                                                        │
            │   • serde_json::Value  (no Rust schema)                │
            │   • palette: surface / content / border / action /     │
            │     status                                             │
            │   • tokens: sizes / radii / spacing / typography /     │
            │     motion / control (per-component geometry)          │
            │   • loaded via Theme::from_json(include_str!(...))     │
            └────────────────────────────────────────────────────────┘
                                       │
                                       │  cx.theme().get_color / get_typed
                                       ▼
            ┌────────────────────────────────────────────────────────┐
            │  renderer crate                                         │
            │   • `yororen-ui-default-renderer`  (TokenXxxRenderer)  │
            │   • `yororen-ui-brutalism-renderer` (BrutalXxxRenderer) │
            │                                                        │
            │   One `XxxRenderer` trait per headless component.      │
            │   Each trait = one compose(&self, &props, cx) method    │
            │   that returns a styled `Stateful<Div>` (or AnyElement).│
            │   Reads theme only — no I/O, no mutable globals.        │
            │   `install(...)` registers all impls via                │
            │   `RendererRegistry`.                                  │
            └────────────────────────────────────────────────────────┘
                                       │
                                       │  cx.renderer_arc::<Marker, dyn Trait>()
                                       ▼
            ┌────────────────────────────────────────────────────────┐
            │  headless  (yororen-ui-core/src/headless)               │
            │   • 54 factory functions:                               │
            │       button(id, cx) -> ButtonProps                    │
            │       text_input(id, cx) -> TextInputProps              │
            │       virtual_list(id, &controller, cx) -> …            │
            │       …                                                 │
            │   • Each props: builder methods + .apply(div) +        │
            │     .render(cx)                                        │
            │   • .apply(div) is purely a11y (id + focus + click)     │
            │   • .render(cx) looks up the registered renderer and   │
            │     composes the visual                                │
            │   • Stateful composites own Entity<XxxState>           │
            │   • Sibling modules: animation, a11y, i18n,             │
            │     notification, rtl                                  │
            └────────────────────────────────────────────────────────┘
                                       │
                                       ▼
                                  gpui-ce 0.3
```

## What goes where, concretely

| Concern | Where it lives | Why |
|---|---|---|
| Click handler, focus wiring, keymap binding | `headless::XxxProps` | Same a11y contract for every renderer. |
| Caret, selection, IME, scroll, blink | `headless::text_input_core::TextInputCore` | Shared by `text_input`, `search_input`, `password_input`, `number_input`, `file_path_input`, `keybinding_input`, `text_area`, `combo_box`. |
| Open / close animation lifecycle | `headless::XxxState::animation: AnimatedVisibility` | Each composite owns its own visibility. |
| bg / fg / border / padding / radius / hover / active | `renderer` | Themable; the renderer is the only thing that reads `cx.theme()`. |
| Palette + per-component geometry | `theme JSON` | Per-deployment, per-locale, per-brand. |
| Notification queue, sticky flag, auto-dismiss | `notification::NotificationCenter` | App-level state, not visual. |
| RTL flip logic | `rtl` module + `i18n::TextDirection` | Locale-driven layout adjustment. |
| `cx.t("key.path")` lookups | `i18n::Translate` trait (impl'd for `App`) | Framework + app strings share one resolver. |
| Scroll-lock counter (nested modals) | `a11y::ScrollLockGuard` | Process-global, RAII. |
| Click-outside, focus trap, keyboard nav | `a11y::*` | Compositional — opt in per element. |

## The 54 markers and 54 trait slots

`crates/yororen-ui-core/src/renderer/markers.rs` defines a zero-sized
marker type per headless component. Each marker is the key into a
global `RendererRegistry`. The render-time path on every `XxxProps`
looks the marker up, fetches the registered trait impl, and calls its
`compose` method.

The markers currently in the registry:

```
Button, ButtonGroup, IconButton, ToggleButton,
Label, Heading, Divider, FocusRing, Badge, Tag,
ProgressBar, Skeleton, Slider, Tooltip, Avatar,
Switch, Checkbox, Radio,
TextInput, TextArea, PasswordInput, NumberInput,
FilePathInput, SearchInput, Select, ComboBox,
Modal, Popover, DropdownMenu, Disclosure,
Toast, Notification, Panel, Card, Form,
ListItem, TreeItem, KeybindingInput, SplitButton,
EmptyState, Image, KeybindingDisplay, ShortcutHint,
Icon, Text, Spacer, Overlay, Menu,
FormField, RadioGroup, Table, Tree,
VirtualList, UniformVirtualList
```

That's **54 markers**, each paired with a corresponding `XxxRenderer`
trait in `yororen-ui-core/src/renderer/<name>.rs` — so 54 trait
slots. The default and brutalism renderers each implement all 54.

> Note on "38": the `yororen-ui-default-renderer` and
> `yororen-ui-brutalism-renderer` crate-level docs and the brutalism
> `register_brutal_renderers` comment both self-describe as "38" —
> that number is a stale comment from the v0.2 design phase. The
> actual source-of-truth count is 54 (see
> `crates/yororen-ui-core/src/renderer/markers.rs`).

## The three render pathways

Every headless factory exposes **both** `.apply(div)` and `.render(cx)`
— they do very different things. A third pathway lets you hand-roll a
custom element.

| API | Returns | What it does |
|---|---|---|
| `props.apply(div)` | `Stateful<Div>` | Sets `id`, `track_focus`, `on_click`, and other a11y wiring. **No visual feedback.** |
| `props.render(cx)` | `Stateful<Div>` (or `AnyElement` for inputs / lists) | Looks up the registered `XxxRenderer`, calls `compose`, then layers the same a11y callbacks on top. |
| Bespoke `gpui::Element` | anything you build | You write the painter yourself. You still call `props.apply(...)` to keep the focus + click wiring. |

### When to use which

- **Default look, fastest path:** `.render(cx)`. The renderer paints
  bg / border / padding / radius / hover / active from the theme.
- **Caller controls every visual:** `.apply(div())...child("Save")`.
  You write the `div()`; the headless layer only contributes the focus
  handle and the click handler.
- **Bespoke animation or brand identity:** hand-roll a `gpui::Element`
  (the `MaterialRippleElement` in `crates/yororen-ui-demos/layers_demo/`
  is the canonical example). You still call `props.apply(...)` for the
  a11y side.

The `layers_demo` puts all three pathways in one window — read it
side by side to internalize the difference.

## When to swap the renderer

`renderer::install(cx, cx.window_appearance())` is the default — a
modern rounded look with `system-light.json` / `system-dark.json`
chosen by OS appearance. Three legitimate reasons to change it:

| If you want… | Use |
|---|---|
| A custom theme, but the default look | `yororen_ui_default_renderer::install_with(cx, my_theme)` |
| A completely different visual (sharp corners, hard shadows) | `yororen_ui_brutalism_renderer::install(cx)` *(feature-gated)* |
| A custom renderer for one component | `cx.register_renderer_arc::<markers::Button, dyn ButtonRenderer>(Arc::new(MyButtonRenderer))` |

The brutalism renderer is a parallel implementation of every
`XxxRenderer` trait; swapping `default_renderer::install` for
`brutalism_renderer::install` flips the entire app's look while
leaving every headless call untouched.

For per-component overrides (one Material ripple button inside an
otherwise-default app), register the renderer once at boot — the
registry is global, not per-render. Replace one slot, get that look
in every place that headless factory is called.

## Why the split matters

The most important consequence is **renderers are swappable**. The
same

```rust
use yororen_ui::headless::button::button;

button("save", cx).on_click(|_, _, cx| { … }).render(cx)
```

produces:

- a modern rounded-corner button with the **default** renderer and
  `system-light.json`
- a sharp-cornered, thick-bordered, hard-shadowed button with the
  **brutalism** renderer and `brutalism-light.json`
- a hand-rolled Material ripple button if the caller writes a custom
  `ButtonRenderer`

Same headless. Same state. Same a11y. Different visual.

A second consequence is **themes are data**, not code. Author a JSON
file, parse it via `Theme::from_json(include_str!("themes/catppuccin.json"))?`,
hand it to `default_renderer::install_with(cx, theme)`. The renderer
reads whatever paths the JSON happens to contain; missing paths fall
back to renderer defaults (see `Theme::get_color` returning `None`
for unknown keys).

A third consequence is **the headless core has zero visual
dependencies**. `yororen-ui-core` is a self-contained crate with no
dependency on either renderer crate. A test harness can spin up
headless components in isolation — no theme install required,
because the headless layer never reads `cx.theme()`.

## Live theme switching

To swap themes at runtime (e.g. a "Next theme" toolbar button), call
`yororen_ui::theme::install(cx, new_theme)` inside a `Render` impl
— every frame. This is the only safe way to swap themes at runtime;
the gallery demo does exactly this.

## Related pages

- [Design logic](Design-Logic) — Components vs Widgets, headless vs
  renderer.
- [Layout rules](Design-Layout-Rules) — what headless factories *don't*
  decide.
- [Keyed state](Design-Keyed-State) — why `.id(...)` / `.key(...)`
  survive across re-renders.
- [Virtualization](Design-Virtualization) — the special case where
  the headless layer is *closure-driven* and the renderer hands the
  closure to `gpui::list`.
- [Accessibility](Design-Accessibility) — the `a11y/*` modules.
- [Internationalization](Design-Internationalization) — the `i18n/*`
  modules and RTL helpers.
- [Theming](Guide-Theming) — authoring custom themes.
- [Composing UI](Guide-Composing-UI) — the headless builder patterns
  in practice.
