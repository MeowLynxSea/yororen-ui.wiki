# Components

> **v0.3:** Components are unchanged at the API level. Internally every
> one of them now reads geometry / typography / motion from
> `cx.theme().tokens` instead of hardcoded `px(...)` values — see
> `Guide-Theming` for the new `DesignTokens` namespaces, and the
> [v0.3 changelog](Changelog#v03-2026-06-02--breaking-release) for the
> upgrade story.

This is an index of Components exposed by `yororen_ui::component`.

Each component has a dedicated page with example code.

Components are the lowest-level UI building blocks in Yororen UI:

- They focus on consistent visuals and small, composable APIs.
- Some components may own small pieces of UI state (cursor/selection, open menus, toggles).
- Higher-level behavior (virtualization control, window chrome, app-level overlays) belongs in
  `Widgets`.

## Keyed state and identity

Many GPUI behaviors are stored against an `ElementId`.

- If a component exposes `key(...)`, it is an alias of `id(...)`.
- Use `key(...)` (stable identity) in lists, reordering UIs, and virtualization.

See: `Design-Keyed-State`.

## One-time registration

Some components require one-time registration (keybindings, text input plumbing).

Call `yororen_ui::component::init(cx)` once during app startup.

See: `Guide-Quick-Start`.

## Picking the right component

- `Select` vs `ComboBox`: use `Select` for small option sets; use `ComboBox` for large sets that
  benefit from search.
- `Checkbox` vs `Switch`: both are boolean toggles; use `Switch` for settings-style toggles.
- `Button` vs `ClickableSurface`: use `Button` for semantic actions; use `ClickableSurface` to make
  an existing layout clickable.

## Foundation / Primitives

- [Label](Component-Label)
- [Text](Component-Text)
- [Heading](Component-Heading)
- [Icon](Component-Icon)
- [Image](Component-Image)
- [Avatar](Component-Avatar)
- [Badge](Component-Badge)
- [Card](Component-Card)
- [Tag](Component-Tag)
- [Divider](Component-Divider)
- [Spacer](Component-Spacer)

## Interaction

- [ClickableSurface](Component-ClickableSurface)
- [FocusRing](Component-FocusRing)
- [Tooltip](Component-Tooltip)
- [ContextMenuTrigger](Component-ContextMenuTrigger)
- [DragHandle](Component-DragHandle)

## Buttons

- [Button](Component-Button)
- [IconButton](Component-IconButton)
- [ToggleButton](Component-ToggleButton)
- [SplitButton](Component-SplitButton)
- [ButtonGroup](Component-ButtonGroup)
- [ShortcutHint](Component-ShortcutHint)

## Inputs

- [Form](Component-Form)
- [TextInput](Component-TextInput)
- [PasswordInput](Component-PasswordInput)
- [TextArea](Component-TextArea)
- [SearchInput](Component-SearchInput)
- [ComboBox](Component-ComboBox)
- [Slider](Component-Slider)
- [NumberInput](Component-NumberInput)
- [KeybindingInput](Component-KeybindingInput)
- [FilePathInput](Component-FilePathInput)
- [TextEditState](Component-TextEditState)
- [Checkbox](Component-Checkbox)
- [Radio](Component-Radio)
- [RadioGroup](Component-RadioGroup)
- [Switch](Component-Switch)
- [Select](Component-Select)

## List / Data

- [Disclosure](Component-Disclosure)
- [ListItem](Component-ListItem)
- [Tree](Component-Tree)
- [VirtualRow](Component-VirtualRow)

## Overlays

- [Popover](Component-Popover)
- [DropdownMenu](Component-DropdownMenu)
- [Modal](Component-Modal)
- [Toast](Component-Toast)

## Progress / Status

- [Spinner](Component-Spinner)
- [ProgressBar](Component-ProgressBar)
- [ProgressCircle](Component-ProgressCircle)
- [Skeleton](Component-Skeleton)
- [EmptyState](Component-EmptyState)

## Utilities

- [Helpers](Component-Helpers) - Common utility functions for components
