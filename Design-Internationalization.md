# Internationalization (i18n)

> **v0.3 split:** `yororen-ui-core` keeps the i18n **mechanism**
> (`I18n`, `Locale`, `TextDirection`, `Translate`, `cx.t()`,
> formatters, embedded `en` / `zh-CN` / `ar` JSON files). The
> 9-language hardcoded `DefaultPlaceholders` table is now considered
> **legacy** — the recommended way to set placeholders is to pass
> them explicitly via `.placeholder(...)` on each component. See
> the v0.2 → v0.3 migration guide for the full rationale.

The i18n framework provides multi-language support, plural forms,
number / date / currency formatting, and RTL (right-to-left) layout
helpers. Everything lives in
`crates/yororen-ui-core/src/i18n/` plus three optional locale
crates (`yororen-ui-locale-en`, `yororen-ui-locale-zh-CN`,
`yororen-ui-locale-ar`).

```text
crates/yororen-ui-core/src/i18n/
├── format/       → NumberFormatter, DateTimeFormatter, Formatter, …
├── loader.rs     → TranslationLoader, parse_translation_value
├── locale.rs     → Locale, TextDirection, SupportedLocale
├── mod.rs        → re-exports the public surface
├── placeholder.rs → PlaceholderResolver, NoopPlaceholderResolver, …
├── runtime.rs    → I18n, I18nContext, Translate, TranslationMap
└── translate.rs  → PluralCategory, TranslatedString, Translator

yororen-ui-locale-{en,zh-CN,ar}/src/lib.rs
                  → bundled translation_map() + install(cx)
```

## Core types

### `Locale`

`Locale` is a strict BCP-47 subset validator (`crates/yororen-ui-core/src/i18n/locale.rs`).
Language primary subtag must be 2-3 ASCII letters; region subtag must
be 2 letters or 3 digits; variant must be 5-8 alphanumerics.

```rust
use yororen_ui::i18n::Locale;

let en   = Locale::new("en").unwrap();
let zhcn = Locale::new("zh-CN").unwrap();
let ar   = Locale::new("ar").unwrap();    // RTL
let he   = Locale::new("he").unwrap();    // RTL
let fa   = Locale::new("fa").unwrap();    // RTL
let ur   = Locale::new("ur").unwrap();    // RTL
let yi   = Locale::new("yi").unwrap();    // RTL
let ps   = Locale::new("ps").unwrap();    // RTL
```

`Locale::text_direction()` returns `TextDirection::Ltr` or `Rtl`
based on the language (`ar | he | fa | ur | yi | ps` map to Rtl).

`SupportedLocale` enumerates 12 common locales (`EnUS`, `EnGB`,
`ZhCN`, `ZhTW`, `Ja`, `Ar`, `He`, `Fr`, `De`, `Es`, `Ko`); use
`SupportedLocale::match_locale(tag)` for fuzzy matching.

### `TextDirection`

```rust
use yororen_ui::i18n::TextDirection;

match locale.text_direction() {
    TextDirection::Ltr => { /* left-to-right layout */ }
    TextDirection::Rtl => { /* right-to-left layout */ }
}
```

The `rtl` module (in `crates/yororen-ui-core/src/rtl.rs`) reads a
`TextDirection` and returns the appropriate `TextAlign`, `FlexDirection`,
`JustifyContent`, padding / margin / inset / corner-radius
placements.

### `TranslationMap`

A nested key-value map (`crates/yororen-ui-core/src/i18n/runtime.rs`).
Flat keys for simple translations; nested maps for grouped
translations. Lookups use dot notation.

```rust
use yororen_ui::i18n::TranslationMap;

let mut map = TranslationMap::new();
map.insert("hello", "Hello");

let mut nested = TranslationMap::new();
nested.insert("placeholder", "Select…");
map.insert_nested("select", nested);

assert_eq!(map.get("hello"),              Some("Hello"));
assert_eq!(map.get("select.placeholder"), Some("Select…"));
```

`TranslationMap::merge(other)` recursively merges — flat keys
override, nested maps merge. Used to layer app strings on top of
framework strings.

### `I18n`

