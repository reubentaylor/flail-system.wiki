# Hirelings

> What this covers: hiring retainers, paying them, keeping them, and what happens when a patron dies.

Hirelings are retainers who join a character's expeditions. They start with **6 HP, a 6 in every attribute, eight inventory slots**, and are unequipped unless their type says otherwise. When their patron goes up a level, so do they (+1 to three attributes of choice, +1 max HP).

## Hiring availability
Run the **Hire Retainers** macro (or `game.flail.rollHiring()`):
- **Village:** roll `d20` twice. **15–20** = no one available. Rolling the **same number twice halves** that type's allowance.
- **City:** all types available.
Pick a result to spin up a hireling actor of that type, grants applied.

The 14 types (Acolyte, Armourer, Apprentice, Blacksmith, Cook, Cutpurse, Flagbearer, Guide, Healer, Knight, Picker, Porter, Torchbearer, Scholar) each have an ability and an allowance; some (Acolyte, Apprentice) only follow a particular class.

## The hireling sheet & patron link
A hireling has three tabs — **Abilities**, **Inventory** (same slot rules as a PC), **Type**. Link a patron by dragging the character onto the hireling's **Service** card, or drag the hireling onto the patron's **Hirelings** tab.

## Running them (Service card / patron's Hirelings tab)
- **Allowance** — paid at hire and the **start of each session**. Pay it from the patron's coins; with no funds, RAW the hireling leaves (you're prompted to dismiss). A **New session** button re-marks allowances due.
- **Morale** — when a hireling is ill-used, the **patron makes a CHA save**; on a fail the hireling **flees**, taking their carried & stashed gear (the system unlinks them and lists what they take).
- **Level up** — when the patron out-levels the hireling, level them up: pick three attributes for +1, +1 max HP (Apprentices also learn a new arcane spell).
- **Abilities** — Healer (cure `d6`, uses = level per day), Armourer / Blacksmith (clear one usage dot per day) are automated with a **New day** reset. Other types' abilities are narrative.

## Death → promote to a PC
If a patron dies, the player may recast their hireling as a **level-1 character of a chosen class**, keeping the hireling's attribute scores and max HP — the **Promote to character** button on the Service card does this.

_See also: [[The Character Sheet|The-Character-Sheet]] · [[GM Tools|GM-Tools]]_
