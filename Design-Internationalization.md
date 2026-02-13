# Internationalization (i18n)

国际化框架为 UI 组件提供多语言支持，包括翻译系统、复数形式处理、数字/日期格式化和 RTL (从右到左) 布局支持。

## 核心概念

### Locale

`Locale` 表示一个语言环境，遵循 BCP 47 标准：

```rust
use yororen_ui::i18n::Locale;

// 创建 locale
let locale = Locale::new("zh-CN").unwrap();
let locale = Locale::new("en").unwrap();
let locale = Locale::new("ar").unwrap(); // RTL 语言
```

### TextDirection

文本方向枚举，用于控制布局的 RTL/LTR 模式：

```rust
use yororen_ui::i18n::TextDirection;

match locale.text_direction() {
    TextDirection::Ltr => { /* 从左到右布局 */ }
    TextDirection::Rtl => { /* 从右到左布局 */ }
}
```

## 翻译系统

### 基本翻译

通过 `I18nContext` 在 App 上下文中获取翻译：

```rust
use yororen_ui::i18n::I18nContext;

// 获取翻译字符串
let text = cx.t("select.placeholder");
```

### 带占位符的翻译

```rust
use std::collections::HashMap;
use yororen_ui::i18n::I18nContext;

let mut args = HashMap::new();
args.insert("name", "World");
args.insert("count", "5");

let text = cx.t_with_args("greeting", &args);
```

### 复数形式

翻译文件支持复数形式：

```json
{
  "items": {
    "one": "{count} item",
    "other": "{count} items"
  }
}
```

使用 `tn!` 宏获取复数形式：

```rust
// 自动根据数量选择正确的复数形式
let text = cx.tn!("items", n = 5);
```

## 格式化

### 数字格式化

```rust
use yororen_ui::i18n::Formatter;

let formatter = Formatter::new(locale);

// 数字
formatter.format_number(1234.5);  // "1,234.5" (en) 或 "1 234,5" (fr)

// 货币
formatter.format_currency(99.99, "USD");  // "$99.99"

// 百分比
formatter.format_percent(0.75);  // "75%"
```

### 日期时间格式化

```rust
// 时间戳 (秒)
let timestamp = 1704067200;

formatter.format_date(timestamp);    // "2024-01-01" (en), "2024年01月01日" (zh)
formatter.format_time(timestamp);    // "14:30"
formatter.format_datetime(timestamp); // "2024-01-01 14:30"
```

## 组件集成

### 使用 localized() 方法

支持 i18n 的组件提供 `.localized()` 方法：

```rust
use yororen_ui::component::{select, combo_box, file_path_input, keybinding_input};

// Select 组件
select()
    .id("my-select")
    .options(vec![...])
    .localized()  // 使用翻译占位符

// ComboBox 组件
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

### 运行时语言切换

```rust
use yororen_ui::i18n::Locale;

// 切换语言
cx.i18n().set_locale(Locale::new("zh-CN").unwrap());

// 获取当前语言信息
let locale = cx.i18n().locale();
let is_rtl = cx.i18n().is_rtl();
```

## RTL 支持

### 主题中的 RTL 配置

`Theme` 结构体包含 `text_direction` 字段：

```rust
let theme = cx.theme();

// 检查 RTL 模式
if theme.is_rtl() {
    // 应用 RTL 布局样式
}
```

### RTL 布局原则

当启用 RTL 模式时：

1. **水平布局镜像**: `flex-start` 和 `flex-end` 交换
2. **文本对齐**: 默认右对齐
3. **图标翻转**: 方向性图标需要水平翻转
4. **滚动方向**: 垂直滚动条出现在左侧

## 翻译资源文件

翻译文件存放在 `locales/` 目录：

```
locales/
├── en.json    # 英语 (默认)
├── zh-CN.json # 简体中文
├── ja.json    # 日语
└── ar.json    # 阿拉伯语
```

### 翻译文件格式

```json
{
  "select": {
    "placeholder": "Select…"
  },
  "combobox": {
    "placeholder": "Select…",
    "search_placeholder": "Search…"
  },
  "common": {
    "ok": "OK",
    "cancel": "Cancel",
    "close": "Close"
  },
  "validation": {
    "required": "This field is required",
    "invalid_email": "Invalid email address"
  }
}
```

## 支持的语言

当前支持的语言：

| 语言代码 | 语言名称 | RTL |
|---------|---------|-----|
| en | 英语 | 否 |
| en-US | 英语 (美国) | 否 |
| en-GB | 英语 (英国) | 否 |
| zh-CN | 简体中文 | 否 |
| zh-TW | 繁体中文 | 否 |
| ja | 日语 | 否 |
| ko | 韩语 | 否 |
| ar | 阿拉伯语 | 是 |
| he | 希伯来语 | 是 |
| fr | 法语 | 否 |
| de | 德语 | 否 |
| es | 西班牙语 | 否 |

## 相关主题

- [Theming](Guide-Theming) - 主题系统
- [Accessibility](Design-Accessibility) - 无障碍访问
