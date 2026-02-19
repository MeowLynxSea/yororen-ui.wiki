# Internationalization (i18n)

The internationalization framework provides multi-language support for UI components, including translation system, plural forms handling, number/date formatting, and RTL (right-to-left) layout support.

## Core Concepts

### Locale

`Locale` represents a language environment, following the BCP 47 standard:

```rust
use yororen_ui::i18n::Locale;

// Create a locale
let locale = Locale::new("zh-CN").unwrap();
let locale = Locale::new("en").unwrap();
let locale = Locale::new("ar").unwrap(); // RTL language
```

The `Locale` type automatically parses:
- **Language code**: `en`, `zh`, `ar`, `fr`, etc.
- **Region code**: `US`, `CN`, `GB`, etc.
- **Variant**: `Hans` (Simplified), `Hant` (Traditional), etc.

### TextDirection

Text direction enum for controlling RTL/LTR layout mode:

```rust
use yororen_ui::i18n::TextDirection;

match locale.text_direction() {
    TextDirection::Ltr => { /* left-to-right layout */ }
    TextDirection::Rtl => { /* right-to-left layout */ }
}
```

RTL languages are automatically detected: `ar` (Arabic), `he` (Hebrew), `fa` (Persian), `ur` (Urdu), `yi` (Yiddish), `ps` (Pashto).

## Quick Start

### Initialize I18n

Yororen UI uses embedded JSON translation resources (located in `locales/*.json`), managed through the `I18n` global state:

```rust
use gpui::App;
use yororen_ui::i18n::{I18n, Locale};

fn init_i18n(cx: &mut App) {
    // Load all embedded locales and set the default language
    cx.set_global(I18n::with_embedded(Locale::new("en").unwrap()));
}
```

After the app starts, you can switch languages at any time:

```rust
// Switch to Arabic (RTL)
cx.set_global(I18n::with_embedded(Locale::new("ar").unwrap()));

// Switch back to Simplified Chinese
cx.set_global(I18n::with_embedded(Locale::new("zh-CN").unwrap()));
```

### Get Translations

Get translations via `I18nContext` in the App context:

```rust
use yororen_ui::i18n::I18nContext;

// Get translated string
let text = cx.t("select.placeholder");
```

---

## Translation System

### Basic Translation

Translation files use JSON format with nested key support:

```json
{
  "select": {
    "placeholder": "Select..."
  },
  "common": {
    "ok": "OK",
    "cancel": "Cancel"
  }
}
```

Use dot notation to access nested keys:

```rust
let text = cx.t("select.placeholder");  // "Select..."
let text = cx.t("common.ok");           // "OK"
```

### Translation with Placeholders

Use `{key}` as placeholders in translation text:

```rust
use std::collections::HashMap;
use yororen_ui::i18n::I18nContext;

let mut args = HashMap::new();
args.insert("name", "World");
args.insert("count", "5");

// Translation file: "greeting": "Hello {name}, you have {count} items"
let text = cx.t_with_args("greeting", &args);
// Result: "Hello World, you have 5 items"
```

### Plural Forms

Translation files support plural forms (following CLDR rules):

```json
{
  "items": {
    "one": "{count} item",
    "other": "{count} items"
  }
}
```

```rust
// Automatically selects the correct plural form based on count
let text = cx.tn!("items", n = 5);  // "5 items"
let text = cx.tn!("items", n = 1);  // "1 item"
```

---

## Number and Currency Formatting

### Number Formatting Basics

`NumberFormatter` automatically selects appropriate formats based on locale:

```rust
use yororen_ui::i18n::{NumberFormatter, Locale};

let formatter = NumberFormatter::new(Locale::new("en").unwrap());
formatter.format_decimal(1234.5);   // "1,234.5"

let fr_formatter = NumberFormatter::new(Locale::new("fr").unwrap());
fr_formatter.format_decimal(1234.5);  // "1 234,5"

let ar_formatter = NumberFormatter::new(Locale::new("ar").unwrap());
ar_formatter.format_decimal(1234.5);  // "١٬٢٣٤٫٥" (Arabic-Indic digits)
```

