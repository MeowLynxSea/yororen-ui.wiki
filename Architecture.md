# Architecture

Yororen UI is built around one rule: **behavior lives in the headless layer, appearance lives in a renderer, and values live in a theme.**

```text
                    ┌──────────────────────────────┐
                    │  your application (gpui)     │
                    └──────────────┬───────────────┘
                                   │ .render(cx)
                    ┌──────────────▼───────────────┐
                    │  headless props (core)       │  id, state, focus, callbacks
                    └──────────────┬───────────────┘
                                   │ registry lookup by marker
                    ┌──────────────▼───────────────┐
                    │ renderer trait implementation│  layout, colors, motion
                    └──────────────┬───────────────┘
                                   │ token paths
                    ┌──────────────▼───────────────┐
                    │  theme JSON                  │  surface / content / action / tokens
                    └──────────────────────────────┘
```

## The four layers

| Layer | Responsibility | Never does |
| --- | --- | --- |
| Headless | Data, state machines, focus handles, keyboard handling, callbacks, accessibility metadata | Choose colors, spacing, fonts, or draw anything |
| Renderer | Turns props into gpui elements, reads theme paths, implements hover/active/focus visuals | Own application state or business logic |
| Theme | Supplies palette and geometry tokens as JSON | Encode behavior |
| Platform | gpui-ce windowing, input, text shaping, GPU painting | Know about components |

The dependency direction is strict: the renderer crate depends on core; core never depends on a renderer. That is what allows the same headless call to produce a default button or a WinUI button.

## Crates in the workspace

| Crate | Package name | Role |
| --- | --- | --- |
| `crates/yororen-ui-core` | `yororen_ui_core` | Headless components, renderer traits and registry, theme access, i18n, RTL, a11y, animation, assets, notifications |
| `crates/yororen-ui-default-renderer` | `yororen_ui_default_renderer` | 58 `TokenXxxRenderer` implementations, `system-light` / `system-dark` themes, `install` |
| `crates/yororen-ui-winui-renderer` | `yororen_ui_winui_renderer` | 58 `WinUIXxxRenderer` implementations, `winui-light` / `winui-dark` themes, `install` |
| `crates/yororen-ui-locale-en` | `yororen_ui_locale_en` | English component catalog |
| `crates/yororen-ui-locale-zh-CN` | `yororen_ui_locale_zh_cn` | Simplified Chinese component catalog |
| `crates/yororen-ui-locale-ar` | `yororen_ui_locale_ar` | Arabic component catalog (RTL) |
| `crates/yororen-ui-xml` | `yororen_ui_xml` | XML parser, schema, code generator, runtime component registry |
| `crates/yororen-ui-xml-macro` | `yororen_ui_xml_macro` | The `xml_file!`, `xml!`, and `bind!` procedural macros |
| `crates/yororen-ui` | `yororen_ui` | Facade: re-exports core, default renderer, locales, optional WinUI and XML |

### The facade

`yororen_ui` is the crate applications depend on. It re-exports:

- `headless`, `theme`, `i18n`, `rtl`, `a11y`, `animation`, `assets`, `notification` from core.
- `renderer` as an alias of `yororen_ui_default_renderer`.
- `ActionVariantKind`, `RendererRegistry`, marker types, and the variant registry types.
- `locale_en`, `locale_zh_cn`, `locale_ar`, plus the `locale` helper module.
- `winui_renderer` when the `winui` feature is enabled.
- `xml`, `xml!`, `xml_file!`, `bind!`, `register_xml_component!` when the `xml` feature is enabled.

Most applications never add the lower-level crates directly. Add `yororen_ui_default_renderer` or `yororen_ui_winui_renderer` explicitly only when you write a renderer crate that needs their concrete types.

Of the XML macros, only `xml_file!` parses markup in 0.4.0. `xml!` is exported
but its token stream reaches the parser with spaces after every `<`, so the
inline form fails to compile; `bind!` is a standalone handler helper. A crate
that registers custom XML tags also needs `yororen_ui_xml` as a direct
dependency, because the generated code names `::yororen_ui_xml`.

## How a component renders

Every component follows the same path. Using a button:

```rust
use yororen_ui::headless::button::button;

button("save", cx)                 // 1. headless factory
    .caption("Save")               // 2. builder mutates props
    .variant(ActionVariantKind::Primary)
    .on_click(|_, _, _| { /* … */ })
    .render(cx)                    // 3. registry lookup + renderer compose
```

Internally, step 3 is:

1. `ButtonProps::render` asks the registry for the renderer registered under the `markers::Button` key and the `dyn ButtonRenderer` trait.
2. The registered renderer (`TokenButtonRenderer` or `WinUIButtonRenderer`) receives the full props plus the focus handle.
3. The renderer reads theme paths such as `action.primary.bg`, `tokens.control.button.min_height`, and `border.focus`.
4. It returns a `Stateful<Div>` with id, focus tracking, hover/active handlers, and visuals already attached.
5. The headless layer layers the click callback on top.

The registry is a process-global `HashMap<TypeId, Arc<dyn Any>>`, keyed by marker type. Registration is **last-wins**, which is what makes runtime renderer switching a single `install` call:

```rust
use std::sync::Arc;
use yororen_ui::renderer::{RendererContext, markers, button::ButtonRenderer};

cx.register_renderer_arc::<markers::Button, dyn ButtonRenderer>(Arc::new(MyButtonRenderer));
```