The global `I18n` (a `gpui::Global`) holds the current locale, an
optional fallback locale, the available locales, and a
`HashMap<Locale, Arc<TranslationMap>>`.

```rust
use yororen_ui::i18n::{I18n, Locale};

let mut i18n = I18n::with_locale(Locale::new("en").unwrap());
// Or with fallback (zh-CN missing keys → fall through to en):
let mut i18n = I18n::with_locale_fallback(
    Locale::new("zh-CN").unwrap(),
    Locale::new("en").unwrap(),
);

// Load a catalog
i18n.load_translations(locale, translation_map);

// Layer additional strings on top:
i18n.merge_translations(locale, app_translation_map);

// Lookup order: current → fallback (if set) → None.
assert_eq!(i18n.t("common.save"), Some("Save"));
```

The fallback chain implements the CLDR "base locale" mechanism: a
partially translated `zh-CN` catalog surfaces the `en` value
instead of leaking raw `common.cancel` keys into the UI.

## Installing a locale

Three locale crates ship — `yororen-ui-locale-en`,
`yororen-ui-locale-zh-CN`, `yororen-ui-brutalism-renderer`'s sibling
`yororen-ui-locale-ar`. Each exposes `translation_map() -> TranslationMap`
and `install(cx: &mut gpui::App)`.

The canonical install paths:

```rust
use gpui::App;
use yororen_ui::i18n::{I18n, Locale, TranslationMap};

// Short form (locale-en only) — installs en + bundles the catalog.
yororen_ui::locale_en::install(cx);
// Or: yororen_ui::locale_zh_cn::install(cx);  // zh-CN
// Or: yororen_ui::locale_ar::install(cx);     // Arabic (RTL)

// Long form — choose a locale and load multiple catalogs.
let mut i18n = I18n::with_locale_fallback(
    Locale::new("zh-CN").unwrap(),
    Locale::new("en").unwrap(),
);
i18n.load_translations(Locale::new("zh-CN").unwrap(),
    yororen_ui::locale_zh_cn::translation_map());
i18n.load_translations(Locale::new("en").unwrap(),
    yororen_ui::locale_en::translation_map());
// Layer app strings on top.
i18n.merge_translations(
    Locale::new("zh-CN").unwrap(),
    my_app_zh_cn_map,
);
cx.set_global(i18n);
```

> **Skill shorthand.** The agent skill `$yororen-ui-app-core` §5
> uses `yororen_ui::locale::install_locale(cx, "en" | "zh-CN" | "ar")`
> and `yororen_ui::locale::install_with_translations(cx, tag, map)`
> as a unified facade. The current `yororen-ui-core` crate exposes
> the per-locale `install(cx)` and the `I18n::load_translations`
> path; the `locale::*` facade is a planned convenience that wraps
> the same calls. Until that lands, use the form above.

## `cx.t(key)` — string lookup

The `Translate` trait is implemented for `gpui::App`:

```rust
pub trait Translate {
    fn t(&self, key: &str) -> SharedString;
    fn t_with_args(&self, key: &str, args: &[&str]) -> SharedString;
    fn lookup(&self, key: &str) -> Option<SharedString>;
}
```

```rust
let save: SharedString = cx.t("common.save");
```

Lookup order: `current_locale` → `fallback_locale` (if set) →
`None`. On `None`, `t()` returns the raw key path with a one-shot
`eprintln!` warning (subsequent misses for the same key are
suppressed).

`lookup(key)` returns `None` if both catalogs miss — use it when
you need to distinguish "missing translation" from "translation
equals key".

### Positional placeholders

Templates use `{}` (consistent with `format!`); multiple `{}`
slots are filled in declaration order. `{{` and `}}` are escapes
for literal braces.

```rust
// Catalog: "greeting": "Hello {}, you have {} items"
let text = cx.t_with_args("greeting", &["World", "5"]);
// → "Hello World, you have 5 items"
```

> **Why positional?** The previous `HashMap<&str, &str>` API was
> unsafe: a value happening to be a substring of another key would
> corrupt the output (`name` vs `name_id`). The positional form
> cannot be confused with literal text containing braces and
> eliminates substring conflicts.

