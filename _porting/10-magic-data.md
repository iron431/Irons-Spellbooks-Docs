---
title: Mana, cooldowns, and client data
order: 10
---

# Mana, cooldowns, and client data

`MagicData` is split in two, along the same line as the mods:

- `MagicData.get(entity)`, from Spells 'n Spellbooks, has the magic: mana and learned spells. It replaces `getPlayerMagicData`.
- `SkillcastingData.get(entity)`, from Skillcasting, has the casting: the current cast, cooldowns, recasts, and the spell bar.

Both work on the client and the server, so `ClientMagicData` is gone.

## Mana

```java
MagicData.get(player).addMana(-50, ManaChangeSource.OTHER);
SyncManaPacket.syncFor(player);
```

Use `addMana`, not `setMana`. Only `addMana` fires `ChangeManaEvent`. In 3.x `setMana` did too, so if you spend mana with `setMana(getMana() - cost)`, it still compiles but other mods can't see it.

`SyncManaPacket.syncFor(player)` replaces `new SyncManaPacket(magicData)`.

### Spells that give or read mana

A spell's cost is taken after `onCast`. In 3.x it was taken before.

- If your spell gives mana, do it in `onPostCast` after `super.onPostCast(castContext)`. In `onCast`, a player near full mana loses part of the gain.
- If your spell saves the caster's mana in `onCast`, the saved number still has the cost in it. Subtract `getManaCost(castContext)`.

## Cooldowns

```java
SkillcastingData.get(player).cooldowns().addCooldown(SpellRegistry.FIREBOLT_SPELL, CooldownInstance.of(100));
SkillcastingManager.syncCooldowns(CasterRef.entity(player));
```

To take one off, use `removeCooldown(spell)`. The client doesn't see either change without the sync call. This replaces `MagicHelper.MAGIC_MANAGER.addCooldown`.

## Learned spells

```java
MagicData.get(player).getLearnedSpellData().add(spell);
player.syncData(DataAttachmentRegistry.MAGIC_DATA);
```

To check: `spell.isLearned(player)`.

## Reading a cast

This replaces both `ClientMagicData` and the server's `MagicData` getters. `data` is `SkillcastingData.get(entity)`:

| 3.x | 4.0 |
| --- | --- |
| `isCasting()` | `data.isCasting()` |
| `getCastingSpell()`, `getCastingSpellId()` | `data.getActiveSkill()`, null when not casting |
| `getCastingSpellLevel()` | `data.getActiveCast().context().getSkillLevel()` |
| `getCastCompletionPercent()` | `data.castCompletionPercent(level.getGameTime())` |
| `getCastDurationRemaining()` | `data.castDurationRemaining(level.getGameTime())` |
| `getPlayerCooldowns()` | `data.cooldowns()` |
| `getCooldownPercent(spell)` | `data.cooldowns().getCooldownPercent(spell)` |
| `getPlayerRecasts()`, `getRecasts()` | `data.recasts()` |
| `getSpellSelectionManager()` | `data.selectionManager()` |
| `ClientMagicData.getPlayerMana()` | `MagicData.get(player).getMana()` |

## Client effects and animations

- Particles on every tick of a cast: `createClientTicker`, as in [Cone](/porting-4.0/5-spell-archetypes/#cone).
- Something rendered in the caster's hand or in the world during a cast: `createLevelRenderable`, returning `LevelRenderable.atHand(...)` or `LevelRenderable.inWorld(...)`. This replaces render layers that checked which spell was being cast.
- Only `.synced` components reach the client.

A custom `AnimationHolder` takes the GeckoLib file that mobs use, and the animation's id:

```java
new AnimationHolder(YourMod.id("animations/casting.json"), YourMod.id("spin"))
```

Whether it loops comes from the animation file, so the `playOnce` argument is gone. Player animation files stay where they are.

Next: [Casting spells from code](/porting-4.0/11-casting-from-code/)
