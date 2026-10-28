# Installation and quick start

This page takes you from an empty Cargo project to a running Yororen UI window, then explains each startup step so you can rearrange it with confidence.

## Requirements

| Requirement | Notes |
| --- | --- |
| Rust 1.95+ | Edition 2024 is used across the workspace |
| `gpui-ce 0.3.0` | Imported as `gpui`; the October 2026 release line |
| `gpui_ce_platform 0.3.0` | Provides `application()`, the native entry point |
| Platform toolchain | macOS: Xcode command line tools. Linux: the usual Wayland/X11 and fontconfig packages. Windows: MSVC build tools |

The repository pins the toolchain in `rust-toolchain.toml`:

```toml
[toolchain]
channel = "1.95.0"
profile = "minimal"
components = ["clippy", "rustfmt"]
```

## Add the dependencies

```toml
[package]
name = "my-app"
version = "0.1.0"
edition = "2024"
rust-version = "1.95"

[dependencies]
gpui = { package = "gpui-ce", version = "0.3.0" }
gpui-ce-platform = { package = "gpui_ce_platform", version = "0.3.0", features = ["font-kit", "wayland", "x11"] }
yororen_ui = "0.4"
```

`yororen_ui` is the facade crate. It re-exports the headless core, the default renderer, and the three bundled locale catalogs, so a typical application needs only this one Yororen dependency.

### Features

| Feature | Default | What it enables |
| --- | --- | --- |
| `xml` | Yes | `xml!`, `xml_file!`, `register_xml_component!`, and the XML runtime |
| `winui` | No | `yororen_ui::winui_renderer` — the WinUI-style renderer |

Disable the default XML layer, or opt into both optional layers:

```toml
# Headless + default renderer only
yororen_ui = { version = "0.4", default-features = false }

# XML + WinUI
yororen_ui = { version = "0.4", features = ["xml", "winui"] }
```

When the `xml` feature is off, the macros still exist but expand to a `compile_error!` that names the missing feature.

## A complete minimal application

Create `src/main.rs`:

```rust
use gpui::{
    App, AppContext, Bounds, Context, IntoElement, ParentElement, Render, Styled, Window,
    WindowBounds, WindowOptions, px, size,
};

use yororen_ui::ActiveTheme;
use yororen_ui::assets::UiAsset;
use yororen_ui::headless::button::button;
use yororen_ui::headless::label::label;
use yororen_ui::headless::layout::{Inset, Spacing, center, column, row};
use yororen_ui::locale_en;
use yororen_ui::renderer;

struct CounterApp {
    count: i32,
}

impl Render for CounterApp {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let entity = cx.entity();
        let dec = entity.clone();
        let reset = entity.clone();
        let inc = entity.clone();

        center("root", cx)
            .w_full()
            .h_full()
            .child(
                column("card", cx)
                    .gap(Spacing::Lg)
                    .p(Inset::Lg)
                    .items_center()
                    .child(label("title", "Counter", cx).strong(true).render(cx))
                    .child(label("count", self.count.to_string(), cx).render(cx))
                    .child(
                        row("actions", cx)
                            .gap(Spacing::Sm)
                            .child(
                                button("dec", cx)
                                    .caption("−")
                                    .on_click(move |_, _, cx| {
                                        dec.update(cx, |state, cx| {
                                            state.count -= 1;
                                            cx.notify();
                                        });
                                    })
                                    .render(cx),
                            )
                            .child(
                                button("reset", cx)
                                    .caption("Reset")
                                    .on_click(move |_, _, cx| {
                                        reset.update(cx, |state, cx| {
                                            state.count = 0;
                                            cx.notify();
                                        });
                                    })
                                    .render(cx),
                            )
                            .child(
                                button("inc", cx)
                                    .caption("+")
                                    .variant(yororen_ui::ActionVariantKind::Primary)
                                    .on_click(move |_, _, cx| {
                                        inc.update(cx, |state, cx| {
                                            state.count += 1;
                                            cx.notify();
                                        });
                                    })
                                    .render(cx),
                            )
                            .render(cx),
                    )
                    .render(cx),
            )
            .render(cx)
            .bg(
                cx.theme()
                    .get_color("surface.base")
                    .unwrap_or_else(|| gpui::hsla(0.0, 0.0, 0.98, 1.0)),
            )
    }
}

fn main() {
    let app = gpui_ce_platform::application().with_assets(UiAsset);

    app.run(|cx: &mut App| {
        // On macOS, gpui-ce 0.3.0 keeps the platform lock held inside the
        // native launch callback. Defer window creation to the foreground task.
        cx.spawn(async |cx| cx.update(open_window)).detach();
    });
}

fn open_window(cx: &mut App) {
    // 1. Install the default renderer + a light or dark system theme.
    renderer::install(cx, cx.window_appearance());

    // 2. Bind the text-input keymap (idempotent).
    yororen_ui::headless::text_input::init(cx);

    // 3. Install the English catalog.
    locale_en::install(cx);

    // 4. Open the window and put the application in front.
    let options = WindowOptions {
        window_bounds: Some(WindowBounds::Windowed(Bounds::centered(
            None,
            size(px(560.), px(360.)),
            cx,
        ))),
        ..Default::default()
    };

    cx.open_window(options, |_, cx| cx.new(|_cx| CounterApp { count: 0 }))
        .expect("failed to open the main window");

    cx.activate(true);
}
```

