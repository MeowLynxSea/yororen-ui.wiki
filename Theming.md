# Theming

A Yororen UI theme is a single JSON object. Renderers do not carry colors or
sizes; they read dot-separated paths out of that object every time they compose
an element. Change the JSON, and every component that uses those keys changes
with it — no per-component styling code, no rebuild.

This page covers what is in the theme tree, how to install one, how to read it
from your own code, and how to ship your own.

## The mental model

```text
theme JSON  ──►  cx.theme()  ──►  TokenXxxRenderer  ──►  gpui element
   (data)         (&Arc<Theme>)      (reads paths)         (painted)
```

Three rules follow from that pipeline:

1. **The theme has no schema.** It is `serde_json::Value` wrapped in a newtype;
   any key you add is readable via `get_*`. The keys documented below are the
   ones the bundled renderers look for.
2. **Missing keys degrade silently.** Renderers use `unwrap_or_default()`, which
   yields a transparent black for colors. A mistyped path shows up as an
   invisible element, not a panic.
3. **The theme is a global.** One tree per process; all windows share it.

## What ships

| Theme | Loader | Palette |
| --- | --- | --- |
| Default light | `yororen_ui_default_renderer::themes::system_light()` | Neutral greys, soft radii |
| Default dark | `yororen_ui_default_renderer::themes::system_dark()` | Neutral greys, dark surfaces |
| WinUI light | `yororen_ui_winui_renderer::themes::winui_light()` | Fluent accent, 4px radii, 1px strokes |
| WinUI dark | `yororen_ui_winui_renderer::themes::winui_dark()` | Fluent dark |

`system_for(appearance)` and `winui_for(appearance)` pick light or dark from a
`gpui::WindowAppearance`.

Each loader is `include_str!` over a JSON file in the renderer crate, parsed with
`Theme::from_json`. If you want to see every key in use, read
`crates/yororen-ui-default-renderer/themes/system-light.json`.

## Installing a theme

The theme and the renderers are separate globals, but the bundled crates install
both in one call:

```rust
use gpui::App;

// Default renderer: theme + 58 TokenXxxRenderer impls.
yororen_ui_default_renderer::install(cx, cx.window_appearance());
```

`install(cx, appearance)` equals `install_with(cx, system_for(appearance))`.
Use `install_with` when you supply your own tree:

```rust
use yororen_ui::theme::Theme;

let theme = Theme::from_json(include_str!("../themes/brand.json"))
    .expect("brand.json is valid");
yororen_ui_default_renderer::install_with(cx, theme);
```

If your renderers are already registered and you only want to swap the palette,
call the core installer directly:

```rust
use yororen_ui::theme::{self, Theme};

theme::install(
    cx,
    Theme::from_json(include_str!("../themes/brand.json")).expect("brand.json is valid"),
);
```

`theme::install` overwrites `GlobalTheme` and touches nothing else. That is the
primitive behind every live theme switch.

## The key map

These are the top-level keys of the bundled themes. Colors are `#rrggbb` or
`#rrggbbaa`; numbers are unitless and interpreted as pixels, multipliers, or
milliseconds depending on the path.

| Key | Contents |
| --- | --- |
| `surface` | Backgrounds: `base`, `canvas`, `raised`, `sunken`, `hover`, `popover`, `scrim` |
| `content` | Text and icon colors: `primary`, `secondary`, `tertiary`, `disabled`, `on_primary`, `on_status` |
| `border` | `default`, `muted`, `focus`, `divider` |
| `action` | One object per variant: `neutral`, `primary`, `danger` |
| `status` | One object per kind: `neutral`, `success`, `warning`, `error`, `info` |
| `shadow` | Elevation alpha colors: `elevation_1`, `elevation_2` (WinUI adds `flyout`, `dialog`, `tooltip`, `tooltip_halo`, `slider_thumb`) |
| `tokens` | Non-color design tokens: `sizes`, `radii`, `spacing`, `typography`, `motion`, `control` |
| `scrollbar` | `track`, `thumb`, `thumb_hover` |
| `winui` | Fluent-specific extras; present only in the WinUI themes |

### Action variants

Each entry under `action` is a complete button palette:

```json
"action": {
  "primary": {
    "bg": "#121214",
    "hover_bg": "#2A2A2E",
    "active_bg": "#404045",
    "fg": "#FFFFFF",
    "disabled_bg": "#2A2A2E",
    "disabled_fg": "#D0D0D6"
  }
}
```

`TokenButtonRenderer` resolves exactly those six fields:
`action.<variant>.{bg,fg,hover_bg,active_bg,disabled_bg,disabled_fg}`. Add a
fourth variant by adding a key — `action.accent` — and reading it from your own
renderer; `ActionVariantKind` itself stays a closed three-value enum.

### Status kinds

