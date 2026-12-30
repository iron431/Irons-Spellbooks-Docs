---
title: Events
order: 9
---

# Events

`io.redspace.skillcasting.event` has the events about casting. `io.redspace.ironsspellbooks.events` has the ones about mana, healing, and spellbooks.

| 3.x | 4.0 |
| --- | --- |
| `SpellPreCastEvent` | `SkillCastEvent.PreCast` |
| `SpellOnCastEvent`, to react to a cast | `SkillCastEvent.PostCast` |
| `SpellOnCastEvent.setSpellLevel`, `ModifySpellLevelEvent` | `BuildCastContextEvent.Level` |
| `SpellOnCastEvent.setManaCost` | `BuildCastContextEvent.Post`, changing `MANA_COST` |
| `SpellDamageEvent` | `BuildCastContextEvent.Post`, changing `DAMAGE`. If it depends on the target, use NeoForge's `LivingIncomingDamageEvent` and check for a `SpellDamageSource` |
| `SpellCooldownAddedEvent.Pre` | `BuildCooldownEvent` |
| `SpellSummonEvent` | `SummonEvent.Spawn` |
| `SetSummonOwnerEvent` | `SummonEvent.Bound` |
| `CounterSpellEvent` | `CounterSpellEvent.Pre` and `.Post` |
| `SpellSelectionManager.SpellSelectionEvent` | `GatherSkillSelectionEvent` |
| `ChangeManaEvent`, `SpellHealEvent`, `InscribeSpellEvent`, `SpellTeleportEvent` | Same names, changes below |

Cast events fire for mobs and dispensers too. In 3.x they were only for players, so if yours is about players, check for one:

```java
@SubscribeEvent
public static void onPreCast(SkillCastEvent.PreCast event) {
    if (event.getCastContext().entityOwner() instanceof ServerPlayer player && player.isInWater()) {
        event.cancelWithMessage(Component.translatable("message.yourmod.no_casting_in_water"));
    }
}
```

## Changing a spell's level, damage, or mana cost

`BuildCastContextEvent` lets you change these while the `CastContext` is being built, before the spell is cast. Tooltips and mana checks then use the changed value too.

```java
@SubscribeEvent
public static void addSpellLevel(BuildCastContextEvent.Level event) {
    if (event.context().skill().value() instanceof AbstractSpell spell && spell.getSchoolType() == SchoolRegistry.FIRE.get()) {
        event.setLevel(event.getLevel() + 1);
    }
}

@SubscribeEvent
public static void changeComponents(BuildCastContextEvent.Post event) {
    event.context().mutate(SkillcastingComponentTypes.DAMAGE, damage -> damage * 1.5f);
    event.context().mutate(SpellcastingComponentTypes.MANA_COST, mana -> mana / 2);
}
```

These run for every tooltip as well as every cast, on both sides. Don't count casts or trigger anything in them.

## Events that changed

- `ChangeManaEvent`: `setNewMana(total)` is now `setAmount(change)`, and `getSource()` says why the mana changed.
- `SpellHealEvent`: `getEntity()` is the entity being healed. It was the caster, who is now `getCaster()`. You can change the amount or cancel it. If you post it yourself, see [Healing spells](/porting-4.0/5-spell-archetypes/#healing-spells).
- `InscribeSpellEvent`: `getSpellData()` is `getScrollData()`. To block an inscription, call `setFailureMessage(message)`, which also cancels the event. It fires on the client when the scroll is placed, to show the player your message, and on the server when they press the button.

## Adding spells to the spell bar

```java
@SubscribeEvent
public static void addSpells(GatherSkillSelectionEvent event) {
    if (event.getEntity().hasEffect(MobEffects.FIRE_RESISTANCE)) {
        event.addSource(ISkillContainer.create(false, new SkillData(SpellRegistry.FIREBOLT_SPELL, 1)),
                CastSource.of("yourmod:fire_blessing", "yourmod:fire_blessing"), SkillSelectionPriority.OTHER);
    }
}
```

See [CastSource](/porting-4.0/11-casting-from-code/#castsource) for how to name the source.

The bar is rebuilt when equipment changes, on login, on respawn, and on changing dimension. If yours depends on something else, rebuild it yourself:

```java
SkillcastingManager.refreshSelection(player);
```

If two sources give the same spell, the bar shows it once, at the higher level.

Next: [Mana, cooldowns, and client data](/porting-4.0/10-magic-data/)
