---
title: Spell archetypes
order: 5
---

# Spell archetypes

Find the one closest to your spell. Each sample is a built-in spell cut down to the methods that changed.

- [Projectile spells](#projectile-spells)
- [Targeted spells](#targeted-spells)
- [Cone spells](#cone-spells)
- [Area spells](#area-spells)
- [Recast spells](#recast-spells)
- [Self buff spells](#self-buff-spells)
- [Healing spells](#healing-spells)
- [Teleport spells](#teleport-spells)

## Projectile spells

The spell itself is [Firebolt](/porting-4.0/3-spells/#firebolt-before-and-after). In your `AbstractMagicProjectile` class:

- Delete `getSpeed()`, and set `PROJECTILE_SPEED` in the spell to the number it returned. Without it the speed is 1.
- The shooter in the constructor is a `@Nullable Entity`, not a `LivingEntity`.
- `getImpactSound()` returns an `Optional<PlayableSound>`. Delete `doImpactSound`.
- `getExplosionRadius()` is `getRadius()`, filled from `CAST_RADIUS`.
- The damage source is `getDamageSource(this)`.

```java
@Override
public Optional<PlayableSound> getImpactSound() {
    return impactSound(SoundEvents.FIREWORK_ROCKET_BLAST);
}

@Override
protected void onHitEntity(EntityHitResult hit) {
    super.onHitEntity(hit);
    DamageSources.applyDamage(hit.getEntity(), getDamage(), SpellRegistry.FIREBOLT_SPELL.get().getDamageSource(this));
    consumeEntityImpact(hit, true);
}
```

To shoot in your own direction, such as a spread, use `applyContext` in place of `shootFromContext`:

```java
projectile.applyContext(castContext);
projectile.shoot(direction, castContext.getOrDefault(SkillcastingComponentTypes.PROJECTILE_SPEED, 1f));
```

Both methods come from `ISkillProjectile`, which `AbstractMagicProjectile` implements. If your projectile extends something else, such as an arrow, implement `ISkillProjectile` on it. You write the getters and setters, and `applyContext` and `shootFromContext` work the same.

## Targeted spells

This is Slow. `preCastTargetHelper` moved to `SkillcastingUtils` and stores the target on the context.

```java
@Override
public void buildContextComponents(CastContext castContext) {
    super.buildContextComponents(castContext);
    castContext.set(SkillcastingComponentTypes.CAST_RANGE, 32f);
    castContext.set(SkillcastingComponentTypes.EFFECT_DURATION_TICKS, (int) (getSpellPower(castContext) * 20));
}

@Override
public boolean checkPreCastConditions(CastContext castContext) {
    return SkillcastingUtils.preCastTargetHelper(castContext, .35f, true,
            target -> Allyship.canHurt(castContext.entityOwner(), target));
}

@Override
public void onCast(ServerLevel level, CastContext castContext) {
    LivingEntity target = SkillcastingUtils.getTargetedLivingEntity(level, castContext);
    if (target != null) {
        int duration = castContext.getOrDefault(SkillcastingComponentTypes.EFFECT_DURATION_TICKS, 0);
        target.addEffect(new MobEffectInstance(MobEffectRegistry.SLOWED, duration));
    }
}
```

The helper takes its range from `CAST_RANGE`. If you don't set it, the range is 0 and the spell never finds a target.

`isFriendlyFireBetween(a, b)` moved from `DamageSources` to `Allyship`. `Allyship.canHurt(a, b)` is its opposite.

## Cone spells

This is Fire Breath. `AbstractConeProjectile` and `ConePart` are gone, so delete the cone entity, its registration, and its renderer. `onCast` runs every 10 ticks, as before, and hits whatever is in the cone.

```java
@Override
public void onCast(ServerLevel level, CastContext castContext) {
    float damage = castContext.getOrDefault(SkillcastingComponentTypes.DAMAGE, 0f);
    SpellDamageSource source = getDamageSource(castContext, false);
    for (Entity target : SkillcastingUtils.collectConeTargets(castContext,
            target -> target.canBeHitByProjectile() && Allyship.canHurt(castContext.entityOwner(), target))) {
        DamageSources.applyDamage(target, damage, source);
    }
}
```

`CAST_RANGE` is the length of the cone. Particles go in `createClientTicker`, which runs every tick on the client while the spell is being cast:

```java
@Override
public Optional<ClientSkillTicker> createClientTicker(CastContext castContext) {
    return Optional.of((caster, data, activeCast) -> {
        Vec3 pos = activeCast.context().position(PositionAnchor.CASTING_POSITION_CENTER);
        Vec3 motion = activeCast.context().direction().scale(.5);
        caster.level().addParticle(ParticleHelper.FIRE_EMITTER, pos.x, pos.y, pos.z, motion.x, motion.y, motion.z);
    });
}
```

## Area spells

This is Blizzard. `AoeEntity` itself barely changed. It doesn't copy anything from the context for you, so set each value.

```java
@Override
public void onCast(ServerLevel level, CastContext castContext) {
    Vec3 spawn = RaycastBuilder.fromCast(castContext, PositionAnchor.CASTING_POSITION)
            .checkForBlocks(true)
            .build()
            .getLocation();
    BlizzardAoe aoe = new BlizzardAoe(EntityRegistry.BLIZZARD_AOE.get(), level);
    aoe.moveTo(Utils.moveToRelativeGroundLevel(level, spawn, 6));
    aoe.setOwner(castContext.entityOwner());
    aoe.setRadius(castContext.getOrDefault(SkillcastingComponentTypes.CAST_RADIUS, 0f));
    aoe.setDuration(castContext.getOrDefault(SkillcastingComponentTypes.EFFECT_DURATION_TICKS, 0));
    level.addFreshEntity(aoe);
}
```

`fromCast` uses `CAST_RANGE` as its distance. In the `AoeEntity`, the damage source is `yourSpell.getDamageSource(level(), this, getOwner())`.

## Recast spells

This is Eldritch Blast. `RecastConfig` takes the number of casts, and how many ticks the player has for each. Delete everything in `onCast` that made a `RecastInstance` or called `addRecast`.

```java
@Override
public Optional<RecastConfig> provideRecastConfig(CastContext castContext) {
    return Optional.of(new RecastConfig(2 + castContext.getSkillLevel(), 80));
}
```

- The count includes the first cast, as in 3.x.
- `castContext.getSkillcastingData().recasts().hasRecast(this)` is false on the first cast and true on the later ones.
- `onRecastFinished(castContext, result)` no longer has to start the cooldown. To skip the cooldown, set `SkillcastingComponentTypes.IGNORE_COOLDOWN` to `Unit.INSTANCE` in there.
- Later casts reuse the components of the first cast, so the damage, cast time, and target stay the same. To change one for a later cast, do it in `checkPreCastConditions`. To pick a new target each time, call `castContext.remove(SkillcastingComponentTypes.TARGETED_ENTITIES)` before the target helper.

If your recast stored data of its own, see [Cast data](/porting-4.0/4-cast-data/).

## Self buff spells

This is Evasion, one of the few spells that need the caster as a `LivingEntity`.

```java
@Override
public void onCast(ServerLevel level, CastContext castContext) {
    if (castContext.entityOwner() instanceof LivingEntity entity) {
        entity.addEffect(new MobEffectInstance(MobEffectRegistry.EVASION,
                castContext.getOrDefault(SkillcastingComponentTypes.EFFECT_DURATION_TICKS, 0),
                castContext.getOrDefault(SkillcastingComponentTypes.EFFECT_AMPLIFIER, 0),
                false, false, true));
    }
}

@Override
public AnimationHolder provideCastFinishAnimation(CastContext castContext) {
    return SpellAnimations.SELF_CAST_ANIMATION;
}
```

## Healing spells

This is the Heal spell. `SpellHealEvent` takes the spell in place of its school, and other mods can change the amount, so heal by what the event returns.

```java
@Override
public void onCast(ServerLevel level, CastContext castContext) {
    float healAmount = castContext.getOrDefault(SkillcastingComponentTypes.HEALING, 0f);
    if (castContext.entityOwner() instanceof LivingEntity entity) {
        SpellHealEvent event = NeoForge.EVENT_BUS.post(new SpellHealEvent(castContext.caster(), entity, healAmount, this));
        entity.heal(event.getHealAmount());
    }
}
```

`Allyship.canHeal(healer, target)` replaces `Utils.shouldHealEntity(healer, target)`, and checks who a healing spell may target.

## Teleport spells

This is the Teleport spell. `TeleportData` is now `TARGET_POSITION`. It's only set when something chose the destination ahead of time, such as a mob.

```java
@Override
public void onCast(ServerLevel level, CastContext castContext) {
    if (!(castContext.entityOwner() instanceof LivingEntity entity)) {
        return;
    }
    Vec3 dest = castContext.getOrNull(SkillcastingComponentTypes.TARGET_POSITION);
    if (dest == null) {
        dest = TeleportSpell.findTeleportLocation(level, entity, castContext.position(), castContext.direction(),
                castContext.getOrDefault(SkillcastingComponentTypes.TELEPORT_RANGE, 0f));
    }
    Utils.handleSpellTeleport(this, entity, dest);
    entity.resetFallDistance();
}

@Override
public void setupAIContext(CastContext castContext, Mob mob) {
    super.setupAIContext(castContext, mob);
    TeleportSpell.findMobTeleportDestination(castContext, mob)
            .ifPresent(dest -> castContext.set(SkillcastingComponentTypes.TARGET_POSITION, dest));
}
```

`setupAIContext` replaces the hardcoded teleport handling in `AbstractSpellCastingMob`. Without it, mobs teleport straight at their target.

Next: [Summons](/porting-4.0/6-summons/)
