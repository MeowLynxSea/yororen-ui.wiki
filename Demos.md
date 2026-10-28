# Demos

Nine runnable crates under `crates/yororen-ui-demos/`. Each one is a real
application — they all use the same startup sequence, the same install calls, and
the same state patterns documented elsewhere in this wiki, so they double as
integration references.

```bash
cargo run -p counter-demo
```

## The set

| Demo | Package | Shows |
| --- | --- | --- |
| Counter | `counter-demo` | Minimal app: state, click, repaint |
| Gallery | `gallery-demo` | Every component, live renderer + locale switching |
| Gallery (XML) | `gallery-xml-demo` | The same gallery, layout in `.xml` files |
| Inputs | `inputs-demo` | All seven text-entry components |
| Layers | `layers-demo` | Headless vs renderer vs custom visuals |
| Showcase (XML) | `showcase-xml-demo` | Full XML feature surface |
| Theme showcase | `theme-showcase-demo` | Live theme JSON swapping |
| Variant showcase | `variant-showcase-demo` | `action.*` variant palettes |
| WinUI showcase | `winui-showcase` | A complete Fluent-styled app frame |

## Counter

```bash
cargo run -p counter-demo
```

The smallest complete application: one entity, three buttons, one label. Read it
first — it is the reference for [Getting-Started](Getting-Started).

| File | Contents |
| --- | --- |
| `src/main.rs` | Startup: platform app, assets, deferred window creation |
| `src/state.rs` | `CounterState` entity |
| `src/counter_app.rs` | View: layout primitives and click handlers |

It also demonstrates painting the window background yourself (`surface.base` via
`cx.theme()`), which every app needs because gpui does not paint a background for
you.

## Gallery

```bash
cargo run -p gallery-demo
```

The component catalogue. Sections cover actions, display, surfaces, inputs,
controls, overlays, lists, and a footer of live counters. The toolbar switches:

- **Renderer**: default ↔ WinUI, re-installing on every render
- **Appearance**: light ↔ dark
- **Locale**: `en` ↔ `zh-CN` ↔ `ar`
- **Toasts**: transient and sticky notifications

| File | Contents |
| --- | --- |
| `src/main.rs` | Boot order: keymap, notification center, locale, renderer |
| `src/gallery_app.rs` | Root layout, toolbar, section dispatch |
| `src/sections/*.rs` | One file per component category |
| `src/theme_switcher.rs` | `install_renderer(cx, kind, dark)` |
| `src/i18n.rs` | Per-locale catalog merge |
| `src/notifications_host.rs` | A hand-written toast host with `deferred(...).priority(3)` |
| `translations/*.json` | Application-level strings (`demo.*`) |

The notification host is worth reading on its own: it is the reference
implementation of [Components-Feedback](Components-Feedback).

## Gallery (XML)

```bash
cargo run -p gallery-xml-demo
```

A port of the gallery where the layout lives in `src/ui/*.xml`. The Rust side is
reduced to state, a controller, and the render function — a direct comparison
against `gallery-demo` for the same screen built two ways.

| File | Contents |
| --- | --- |
| `src/ui/sections.xml` | Root: includes shared templates, builds a `<VirtualList>` |
| `src/ui/shared/section.xml` | `<Template name="Section">` with `<Slot />` |
| `src/ui/sections/*.xml` | One file per category |
| `src/view.rs` | Binds identifiers into scope, then `xml_file!` |
| `src/controller.rs` | All handlers |

Useful for seeing how far markup can go without inline logic: every `on_click`
here points at a controller method.

## Inputs

```bash
cargo run -p inputs-demo
```

One panel per text-entry component: text, password, number, search, file path,
keybinding, and text area. The file-path panel shows the browse callback
signature, and the keybinding panel shows the capture state machine
(`Idle` / `Capturing`).

| File | Contents |
| --- | --- |
| `src/main.rs` | Includes the required `text_input::init(cx)` keymap install |
| `src/inputs_app.rs` | Panels and shared state |

## Layers

```bash
cargo run -p layers-demo
```

Four panels that render the same button different ways:

1. **Headless only** — `headless::button` plus a raw `div()`, no renderer.
2. **Headless + renderer** — the same factory with `.render(cx)`.
3. **Headless + custom visuals** — `.apply(div)` with caller-drawn styling.
4. **Custom renderer** — a registered `ButtonRenderer` implementation.

