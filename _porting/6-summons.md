---
title: Summons
order: 6
---

# Summons

If you already ported to the 3.14 `SummonManager`, this is mostly deleting code. The recast, the dismissing, and the cooldown all happen on their own now.

## The spell

This is Summon Vex:

```java
@Override
public Optional<RecastConfig> provideRecastConfig(CastContext castContext) {
    return Optional.of(new RecastConfig(2, SUMMON_DURATION_TICKS));
}

@Override
public void buildContextComponents(CastContext castContext) {
    super.buildContextComponents(castContext);
    castContext.set(SkillcastingComponentTypes.SUMMON_COUNT, castContext.getSkillLevel() + 2);
    castContext.set(SkillcastingComponentTypes.SUMMON_HEALTH, 14f);
}

@Override
public void onCast(ServerLevel level, CastContext castContext) {
    if (castContext.getSkillcastingData().recasts().hasRecast(this)) {
        return;
    }
    int count = castContext.getOrDefault(SkillcastingComponentTypes.SUMMON_COUNT, 0);
    for (int i = 0; i < count; i++) {
        SummonedVex vex = new SummonedVex(level);
        vex.moveTo(castContext.position().add(Utils.getRandomScaled(2), 1, Utils.getRandomScaled(2)));
        vex.finalizeSpawn(level, level.getCurrentDifficultyAt(vex.blockPosition()), MobSpawnType.MOB_SUMMONED, null);
        vex.getAttribute(Attributes.MAX_HEALTH).setBaseValue(castContext.getOrDefault(SkillcastingComponentTypes.SUMMON_HEALTH, 14f));
        vex.setHealth(vex.getMaxHealth());
        SummonManager.summon(castContext, vex, SUMMON_DURATION_TICKS);
    }
}
```

- `SummonManager.summon` spawns the mob. Don't call `addFreshEntity` as well, or recasting won't dismiss it.
- Set the health before `summon`, because `summon` applies the caster's summon health to it.
- Delete `getRecastCount`, `onRecastFinished`, `getEmptyCastData`, `SummonManager.initSummon`, and the `SpellSummonEvent` post.

## The mob

`IMagicSummon` is gone, and split into two interfaces: `ISummon` and `AntiMagicSusceptible`. You want both. Without `AntiMagicSusceptible`, Counterspell does nothing to it.

```java
public class SummonedVex extends Vex implements ISummon, AntiMagicSusceptible {
    @Override
    public void onUnsummon() {
        MagicManager.spawnParticles(level(), ParticleTypes.POOF, getX(), getY(), getZ(), 25, .4, .8, .4, .03, false);
        discard();
    }

    @Override
    public void onAntiMagic(MagicData magicData) {
        SummonManager.unsummon(this, SummonEvent.Ended.Reason.ANTI_MAGIC);
    }

    @Override
    public boolean doHurtTarget(Entity target) {
        return Utils.doMeleeAttack(this, target, SpellRegistry.SUMMON_VEX_SPELL.get().getDamageSource(level(), this, getSummoner()));
    }
}
```

`onUnSummon` is spelled `onUnsummon` now. `getSummoner()` and your goals stay the same.

`SummonManager` takes care of these for every summon now, so you don't call its helpers from your mob anymore. Delete each override that only called the helper:

| Override | 3.x helper |
| --- | --- |
| `die` | `onDeathHelper` |
| `onRemovedFromLevel` | `onRemovedHelper` |
| `isAlliedTo` | `isAlliedHelper` |
| `hurt` | `shouldIgnoreDamage` |
| `setSummoner`, and the constructor that takes an owner | `SummonManager.setOwner` |

## Asking who owns a mob

These moved from `SummonManager` to `SummonHelper`:

| | |
| --- | --- |
| `SummonHelper.getOwner(mob)` | The owner, or null if they're offline or in another dimension |
| `SummonHelper.isSummon(mob)` | Whether it has an owner |
| `SummonHelper.isOwnedBy(mob, CasterId.entity(player))` | Whether this player owns it |

If you track ownership your own way, keep doing that, and don't call `SummonManager.setOwner` on those mobs. Skillcasting would start managing them, so they would leave the world with their owner, expire, and not be able to change dimension.

Next: [Imbued items, scrolls, and spellbooks](/porting-4.0/7-items/)