`status.<kind>` has two fields, `bg` and `fg`. The notification host, badges,
and tags read them:

```json
"status": { "success": { "bg": "#DFF6DD", "fg": "#0F7B0F" } }
```

### Tokens

`tokens` holds everything that is not a color. The bundles populate:

| Sub-key | Sample entries | Read by |
| --- | --- | --- |
| `sizes` | `control_h_xxs` … `control_h_xl`, `icon_xxs` … `icon_xl`, `avatar_xs` … `avatar_xl`, `status_dot` | Buttons, inputs, avatars |
| `radii` | `none`, `xs`, `sm`, `md`, `lg`, `xl`, `pill` | Rounded corners everywhere |
| `spacing` | `gap_0` … `gap_7`, `inset_xs` … `inset_xl` | `Spacing`, `Inset` |
| `typography` | `font_size_xs` … `font_size_2xl`, `line_height_*`, `weight_*`, `family_default`, `family_mono` | Label, text, heading |
| `motion` | `duration_instant`, `duration_fast`, `duration_normal`, `duration_slow`, `duration_cursor_blink`, plus component-specific durations | Animations, cursor |
| `control` | Per-component overrides, e.g. `button.radius`, `button.min_height`, `progress.bar_default_h` | Individual renderers |

Component-level overrides are nested under `control`. A button reads
`tokens.control.button.horizontal_padding`, `.vertical_padding`, `.radius`,
`.min_height`, and `.icon_gap`, and falls back to `tokens.radii.md` and built-in
defaults when a nested key is absent.

`Spacing` and `Inset` map to specific paths:

| Rust value | Theme path |
| --- | --- |
| `Spacing::Xs` | `tokens.spacing.gap_1` |
| `Spacing::Sm` | `tokens.spacing.gap_2` |
| `Spacing::Md` | `tokens.spacing.gap_3` |
| `Spacing::Lg` | `tokens.spacing.gap_4` |
| `Spacing::Xl` | `tokens.spacing.gap_5` |
| `Spacing::Xxl` | `tokens.spacing.gap_6` |
| `Inset::Xs` | `tokens.spacing.inset_xs` |
| `Inset::Sm` | `tokens.spacing.inset_sm` |
| `Inset::Md` | `tokens.spacing.inset_md` |
| `Inset::Lg` | `tokens.spacing.inset_lg` |
| `Inset::Xl` | `tokens.spacing.inset_xl` |

`Spacing::Px(n)` and `Inset::Px(n)` bypass the theme and use `n` directly.

### Color syntax

`get_color` accepts exactly three shapes:

| Form | Example |
| --- | --- |
| Hex string | `"#121214"`, `"#FFFFFFB3"` |
| HSL object | `{ "h": 0.6, "s": 0.8, "l": 0.5, "a": 1.0 }` |
| HSL array | `[0.6, 0.8, 0.5, 1.0]` |

Hue is `0.0..=1.0`, not degrees. CSS function strings such as
`"rgba(0,0,0,0.2)"` are **not** parsed — they return `None`. When you hand-author
a theme, write `#rrggbbaa` instead.

## Reading the theme from your code

`ActiveTheme` gives you `cx.theme() -> &Arc<Theme>` on both `App` and
`Context<T>`:

```rust
use yororen_ui::theme::ActiveTheme;

fn paint_root(&self, cx: &mut Context<Self>) -> impl IntoElement {
    let theme = cx.theme();
    let bg = theme
        .get_color("surface.base")
        .unwrap_or_else(|| gpui::hsla(0.0, 0.0, 1.0, 1.0));
    let border = theme.get_color("border.default").unwrap_or_default();
    let radius = theme.get_number("tokens.radii.lg").unwrap_or(8.0) as f32;
    let compact = theme.get_bool("density.compact").unwrap_or(false);

    gpui::div()
        .bg(bg)
        .border_1()
        .border_color(border)
        .rounded(gpui::px(radius))
        .when(compact, |this| this.p_2())
}
```

| Method | Returns | Notes |
| --- | --- | --- |
| `get(path)` | `Option<&Value>` | Raw JSON leaf |
| `get_string(path)` | `Option<&str>` | Only for string leaves |
| `get_bool(path)` | `Option<bool>` | Only for bool leaves |
| `get_number(path)` | `Option<f64>` | Integers arrive as `f64` |
| `get_color(path)` | `Option<Hsla>` | Hex, HSL object, HSL array |
| `get_typed::<T>(path)` | `Option<T>` | `serde::DeserializeOwned` round-trip |
| `value()` | `&Value` | The whole tree |
| `set(path, value)` | `Option<Value>` | Previous value, if any |

`get_typed` is the escape hatch for theme packages that ship structured
extensions:

```rust
use serde::Deserialize;

#[derive(Deserialize)]
struct Density {
    compact: bool,
    row_height: f32,
}

let density: Option<Density> = cx.theme().get_typed("density");
```