### Formatting Options

Customize formatting behavior via `NumberFormatOptions`:

```rust
use yororen_ui::i18n::{NumberFormatter, Locale, NumberFormatOptions};

let formatter = NumberFormatter::new(Locale::new("en").unwrap());

let options = NumberFormatOptions {
    min_fraction_digits: Some(2),
    max_fraction_digits: Some(2),
    use_grouping: true,
    currency: None,
    currency_as_suffix: None,
    currency_display: CurrencyDisplay::default(),
};

formatter.format_decimal_with_options(1000.0, &options);  // "1,000.00"
```

### Currency Formatting

Currency formatting supports multiple display styles and localization:

```rust
use yororen_ui::i18n::{NumberFormatter, Locale, CurrencyDisplay};

// Symbol display
let formatter = NumberFormatter::new(Locale::new("en").unwrap());
formatter.format_currency(99.99, "USD");   // "$ 99.99"
formatter.format_currency(99.99, "EUR");   // "€ 99.99"
formatter.format_currency(99.99, "JPY");   // "¥99" (JPY has no decimals)

// Code display
let options = NumberFormatOptions {
    currency: Some("USD"),
    currency_display: CurrencyDisplay::Code,
    ..Default::default()
};
formatter.format_with_options(100.0, &options);  // "USD 100.00"

// Localized currency names
let zh_formatter = NumberFormatter::new(Locale::new("zh").unwrap());
zh_formatter.format_currency(100.0, "USD");  // "$ 100.00"
zh_formatter.format_currency(100.0, "EUR");  // "€ 100.00"

let ar_formatter = NumberFormatter::new(Locale::new("ar").unwrap());
ar_formatter.format_currency(100.0, "SAR");  // "١٠٠ ر.س" (Saudi Riyal localized)
```

#### Currency Symbol Position

Different languages have different conventions for currency symbol placement:

```rust
// Euro is prefixed in English, suffixed in French/German
let en_formatter = NumberFormatter::new(Locale::new("en").unwrap());
en_formatter.format_currency(100.0, "EUR");  // "€ 100.00"

let fr_formatter = NumberFormatter::new(Locale::new("fr").unwrap());
fr_formatter.format_currency(100.0, "EUR");   // "100,00 €"

// Specify position manually
let options = NumberFormatOptions {
    currency: Some("USD"),
    currency_as_suffix: Some(true),  // Force suffix
    ..Default::default()
};
formatter.format_with_options(100.0, &options);  // "100.00 $"
```

#### Supported Currencies

| Currency Code | Symbol | Localized Example |
|--------------|--------|-------------------|
| USD | $ | $100.00 |
| EUR | € | €100.00 |
| GBP | £ | £100.00 |
| JPY | ¥ | ¥99 |
| CNY | ¥ | ¥100.00 |
| KRW | ₩ | ₩100 |
| INR | ₹ | ₹100.00 |
| RUB | ₽ | ₽100.00 |
| SAR | ر.س / SAR | ١٠٠ ر.س |

### Percentage Formatting

```rust
let formatter = NumberFormatter::new(Locale::new("en").unwrap());
formatter.format_percent(0.75);   // "75%"
formatter.format_percent(0.123);  // "12.3%"
```

### Locale-Specific Number Display

Different languages use different digit shapes and separators:

| Language | Number Example | Decimal | Thousands |
|----------|---------------|---------|-----------|
| English | 1,234.56 | . | , |
| French | 1 234,56 | , | space |
| German | 1.234,56 | , | . |
| Arabic | ١٬٢٣٤٫٥٦ | ٫ | ٬ |

Arabic also automatically converts Latin digits to Arabic-Indic digits:

```rust
let ar_formatter = NumberFormatter::new(Locale::new("ar").unwrap());
ar_formatter.format_decimal(1234567.89);
// Result: "١٬٢٣٤٫٥٦٧٫٨٩"
```

---

## Date and Time Formatting

