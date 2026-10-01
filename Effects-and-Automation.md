# Effects & Automation

> What this covers: the shared effects framework behind chat-card buttons.

Many FLAIL abilities (spells, gadgets, creature attacks, prayers) post a **chat card** with action buttons so the table can apply outcomes consistently:

- **Apply Damage** / **Apply Heal** — apply the rolled amount to targeted/selected actors.
- **Apply Condition** / **Suppress Condition** — place or lift a condition card (see [[Conditions]]).
- **Roll Saves** — prompt targets for the relevant save.

## Scaling magnitudes
Spell and gadget magnitudes can scale with how much power was channelled — formulas use `@DICE` (dice spent) and `@SUM` (their rolled sum). For example, a spell authored with `@SUM` damage hits harder the higher you roll. Wizard miscasts auto-apply **Drained** into a free slot.

## Authoring effects (GM / designer)
Spells and gadgets carry a shared **effects editor** on their item sheets: add handlers (damage, save, heal, apply/suppress condition, passive, custom) with Foundry roll-formula magnitudes. This is how a custom spell or gadget gets the same automated chat card as the built-ins.

_See also: [[Conditions]] · [[Class: Wizard|Class-Wizard]] · [[Class: Tinkerer|Class-Tinkerer]]_
