---
title: Spells
order: 3
---

# Spells

Run the [port script](/porting-4.0/1-project-setup/#run-the-port-script) first if you haven't. For the package of any class on this page, see [Packages](/porting-4.0/renames/#packages).

Your spell still extends `AbstractSpell`, which now extends Skillcasting's `AbstractSkill`. `AbstractSkill` runs the cast: timing, sounds, animations, cooldown, and recasts. `AbstractSpell` adds the magic: mana, spell power, schools, and learning.

3.x passed `spellLevel, entity, castSource, playerMagicData` to every method. 4.0 passes a `CastContext`.

Damage, range, radius, duration, and the like are calculated once, in `buildContextComponents`, and stored on the context as components. `onCast` and the tooltip both read them from there, so an event or an item that changes a spell's damage changes it everywhere.

## Firebolt, before and after

```java
// 3.x
@Override
public ResourceLocation getSpellResource() {
    return spellId;
}

@Override
public List<MutableComponent> getUniqueInfo(int spellLevel, LivingEntity caster) {
    return List.of(Component.translatable("ui.irons_spellbooks.damage", Utils.stringTruncation(getDamage(spellLevel, caster), 2)));
}

@Override
public void onCast(Level world, int spellLevel, LivingEntity entity, CastSource castSource, MagicData playerMagicData) {
    FireboltProjectile firebolt = new FireboltProjectile(world, entity);
    firebolt.setPos(entity.position().add(0, entity.getEyeHeight() - firebolt.getBoundingBox().getYsize() * .5f, 0));
    firebolt.shoot(entity.getLookAngle());
    firebolt.setDamage(getDamage(spellLevel, entity));
    world.addFreshEntity(firebolt);
    super.onCast(world, spellLevel, entity, castSource, playerMagicData);
}

@Override
public SpellDamageSource getDamageSource(@Nullable Entity projectile, Entity attacker) {
    return super.getDamageSource(projectile, attacker).setFireTicks(60);
}

private float getDamage(int spellLevel, LivingEntity entity) {
    return getSpellPower(spellLevel, entity) * .5f;
}
```

```java
// 4.0
@Override
public void buildContextComponents(CastContext castContext) {
    super.buildContextComponents(castContext);
    castContext.set(SkillcastingComponentTypes.DAMAGE, getSpellPower(castContext) * .5f);
    castContext.set(SkillcastingComponentTypes.PROJECTILE_SPEED, 1.75f);
    castContext.set(SkillcastingComponentTypes.FIRE_TICKS, 60);
}

@Override
public List<MutableComponent> getUniqueInfo(CastContext castContext) {
    return List.of(Component.translatable("ui.irons_spellbooks.damage",
            Utils.stringTruncation(castContext.getOrDefault(SkillcastingComponentTypes.DAMAGE, 0f), 2)));
}

@Override
public void onCast(ServerLevel level, CastContext castContext) {
    FireboltProjectile firebolt = new FireboltProjectile(level, castContext.entityOwner());
    firebolt.setPos(castContext.position());
    firebolt.shootFromContext(firebolt, castContext);
    level.addFreshEntity(firebolt);
}
```

`shootFromContext` puts the damage, fire ticks, and speed on the projectile for you. The constructor, `getCastType`, and `getDefaultConfig` don't change. Delete `getSpellResource`.

## Always call `super`

**`AbstractSpell` does its work in these methods. If you override one, call `super` first.** Forgetting it compiles fine and breaks the spell:

| Override | Without `super` |
| --- | --- |
| `buildContextComponents` | The spell is free, ignores the caster's spell power, cooldown reduction, and cast time reduction, and has no sounds or animations |
| `canBeCastBy` | No mana, cooldown, or learning check |
| `onPostCast` | The spell costs no mana and plays no cast sound |
| `onServerCastStart` | No start sound |
| `onClientCastStart` | No animation, and `createClientTicker` never runs |
| `onClientCastComplete` | No finish animation, and the start sound keeps playing after a cancel |
| `setupAIContext` | Mobs don't aim at their target |

`onCast` is the exception. It's abstract now, so delete `super.onCast(...)`.

## Where to get things

| 3.x | 4.0 |
| --- | --- |
| `spellLevel` | `castContext.getSkillLevel()` |
| `getSpellPower(spellLevel, entity)` | `getSpellPower(castContext)` |
| `getEntityPowerMultiplier(entity)` | `getSpellPowerMultiplier(castContext)` |
| `entity.getEyePosition()` | `castContext.position()` |
| `entity.position()` | `castContext.position(PositionAnchor.BOTTOM_CENTER)` |
| `entity.getLookAngle()`, `getForward()` | `castContext.direction()` |
| `Utils.raycastForEntity(...)` | `RaycastBuilder.fromCast(castContext, PositionAnchor.CASTING_POSITION)` |
| `castSource` | `castContext.getCastSource()` |
| `playerMagicData` | `castContext.getSkillcastingData()` for the cast, recasts, and cooldowns |
| `playerMagicData.getAdditionalCastData()` | See [Cast data](/porting-4.0/4-cast-data/) |

## Leave `entityOwner()` alone

`castContext.entityOwner()` is the entity that gets credit for the spell. Don't read a position, a direction, or a target from it, and don't cast it to `LivingEntity`. A spell can come from a dispenser or from a point in the world, where the owner is somewhere else or is null. Use `position()` and `direction()` and the spell works from anywhere.

Passing it along as the owner of a projectile or a damage source is fine. The only spells that should do more with it are the ones that act on the caster's own body, like [self buffs](/porting-4.0/5-spell-archetypes/#self-buff) and [teleports](/porting-4.0/5-spell-archetypes/#teleport).

## Registering

The spell's id is the name you register it under:

```java
public static final DeferredRegister<AbstractSkill> SPELLS =
        DeferredRegister.create(SkillcastingRegistries.SKILL_REGISTRY_KEY, YourMod.MODID);

public static final DeferredHolder<AbstractSkill, FireboltSpell> FIREBOLT_SPELL =
        SPELLS.register("firebolt", FireboltSpell::new);
```

Declare the field as a `DeferredHolder`, not a `Supplier`. Most 4.0 methods that take a spell take the holder.

## Common components

Use one of these before you register your own.

`SkillcastingComponentTypes` has everything that any kind of cast could use:

| | |
| --- | --- |
| Damage and healing | `DAMAGE`, `DOT_DAMAGE`, `HEALING` |
| Reach | `CAST_RANGE`, `CAST_RADIUS`, `TELEPORT_RANGE` |
| Effects | `EFFECT_DURATION_TICKS`, `EFFECT_AMPLIFIER`, `FIRE_TICKS`, `FREEZE_TICKS` |
| Projectiles | `PROJECTILE_SPEED`, `PROJECTILE_COUNT`, `PROJECTILE_PIERCE`, `PROJECTILE_RICOCHET` |
| Targets | `TARGETED_ENTITIES`, `TARGET_POSITION`, `MAX_TARGETS` |
| Summons | `SUMMON_COUNT`, `SUMMON_HEALTH`, `SUMMON_ATTACK_DAMAGE` |
| Shields, roots, and chains | `CONSTRUCT_HEALTH` |

`SpellcastingComponentTypes` has what's specific to Spells 'n Spellbooks:

| | |
| --- | --- |
| Mana | `MANA_COST`, `IGNORE_MANA` |
| Power | `SPELL_POWER_MULTIPLIER`, and one for each school, like `FIRE_POWER_MULTIPLIER` |
| Data of one spell | `FIRE_WALL_DATA`, `PORTAL_DATA`, `DIG_DEPTH` |

## Method names

| 3.x | 4.0 |
| --- | --- |
| `getSpellResource()` | `getSkillId()` |
| `getSpellId()` | `getSkillId().toString()` |
| `getSpellName()` | `getSkillId().getPath()` |
| `getSpellIconResource()` | `getIconLocation()` |
| `getTargetingColor()` | `getAccentColor()` |
| `getManaCost(level)` | `getManaCost(castContext)` |
| `getSpellCooldown()` | `provideCooldownTicks(castContext)` |
| `getCastTime(level)` | `provideCastTimeTicks(castContext)` |
| `getEffectiveCastTime(level, entity)` | The `CAST_TIME` component |
| `getRecastCount(level, entity)` | [`provideRecastConfig(castContext)`](/porting-4.0/5-spell-archetypes/#recast) |
| `getCastStartSound()` | `provideCastStartSound(castContext)`, returning `Optional<PlayableSound>` |
| `getCastFinishSound()` | `provideOnCastSound(castContext)`, returning `Optional<PlayableSound>` |
| `getCastStartAnimation()` | `provideCastStartAnimation(castContext)`. For an `INSTANT` spell, use `provideCastFinishAnimation` |
| `getCastFinishAnimation()` | `provideCastFinishAnimation(castContext)` |
| `canBeCastedBy(...)` | `canBeCastBy(castContext)` |
| `checkPreCastConditions(...)` | `checkPreCastConditions(castContext)` |
| `onServerPreCast(...)` | `onServerCastStart(castContext)` |
| `onServerCastTick(...)` | `onServerCastTick(castContext)` |
| `onServerCastComplete(..., cancelled)` | `onServerCastComplete(castContext, reason)`. Cancelled is `CastEndReason.INTERRUPTED` |
| `onClientPreCast(...)` | `onClientCastStart(castContext)` |
| `onClientCast(...)` | Gone. Spawn the particles from `onCast` with `MagicManager.spawnParticles` |
| `shouldAIStopCasting(level, mob, target)` | `shouldAIStopCasting(castContext, mob, target)` |
| `getDamageSource(attacker)` | `getDamageSource(castContext, true)` |
| `getDamageSource(projectile, attacker)` | `getDamageSource(this)` in the projectile |

For the sounds, `PlayableSound.standard(SoundRegistry.FIRE_CAST).toOpt()` plays the same as in 3.x.

Next: [Cast data](/porting-4.0/4-cast-data/) if any of your spells used `ICastData`, otherwise [Spell archetypes](/porting-4.0/5-spell-archetypes/)
