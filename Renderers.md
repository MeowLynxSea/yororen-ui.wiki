# Renderers

A renderer turns headless props into a painted gpui element. There is one
renderer trait per component, one implementation per visual language, and one
global registry that decides which implementation a component call uses.

This page covers installing the bundled renderers, switching them, and writing
your own.

## The pieces

| Piece | Where | Role |
| --- | --- | --- |
| `XxxProps` | `yororen_ui::headless::xxx` | Data: id, state handle, callbacks, flags |
| `XxxRenderer` trait | `yororen_ui::renderer::xxx` | `compose(&self, props, …, cx) -> element` |
| `markers::Xxx` | `yororen_ui::renderer::markers` | Zero-sized type used as the registry key |
| `RendererRegistry` | `yororen_ui::renderer` | Global `HashMap<TypeId, Arc<dyn Any + Send + Sync>>` |
| `TokenXxxRenderer` | `yororen_ui::renderer::renderers` | Default implementation |
| `WinUIXxxRenderer` | `yororen_ui::winui_renderer` | Fluent implementation |

```rust
// What the component call does internally:
let r: &Arc<dyn ButtonRenderer> = cx
    .renderer_arc::<markers::Button, dyn ButtonRenderer>()
    .expect("ButtonRenderer registered");
let el = r.compose(&props, &props.focus_handle, cx);
```

If the lookup fails, that `expect` panics on first paint. A missing `install` is
the single most common integration error; see [Troubleshooting](Troubleshooting).

## The two bundled renderers

| Crate | Facade path | Look |
| --- | --- | --- |
| `yororen_ui_default_renderer` | `yororen_ui::renderer` | Rounded, soft, neutral palette |
| `yororen_ui_winui_renderer` | `yororen_ui::winui_renderer` (feature `winui`) | Fluent: 4px radii, 1px strokes, accent focus |

Both register 58 renderers — one per marker in
`yororen_ui_core::renderer::markers` — so installing either one covers the
entire component set.

| Function | Default renderer | WinUI renderer |
| --- | --- | --- |
| Install theme + renderers by OS appearance | `install(cx, appearance)` | `install(cx, appearance)` |
| Install an explicit theme + renderers | `install_with(cx, theme)` | `install_with(cx, theme)` |
| Renderers only, theme untouched | `register_default_renderers(cx)` | `register_winui_renderers(cx)` |
| Bundled light theme | `themes::system_light()` | `themes::winui_light()` |
| Bundled dark theme | `themes::system_dark()` | `themes::winui_dark()` |
| Pick by appearance | `themes::system_for(a)` | `themes::winui_for(a)` |

```rust
// Default renderer, following the OS light/dark setting.
yororen_ui::renderer::install(cx, cx.window_appearance());
```

```rust
// WinUI renderer. Requires the facade's `winui` feature.
yororen_ui::winui_renderer::install(cx, cx.window_appearance());
```

Enable the feature in `Cargo.toml`:

```toml
yororen_ui = { version = "0.4", features = ["winui"] }
```

The renderer and the theme are independent. Installing WinUI renderers with a
default-renderer theme works, but the WinUI renderers read `winui.*` keys that
the default themes do not define, so those parts fall back to transparent. Pair
each renderer with its own theme.

## The registry

`RendererRegistry` is keyed by `TypeId` of the marker type, not by component
name or string. Registration is **last-wins**:

```rust
use std::sync::Arc;
use yororen_ui::renderer::markers;
use yororen_ui::renderer::button::ButtonRenderer;

// Overrides whatever was registered for `markers::Button` before.
cx.register_renderer_arc::<markers::Button, dyn ButtonRenderer>(Arc::new(MyButton));
```

| Method | Signature | Notes |
| --- | --- | --- |
| `register_renderer_arc::<T, R>` | `(&mut self, Arc<R>)` | Lazily creates the registry global |
| `renderer_arc::<T, R>` | `(&self) -> Option<&Arc<R>>` | `None` if absent or wrong type |
| `has_renderer::<T>` | `(&self) -> bool` | Safe existence check |
| `init_renderer_registry(cx)` | `(&mut App)` | Optional explicit setup at boot |