Because `cx.theme()` returns `&Arc<Theme>`, you can clone the handle into a
`'static` closure or send it to another thread without deep-copying the JSON:

```rust
let theme = cx.theme().clone();
```

## Writing a custom theme

### Start from a bundled theme

The shortest path to a branded look is to load a system theme and override the
keys you care about. `Theme::set` creates intermediate objects as needed:

```rust
use serde_json::json;
use yororen_ui::theme::Theme;

fn brand_theme() -> Theme {
    let mut theme = yororen_ui_default_renderer::themes::system_light();

    theme.set("action.primary.bg", json!("#2F63FF"));
    theme.set("action.primary.hover_bg", json!("#2456E6"));
    theme.set("action.primary.active_bg", json!("#1C46C4"));
    theme.set("action.primary.fg", json!("#FFFFFF"));

    theme.set("border.focus", json!("#2F63FF"));
    theme.set("content.secondary", json!("#5B6474"));
    theme.set("tokens.radii.md", json!(8));
    theme.set("tokens.control.button.min_height", json!(34));

    theme
}
```

Then install it:

```rust
yororen_ui_default_renderer::install_with(cx, brand_theme());
```

### Ship a JSON file

For anything larger than a handful of overrides, keep the tree in a file and
`include_str!` it so the binary stays self-contained:

```json
{
  "surface": {
    "base": "#0E1014",
    "canvas": "#0A0C10",
    "raised": "#161A21",
    "sunken": "#080A0D",
    "hover": "#FFFFFF0F",
    "popover": "#1A1F27",
    "scrim": "#00000099"
  },
  "content": {
    "primary": "#F2F4F8",
    "secondary": "#B9C0CC",
    "tertiary": "#7C8698",
    "disabled": "#525B6B",
    "on_primary": "#0E1014",
    "on_status": "#0E1014"
  },
  "border": {
    "default": "#252B36",
    "muted": "#1C222B",
    "focus": "#5B8CFF",
    "divider": "#1C222B"
  },
  "action": {
    "neutral": {
      "bg": "#1B2029",
      "hover_bg": "#232A35",
      "active_bg": "#2B3340",
      "fg": "#F2F4F8",
      "disabled_bg": "#20262F",
      "disabled_fg": "#5E6878"
    },
    "primary": {
      "bg": "#5B8CFF",
      "hover_bg": "#739CFF",
      "active_bg": "#4A78E0",
      "fg": "#0E1014",
      "disabled_bg": "#33415C",
      "disabled_fg": "#8B97AA"
    },
    "danger": {
      "bg": "#FF6B63",
      "hover_bg": "#FF847D",
      "active_bg": "#E85A52",
      "fg": "#160A09",
      "disabled_bg": "#4A2B29",
      "disabled_fg": "#9C7A77"
    }
  },
  "status": {
    "neutral": { "bg": "#20262F", "fg": "#B9C0CC" },
    "success": { "bg": "#16301F", "fg": "#7BD88F" },
    "warning": { "bg": "#33290F", "fg": "#F2C14E" },
    "error":   { "bg": "#331A18", "fg": "#FF8A82" },
    "info":    { "bg": "#15263D", "fg": "#7FB4FF" }
  },
  "shadow": {
    "elevation_1": "#00000033",
    "elevation_2": "#00000059"
  },
  "scrollbar": {
    "track": "#FFFFFF0A",
    "thumb": "#FFFFFF26",
    "thumb_hover": "#FFFFFF40"
  },
  "tokens": {
    "sizes": { "control_h_md": 32, "icon_md": 14, "avatar_md": 36, "status_dot": 12 },
    "radii": { "none": 0, "xs": 2, "sm": 4, "md": 6, "lg": 8, "xl": 12, "pill": 9999 },
    "spacing": {
      "gap_0": 0, "gap_1": 4, "gap_2": 8, "gap_3": 12,
      "gap_4": 16, "gap_5": 20, "gap_6": 24, "gap_7": 32,
      "inset_xs": 4, "inset_sm": 8, "inset_md": 12, "inset_lg": 16, "inset_xl": 24
    },
    "typography": {
      "font_size_xs": 11, "font_size_sm": 12, "font_size_md": 14,
      "font_size_lg": 16, "font_size_xl": 20, "font_size_2xl": 24,
      "line_height_tight": 1.2, "line_height_normal": 1.5, "line_height_loose": 1.8,
      "weight_regular": 400, "weight_medium": 500, "weight_semibold": 600, "weight_bold": 700,
      "family_default": "system-ui", "family_mono": "ui-monospace"
    },
    "motion": {
      "duration_instant": 0, "duration_fast": 150, "duration_normal": 200,
      "duration_slow": 300, "duration_cursor_blink": 500
    },
    "control": {
      "button": {
        "min_height": 34, "horizontal_padding": 16, "vertical_padding": 6,
        "icon_gap": 8, "radius": 6
      },
      "input": {
        "min_height": 32, "horizontal_padding": 12, "radius": 4,
        "text_area_min_h": 120
      },
      "progress": { "bar_default_h": 6 }
    }
  }
}
```