## Plural forms

`TranslationMap::tn(key, n)` (in
`crates/yororen-ui-core/src/i18n/translate.rs`) selects the
language-appropriate `PluralCategory` for `n` and looks up
`key.<category>`. If the count-specific form is missing, it falls
back to `key.other`.

Supported categories (CLDR-ish, simplified):

| Category | Example languages |
|---|---|
| `Zero` / `One` / `Two` / `Few` / `Many` / `Other` | Arabic (six forms) |
| `One` / `Other` | English, German, Dutch |
| `Other` (no plural) | Chinese, Japanese, Korean, Vietnamese, Thai |

```json
{
  "items": {
    "one":  "{} item",
    "other": "{} items"
  }
}
```

```rust
let en = Locale::new("en").unwrap();
let cat = PluralCategory::for_number(5, &en);  // Other
let cat = PluralCategory::for_number(1, &en);  // One
let cat = PluralCategory::for_number(0, &en);  // Other
```

> **`cx.tn!` macro.** The agent skills show `cx.tn!(key, n = N)` as
> an `App`-level shortcut for plural lookup. The current public
> surface is `Translator::tn(&self, key, n)` on `TranslationMap`
> (use `cx.i18n().translations().unwrap().tn(key, n)` or build a
> `cx.t(...)` wrapper in your app). The macro form is a planned
> sugar layer — until it lands, call `tn` on the `TranslationMap`
> directly.

## Runtime language switching

```rust
use yororen_ui::i18n::{Locale, I18nContext};

// Swap the active locale (use the new locale's catalog if loaded).
cx.i18n().set_locale(Locale::new("zh-CN").unwrap());

// Read the active locale / direction.
let locale = cx.i18n().locale();
let is_rtl = cx.i18n().is_rtl();
let direction = cx.i18n().text_direction();

// Configure or clear the fallback chain.
cx.i18n().set_fallback_locale(Some(Locale::new("en").unwrap()));
cx.i18n().set_fallback_locale(None);
```

## Number / date / currency formatting

The `format` submodule ships three formatters keyed on `Locale`:

| Formatter | What it does |
|---|---|
| `NumberFormatter` | decimals, percentages, currency, digit shaping (Arabic-Indic) |
| `DateTimeFormatter` | locale-aware date / time / datetime strings |
| `Formatter` | combined wrapper |

```rust
use yororen_ui::i18n::{NumberFormatter, Locale};

let formatter = NumberFormatter::new(Locale::new("en").unwrap());
formatter.format_decimal(1234.5);    // "1,234.5"
formatter.format_currency(99.99, "USD"); // "$ 99.99"

let ar_formatter = NumberFormatter::new(Locale::new("ar").unwrap());
ar_formatter.format_decimal(1234567.89); // "١٬٢٣٤٫٥٦٧٫٨٩"
```

Date formatting examples:

| Locale | format_date(2024-01-01) |
|---|---|
| en | `2024-01-01` |
| zh / ja | `2024年01月01日` |
| de | `01.01.2024` |
| fr | `01/01/2024` |

## RTL support

`crates/yororen-ui-core/src/rtl.rs` is a small set of helpers that
flip common "start / end" concepts. They take a `TextDirection`
and return the appropriate gpui type or set the appropriate field
on a `StyleRefinement`.

```rust
use yororen_ui::i18n::TextDirection;
use yororen_ui::rtl;

let direction = cx.i18n().text_direction();
```

### Text alignment

```rust
let align = rtl::text_align_start(direction); // LTR: Left,  RTL: Right
let align = rtl::text_align_end(direction);   // LTR: Right, RTL: Left
```

### Flex direction

```rust
let flex = rtl::flex_row(direction);  // LTR: Row, RTL: RowReverse
let justify = rtl::justify_start();   // FlexStart (respects RowReverse)
let justify = rtl::justify_end();     // FlexEnd
let reversed = rtl::is_row_reverse(direction);
let pair = rtl::flip_left_right(direction, ArrowDirection::Right, ArrowDirection::Left);
```

### Padding / margin / inset / corner radius

