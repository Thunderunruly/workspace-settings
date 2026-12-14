# Releases

**English** | [简体中文](版本记录)

## Versioning

Semantic versioning. The plugin targets DSH `0.3.0-rc.1` and declares
`engines.dsh = ">=0.3.0-rc.1 <0.4.0-0"`. Breaking DSH integrations may require a matching
plugin release even when the plugin's own behavior is unchanged.

## v1.2.1 — 2026-12-14

- All user-visible product copy is now read live from the official client locale namespaces
  (`settings.agentPreset`, `settings.permission`, `agent-team`, `chat`, `model`). The dialog
  no longer carries its own copies as the primary source, and built-in preset copy keys are
  derived from the preset id so future shipped modes resolve automatically.

## v1.2.0 — 2026-12-14

First release targeting DSH 0.3.

### Features

- The settings page now matches DSH 0.3's title/group/card layout instead of the old flat
  row list.
- Built-in mode and permission labels, and the mode menu descriptions, are read directly from
  the host's `settings.agentPreset` and `settings.permission` dictionaries. Chat mode and its
  description therefore appear with the same wording as DSH.
- Model options now come from the 0.3 `modelController` catalog.

### Fixes

- DSH 0.3 compatibility: widened `engines.dsh`, adapted projection reads to
  `getProjections`, and kept the native context-menu action working.

Install:

```sh
dsh plugin --profile <profile> add dsh-workspace-settings@1.2.0
```

## v1.1.0 — 2026-11-16

First release targeting DSH 0.2.2.

### Features

- The **Workspace settings** action is now a native workspace context-menu contribution through
  `ctx.contextMenus`; native Rename/Delete/Open-in-folder and other plugins' rows are preserved
  instead of being re-rendered by this plugin.
- New per-workspace **Enable agent teamwork** switch. It is applied to blank root Sessions via
  `agentTeams.setEnabled`, so new and reused blank Sessions inherit the workspace's choice.

### Fixes

- DSH 0.2.2 compatibility: the bundle now requires DSH `0.2.2-rc.3`, the old DOM menu
  interception is gone, and the plugin re-registers in the updated profile.

Install:

```sh
dsh plugin --profile <profile> add dsh-workspace-settings@1.1.0
```

## v1.0.3 — 2026-11-06

First npm release after 1.0.1; it rolls up the 1.0.2 model/effort and native-picker fixes.

### Fixes

- Built-in presets, permission presets, work-details levels and collapse timings are labelled
  in the active UI locale. The host roster's canonical Chinese preset names no longer leak
  into an English UI, and the inherit-global parentheses follow the locale too.
- Removed the redundant explanatory footer from the dialog.
- A workspace model and its reasoning effort are written into a blank Session immediately and
  applied to its first request.
- The workspace model menu uses the host `MenuSurface`/`MenuGroup` and the native
  `conversation.input.model.label` decorators (1017 and Qoder promotion/free chips), with
  search, a bounded height and native styling.
- The live model catalog is refreshed when the settings are opened, so per-model reasoning
  effort options stay current.

Install:

```sh
dsh plugin --profile <profile> add dsh-workspace-settings@1.0.3
```

## v1.0.2 — 2026-11-06

### Fixes

- A workspace model is now recorded as the blank Session's selected model and reasoning
  effort immediately. The composer shows both before the first request instead of keeping
  the global default until the first request header exists.
- The model field is now a native-style model picker: searchable, provider-grouped with
  sticky headings, a bounded 360px popover height, 34px rows and a selected-row check.
- Opening the workspace settings from the workspace menu or the settings page refreshes the
  live model catalog, so each model's own effort options (for example Qoder's per-model
  levels) are offered instead of a stale/global list.
- The model selection sync respects an explicit in-session pick and refreshes the live model
  catalog before applying a provider/model that the current catalog does not list.

This release was not published to npm; use 1.0.3 or the `v1.0.2` GitHub tag.

## v1.0.1 — 2026-10-29

First npm release.

### Fixes

- The workspace mode is re-asserted when the built-in new-session flow reuses a live blank
  Session and resets its preset to the requested/default one.
- Any activation of a blank Session now re-applies the stored defaults through the new
  `POST /api/workspace-settings/apply` route, covering live reuse and restored blanks.

### Packaging

- Published on npm as [`dsh-workspace-settings`](https://www.npmjs.com/package/dsh-workspace-settings).
- Added a 180×180 storefront icon for plugin listings.
- Install with `dsh plugin --profile <profile> add dsh-workspace-settings` and reload the
  window once.

## v1.0.0 — 2026-10-27

First public release.

### Features

- Workspace-scoped session defaults: Agent mode, permission preset, model, reasoning effort.
- Workspace-scoped Chat presentation: work details and collapse timing.
- Entry in each workspace row's official `...` menu (and right-click) plus a Settings page.
- Official UI primitives (`Menu`, `Modal`, `Button`, `Input`) and settings-row geometry;
  changes apply immediately, no Save/Cancel.
- Product labels for built-in presets and permissions (never raw machine keys); custom
  presets keep their own names.
- Blank/new session inheritance with explicit in-session choices preserved.
- First-request-only model override, so the session model selector stays authoritative.
- Local JSON store with atomic writes; no network and no telemetry.
- Offline host checks (`node --test test/host.check.mjs`).

### Installation

This release is installed from the repository directory:

```sh
git clone https://github.com/Thunderunruly/workspace-settings.git
```

Then install the folder through the desktop plugin manager (local bundle) or a CLI profile
(`dsh plugin --profile web add file:/path/to/workspace-settings`), and reload the window once.
See [Installation](Installation).

### Known limitations

- No native workspace-menu slot in DSH 0.2.1; the menu is re-rendered with the official
  `Menu` primitive.
- Model/effort applies to the first model request only.
- Work details / collapse timing are switched through the official global Chat preference
  while a workspace session is active (no per-session API).
- Not an official DeepSeek product.

## Upgrade notes

No migrations are required at this time. The store is normalized on load; unknown or removed
preset/permission/model values are masked until they become available again.
