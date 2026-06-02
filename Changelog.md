# Changelog / release notes

This project currently tracks changes via git history.

## v0.3 (2026-06-02) — Breaking release

> ⚠️ **v0.3 is a breaking release.** See
> [`MIGRATION.md`](../../MIGRATION.md) for the full list of changes
> and a step-by-step upgrade guide.

### Highlights

- **Workspace split** — `yororen-ui` is now a Cargo workspace:
  - `yororen-ui-core` (headless primitives, animation, a11y, RTL, i18n
    mechanism, embedded `en` / `zh-CN` / `ar` JSONs, 13 universal icons).
  - `yororen-ui-theme-system` (the default neutral light/dark palette,
    with `theme_system::install`, `theme_system::light()`,
    `theme_system::dark()`, `theme_system::themeset()`).
  - `yororen-ui` (meta-crate that re-exports the two above — same
    surface area as v0.2, just organized differently).
- **Design tokens** — every `Theme` now carries a `DesignTokens` struct
  (`tokens.sizes`, `tokens.radii`, `tokens.spacing`, `tokens.typography`,
  `tokens.motion`, `tokens.control.<component>`) replacing all
  hardcoded `px(...)` literals in component code. Defaults are pinned
  to the v0.2 pixel values, so existing apps see no visual change.
- **Theme validation** — `yororen_ui::theme::validate(&theme)` returns
  a list of `Issue`s (contrast, switch geometry, motion opacities).
  Ship this in CI for custom themes.
- **Icon API** — `IconName` was narrowed to 13 universal variants. The
  5 app-specific variants (`Microsoft`, `Minecraft`, `Modpack`,
  `Server`, `PingIndicator`) were removed; load them via
  `IconPath::External("icons/your.svg")` instead.
- **i18n split** — locale data is no longer monolithic. Core keeps the
  i18n **mechanism** (`I18n`, `Locale`, `TextDirection`, `Translate`,
  `cx.t()`, formatters) plus 3 embedded JSONs. The legacy 9-language
  `DefaultPlaceholders` helper is treated as deprecated — pass
  `.placeholder(...)` explicitly or depend on a `yororen-ui-locale-*`
  package.
- **Demo relocation** — `demo/<name>/` → `crates/yororen-ui-demos/<name>/`.
  Six demos: `counter`, `todolist`, `file_browser`, `popover_placement`,
  `toast_notification`, `tree_expanded`.
- **CI** — new GitHub Actions workflow runs `cargo check`,
  `cargo clippy --strict`, `cargo fmt --check`, and tests on every PR.
- **Tree flex-row regression fix** — the `display: flex` regression
  caused by `flex_row()` only setting `flex-direction` (not `display`)
  is fixed in `TreeItem`; new code should always pair `.flex_row()`
  with `.flex()` (or use `.h_flex()` / `.v_flex()`).

### What doesn't change

- `cx.theme()` / `ActiveTheme` API — same shape.
- `cx.i18n()` / `cx.t(key)` / `cx.t_with_args(key, args)` — unchanged.
- `cx.tn!(key, n = N)` macro — unchanged.
- `TextDirection`, `Locale`, `I18n::with_embedded(...)` — unchanged.
- All component prop names, all `IconName` variants listed in
  `Component-Icon`, and the `assets::UiAsset` / `CompositeAssetSource`
  helpers — unchanged.

### Migration TL;DR

```toml
# Cargo.toml
[dependencies]
yororen-ui = "0.3"
yororen-ui-theme-system = "0.3"   # only if you use the preset theme
```

```rust
use yororen_ui::theme_system;
theme_system::install(cx, cx.window_appearance());
```

…and replace the 5 removed `IconName` variants with
`IconPath::External("icons/<name>.svg")`. That's it for most users.

## Changes (2025-02-14)

### ID System Improvements

- **Auto-generated IDs**: Components now automatically generate unique UUID-based IDs (e.g., `ui:text-input:a1b2c3d4-...`) when no ID is provided via `.id()`. This prevents runtime panics and ID collisions.
- **Recommended practice**: While IDs are now auto-generated, it is still recommended to provide stable IDs using `.id()` for components that manage state, as auto-generated IDs change on each render.

## Breaking changes (2025-02-13)

### ID System Changes

- **Removed automatic ID generation**: Components no longer automatically generate IDs using `Location::caller()`. This was causing issues in virtualized lists where IDs would collide.
- **Components requiring explicit IDs**: The following components now require an explicit `.id(...)` call and will panic if rendered without one:
  - TextInput, Select, Checkbox, Radio, RadioGroup, Switch, Slider
  - SearchInput, PasswordInput, TextArea, NumberInput
  - FilePathInput, ComboBox, KeybindingInput
  - DropdownMenu, ToggleButton, SplitButton
- **Optional IDs**: Other components (Button, Card, Badge, etc.) now have optional IDs - provide one only if needed for state management.

### New Features

- **TextInput.max_length()**: New method to limit input characters.
- **Modal.closable() / on_close()**: New methods to show close button and handle close events.
- **constants.rs**: New module with named constants for animation durations and timing values.

### Migration

Before:
```rust
// This would generate different IDs on each render
text_input().placeholder("Name")
```

After:
```rust
// Explicit ID required for stateful components
text_input().id("username").placeholder("Name")
```