```rust
rtl::padding_start(&mut style, direction, px(8.));   // LTR: left,  RTL: right
rtl::padding_end(&mut style, direction, px(8.));     // LTR: right, RTL: left
rtl::margin_start(&mut style, direction, px(8.));
rtl::margin_end(&mut style, direction, px(8.));
rtl::place_start(&mut style, direction, px(10.));
rtl::place_end(&mut style, direction, px(10.));
rtl::place_start_0(&mut style, direction);
rtl::place_end_0(&mut style, direction);

rtl::corner_radius_start(&mut style, direction, px(4.));
rtl::corner_radius_end(&mut style, direction, px(4.));
rtl::corner_radius_start_none(&mut style, direction);
rtl::corner_radius_end_none(&mut style, direction);
```

If your custom layout uses `.left_*` / `.right_*` directly instead
of these helpers, it will render wrong in RTL locales. Use the
helpers, or `gpui::div`'s built-in `.start_*` / `.end_*` methods
where available.

### Detecting RTL at runtime

```rust
use yororen_ui::i18n::I18nContext;

let is_rtl = cx.i18n().is_rtl();
let direction = cx.i18n().text_direction();
```

## Translation resource files

v0.3 ships **three** embedded JSON files in the locale crates:

```
yororen-ui-locale-en/translations/en.json
yororen-ui-locale-zh-CN/translations/zh-CN.json
yororen-ui-locale-ar/translations/ar.json
```

Each `yororen-ui-locale-<tag>` crate's `translation_map()` parses
the bundled JSON via `parse_translation_value`
(`crates/yororen-ui-core/src/i18n/loader.rs`) into a `TranslationMap`.

Add more languages by either:

1. Depending on a third-party `yororen-ui-locale-<tag>` crate and
   calling its `translation_map()` from `I18n::load_translations`.
2. Authoring your own `TranslationMap` directly and merging it into
   the active `I18n` via `I18n::merge_translations`.

## Supported languages

Languages whose plural + direction logic ships in
`crates/yororen-ui-core/src/i18n/translate.rs` + `locale.rs`:

| Code | Language | RTL | Plural logic |
|---|---|---|---|
| en / en-US / en-GB | English | no | one / other |
| zh / zh-CN / zh-TW | Chinese | no | other only |
| ja | Japanese | no | other only |
| ko | Korean | no | other only |
| ar | Arabic | yes | six forms |
| he | Hebrew | yes | inherits `ar` RTL, en plural |
| fa | Persian | yes | RTL |
| ur | Urdu | yes | RTL |
| fr / pt / it / es / ca / gl | Romance | no | one / other |
| de / nl / sv / da / no / fi / et / el | Germanic | no | one / other |
| pl / cs / sk / sl / uk / ru / bg / sr / hr | Slavic | no | one / few / other |
| ro / hu | Romanian / Hungarian | no | one / few / other |

Other languages use the English fallback for plural rules; add a
custom `TranslationMap` to extend as needed.

## Best practices

1. **Always provide explicit placeholders** on components that
   default to one. The v0.3 default placeholders are no longer
   auto-derived from a hardcoded table.
2. **Use positional `{}` placeholders**, not the legacy `{name}`
   form. The runtime parser is non-greedy and ignores anything
   between `{` and `}`, treating each `{}` as the next positional
   slot.
3. **Always pair a non-en locale with an `en` fallback** so a
   partial catalog doesn't leak raw `common.cancel` keys into the
   UI. Use `I18n::with_locale_fallback(current, en)`.
4. **Use the `rtl::*` helpers** for any direction-sensitive style.
   Never call `.left_*` / `.right_*` directly on a custom div.
5. **Layer app strings on top of framework strings.** Framework
   strings ship in the locale crates; your app strings merge via
   `I18n::merge_translations(locale, app_map)` so the framework's
   `common.save` continues to resolve.

## Related pages

- [Design-Three-Layer-Architecture](Design-Three-Layer-Architecture)
  — i18n lives in the headless layer; renderers don't change strings.
- [Design-Accessibility](Design-Accessibility) — `cx.i18n()` is
  a global like any other.
- [Theming](Guide-Theming) — themes are JSON; locales are JSON.