Two consequences:

1. **Order matters.** Install the renderer crate first, override specific
   components second.
2. **Re-installing is a switch.** Because `insert` overwrites, calling
   `install_with` again with a different theme and renderer set hot-swaps the
   look. The gallery demo does exactly that on every frame, driven by a toolbar
   toggle.

```rust
use gpui::App;

#[derive(Clone, Copy, PartialEq)]
pub enum Look {
    Default,
    Fluent,
}

pub fn apply_look(cx: &mut App, look: Look) {
    let appearance = cx.window_appearance();
    match look {
        Look::Default => yororen_ui::renderer::install(cx, appearance),
        Look::Fluent => yororen_ui::winui_renderer::install(cx, appearance),
    }
}
```

Calling this from a click handler and then `cx.notify()` repaints the window with
the new renderers, since every component resolves its renderer during render.

## Writing a renderer

Four steps: choose the trait, implement `compose`, register it, keep the theme
keys you read documented.

### 1. Choose the trait

Every component marker has a matching trait in
`yororen_ui::renderer::<component>`. The trait has a single method whose
signature is the component's contract:

| Component | Trait | `compose` signature |
| --- | --- | --- |
| Button | `ButtonRenderer` | `(&self, &ButtonProps, &FocusHandle, &App) -> Stateful<Div>` |
| Label | `LabelRenderer` | `(&self, &LabelProps, &App) -> Div` |
| Text input | `TextInputRenderer` | `(&self, &TextInputProps, &mut App, &mut Window) -> AnyElement` |
| Progress | `ProgressBarRenderer` | `(&self, &ProgressBarProps, &App) -> Div` |
| Skeleton | `SkeletonRenderer` | `(&self, &SkeletonProps, &App) -> Div` |

Traits that need a window (text entry, tree rows) take `&mut Window`; the rest
compose from `&App` alone. Return types vary because some components produce a
`Div` and others need element identity (`Stateful<Div>`).

### 2. Implement `compose`

Take only what the props give you plus what the theme provides. Do not reach for
global UI state; a renderer that reads app state cannot be reused.

```rust
use gpui::{App, Div, FocusHandle, Stateful, Styled, div, px};
use yororen_ui::headless::button::ButtonProps;
use yororen_ui::renderer::button::ButtonRenderer;
use yororen_ui::theme::ActiveTheme;

/// Outlined button: uses the variant color as text and stroke,
/// and leaves the fill transparent.
pub struct OutlineButton;

impl ButtonRenderer for OutlineButton {
    fn compose(
        &self,
        props: &ButtonProps,
        focus_handle: &FocusHandle,
        cx: &App,
    ) -> Stateful<Div> {
        let theme = cx.theme();
        let accent = theme
            .get_color(&format!("action.{}.bg", props.variant.as_str()))
            .unwrap_or_default();
        let border = theme.get_color("border.default").unwrap_or_default();
        let hover = theme.get_color("surface.hover").unwrap_or_default();
        let radius = px(theme
            .get_number("tokens.control.button.radius")
            .unwrap_or(6.0) as f32);
        let min_h = px(theme
            .get_number("tokens.control.button.min_height")
            .unwrap_or(34.0) as f32);
        let pad = px(theme
            .get_number("tokens.control.button.horizontal_padding")
            .unwrap_or(16.0) as f32);

        let mut el = div()
            .id(props.id.clone())
            .flex()
            .items_center()
            .justify_center()
            .gap(px(8.))
            .min_h(min_h)
            .px(pad)
            .rounded(radius)
            .text_color(accent)
            .border_1()
            .border_color(border)
            .hover(|this| this.bg(hover))
            .cursor_pointer()
            .track_focus(focus_handle);

        if let Some(caption) = props.caption.clone() {
            el = el.child(caption);
        }
        if props.disabled {
            el = el.opacity(0.5).cursor(gpui::CursorStyle::OperationNotAllowed);
        }

        el
    }
}
```

