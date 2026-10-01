# Installation & Updating

> What this covers: installing the FLAIL system in Foundry, and updating it to a new version.

## Requirements
- **Foundry VTT v13** (minimum) — verified on **v14**.
- No mandatory third-party modules. Optional: **Tokenizer** (portrait/token art) and the **Token Action HUD FLAIL** companion module.

## Install from manifest (recommended)
1. Foundry **Setup → Game Systems → Install System**.
2. Paste the manifest URL into **Manifest URL**:
   ```
   https://github.com/reubentaylor/flail-system/releases/latest/download/system.json
   ```
3. Click **Install**. Create or launch a world with **FLAIL!** as its system.

## Install from a zip (manual)
1. Download `flail.zip` for the version you want.
2. Extract it so the `flail/` folder sits inside your Foundry **`Data/systems/`** directory (final path: `…/Data/systems/flail/system.json`).
3. Restart Foundry.

## Updating
- **Manifest installs:** Foundry's **Game Systems** list shows an *Update* when a newer release is published. Click it.
- **Manual installs:** close the world, overwrite the files in `…/Data/systems/flail/` with the new `flail/` contents, relaunch. Foundry reads the new version from `system.json`; any data migrations run automatically on load.

> First load as GM creates the bundled compendia and macros — see [[What Gets Installed|What-Gets-Installed]].

_See also: [[What Gets Installed|What-Gets-Installed]] · [[Troubleshooting & FAQ|Troubleshooting-and-FAQ]]_
