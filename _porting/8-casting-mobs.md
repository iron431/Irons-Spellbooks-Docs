---
title: Casting mobs
order: 8
---

# Casting mobs

Skillcasting runs all mob casting now, and any `Mob` can cast. `AbstractSpellCastingMob` no longer starts, ticks, saves, or syncs a cast. What's left in it is specific to Spells 'n Spellbooks, like the GeckoLib cast animations and drinking potions, plus two helpers, `isCasting()` and `cancelCast()`.

## Starting a cast

```java
SkillcastingManager.initiateMobCast(mob, SpellRegistry.FIREBOLT_SPELL, 3, null);
```

The last argument can change the cast before it starts:

```java
SkillcastingManager.initiateMobCast(mob, SpellRegistry.FIREBOLT_SPELL, 3,
        castContext -> castContext.set(SkillcastingComponentTypes.DAMAGE, 4f));
```

| 3.x | 4.0 |
| --- | --- |
| `mob.initiateCastSpell(spell, level)` | `SkillcastingManager.initiateMobCast(mob, spell, level, null)` |
| `mob.isCasting()` | `SkillcastingData.get(mob).isCasting()` |
| `mob.cancelCast()` | `SkillcastingManager.cancelCast(CasterRef.entity(mob), CastEndReason.INTERRUPTED)` |
| `mob.getMagicData()` | `SkillcastingData.get(mob)` for the cast |
| `setTeleportLocationBehindTarget`, `setBurningDashDirectionData` | [`setupAIContext`](/porting-4.0/5-spell-archetypes/#teleport-spells) in the spell |
| `startDrinkingPotion()`, `isDrinkingPotion()` | Implement `IDrinkPotions` |

`IMagicEntity` is gone. If your mob implemented it, delete the interface, the `MagicData` field, and the code that ticked, saved, and synced it. For cast animations on a mob that doesn't extend `AbstractSpellCastingMob`, implement `IAnimatedCastingMob`.

## Wizard goals

The goals work as before. Add `<>`:

```java
this.goalSelector.addGoal(2, new WizardAttackGoal<>(this, 1.25f, 25, 50)
        .setSpells(
                List.of(SpellRegistry.FIREBOLT_SPELL.get(), SpellRegistry.FIRE_BREATH_SPELL.get()),
                List.of(),
                List.of(SpellRegistry.BURNING_DASH_SPELL.get()),
                List.of()
        )
        .setDrinksPotions());
```

The same goes for `WarlockAttackGoal` and `WizardRecoverGoal`. If you passed one attack interval, pass it twice.

`WizardAttackGoal` doesn't scale its speed by the mob's movement speed attribute anymore. Mobs with a movement speed around 0.25 move as before. Check any that are much faster or slower.

Next: [Events](/porting-4.0/9-events/)
