---
title: Casting spells from code
order: 11
---

# Casting spells from code

Don't call `spell.onCast(...)` yourself. Pick the call that matches who is casting:

| Who | Call |
| --- | --- |
| A player, paying mana and cooldown | `SkillcastingManager.attemptInitiateCast(CasterRef.entity(player), spell, level, castSource)` |
| A player, casting their selected spell | `SkillcastingManager.attemptInitiateFromSelection(CasterRef.entity(player))` |
| A mob | `SkillcastingManager.initiateMobCast(mob, spell, level, null)` |
| A proc, trap, or block, for free | `SkillcastingManager.castAt(...)` |

Two things to watch:

- Pass the spell's plain level. `getLevelFor` is gone, because level bonuses are added when the `CastContext` is built.
- `SkillcastingManager.initiateCast` looks like the 3.x method but skips the mana, cooldown, and learning checks. For players you want `attemptInitiateCast`.

## Procs

Cast from a point in the world, with the player as the owner. It costs nothing, starts no cooldown, and doesn't interrupt what they're casting:

```java
SkillcastingManager.castAt(level, player.getEyePosition(), player.getLookAngle(), SpellRegistry.FIREBOLT_SPELL, 3,
        CastSource.of("yourmod:proc", ""), player);
```

## CastSource

`CastSource` is a record now: what kind of source it is, and which slot it came from. The kind decides what the cast costs.

| Source | Cost |
| --- | --- |
| `CastSource.of(SpellCastSources.SPELLBOOK, Curios.SPELLBOOK_SLOT)` | Mana and cooldown |
| `CastSource.of(SpellCastSources.IMBUE, EquipmentSlot.MAINHAND)` | Whatever the server config says for imbued items |
| `CastSource.of(SpellCastSources.SCROLL, EquipmentSlot.MAINHAND)` | Free, and uses up the scroll |
| `CastSource.of("yourmod:ability", EquipmentSlot.MAINHAND)` | Mana and cooldown |

How to name them:

- **Kind:** an id in your own namespace, like `yourmod:ability`. Use the `SpellCastSources` constants only for real scrolls, spellbooks, and imbued items, since they decide the cost.
- **Slot:** where the item is.
  - Vanilla slots: pass the `EquipmentSlot`.
  - Curios: the slot id and index, like `ring_0`. The spellbook slot is `Curios.SPELLBOOK_SLOT`.
  - Not an item: leave it empty, `""`. For a source you [add to the spell bar](/porting-4.0/9-events/#adding-spells-to-the-spell-bar), repeat the id of the kind, because the bar tells sources apart by slot. Don't borrow a vanilla slot, because swapping the item in it interrupts the cast.

To compare one: `castSource.isType(SpellCastSources.SCROLL)`. `CastSource.MOB` and `CastSource.NONE` are `CastSource.EMPTY`.

## Canceling

| 3.x | 4.0 |
| --- | --- |
| `Utils.serverSideCancelCast(player)` | `SkillcastingManager.cancelCast(CasterRef.entity(player), CastEndReason.INTERRUPTED)` |
| `CancelCastPacket.cancelCast(player, false)` | `SkillcastingManager.cancelCast(CasterRef.entity(player), CastEndReason.INTERRUPTED)` |
| `CancelCastPacket.cancelCast(player, true)` | `SkillcastingManager.cancelCastWithCooldown(CasterRef.entity(player), CastEndReason.INTERRUPTED)` |
| `Utils.serverSideInitiateCast(player)` | `SkillcastingManager.attemptInitiateFromSelection(CasterRef.entity(player))` |
| `Utils.serverSideInitiateQuickCast(player, slot)` | `SkillcastingManager.attemptInitiateFromQuickCastSlot(CasterRef.entity(player), slot)` |

Starting a second spell interrupts the first one, but only if the second one is allowed to start. Starting the spell that's already being cast cancels it.

Before you release, go through [Behavior changes](/porting-4.0/behavior-changes/).
