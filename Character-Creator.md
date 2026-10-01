# Character Creator

> What this covers: the guided creation wizard, Quick Build, and how players run it.

## Opening it
Three ways, all equivalent:
- The **Create Character** macro (FLAIL Macros compendium → hotbar).
- The **Create Character** button on the **Actors** sidebar header.
- The console/API: `game.flail.createCharacter()`.

## The steps
1. **Identity** — name (with a **random-name** button) and portrait. If **Tokenizer** is installed, clicking the portrait opens it (Shift-click forces the plain file picker).
2. **Class** — pick from the [[eight classes|Classes]]; the card previews hit points, armour, weapon specialty and special skills.
3. **Attributes** — click **Roll**: `3d6` keeping the two highest (a value of 2–12) for STR, DEX, CHA, INT, LUCK, in order. The kept dice are highlighted and the dropped one greyed. You may then **swap two scores** (with Undo). There is **no reroll** — FLAIL is roll-once.
4. **Background** — opens the [[Background Picker|Backgrounds]].
5. **Class options** — opens your sheet's **Class** tab, where the per-class pickers live (talents, master, religion, gadgets, etc.).
6. **Starting gear** — opens the [[Starting Gear Wizard|Starting-Gear]].
7. **Review → Finish** — a summary, then your sheet opens.

## Quick Build
The **Quick Build** button on the first step rolls a complete level-1 character in one click: choose a class or let it pick at random, attributes rolled with the highest auto-placed in the class's key attribute, and a random class-appropriate background. Finish class picks and gear on the sheet.

## Players without "Create Actors" permission
The creator detects whether you can create actors. If you can't, it asks an **online GM's** client to mint the character (owned by you) over the system socket. If no GM is connected it tells you to try again when one is. GMs can also grant *Create New Actors* in **Configure Permissions** to let players create directly.

_See also: [[The Character Sheet|The-Character-Sheet]] · [[Backgrounds]] · [[Starting Gear|Starting-Gear]]_
