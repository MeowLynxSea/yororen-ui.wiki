# Internationalization

Yororen UI splits strings into two catalogs:

| Catalog | Owner | Example keys |
| --- | --- | --- |
| Framework | `yororen-ui-locale-*` crates | `common.save`, `button.neutral`, `select.placeholder` |
| Application | your crate | `demo.title`, `settings.email`, `errors.upload_failed` |

The framework catalog covers text the components draw themselves. Everything
else belongs to you, and the two are layered at install time so a missing
application key can still resolve — or, at minimum, the framework defaults stay
translated.

## Bundled locales

```rust
use yororen_ui::locale::{SUPPORTED_LOCALE_TAGS, install_locale};

// ["en", "zh-CN", "ar"]
```

| Tag | Crate | Direction |
| --- | --- | --- |
| `en` | `yororen_ui_locale_en` | LTR |
| `zh-CN` | `yororen_ui_locale_zh_cn` | LTR |
| `ar` | `yororen_ui_locale_ar` | RTL |

Each crate has the same three exports: `LOCALE_TAG`, `translation_map()`, and
`install(cx)`.

```rust
// One call at startup.
yororen_ui::locale::install_locale(cx, "zh-CN");
```

`install_locale` panics on an unsupported tag. That is deliberate: a hard-coded
tag is either right or a bug, and a silent fallback to English hides it until a
user reports it.

Calling a locale crate directly is equivalent and skips the tag match:

```rust
yororen_ui::locale_en::install(cx);
```

## Layering your own strings

`install_with_translations` installs the framework catalog for a tag, then
merges your map on top of the same locale:

```rust
use yororen_ui::locale;

let app_map = locale::parse_bundled_translations(include_str!("../translations/en.json"));
locale::install_with_translations(cx, "en", app_map);
```

`parse_bundled_translations` accepts a JSON object, flattens nested objects into
dotted keys, and panics on malformed JSON. Both behaviours are intentional:
catalogs are checked-in build artifacts, so a syntax error should fail at
startup, not degrade a label at runtime.

```json
{
  "app": {
    "title": "Acme Console",
    "nav": { "home": "Home", "settings": "Settings" }
  },
  "errors": {
    "upload_failed": "Upload failed: {reason}"
  }
}
```

That file produces the keys `app.title`, `app.nav.home`, `app.nav.settings`, and
`errors.upload_failed`. You never write the dotted form by hand.

If you prefer to control the layering yourself, build the map and merge it:

```rust
use yororen_ui::i18n::{I18n, Locale};

// Lower-level path: framework map first, then your own.
let mut map = yororen_ui::locale::framework_translation_map("en");
map.merge(app_map);

let locale = Locale::new("en").unwrap();
let mut i18n = I18n::with_locale(locale.clone());
i18n.load_translations(locale, map);
cx.set_global(i18n);
```

`TranslationMap::merge` overwrites existing keys and keeps the rest, so the
later map wins per key.

## Reading strings

`Translate` is implemented for `App` and `Context<T>`, so every render body and
callback already has it:

```rust
use yororen_ui::i18n::Translate;

let title = cx.t("app.title");
```

| Method | Returns | Missing key behaviour |
| --- | --- | --- |
| `t(key)` | `SharedString` | Returns the key itself, logs once to stderr |
| `lookup(key)` | `Option<SharedString>` | `None` |
| `t_with_args(key, &[&str])` | `SharedString` | Fills `{}` placeholders in order |
| `t_with_named_args(key, &HashMap<&str, V>)` | `SharedString` | Fills `{name}` placeholders |

The two macros shorten the common cases:

```rust
use yororen_ui::{t, t_named};

let save = t!(cx, "common.save");
let failed = t_named!(cx, "errors.upload_failed", reason => "timeout");
```

`t!` is a plain lookup — it takes no arguments. Anything with placeholders needs
`t_named!` or an explicit `t_with_named_args` call.

### Placeholder styles

Named placeholders survive translation and reordering:

```rust
use std::collections::HashMap;

let mut args = HashMap::new();
args.insert("count", "3");
args.insert("name", "notes.txt");
let message = cx.t_with_named_args("upload.done", &args);
// "upload.done": "{count} files uploaded, latest {name}"
```

Positional placeholders are shorter but fragile — translators must keep the
order:

```rust
let message = cx.t_with_args("upload.done_short", &["3", "notes.txt"]);
```

Prefer named placeholders for anything a translator will touch.

### Missing keys

`t` falls back to the key and prints a one-shot warning per key. A screen
showing `settings.email` where a label should be means the key is spelled
differently in the JSON, or the catalog was not merged into the active locale.

`lookup` is the escape hatch when you need to branch:

```rust
if cx.lookup("feature.beta_banner").is_some() {
    // draw the banner
}
```

## Switching languages

Re-installing swaps the locale in place. Repaint afterwards:

```rust
use gpui::Context;
use yororen_ui::i18n::Translate;

#[derive(Clone, Copy, PartialEq)]
pub enum Lang {
    En,
    ZhCn,
    Ar,
}

fn apply_language(&mut self, cx: &mut Context<Self>, lang: Lang) {
    let tag = match lang {
        Lang::En => "en",
        Lang::ZhCn => "zh-CN",
        Lang::Ar => "ar",
    };
    let catalog = match lang {
        Lang::En => include_str!("../translations/en.json"),
        Lang::ZhCn => include_str!("../translations/zh-CN.json"),
        Lang::Ar => include_str!("../translations/ar.json"),
    };
    let map = yororen_ui::locale::parse_bundled_translations(catalog);
    yororen_ui::locale::install_with_translations(cx, tag, map);
    self.lang = lang;
    cx.notify();
}
```

Nothing caches translated text, so the next frame re-reads `cx.t(...)` and the
whole UI changes language. The gallery demo wires this to a toolbar dropdown and
relies on the same property.

### Fallback locale

To keep a partially translated catalog from showing raw keys, set a fallback:

```rust
use yororen_ui::i18n::{I18n, Locale};

let mut i18n = I18n::with_locale_fallback(
    Locale::new("zh-CN").unwrap(),
    Locale::new("en").unwrap(),
);
i18n.load_translations(Locale::new("zh-CN").unwrap(), zh_map);
i18n.load_translations(Locale::new("en").unwrap(), en_map);
cx.set_global(i18n);
```

`I18n::t` consults `current_locale` first and `fallback_locale` second. The
`install_*` helpers do not set a fallback; use this constructor when you need
one.

## Text direction and RTL

`Locale::text_direction()` classifies by language: `ar`, `he`, `fa`, `ur`,
`yi`, and `ps` are RTL; everything else is LTR. The result is a
`TextDirection` (`Ltr` | `Rtl`), available through the locale or the runtime:

```rust
use yororen_ui::i18n::I18nContext;
use yororen_ui::rtl;

let direction = cx.i18n().text_direction();
let rtl = direction.is_rtl();
```

gpui has no global layout direction, so mirroring is explicit. The `rtl` module
gives logical helpers that resolve to the correct physical side:

| Helper | Result |
| --- | --- |
| `text_align_start(d)` | `Left` for LTR, `Right` for RTL |
| `text_align_end(d)` | `Right` for LTR, `Left` for RTL |
| `flex_row(d)` | `Row` or `RowReverse` |
| `is_row_reverse(d)` | `true` for RTL |
| `justify_start()` / `justify_end()` | Direction-respecting `JustifyContent` |
| `flip_left_right(d, left, right)` | Picks the value matching the direction |
| `padding_start(style, d, v)` / `padding_end` | Sets the logical padding side |
| `margin_start(style, d, v)` / `margin_end` | Sets the logical margin side |
| `place_start(style, d, px)` / `place_end` | Logical inset for absolute elements |
| `corner_radius_start(style, d, px)` / `corner_radius_end` | Logical corner rounding |

`padding_start` and friends take `&mut StyleRefinement`; apply the result with
`.refine_style(&style)`:

```rust
use gpui::{Context, ParentElement, Styled, div, px};
use yororen_ui::headless::icon::{IconSource, icon};
use yororen_ui::headless::label::label;
use yororen_ui::i18n::{I18nContext, Translate};
use yororen_ui::rtl;

fn chip_with_icon(cx: &mut Context<Self>) -> impl IntoElement {
    let direction = cx.i18n().text_direction();
    let mut style = gpui::StyleRefinement::default();
    rtl::padding_start(&mut style, direction, gpui::px(8.));
    rtl::padding_end(&mut style, direction, gpui::px(12.));

    div()
        .flex()
        .flex_direction(rtl::flex_row(direction))
        .gap(px(6.))
        .refine_style(&style)
        .child(icon("chip-icon", IconSource::Builtin("info".into()), cx).render(cx))
        .child(label("chip-label", cx.t("app.chip").to_string(), cx).render(cx))
}
```

Two rules keep RTL correct:

1. **Use `.flex_direction(rtl::flex_row(direction))` instead of `.flex_row()`** for
   any row whose children are direction-sensitive — icon plus label, leading
   plus trailing. A plain `Row` in an RTL locale reads backwards.
2. **Use `flip_left_right` for directional icons.** A back chevron points right in
   RTL:

```rust
use yororen_ui::headless::icon::{IconSource, icon};

let chevron = rtl::flip_left_right(
    direction,
    IconSource::Builtin("chevron-left".into()),
    IconSource::Builtin("chevron-right".into()),
);
```

Left/right padding written as `.pl(...)` / `.pr(...)` is physical and will not
mirror. Either use the helpers above, or keep padding symmetric.

## Locale parsing

`Locale` is a small BCP-47 subset type:

```rust
use yororen_ui::i18n::Locale;

let locale = Locale::new("en-US-oxford").expect("valid tag");
locale.language();        // "en"
locale.region();          // Some("US")
locale.variant();         // Some("oxford")
locale.text_direction();  // TextDirection::Ltr
locale.to_tag();          // "en-US-oxford"
```

`Locale::new` validates shape only: language 2–3 letters, region 2 letters or 3
digits, variant 5–8 alphanumerics. It does not check whether a catalog exists —
that is what `install_locale` does when it panics on an unsupported tag.

`SupportedLocale` is the fixed list of locales the runtime knows about:

```rust
use yororen_ui::i18n::SupportedLocale;

SupportedLocale::all();                    // 11 variants
SupportedLocale::match_locale("zh-TW");    // Some(SupportedLocale::ZhTW)
SupportedLocale::match_locale("fr-CA");    // Some(SupportedLocale::Fr) — language match
```

`match_locale` tries an exact tag first, then falls back to a language-only
match. It is useful for mapping an OS locale onto a menu entry, not for
installing a catalog — only `en`, `zh-CN`, and `ar` ship translations.

## Plurals

Catalog entries can carry CLDR plural categories. Write them as nested keys:

```json
{
  "items": {
    "one": "{count} item",
    "other": "{count} items"
  }
}
```

And select with `Translator::tn` on the map:

```rust
use yororen_ui::i18n::{I18nContext, Translator};

let map = cx.i18n().translations().expect("catalog loaded");
let label = map.tn("items", 3).unwrap_or("items");
let label = label.replace("{count}", "3");
```

`tn` resolves `items.<category>` for the count, and falls back to
`items.other` when that category is missing. Categories come from
`PluralCategory::for_number(n, &locale)`:

| Category | Typical locales |
| --- | --- |
| `Zero` | `ar`, `lv` |
| `One` | `en`, `de`, `fr`, `ru` |
| `Two` | `ar`, `cy` |
| `Few` | `ru`, `pl`, `ar` |
| `Many` | `ru`, `pl`, `ar` |
| `Other` | Every locale (the fallback) |

Two limits worth knowing:

- **`cx.t` does not select plurals.** It returns one key. Use the map's `tn` and
  substitute `{count}` yourself, or wrap that in a helper.