Run it:

```bash
cargo run
```

You should get a window with a title, a number, and three buttons. Clicking a button mutates the `CounterApp` entity and calls `cx.notify()`, which schedules the next frame.

## Why the startup code is shaped this way

### 1. `gpui_ce_platform::application()`

`application()` creates the GPUI application with the platform backend already selected. `with_assets(UiAsset)` registers the embedded icon set so `IconSource::Builtin("check")` resolves without any filesystem setup.

### 2. The deferred window creation

The demos use exactly this sequence:

```rust
app.run(|cx: &mut gpui::App| {
    cx.spawn(async |cx| cx.update(open_demo)).detach();
});
```

On **macOS**, `gpui-ce 0.3.0` runs the `run` closure inside the native launch callback while holding a platform lock. `open_window` needs that same lock, so creating the window synchronously re-enters the lock and the process hangs before the first frame. `App::spawn` schedules the work on the foreground executor; it runs as soon as the launch callback returns and the lock is released.

Keep this shape even on platforms where it is not strictly required: it is safe everywhere and avoids platform-specific branching. The important rule is that **all window setup happens inside `open_window`**, not directly in the `run` callback.

### 3. Renderer and theme installation

`renderer::install(cx, appearance)` does three things:

1. Chooses `system-light.json` or `system-dark.json` from `WindowAppearance`.
2. Installs that JSON as the global `Theme`.
3. Registers all 58 default `TokenXxxRenderer` implementations in the global `RendererRegistry`.

Both the renderer registry and the theme are replaceable at any time; calling `install*` again is the supported way to switch looks at runtime. See [Theming](Theming) and [Renderers](Renderers).

### 4. Text-input keymap

`yororen_ui::headless::text_input::init(cx)` binds Backspace, Delete, arrows, selection, clipboard, Home/End, and the character palette against gpui's `UITextInput` key context. It is idempotent. Call it once at startup if the application uses any text entry — including `text_input`, `password_input`, `number_input`, `search_input`, `file_path_input`, `text_area`, `keybinding_input`, and `combo_box`.

### 5. Locale installation

`locale_en::install(cx)` creates the global `I18n`, sets the active locale, and loads the framework's component strings. Application strings are layered on top with `yororen_ui::locale::install_with_translations`; see [Internationalization and RTL](Internationalization).

### 6. Window creation and activation

`cx.open_window` takes a `WindowOptions` and a closure that builds the root view. The root can be any `Entity<T>` where `T: Render`. `cx.activate(true)` brings the application to the foreground — without it the window may open behind other applications on macOS.

## What just happened

| Step | Global state installed | Consumed by |
| --- | --- | --- |
| `renderer::install` | `RendererRegistry`, `GlobalTheme` | Every `.render(cx)` call |
| `text_input::init` | Key bindings on the `UITextInput` context | Text-entry components |
| `locale_en::install` | `I18n` | `cx.t(...)`, component defaults |
| `open_window` | A window and its root entity | Your `Render` implementation |

## Next steps

- [Architecture](Architecture) — understand what those globals actually are.
- [Development model](Development-Model) — learn the props / state / event conventions.
- [Components overview](Components) — start composing screens.
- [Theming](Theming) — replace the system palette with your brand.