`renderer::install` is simply a loop that performs 58 of those registrations plus one theme installation.

## The 58 slots

`yororen_ui_core::renderer::markers` defines 58 zero-sized marker types — one per renderer slot:

```text
Button, ButtonGroup, IconButton, ToggleButton, Label, Heading, Divider,
FocusRing, Badge, Tag, ProgressBar, Skeleton, Slider, Tooltip, Avatar,
Switch, Checkbox, Radio, TextInput, TextArea, PasswordInput, NumberInput,
FilePathInput, SearchInput, Select, ComboBox, Modal, Popover, DropdownMenu,
Disclosure, Toast, Notification, Panel, Card, Form, GridView, ListItem,
Listbox, TreeItem, KeybindingInput, SplitButton, EmptyState, Image,
KeybindingDisplay, ShortcutHint, Icon, Text, Spacer, Overlay, Menu,
FormField, RadioGroup, Table, Tree, VirtualList, UniformVirtualList,
ScrollView, PipsPager
```

Both bundled renderers implement **all 58**. A custom renderer must do the same to be a full replacement, but you rarely replace everything: registering one component over the default renderer is a supported and common pattern. See [Renderers and custom renderers](Renderers).

Layout primitives (`column`, `row`, `center`, `stack`, `wrap`, `expanded`, `layout::spacer`) are the exception: they expand directly to gpui builder calls and have no marker or renderer. They still read spacing tokens from the theme.

## State lives in gpui entities

There are three kinds of state, and they have different owners:

| State | Owner | Example |
| --- | --- | --- |
| Application state | Your `Entity<MyApp>` or a global | Form values, selected record, current route |
| Component state | An `Entity<XxxState>` you create once | `SelectState`, `ModalState`, `VirtualListController` |
| Framework globals | Installed at startup | `Theme`, `I18n`, `RendererRegistry`, `NotificationCenter` |

Headless props are **values**, rebuilt every frame. They describe the current frame; they do not store state. Composite components put their persistent state in an entity you own:

```rust
use yororen_ui::headless::select::SelectState;

let select = SelectState::new(cx);          // Entity<SelectState>, created once
select.update(cx, |state, _cx| {
    state.set_options(options);
    state.set_on_change(|value, _window, _cx| { /* … */ });
});
```

At render time you pass a clone of the entity into the factory. The entity survives re-renders; the props do not.

## Events

All callbacks are `Send + Sync` closures stored in the props value for the duration of the frame. The common shapes are:

| Callback | Signature |
| --- | --- |
| `on_click` | `Fn(&ClickEvent, &mut Window, &mut App)` |
| `on_toggle` | `Fn(bool, Option<&ClickEvent>, &mut Window, &mut App)` |
| `on_change` (text) | `Fn(&str, &mut Window, &mut App)` |
| `on_change` (number) | `Fn(f64, &mut Window, &mut App)` |
| `on_change` (slider) | `Fn(f32, &mut Window, &mut App)` |
| `on_select` (menu/table) | `Fn(SharedString, &mut Window, &mut App)` / `Fn(usize, …)` |

Because the closure must be `'static`, capture entity handles, not `cx`:

```rust
let entity = cx.entity();
button("save", cx).on_click(move |_, _, cx| {
    entity.update(cx, |state, cx| {
        state.saved = true;
        cx.notify();
    });
});
```

## Theme and i18n are globals

- `GlobalTheme` holds an `Arc<Theme>`. `cx.theme()` is provided by the `ActiveTheme` trait on both `App` and `Context<T>`.
- `I18n` holds the active locale, fallback locale, and translation maps. `cx.t(...)` comes from the `Translate` trait on `App`, reachable through `Context`'s deref.

Neither is passed through props. Renderers and application code read them directly, which keeps component signatures small and makes hot-swapping a single global assignment.

## The XML pipeline

When the `xml` feature is enabled, the XML layer sits **in front of** the headless layer and disappears at compile time:

```text
screen.xml ──▶ parser (roxmltree) ──▶ schema lookup ──▶ codegen ──▶ headless builder calls
```

- `yororen-ui-xml` owns the AST, parser, schema, code generator, and the runtime
  registry for custom tags.
- `yororen-ui-xml-macro` exposes the procedural macros.
- The facade re-exports them.

Built-in tags are checked against the schema at compile time. A tag the schema
does not know falls back to the runtime registry, so custom tags are looked up by
name on every frame instead.

There is no interpreter and no runtime cost beyond the element tree the generated code builds. See [XML DSL](XML).

## Design consequences

A few properties follow directly from this architecture:

1. **A missing theme path is not an error.** Renderers fall back to their own defaults, so partial themes are valid.
2. **One renderer per slot.** Registering a second button renderer replaces the first; there is no layering. Compose explicitly if you need hybrid behavior.
3. **The headless layer is renderer-agnostic.** It cannot depend on a specific renderer crate, which is why the traits live in core and the implementations live outside.
4. **Accessibility is not a renderer concern.** Focus handles, activation semantics, and keyboard behavior are attached before the renderer runs, so every renderer inherits them.
5. **Renderers can be swapped live.** Because both theme and registry are globals with last-wins semantics, changing look at runtime requires no rebuild of the view tree.

Continue with [Development model](Development-Model) to see how these pieces are used in day-to-day code.