### Basic Formatting

```rust
use yororen_ui::i18n::{DateTimeFormatter, Locale};

let formatter = DateTimeFormatter::new(Locale::new("en").unwrap());
let timestamp = 1704067200; // 2024-01-01 00:00:00 UTC

formatter.format_date(timestamp);      // "2024-01-01"
formatter.format_time(timestamp);     // "00:00"
formatter.format_datetime(timestamp); // "2024-01-01 00:00"
```

### Locale-Specific Date Formats

Different languages have different date formats:

```rust
let en_formatter = DateTimeFormatter::new(Locale::new("en").unwrap());
en_formatter.format_date(timestamp);  // "2024-01-01"

let zh_formatter = DateTimeFormatter::new(Locale::new("zh").unwrap());
zh_formatter.format_date(timestamp);  // "2024年01月01日"

let ja_formatter = DateTimeFormatter::new(Locale::new("ja").unwrap());
ja_formatter.format_date(timestamp);  // "2024年01月01日"

let de_formatter = DateTimeFormatter::new(Locale::new("de").unwrap());
de_formatter.format_date(timestamp);  // "01.01.2024"

let fr_formatter = DateTimeFormatter::new(Locale::new("fr").unwrap());
fr_formatter.format_date(timestamp);  // "01/01/2024"
```

### Using the Combined Formatter

`Formatter` combines number and date/time formatting:

```rust
use yororen_ui::i18n::{Formatter, Locale};

let formatter = Formatter::new(Locale::new("en").unwrap());

formatter.format_number(1234.5);        // "1,234.5"
formatter.format_currency(99.99, "USD"); // "$ 99.99"
formatter.format_date(timestamp);        // "2024-01-01"
```

---

## RTL Support

Yororen UI provides complete RTL (right-to-left) layout support for Arabic, Hebrew, and other RTL languages.

### RTL Layout Helper Functions

The `yororen_ui::rtl` module provides a set of helper functions to easily implement RTL layouts:

```rust
use yororen_ui::i18n::{TextDirection, I18nContext};
use yororen_ui::rtl::{
    text_align_start,
    text_align_end,
    flip_left_right,
    is_row_reverse,
    place_start,
    place_end,
};

// Get current text direction
let direction = cx.i18n().text_direction();
```

#### Text Alignment

```rust
// Returns correct start alignment based on text direction
let align = text_align_start(direction);
// LTR: TextAlign::Left
// RTL: TextAlign::Right

// Returns correct end alignment based on text direction
let align = text_align_end(direction);
// LTR: TextAlign::Right
// RTL: TextAlign::Left
```

#### Flipping Directional Elements

```rust
// Flip left/right icons in RTL mode (e.g., forward/back arrows)
let icon = flip_left_right(direction, "chevron-right", "chevron-left");
```

#### Layout Direction

```rust
// Returns whether row direction should be reversed
let reversed = is_row_reverse(direction);
// Used for flex-direction in flex layouts
```

#### Absolute Positioning

```rust
// Place element at logical start position
place_start(&mut style, direction, px(10.0));
// RTL: style.inset.right = 10px
// LTR: style.inset.left = 10px

// Place element at logical end position
place_end(&mut style, direction, px(10.0));
// RTL: style.inset.left = 10px
// LTR: style.inset.right = 10px
```

### RTL Layout Principles

When RTL mode is enabled, the UI should follow these principles:

1. **Horizontal Layout Mirroring**
   - `flex-start` ↔ `flex-end` (and vice versa)
   - Left margin → Right margin
   - Right margin → Left margin

2. **Text Alignment**
   - Default right alignment
   - Use `text_align_start()` and `text_align_end()` helper functions

3. **Icon Flipping**
   - Directional icons (arrows, navigation icons) need horizontal flipping
   - Use `flip_left_right()` helper function

4. **Input Direction**
   - Text input flows from right to left

5. **Scrollbars**
   - Vertical scrollbars appear on the left side

### Detecting RTL at Runtime

