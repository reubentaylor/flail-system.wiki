# Troubleshooting & FAQ

> What this covers: common snags and fixes.

**A player can't create a character ("couldn't create actors").**
Players need the *Create New Actors* permission, or a GM online — the creator proxies creation through a connected GM. If no GM is connected it will say so; have your GM join, then retry. Grant the permission under **Game Settings → Configure Permissions** to let players create directly. See [[Character Creator|Character-Creator]].

**The portrait doesn't open Tokenizer.**
Make sure Tokenizer is installed and enabled. The system supports both **Tokenizer 2** (`tokenizer-2`) and the original (`vtta-tokenizer`). **Shift-click** always falls back to Foundry's file picker. If it still won't open, press **F12** and check the console for a `FLAIL | Tokenizer …` line.

**A compendium looks empty or out of date.**
Compendia build for a **GM** on load, only when their bundled version changed. Reload the world as GM. Some packs expose a force-resync via `game.flail` (e.g. `game.flail.resyncCombatTrees()`).

**Foundry doesn't offer an update.**
The in-app updater compares the installed `version` against the manifest URL, which serves the **latest GitHub release**. If no release is published for the new version, update manually (overwrite the system folder). See [[Installation & Updating|Installation-and-Updating]].

**A hireling vanished.**
A failed morale save makes a hireling flee (they're unlinked and take carried/stashed gear), and unpaid allowances with no funds can dismiss them. See [[Hirelings]].

_See also: [[Installation & Updating|Installation-and-Updating]] · [[Reference: Settings|Reference-Settings]]_
