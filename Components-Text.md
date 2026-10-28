# Text and display

These components present information. They do not own application state, and most of them have no callbacks. Their job is to render text, icons, images, and identity marks with the active theme's typography and palette.

```rust
use yororen_ui::headless::avatar::avatar;
use yororen_ui::headless::badge::{BadgeVariant, badge};
use yororen_ui::headless::heading::{HeadingLevel, heading};
use yororen_ui::headless::icon::{IconSource, icon};
use yororen_ui::headless::image::{ImageSource, image};
use yororen_ui::headless::label::label;
use yororen_ui::headless::tag::tag;
use yororen_ui::headless::text::text;
```

## Label

The workhorse for body text, captions, and inline labels.

```rust
label("email-label", "Email address", cx)
    .muted(true)
    .render(cx)
```

| Method | Effect |
| --- | --- |
| `.muted(true)` | `content.tertiary` — secondary information |
| `.strong(true)` | Semibold weight |
| `.mono(true)` | Monospace family (`tokens.typography.family_mono`) |
| `.inherit_color(true)` | Do not set a color; inherit from the parent |
| `.ellipsis(true)` | Single-line truncation |
| `.wrap()` | Allow multi-line text |
| `.max_lines(n)` | Clamp to `n` lines |

Use `inherit_color` when the label sits inside a colored surface (a primary button, a status banner) and should follow the parent's foreground.

## Text

`text` is the minimal text span: content plus an optional size.

```rust
text("version", "0.4.0", cx).size(gpui::px(12.)).render(cx)
```

Prefer `label` when you need muted/strong/ellipsis behavior, and `text` when you only need a size override.

## Heading

`heading` takes a level and renders the matching type scale from `tokens.typography`.

```rust
heading("page-title", HeadingLevel::H1, "Projects", cx).render(cx)
heading("section-title", HeadingLevel::H2, "Recent", cx).render(cx)
```

| Level | Typical use |
| --- | --- |
| `H1` | Page title |
| `H2` | Section title |
| `H3` | Subsection (default) |
| `H4`–`H6` | Dense hierarchies, cards, side panels |

## Icon

`icon` renders an SVG from the embedded set or from your asset source.

```rust
use gpui::px;
use yororen_ui::ActiveTheme;
use yororen_ui::headless::icon::{IconSource, icon};

icon("check-icon", IconSource::Builtin("check".into()), cx)
    .size(px(16.))
    .color(cx.theme().get_color("content.secondary").unwrap_or_default())
    .render(cx)
```

| Source | Meaning |
| --- | --- |
| `IconSource::Builtin("check")` | One of the embedded icons (name without `.svg`) |
| `IconSource::Resource("icons/logo.svg")` | A path resolved through the application's `AssetSource` |

gpui's SVG element does not inherit `text_color` from its parent, so the renderer paints the icon with its own color. The bundled renderers fall back to `content.primary`; set an explicit color when the icon should follow a different tone, as inside a primary button.

### Bundled icons

```text
arrow-down   arrow-left   arrow-right   arrow-up
check        close        file          folder
info         maximize-off maximize-on   minimize
pencil       search       trash         ui-progress-circle
ui-spinner   user         warning       window-close
window-maximize-off       window-maximize-on       window-minimize
```

The names are the file stems under `crates/yororen-ui-core/assets/icons/`. Add your own icons through `CompositeAssetSource` (see [Installation and quick start](Getting-Started)).

## Image

```rust
use yororen_ui::headless::image::{ImageSource, image};

image("logo", ImageSource::Embedded("images/logo.png".into()), cx)
    .alt("Company logo")
    .render(cx)
```

| Variant | Meaning |
| --- | --- |
| `ImageSource::Resource(s)` | `http://` / `https://` fetched over HTTP; anything else is a filesystem path |
| `ImageSource::Embedded(s)` | Key into the registered `AssetSource` |
| `ImageSource::Handle(img)` | A pre-loaded `gpui::Image` |

`.alt(text)` carries the accessible description.

## Avatar

```rust
avatar("user", cx)
    .name("Ada Lovelace")
    .initials("AL")
    .size(gpui::px(36.))
    .circle(true)
    .has_status(true)
    .render(cx)
```