```rust
use yororen_ui::i18n::I18nContext;

// Check if currently in RTL mode
let is_rtl = cx.i18n().is_rtl();

// Get text direction
let direction = cx.i18n().text_direction();
```

---

## Component Integration

### Using the localized() Method

Components with i18n support provide a `.localized()` method that automatically uses translation placeholders:

```rust
use yororen_ui::component::{select, combo_box, file_path_input, keybinding_input};

// Select component
select()
    .id("my-select")
    .options(vec![...])
    .localized()  // Use translation placeholders

// ComboBox component
combo_box()
    .id("my-combobox")
    .options(vec![...])
    .localized()

// FilePathInput
file_path_input()
    .id("my-file")
    .localized()

// KeybindingInput
keybinding_input()
    .id("my-keybinding")
    .localized()
```

### Runtime Language Switching

```rust
use yororen_ui::i18n::{Locale, I18nContext};

// Switch language
cx.i18n().set_locale(Locale::new("zh-CN").unwrap());

// Get current language info
let locale = cx.i18n().locale();
let is_rtl = cx.i18n().is_rtl();
```

---

## Translation Resource Files

### File Location

Translation files are stored in the `locales/` directory at the repository root:

```
locales/
├── en.json    # English (default)
├── zh-CN.json # Simplified Chinese
├── zh-TW.json # Traditional Chinese
├── ja.json    # Japanese
├── ko.json    # Korean
├── fr.json    # French
├── de.json    # German
├── es.json    # Spanish
├── ar.json    # Arabic (RTL)
└── he.json    # Hebrew (RTL)
```

### Translation File Format

```json
{
  "select": {
    "placeholder": "Select...",
    "no_results": "No results found"
  },
  "combobox": {
    "placeholder": "Select...",
    "search_placeholder": "Search...",
    "no_results": "No results"
  },
  "common": {
    "ok": "OK",
    "cancel": "Cancel",
    "close": "Close",
    "save": "Save",
    "delete": "Delete"
  },
  "validation": {
    "required": "This field is required",
    "invalid_email": "Invalid email address",
    "min_length": "Must be at least {min} characters"
  },
  "items": {
    "one": "{count} item",
    "other": "{count} items"
  }
}
```

### Nested Structure

Multi-level nested structures are supported:

```json
{
  "dialog": {
    "confirm": {
      "title": "Confirm Action",
      "message": "Are you sure you want to proceed?",
      "yes": "Yes, proceed",
      "no": "No, cancel"
    }
  }
}
```

Usage:

```rust
cx.t("dialog.confirm.title");     // "Confirm Action"
cx.t("dialog.confirm.message");   // "Are you sure..."
cx.t("dialog.confirm.yes");       // "Yes, proceed"
```

---

## Supported Languages

Currently supported languages and their features:

| Code | Language | RTL | Number Format | Date Format |
|------|----------|-----|---------------|-------------|
| en | English | No | 1,234.56 | 2024-01-01 |
| en-US | English (US) | No | 1,234.56 | 01/01/2024 |
| en-GB | English (UK) | No | 1,234.56 | 01/01/2024 |
| zh-CN | Simplified Chinese | No | 1,234.56 | 2024年01月01日 |
| zh-TW | Traditional Chinese | No | 1,234.56 | 2024年01月01日 |
| ja | Japanese | No | 1234.56 | 2024年01月01日 |
| ko | Korean | No | 1,234.56 | 2024-01-01 |
| ar | Arabic | Yes | ١٬٢٣٤٫٥٦ | 01/01/2024 |
| he | Hebrew | Yes | 1,234.56 | 01/01/2024 |
| fr | French | No | 1 234,56 | 01/01/2024 |
| de | German | No | 1.234,56 | 01.01.2024 |
| es | Spanish | No | 1.234,56 | 01/01/2024 |
| ru | Russian | No | 1 234,56 | 01.01.2024 |

---

## Related Topics

- [Theming](Guide-Theming) - Theme system
- [Accessibility](Design-Accessibility) - Accessibility
