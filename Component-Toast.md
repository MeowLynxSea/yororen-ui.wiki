# Toast

A single toast primitive.

This is just the visual element (one toast). List/queue placement belongs in a widget layer.

## 适用场景

- 单条状态提示（保存成功、网络错误、同步中等）
- 由更高层（widget/app）决定堆叠位置、队列、自动消失等行为

## API

- `toast("...")`：构造器
- `kind(ToastKind)`：
  - `Neutral | Success | Warning | Error | Info`
- `icon(bool)`：是否显示左侧图标（默认 `true`）
- `wrap(bool)`：
  - 默认 `false`：**单行 + 省略号**（推荐 toast 默认行为）
  - `true`：允许换行（配合 `max_width`）
- `width(px(...))`：固定宽度
- `max_width(px(...))`：最大宽度（超过时根据 `wrap` 决定换行或省略号）
- `bg(...) / fg(...)`：覆盖默认 theme 色

## 布局行为

- 默认情况下 Toast 会根据内容自适应宽度。
  - 在 `flex_col()` 容器中，为避免被 cross-axis 拉伸，Toast 会设置 `align_self = FlexStart`。
- 当你设置 `width` 或 `max_width` 时，内部文本区域会进入可伸缩布局，以确保省略号/换行正确生效。

## Example

```rust
use yororen_ui::component::{toast, ToastKind};

let view = toast("Saved").kind(ToastKind::Success);
```

## Example: 固定宽度

```rust
use gpui::px;
use yororen_ui::component::{toast, ToastKind};

let view = toast("Fixed width")
    .kind(ToastKind::Info)
    .width(px(260.));
```

## Example: 最大宽度 + 换行

```rust
use gpui::px;
use yororen_ui::component::{toast, ToastKind};

let view = toast("A longer message that should wrap")
    .kind(ToastKind::Error)
    .max_width(px(360.))
    .wrap(true);
```