| Method | Effect |
| --- | --- |
| `.src(url/path)` | Image source; falls back to initials when absent |
| `.initials("AL")` | Initials shown when there is no image |
| `.name("Ada")` | Accessible name |
| `.size(px)` | Diameter |
| `.circle(bool)` | Circular vs rounded square |
| `.has_status(bool)` | Show the status dot |
| `.has_custom_bg(bool)` | Tell the renderer you are supplying a background |

## Badge

Small status labels.

```rust
badge("state", "Active", cx)
    .variant(BadgeVariant::Success)
    .render(cx)
```

| Variant | Theme path |
| --- | --- |
| `Neutral` (default) | `status.neutral.*` |
| `Success` | `status.success.*` |
| `Warning` | `status.warning.*` |
| `Danger` | `status.danger.*` |
| `Info` | `status.info.*` |

`.icon("check")` adds a leading built-in icon.

## Tag

Tags are compact, optionally interactive labels — filters, tokens, selections.

```rust
tag("rust", "Rust", cx)
    .selected(true)
    .closable(true)
    .on_click(|_, _, _| { /* filter by tag */ })
    .on_close(|_, _, _| { /* remove tag */ })
    .render(cx)
```

| Method | Effect |
| --- | --- |
| `.selected(bool)` | Selected styling |
| `.closable(bool)` | Show a close affordance and fire `on_close` |
| `.disabled(bool)` | Disable interaction |
| `.on_click(f)` | `Fn(&ClickEvent, &mut Window, &mut App)` |
| `.on_close(f)` | Fires when the close affordance is activated |

## KeybindingDisplay and ShortcutHint

`keybinding_display` renders a sequence of keycaps. `shortcut_hint` renders a label followed by keycaps.

```rust
use yororen_ui::headless::keybinding_display::keybinding_display;
use yororen_ui::headless::shortcut_hint::shortcut_hint;

keybinding_display("save-keys", ["Ctrl", "S"], cx).render(cx)

shortcut_hint("save-hint", "Save", ["Ctrl", "S"], cx).render(cx)
```

Key names are plain strings; the renderer only draws them. Platform-aware labels are your responsibility (for example, show `⌘` on macOS and `Ctrl` elsewhere).

## Composition: a person row

```rust
use gpui::{IntoElement, ParentElement, Styled, px};
use yororen_ui::headless::avatar::avatar;
use yororen_ui::headless::badge::{BadgeVariant, badge};
use yororen_ui::headless::label::label;
use yororen_ui::headless::layout::{AlignItems, Spacing, column, row};

fn initials(name: &str) -> String {
    name.split_whitespace()
        .filter_map(|part| part.chars().next())
        .take(2)
        .collect()
}

fn person_row(ix: usize, name: &str, role: &str, online: bool, cx: &mut gpui::App) -> impl IntoElement {
    row(("person", ix), cx)
        .gap(Spacing::Md)
        .items(AlignItems::Center)
        .child(
            avatar(format!("person-avatar-{ix}"), cx)
                .name(name)
                .initials(initials(name))
                .size(px(36.))
                .circle(true)
                .has_status(online)
                .render(cx),
        )
        .child(
            column(format!("person-text-{ix}"), cx)
                .gap(Spacing::Xs)
                .child(
                    label(format!("person-name-{ix}"), name, cx)
                        .strong(true)
                        .render(cx),
                )
                .child(
                    label(format!("person-role-{ix}"), role, cx)
                        .muted(true)
                        .render(cx),
                )
                .render(cx),
        )
        .child(
            badge(
                format!("person-status-{ix}"),
                if online { "Online" } else { "Away" },
                cx,
            )
            .variant(if online {
                BadgeVariant::Success
            } else {
                BadgeVariant::Neutral
            })
            .render(cx),
        )
        .render(cx)
}
```

`row(("person", ix), cx)` uses gpui's `(&'static str, usize)` id form: the string names the group, the index keeps rows distinct. Longer names use `format!`.

## See also

- [Actions](Components-Actions) — buttons and shortcut affordances.
- [Layout and containers](Components-Layout) — arranging these elements.
- [Theming](Theming) — `content.*`, `status.*`, and typography tokens.
