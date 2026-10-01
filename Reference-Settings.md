# Reference: System Settings

> What this covers: the system's registered settings and a few useful `game.flail` calls.

## Settings
The system registers world settings for version-gating its bundled content (compendia, rolltables, macros) and for persistent state such as the **potion recipe book**. Most are managed automatically; you won't normally touch them.

## `game.flail` API
A small public API (used by the companion module and handy from the console):
- `game.flail.createCharacter()` — open the character creator.
- `game.flail.rollHiring()` — open the hiring-availability roller.
- `game.flail.rollSave(actor, attribute, options)` — roll a save.
- `game.flail.rollAttack(actor, weapon, options)` — roll a To Hit.
- `game.flail.triggerSheetAction(actor, actionName, data, eventOptions)` — fire any sheet action.
- `game.flail.resyncCombatTrees()` — force-rebuild the Combat Trees compendium.

_See also: [[Tips & Shortcuts|Tips-and-Shortcuts]] · [[Troubleshooting & FAQ|Troubleshooting-and-FAQ]]_