```rust
use yororen_ui::theme::Theme;

fn midnight() -> Theme {
    Theme::from_json(include_str!("../themes/midnight.json"))
        .expect("midnight.json is valid")
}
```

You do not have to spell out every key. Anything you omit falls back to the
renderer's built-in default, and a partially-specified theme is a valid theme —
but the fallbacks are neutral values, not "the other bundle's value", so a
sparse dark theme on top of a light palette produces mixed results. Copy the
bundle you are closest to and change what you need.

## Switching themes at runtime

Re-installing is the switch. `theme::install` replaces the global, and the next
frame reads the new tree. Trigger a repaint afterwards:

```rust
use gpui::{App, Context, WindowAppearance};
use yororen_ui::theme::{self, Theme};

pub fn set_theme(cx: &mut Context<Self>, dark: bool) {
    let theme = if dark {
        yororen_ui_default_renderer::themes::system_dark()
    } else {
        yororen_ui_default_renderer::themes::system_light()
    };
    theme::install(cx, theme);
    cx.notify();
}

pub fn follow_system(cx: &mut Context<Self>, appearance: WindowAppearance) {
    theme::install(cx, yororen_ui_default_renderer::themes::system_for(appearance));
    cx.notify();
}
```

Nothing is cached between frames, so no component needs to subscribe: the whole
UI re-reads the tree when it repaints. The gallery demo relies on exactly this
and calls `install_with` on every render, which is why its renderer toggle
updates without a restart.

Switching the *renderer* is the same idea with more moving parts — see
[Renderers](Renderers).

## Variants

`ActionVariantKind` has three values, and each maps to an `action.*` object:

| Value | `as_str()` | Theme path |
| --- | --- | --- |
| `ActionVariantKind::Neutral` | `"neutral"` | `action.neutral` |
| `ActionVariantKind::Primary` | `"primary"` | `action.primary` |
| `ActionVariantKind::Danger` | `"danger"` | `action.danger` |

```rust
use yororen_ui::ActionVariantKind;
use yororen_ui::headless::button::button;

button("delete", cx)
    .variant(ActionVariantKind::Danger)
    .render(cx)
```

Changing `action.danger.bg` restyles every danger button, danger icon button, and
danger split button in the app at once, because they all resolve the same path.

### Custom variant styles

Beyond palette keys, core exposes a variant registry for renderers that want
variant objects rather than a fixed enum:

| Type | Purpose |
| --- | --- |
| `VariantKey` | `Cow<'static, str>` newtype; `borrowed("accent")` or `owned(name)` |
| `VariantState` | `{ disabled: bool }` passed to every method |
| `VariantStyle` | `bg`, `fg`, `border`, `disabled_opacity` |
| `TokenVariantStyle` | Built-in style backed by `action.<name>.*` |
| `VariantRegistry` | Immutable builtins + `RwLock` custom map |
| `GlobalVariantRegistry` | `Arc<VariantRegistry>` as a gpui `Global` |
| `ButtonVariant` | `Builtin(ActionVariantKind)` or `Custom(VariantKey)` |
| `variant_compose` | Overlay a list of styles on a base; last override wins |

```rust
use std::sync::Arc;
use yororen_ui::{TokenVariantStyle, VariantKey, VariantRegistry};

let registry = VariantRegistry::with_defaults_for_theme(cx.theme());
registry.register(
    VariantKey::borrowed("accent"),
    Arc::new(TokenVariantStyle::from_action(
        yororen_ui::ActionVariantKind::Primary,
        cx.theme(),
    )),
);
```

The bundled renderers do not consult the registry — they read
`ActionVariantKind` straight from the props. The registry is there for custom
renderers that want an open set of variants; see [Renderers](Renderers).

## Checking a theme

Because a missing key is silent, verify a new theme by exercising the surfaces
that use it: a default page (surface, content, border), a hover state
(`action.*.hover_bg`), a disabled button (`disabled_bg` / `disabled_fg`), a
notification (`status.*`), and a modal (`surface.popover`, `surface.scrim`,
`shadow.elevation_2`). If one of those is invisible or black, the path is either
misspelled or holding a CSS color function that `get_color` rejects.

## Related

- [Renderers](Renderers) — installing, switching, and writing renderers that consume these keys
- [Components](Components) — which components read which keys
- [Architecture](Architecture) — why the theme is data and not code
- [Internationalization](Internationalization) — the other global that shapes every frame
