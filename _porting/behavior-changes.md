---
title: Behavior changes
order: 13
lookup: true
---

# Behavior changes

Everything on this page compiles without an error but acts differently from the 3.0 API.

> This list may not be complete. If you find something that should be on it, please mention it in the [Discord](https://discord.gg/TRzEdrndM2).
{: .prompt-warning }

## Spells

- Overriding a method without calling `super` can drop the mana cost, spell power, sounds, or animations. [Always call `super`](/porting-4.0/3-spells/#always-call-super)
- A target spell without `CAST_RANGE` has a range of 0. [Targeted spells](/porting-4.0/5-spell-archetypes/#targeted-spells)
- A projectile spell without `PROJECTILE_SPEED` shoots at speed 1. [Projectile spells](/porting-4.0/5-spell-archetypes/#projectile-spells)
- Mana is taken after `onCast`, not before. [Spells that give or read mana](/porting-4.0/10-magic-data/#spells-that-give-or-read-mana)
- Later recasts reuse the damage, cast time, and target of the first cast. [Recast spells](/porting-4.0/5-spell-archetypes/#recast-spells)
- The cooldown after a recast always starts, even without `super.onRecastFinished`. [Recast spells](/porting-4.0/5-spell-archetypes/#recast-spells)
- An `INSTANT` spell with a custom `provideCastStartAnimation` gets the default animation a tick later. Use `provideCastFinishAnimation`.
- Cast time, cooldown, and casting move speed are read once, when the cast starts. An effect the spell gives in `onServerCastStart` is too late to change them.
- `castContext.getXRot()` and `getYRot()` are in radians.
- Cast data without `.persisted(...)` is lost when a player relogs mid-recast. [Cast data](/porting-4.0/4-cast-data/)

## Everything else

- JSON and config files that still have the 3.x attribute ids don't work. [Attributes](/porting-4.0/2-attributes-and-schools/#attributes)
- `setMana` doesn't fire `ChangeManaEvent`. [Mana](/porting-4.0/10-magic-data/#mana)
- Cast events fire for mobs and dispensers. [Events](/porting-4.0/9-events/)
- `SpellHealEvent.getEntity()` is the healed entity, not the caster. [Events](/porting-4.0/9-events/#events-that-changed)
- Calling `addFreshEntity` on a summon stops the recast from dismissing it. [Summons](/porting-4.0/6-summons/)
- Summons without `AntiMagicSusceptible` ignore Counterspell. [Summons](/porting-4.0/6-summons/#the-mob)
- `SpellRegistry.getSpell(id)` returns null for an unknown id. It used to return `SpellRegistry.none()`.
- `Allyship.canHeal` allows more targets than `Utils.shouldHealEntity`: a player without a team can heal any mob that isn't a monster or fighting them.
- `WizardAttackGoal` ignores the movement speed attribute. [Casting mobs](/porting-4.0/8-casting-mobs/)