- **`Translator::tn` uses the default locale for category selection**, not the
  active one. If plural correctness matters for `ar` or `ru`, compute the
  category yourself and look up the key.

## Numbers, currency, and dates

`i18n::format` provides locale-aware formatters. Construct one with the locale
you want to format for:

```rust
use yororen_ui::i18n::{Formatter, Locale};

let locale = Locale::new("en-US").unwrap();
let fmt = Formatter::new(locale);

fmt.format_number(1234.5);        // "1,234.5"
fmt.format_currency(100.5, "USD"); // "$ 100.50"
fmt.format_percent(0.42);          // "42%"
fmt.format_date(1_704_067_200);    // 2024-01-01
fmt.format_time(1_704_067_200);    // 00:00
fmt.format_datetime(1_704_067_200);
```

Timestamps are **seconds** since the Unix epoch, not milliseconds. Note the
difference from `Notification.created_at_ms`, which is milliseconds — divide by
1000 before formatting.

The individual formatters are public too, when you want more control:

| Type | Methods |
| --- | --- |
| `NumberFormatter` | `format_decimal`, `format_currency`, `format_percent`, `format_with_options` |
| `DateTimeFormatter` | `format_date`, `format_time`, `format_datetime` |
| `Formatter` | `number()`, `datetime()`, plus the six shortcuts above |

`NumberFormatOptions` carries grouping, minimum and maximum fraction digits;
`DateTimeFormatOptions` and `DateTimeLength` control date length.

## Component placeholders

Several components ship an English default for their empty-state hint
(`Select…`, `Type to filter…`, `Press keys…`, `No file selected`). Those strings
are not read from the catalog. To translate them, register a resolver:

```rust
use std::sync::Arc;
use gpui::SharedString;
use yororen_ui::i18n::{
    GlobalPlaceholderResolver, PlaceholderKey, PlaceholderResolver,
};

struct MyPlaceholders;

impl PlaceholderResolver for MyPlaceholders {
    fn resolve(&self, key: PlaceholderKey) -> Option<SharedString> {
        let text = match key {
            PlaceholderKey::Select => "请选择…",
            PlaceholderKey::ComboBoxSearch => "输入以筛选…",
            PlaceholderKey::KeybindingPressKeys => "按下组合键…",
            PlaceholderKey::KeybindingWaiting => "等待按键…",
            PlaceholderKey::FilePath => "未选择文件",
            PlaceholderKey::PasswordInput => "输入密码",
        };
        Some(text.into())
    }
}

cx.set_global(GlobalPlaceholderResolver(Arc::new(MyPlaceholders)));
```

Returning `None` defers to the component's default. An explicit
`.placeholder(...)` on the component always wins over both.

## Loading translations from files

The bundled catalogs are compile-time JSON. For catalogs that ship next to the
binary or come from a plugin directory, use a loader:

```rust
use yororen_ui::i18n::{FileLoader, TranslationLoader, Locale};

let loader = FileLoader::new("./translations");
let locale = Locale::new("fr").unwrap();
if loader.is_available(&locale) {
    let map = loader.load(&locale)?;
    // merge into the active I18n
}
```

`filename_for_locale(&locale)` produces the expected file name
(`fr.json`, `zh-CN.json`). `FallbackLoader` wraps a base path and falls back to
another source when a locale file is missing.

## Checklist

- Install a locale at startup, before the first window paints, or `cx.t()`
  panics on the missing `I18n` global.
- Keep application keys in their own JSON and merge them with
  `install_with_translations`; do not edit the framework catalogs.
- Use named placeholders for anything a translator will see.
- Call `cx.notify()` after switching languages.
- Use `rtl::flex_row` and the padding helpers instead of physical directions.
- Run the app once with `ar` to catch hard-coded left/right assumptions.

## Related

- [Components](Components) — which components read framework keys like `select.placeholder`
- [Theming](Theming) — the other global that is re-read every frame
- [Accessibility](Accessibility) — focus order and keyboard interaction, which also follow direction
- [Demos](Demos) — the gallery's live language switcher
