---
title: Attributes and schools
order: 2
---

# Attributes and schools

## Attributes

These four are part of the casting flow, so they belong to Skillcasting now. Mana, spell power, and spell resistance are magic, so those attributes stayed in Spells 'n Spellbooks' `AttributeRegistry`.

| 3.x | 4.0 | Id |
| --- | --- | --- |
| `AttributeRegistry.COOLDOWN_REDUCTION` | `SkillcastingAttributes.COOLDOWN_REDUCTION` | `skillcasting:cooldown_reduction` |
| `AttributeRegistry.CAST_TIME_REDUCTION` | `SkillcastingAttributes.CAST_TIME_REDUCTION` | `skillcasting:cast_time_reduction` |
| `AttributeRegistry.CASTING_MOVESPEED` | `SkillcastingAttributes.CASTING_MOVESPEED` | `skillcasting:casting_movespeed` |
| `AttributeRegistry.SUMMON_DAMAGE` | `SkillcastingAttributes.SUMMON_DAMAGE` | `skillcasting:summon_damage` |

`SkillcastingAttributes.SUMMON_HEALTH` is new.

**Handwritten JSON breaks without a compile error.** Any file that uses one of these ids by name has to change: Apotheosis gems, Iron's Gems 'n Jewelry materials, Tetra materials, upgrade orbs, recipes, loot tables. The port script fixes the ones in `src`. It can't reach datapacks you ship separately or config files your players already have.

For your own attributes, use NeoForge's `PercentageAttribute` where you had `MagicPercentAttribute`, and vanilla's `RangedAttribute` where you had `MagicRangedAttribute`.

## Schools

`SchoolType` has a builder. The fire school, before and after:

```java
// 3.x
public static final Supplier<SchoolType> FIRE = registerSchool(new SchoolType(
        FIRE_RESOURCE,
        ModTags.FIRE_FOCUS,
        Component.translatable("school.irons_spellbooks.fire").withStyle(ChatFormatting.GOLD),
        AttributeRegistry.FIRE_SPELL_POWER,
        AttributeRegistry.FIRE_MAGIC_RESIST,
        SoundRegistry.FIRE_CAST,
        ISSDamageTypes.FIRE_MAGIC
));
```

```java
// 4.0
public static final DeferredHolder<SchoolType, SchoolType> FIRE = SCHOOLS.register("fire", () -> SchoolType.builder()
        .focus(ModTags.FIRE_FOCUS)
        .displayName(Component.translatable("school.irons_spellbooks.fire").withStyle(ChatFormatting.GOLD))
        .powerComponent(SpellcastingComponentTypes.FIRE_POWER_MULTIPLIER)
        .powerAttribute(AttributeRegistry.FIRE_SPELL_POWER)
        .resistanceAttribute(AttributeRegistry.FIRE_MAGIC_RESIST)
        .castSound(SoundRegistry.FIRE_CAST)
        .damageType(ISSDamageTypes.FIRE_MAGIC)
        .build());
```

`powerComponent` is the new part. A cast stores the caster's school power on its `CastContext`, and each school needs its own component to store it in. Register one for yours:

```java
public static final DeferredRegister<ComponentType<?>> COMPONENT_TYPES =
        DeferredRegister.create(SkillcastingRegistries.COMPONENT_TYPE_REGISTRY_KEY, YourMod.MODID);

public static final DeferredHolder<ComponentType<?>, ComponentType<Float>> FIRE_POWER_MULTIPLIER =
        COMPONENT_TYPES.register("fire_power", () -> ComponentType.<Float>builder()
                .persisted(Codec.FLOAT)
                .synced(ByteBufCodecs.FLOAT)
                .build());
```

`ComponentType` here is `io.redspace.skillcasting.component.ComponentType`, not vanilla's `DataComponentType`. Register `COMPONENT_TYPES` on your mod event bus like any other deferred register.

The two booleans at the end of the 3.x constructor are now `.requiresLearning()` and `.noLooting()`.

`SchoolType` can't be extended anymore. If you overrode `getPowerFor`, override `getSpellPowerMultiplier(castContext)` in your spells instead.

Next: [Spells](/porting-4.0/3-spells/)