Notes that apply to every renderer:

- **Element identity comes from `props.id`.** Clone it into `.id(...)`; without
  it, hover and focus state leak between instances.
- **`track_focus` is not optional** for focusable components. The headless layer
  already minted the handle; the renderer must attach it.
- **Read colors with `get_color`, sizes with `get_number`.** Both return
  `Option`, so a partial theme degrades instead of panicking.
- **Do not paint text yourself.** `props.caption` is already a
  `SharedString`; the surrounding `text_color` applies to it.

### 3. Register it

```rust
use std::sync::Arc;

pub fn install_outline_buttons(cx: &mut gpui::App) {
    cx.register_renderer_arc::<yororen_ui::renderer::markers::Button, dyn ButtonRenderer>(
        Arc::new(OutlineButton),
    );
}
```

Call it after the bundled install:

```rust
yororen_ui::renderer::install(cx, cx.window_appearance());
install_outline_buttons(cx);
```

Now every `button(...).render(cx)` in the app uses `OutlineButton`, while icons,
inputs, modals, and everything else keep the default look. Replacing one
component does not require reimplementing the other 57.

### 4. Document the keys you read

Your renderer is part of the theme contract from that moment on. If it reads
`action.<variant>.bg` and `tokens.control.button.radius`, a theme author must
provide both. Anything you read without a fallback becomes a required key.

## Checking coverage

Before shipping a partial renderer set, assert it at boot:

```rust
use yororen_ui::renderer::{markers, RendererContext};

fn assert_rendering_ready(cx: &mut gpui::App) {
    assert!(cx.has_renderer::<markers::Button>(), "Button renderer missing");
    assert!(cx.has_renderer::<markers::TextInput>(), "TextInput renderer missing");
    assert!(cx.has_renderer::<markers::Modal>(), "Modal renderer missing");
}
```

`has_renderer` returns `false` instead of panicking, so this turns a
first-paint crash into a startup message you can read.

## Marker reference

The registry key for each component is `yororen_ui::renderer::markers::<Name>`.
The built-in set is 58 markers:

| Area | Markers |
| --- | --- |
| Text and display | `Label`, `Text`, `Heading`, `Icon`, `Image`, `Avatar`, `Badge`, `Tag` |
| Actions | `Button`, `IconButton`, `ToggleButton`, `ButtonGroup`, `SplitButton`, `FocusRing` |
| Inputs | `TextInput`, `PasswordInput`, `NumberInput`, `SearchInput`, `FilePathInput`, `TextArea`, `KeybindingInput`, `Switch`, `Checkbox`, `Radio`, `RadioGroup`, `Slider`, `Form`, `FormField` |
| Selection | `Select`, `ComboBox`, `Listbox`, `GridView` |
| Menus | `Menu`, `DropdownMenu` |
| Lists | `ListItem`, `Table`, `Tree`, `TreeItem`, `VirtualList`, `UniformVirtualList`, `ScrollView`, `Disclosure`, `PipsPager` |
| Overlays | `Modal`, `Popover`, `Tooltip`, `Overlay` |
| Feedback | `ProgressBar`, `Skeleton`, `EmptyState`, `Notification`, `Toast` |
| Layout | `Panel`, `Card`, `Divider`, `Spacer` |
| Affordances | `KeybindingDisplay`, `ShortcutHint` |

If a marker has no registered renderer and a component of that kind is rendered,
the component's `render` panics with `"<Name>Renderer registered"`. Renderers you
never use never need to exist — only the ones you actually call.

## Related

- [Theming](Theming) — the key tree your renderer reads
- [Architecture](Architecture) — how the registry fits into the four layers
- [Development-Model](Development-Model) — when to use `render`, `apply`, or a custom element
- [Demos](Demos) — the gallery's live renderer switch