Read it when the `render` / `apply` / custom-renderer distinction is still blurry;
it is the executable version of [Development-Model](Development-Model).

| File | Contents |
| --- | --- |
| `src/layers_app.rs` | The four panels |
| `src/material_button.rs` | A custom `ButtonRenderer` |

## Showcase (XML)

```bash
cargo run -p showcase-xml-demo
```

The XML feature surface in one window: layout components and leaves,
interpolation, brace expressions, `@bind`, `<If>/<ElseIf>/<Else>`, `<For>` with
per-row binding, `<Match>/<Case>`, `<State>`, and a runtime-registered
`<CustomWidget>`.

| File | Contents |
| --- | --- |
| `src/ui/showcase.xml` | The whole interface |
| `src/view.rs` | State projection + `xml_file!` |
| `src/controller.rs` | One method per handler |
| `src/state.rs` | Entities, one per bound field |
| `src/main.rs` | `register_xml_component!` and boot |

The header comment in `showcase.xml` is a feature index; read it first.

## Theme showcase

```bash
cargo run -p theme-showcase-demo
```

Cycles through four themes on every click: two bundled JSON files and two inline
palettes defined in Rust. The renderer never changes — only the JSON does.

| File | Contents |
| --- | --- |
| `src/main.rs` | Inline theme builders |
| `themes/*.json` | Local copies of the bundled palettes |
| `src/theme_app.rs` | Swapping and repainting |

This is the fastest way to see that a theme is data, not code. Pair it with
[Theming](Theming).

## Variant showcase

```bash
cargo run -p variant-showcase-demo
```

Three buttons side by side, each pulling a different `action.<variant>.*` slot.
It calls the renderer through the registry directly to show the palette lookup:

```rust
let r = cx.renderer_arc::<markers::Button, dyn ButtonRenderer>();
```

Read it when you need to reach a renderer's token helpers from your own code.

| File | Contents |
| --- | --- |
| `src/variant_app.rs` | Renderer lookup and the three buttons |

## WinUI showcase

```bash
cargo run -p winui-showcase
```

A Fluent-styled app frame: navigation sidebar, content area, and functional
Controls / Inputs / Toggles / Lists pages. Every panel is drawn from the
`winui.*` keys, and all controls are wired to real state.

The demo depends on `yororen_ui_winui_renderer` directly rather than through the
facade's `winui` feature, so the plain command is enough. An application that
wants `yororen_ui::winui_renderer` instead needs `features = ["winui"]`.

| File | Contents |
| --- | --- |
| `src/app.rs` | Frame, sidebar, page switching |
| `src/pages.rs` | Page content |
| `src/keyboard_repro.rs` | Keyboard handling experiments |

Read it for a complete second visual language and for the sidebar selected-state
pattern.

## Choosing a demo

| If you want to… | Run |
| --- | --- |
| See the smallest working app | `counter-demo` |
| Find a component's usage | `gallery-demo` |
| Learn the XML macro | `showcase-xml-demo` |
| Port an app to XML | `gallery-xml-demo` |
| Understand the layer split | `layers-demo` |
| Change the palette | `theme-showcase-demo` |
| Change one variant | `variant-showcase-demo` |
| See a different design language | `winui-showcase` |
| Debug text entry | `inputs-demo` |

## The shared startup shape

All nine demos use the same sequence, documented in
[Getting-Started](Getting-Started):

```rust
fn main() {
    let app = gpui_ce_platform::application().with_assets(UiAsset);

    app.run(|cx: &mut App| {
        // gpui-ce 0.3.0 holds the macOS platform lock in the launch callback.
        cx.spawn(async |cx| cx.update(open_demo)).detach();
    });
}

fn open_demo(cx: &mut App) {
    yororen_ui::renderer::install(cx, cx.window_appearance());
    yororen_ui::headless::text_input::init(cx);
    yororen_ui::locale::install_locale(cx, "en");

    let options = WindowOptions { /* … */ };
    cx.open_window(options, |_, cx| cx.new(|cx| MyApp::new(cx)))
        .expect("failed to open the main window");
    cx.activate(true);
}
```

The comment inside `run` appears in every demo's source. It marks the
macOS-specific workaround: window creation is deferred until the platform lock is
released.

## Related

- [Getting-Started](Getting-Started) — the same startup code, explained line by line
- [Components](Components) — the components each demo exercises
- [XML](XML) — the macro behind the two XML demos
- [Renderers](Renderers) — the switching mechanism in `gallery-demo`
