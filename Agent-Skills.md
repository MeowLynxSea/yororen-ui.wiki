# Agent Skills

This page explains how to install the Yororen UI Agent Skills into your local Codex setup.

These skills are intended for **end users** who build apps with `gpui` + `yororen_ui`.
They are **not** intended for contributing to the `yororen-ui` library itself.

## What you get

The skills are split into small modules so the agent loads only what it needs:

- `yororen-ui-user`: Router + output standards (when to use which module)
- `yororen-ui-app-core`: App bootstrap (assets/theme/i18n/window) and project layout
- `yororen-ui-state-inputs`: State + forms + modals + input best practices (avoid TextInput sync loops)
- `yororen-ui-recipes`: End-to-end examples based on the demos (especially `crates/yororen-ui-demos/todolist`)

## Prerequisites

- You have Codex installed and a local Codex home directory (commonly `~/.codex`).
- Your Rust app uses Yororen UI as a dependency, for example:

```toml
[dependencies]
yororen_ui = "0.3"
```

Or from GitHub:

```toml
[dependencies]
yororen_ui = { git = "https://github.com/MeowLynxSea/yororen-ui.git", tag = "v0.3.0" }
```

## Install

1) Get the skill folders

Option A (recommended): clone the Yororen UI repo locally and copy from this repo

- In this repo, the skills live under `codex-skills/`.

2) Copy skills into your Codex home

Copy these folders into `~/.codex/skills/`:

- `yororen-ui-user/`
- `yororen-ui-app-core/`
- `yororen-ui-state-inputs/`
- `yororen-ui-recipes/`

Resulting layout:

```
~/.codex/skills/
  yororen-ui-user/
  yororen-ui-app-core/
  yororen-ui-state-inputs/
  yororen-ui-recipes/
```

3) Restart / refresh

- Restart Codex (or refresh the skill list if your UI supports it).

## How to use

The skills should auto-trigger when you ask to build an app with Yororen UI / gpui.
If they do not, explicitly invoke the router skill:

- `$yororen-ui-user`

Example prompts:

- "Use yororen ui to build a beautiful counter app with i18n and theme support"
- "Build a todolist with a modal editor and form validation using yororen ui"
- "My TextInput typing is laggy; fix the state pattern"

## Notes about docs

End users typically do **not** have the repo wiki checked out.
The agent should read docs and examples from the `yororen_ui` **dependency source checkout** that Cargo already fetched.

Practical approach:

- Run `cargo metadata --format-version 1` in the app repo.
- Find the `yororen_ui` package `manifest_path`.
- Read docs/examples in that checkout (`README.md`, `crates/yororen-ui-demos/todolist/`, and `src/component/text_input.rs` in the core crate).

