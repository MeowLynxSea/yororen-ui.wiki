# ShortcutHint

Renders a labelled keybinding (e.g. ⌘ S). Composed of a `label` and a list of `keys`.

## Import

```rust
use yororen_ui::headless::shortcut_hint::shortcut_hint;
```

## Minimal example

```rust
use yororen_ui::headless::shortcut_hint::shortcut_hint;

shortcut_hint("save-hint", "Save", ["Cmd", "S"], cx).render(cx)
```

## Props

There are no builder methods. The factory takes:

| Arg | Purpose |
| --- | --- |
| `id` | Stable element id. |
| `label` | Human description (e.g. "Save"). |
| `keys` | An iterator of key names (e.g. `["Cmd", "S"]`). Each becomes a separate key cap. |

## Notes

- Factory takes `(id, label, keys, _cx)`. The `keys` iterator is consumed eagerly into a `Vec<String>`.
- No state entity. No builder chain.
- `.render(cx)` returns `Stateful<Div>`.

## See also

KeybindingInput, Button, Tooltip
