# Yororen UI Wiki

> **Heads up — v0.3 is a breaking release.** Yororen UI is now a Cargo
> **workspace** (`yororen-ui-core` + `yororen-ui-theme-system` +
> `yororen-ui` meta-crate) with **design tokens** and a slimmer
> `IconName`. Existing apps upgrade with a one-line bootstrap change
> (`theme_system::install`) plus a handful of icon renames. See
> [`MIGRATION.md`](../../MIGRATION.md) and the
> [v0.3 changelog entry](Changelog#v03-2026-06-02--breaking-release).

Welcome to Yororen UI.

This wiki documents Yororen UI’s design philosophy, recommended usage patterns, and the
available Components and Widgets.

## Getting started

- [Quick start](Guide-Quick-Start)
- [Recommended practices](Guide-Recommended-Practices)
- [Composing UI (common patterns)](Guide-Composing-UI)
- [Agent Skills (install)](Agent-Skills)

## Recipes

Practical end-to-end examples you can copy and adapt:

- [Settings form (Form + inputs + validation)](Guide-Recipes-Settings-Form)
- [Search + results list (SearchInput + VirtualList)](Guide-Recipes-VirtualList-Search)
- [Context menu on a list row (ContextMenuTrigger + Popover)](Guide-Recipes-ContextMenu)
- [Tree row (VirtualRow + ListItem + Disclosure)](Guide-Recipes-ListTreeRow)

## Design

- [Design logic](Design-Logic)
- [Virtualization (VirtualList / VirtualRow)](Design-Virtualization)
- [Keyed state (key / id)](Design-Keyed-State)
- [Layout rules (ListItem and sizing)](Design-Layout-Rules)

## Reference

- [Components](Components)
- [Widgets](Widgets)
- [Changelog / release notes](Changelog)
