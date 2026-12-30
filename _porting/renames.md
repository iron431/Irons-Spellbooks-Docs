---
title: Renames
order: 12
lookup: true
---

# Renames

If your errors are about `io.redspace.ironsspellbooks.api`, run the [port script](/porting-4.0/1-project-setup/#run-the-port-script) before you fix anything by hand. It does all the plain moves, and this page only lists what's left after it.

Search for the name in your compile error. For the package of a 4.0 class, see [Packages](#packages).

Methods of `AbstractSpell` are in [Spells](/porting-4.0/3-spells/#method-names), and events are in [Events](/porting-4.0/9-events/).

## Classes

| 3.x | 4.0 |
| --- | --- |
| `AbstractConeProjectile`, `ConePart` | Gone. See [Cone spells](/porting-4.0/5-spell-archetypes/#cone-spells) |
| `ClientMagicData` | `SkillcastingData.get(player)`. See [Reading a cast](/porting-4.0/10-magic-data/#reading-a-cast) |
| `GeoHumanoidRenderer` | `io.redspace.ironsspellbooks.entity.mobs.HumanoidRenderer` |
| `ICastData`, `ICastDataSerializable` | A component. See [Cast data](/porting-4.0/4-cast-data/) |
| `IMagicEntity` | Gone. See [Casting mobs](/porting-4.0/8-casting-mobs/) |
| `IMagicSummon` | `ISummon` and `AntiMagicSusceptible`. See [Summons](/porting-4.0/6-summons/) |
| `ImbuableChestplateArmorItem` | `ExtendedArmorItem.imbuable(properties)`. See [Items](/porting-4.0/7-items/#armor-and-curios) |
| `IPresetSpellContainer` | A component in the item's properties. See [Items](/porting-4.0/7-items/) |
| `ISpellbook`, `IScroll` | `instanceof SpellBook`, `instanceof Scroll` |
| `ISpellContainer`, `SpellContainer` | `ISkillContainer`, with a typed class for each kind of item. See [Items](/porting-4.0/7-items/#reading-and-changing-the-spells-on-a-stack) |
| `ItemPropertiesHelper` | `new Item.Properties()` |
| `MagicSwordItem` | `ExtendedSwordItem.imbued(...)`. See [Items](/porting-4.0/7-items/#weapons-with-a-spell) |
| `NoneSpell`, `SpellRegistry.none()` | `null` |
| `PlayerCooldowns` | `SkillcastingData.get(entity).cooldowns()` |
| `PlayerRecasts` | `SkillcastingData.get(entity).recasts()` |
| `SpellData`, `SpellSlot` | `SkillData`, `SkillSlot` |
| `SpellDataRegistryHolder` | `SkillData` |
| `SpellSelectionManager` | `SkillcastingData.get(player).selectionManager()` |
| `SpellWheelOverlay` | `SkillWheelOverlay` |
| `SummonTimer` | Delete it |
| `SyncedSpellData` | `SkillcastingData` for the cast, `MagicData.getLearnedSpellData()` for learning |
| `TargetEntityCastData` and other cast data | See [Cast data](/porting-4.0/4-cast-data/) |
| `UniqueItem` | Delete it |
| `UniqueSpellBook` | `SpellBook` with a component. See [Items](/porting-4.0/7-items/#spellbooks) |
| `UpgradeType`, `UpgradeTypes` | A JSON file in `data/<modid>/irons_spellbooks/upgrade_orb_type` |

## Methods and fields

| 3.x | 4.0 |
| --- | --- |
| `CancelCastPacket.cancelCast(player, ...)` | See [Canceling](/porting-4.0/11-casting-from-code/#canceling) |
| `CastResult.message` | `message()` |
| `new CastResult(...)` | `CastResult.success()`, `CastResult.failure(message)` |
| `CastSource.SCROLL`, `SPELLBOOK`, `SWORD` | See [CastSource](/porting-4.0/11-casting-from-code/#castsource) |
| `CastSource.consumesMana()` | `!castContext.has(SpellcastingComponentTypes.IGNORE_MANA)` |
| `ComponentRegistry.CASTING_IMPLEMENT` | `SkillcastingDataComponents.CASTING_IMPLEMENT` |
| `DamageSources.isFriendlyFireBetween(a, b)` | `Allyship.isFriendlyFireBetween(a, b)` |
| `MagicData.addMana(amount)` | `addMana(amount, ManaChangeSource.OTHER)` |
| `MagicData.getPlayerCooldowns()` | `SkillcastingData.get(entity).cooldowns()` |
| `MagicData.getPlayerRecasts()` | `SkillcastingData.get(entity).recasts()` |
| `MagicHelper.MAGIC_MANAGER.addCooldown(...)` | See [Cooldowns](/porting-4.0/10-magic-data/#cooldowns) |
| `new SyncManaPacket(magicData)` | `SyncManaPacket.syncFor(player)` |
| `RaycastBuilder.range(32)` | `.end(direction, 32)` |
| `SpellData.EMPTY`, `getSpell()`, `getDisplayName()` | See [Items](/porting-4.0/7-items/#reading-and-changing-the-spells-on-a-stack) |
| `SpellDamageSource.source(...)` | `spell.getDamageSource(...)` |
| `SpellRegistry.REGISTRY` | `SkillcastingRegistries.SKILL_REGISTRY` |
| `SpellRegistry.SPELL_REGISTRY_KEY` | `SkillcastingRegistries.SKILL_REGISTRY_KEY` |
| `SummonManager.getOwner(mob)` | `SummonHelper.getOwner(mob)` |
| `SummonManager.getSummons(owner)` | `SummonHelper.getSummons(server, CasterId.entity(owner))` |
| `SummonManager.initSummon(...)` | `SummonManager.summon(castContext, mob, lifetime)` |
| `Utils.preCastTargetHelper` | `SkillcastingUtils.preCastTargetHelper`. See [Targeted spells](/porting-4.0/5-spell-archetypes/#targeted-spells) |
| `Utils.raycastForEntity(...)` | `RaycastBuilder.fromCast(castContext, PositionAnchor.CASTING_POSITION)` |
| `Utils.serverSideCancelCast(player)` | See [Canceling](/porting-4.0/11-casting-from-code/#canceling) |
| `Utils.shouldHealEntity(healer, target)` | `Allyship.canHeal(healer, target)` |

## Packages

`io.redspace.skillcasting` has the casting classes:

| Package | Classes |
| --- | --- |
| `.animation` | `AnimationHolder`, `IAnimatedCastingMob` |
| `.cast` | `CastContext`, `CastEndReason`, `CasterId`, `CasterRef`, `CastResult`, `CastSource`, `CastType`, `PositionAnchor`, `SkillcastingData`, `SkillcastingManager` |
| `.client.render` | `ClientSkillTicker`, `LevelRenderable` |
| `.component` | `ComponentType`, `TargetedEntitiesData` |
| `.container` | `ISkillContainer`, `SkillSlot` |
| `.cooldown` | `CooldownInstance` |
| `.event` | `BuildCastContextEvent`, `BuildCooldownEvent`, `GatherSkillSelectionEvent`, `SkillCastEvent`, `SummonEvent` |
| `.projectile` | `ISkillProjectile` |
| `.recast` | `RecastConfig`, `RecastResult` |
| `.registry` | `SkillcastingAttributes`, `SkillcastingComponentTypes`, `SkillcastingDataComponents`, `SkillcastingRegistries` |
| `.relation` | `Allyship` |
| `.selection` | `SkillSelectionPriority` |
| `.skill` | `AbstractSkill`, `PlayableSound`, `SkillData` |
| `.summon` | `ISummon`, `SummonHelper`, `SummonManager` |
| `.util` | `RaycastBuilder`, `SkillcastingUtils` |

`io.redspace.ironsspellbooks` has the rest:

| Package | Classes |
| --- | --- |
| `.compat` | `Curios` |
| `.data` | `MagicData`, `ManaChangeSource` |
| `.entity.mobs` | `AntiMagicSusceptible` |
| `.entity.mobs.abstract_spell_casting_mob` | `AbstractSpellCastingMob`, `IDrinkPotions` |
| `.item.spell_containers` | `ImbuedContainer`, `ScrollContainer`, `SpellbookContainer`, `SpellbookSkillContainer` |
| `.network` | `SyncManaPacket` |
| `.registries` | `AttributeRegistry`, `ComponentRegistry`, `DataAttachmentRegistry`, `SchoolRegistry`, `SpellRegistry` |
| `.spells` | `AbstractSpell`, `SchoolType`, `SpellAnimations`, `SpellcastingComponentTypes`, `SpellCastSources`, `SpellDamageSource` |

If a class isn't here, find the built-in spell, mob, or item closest to yours and compare the two versions of it: [3.x](https://github.com/iron431/Irons-Spells-n-Spellbooks/tree/v1.21.1-3.16.5/src/main/java/io/redspace/ironsspellbooks), [4.0](https://github.com/iron431/Irons-Spells-n-Spellbooks/tree/1.21/src/main/java/io/redspace/ironsspellbooks).
